A user task is a task which a human does. The BPMN engine stops and waits until the human input
(for example from a graphical user interface) is reported through an API. Asynchronous service
tasks work the same way, for example a call to an external service which confirms after a while by
calling a REST endpoint.

## The task id

In both cases you need a reference id to complete the task once the work is done, by a human or by
a service. This reference id is called the *task id*, and you get it with the `@TaskId`
annotation:

```java
@Component
@WorkflowService(
    workflowAggregateClass = Aggregate.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "loan_approval"))
public class WorkflowTaskHandler {
  ...
  @WorkflowTask
  public void assessRisk(
      final Aggregate loanRequest,
      @TaskId final String taskId,
      @TaskEvent final TaskEvent.Event event) {

    switch (event) {
      case CREATED -> loanApproval.riskAssessmentOpened(loanRequest, taskId);
      case CANCELED -> loanApproval.riskAssessmentClosed(loanRequest);
      default -> throw new IllegalStateException("Unexpected task event '"
          + event
          + "'");
    }

  }
  ...
}
```

From the blueprint [`bpmn-user-task`](https://github.com/vanillabp-blueprints/bpmn-user-task-springboot),
file [`WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-user-task-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/WorkflowTaskHandler.java).
On `CREATED`, the business service stores the task id on the aggregate
(`loanApproval.setRiskAssessmentTaskId(taskId)`). On `CANCELED`, it removes it again.

The `@TaskId` parameter makes the task asynchronous. When the method returns, the task is **not**
completed, and the workflow stays there until the application says otherwise. The same method
without the parameter would complete the task by returning.

*Heads up:* Some task methods cannot be processed asynchronously, for example if the task is not a
user task, or if the BPMN engine does not support asynchronous tasks. If such a method asks for the
task id, it gets `null`.

## Task events

In the life cycle of an asynchronous task, there are two moments at which you may want the engine
to tell you something:

![User task life cycle](https://raw.githubusercontent.com/vanillabp/spi-for-java/main/readme/user-task.png)

A parameter annotated with `@TaskEvent` lets a method be called at one of these moments or at
both. Whether such a parameter is there, and its value, decide at which events the method is
called:

* `@TaskEvent(TaskEvent.Event.CREATED)`: the method is called only when the task is created.
* `@TaskEvent(TaskEvent.Event.CANCELED)`: the method is called only when the task is canceled (for
  example by an interrupting boundary event). Use it to remove a task id stored before.
* `@TaskEvent(TaskEvent.Event.ALL)`: the method is called twice, once for `CREATED` and once for
  `CANCELED`. This is the default if the `@TaskEvent` annotation has no value.
* No `@TaskEvent` annotation: the method is called only when the task is created.

The example above wants both, so it tells them apart itself with a `switch`. How these two events
relate to the life cycle BPMN describes is on the page
[Workflow tasks](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#two-task-events-and-the-life-cycle-bpmn-describes)
of the VanillaBP wiki.

## Completing asynchronous tasks

On the `CREATED` event of a user task, a method may for example send a notification to the user.
For an asynchronous task, it calls the external service. Store the task id you got. When the work
is done, you need it to tell the BPMN engine which task is done.

Four methods of `ProcessService` end such a task, one pair for each kind of task:

| Kind of task              | Regular answer                        | Answer taking the error path                       |
|---------------------------|---------------------------------------|----------------------------------------------------|
| user task                 | `completeUserTask(aggregate, taskId)` | `cancelUserTask(aggregate, taskId, bpmnErrorCode)` |
| asynchronous service task | `completeTask(aggregate, taskId)`     | `cancelTask(aggregate, taskId, bpmnErrorCode)`     |

The user task pair:

```java
@Component
@Transactional
public class Workflow {

  public static final String LOAN_WITHDRAWN = "loan-withdrawn";

  @Autowired
  private ProcessService<Aggregate> bpms;
  ...
  public void riskAssessed(
      final Aggregate loanApproval,
      final String taskId) {

    bpms.completeUserTask(loanApproval, taskId);

  }

  public void loanRequestWithdrawn(
      final Aggregate loanApproval,
      final String taskId) {

    bpms.cancelUserTask(loanApproval, taskId, LOAN_WITHDRAWN);

  }

}
```

From the blueprint [`bpmn-user-task`](https://github.com/vanillabp-blueprints/bpmn-user-task-springboot),
file [`Workflow.java`](https://github.com/vanillabp-blueprints/bpmn-user-task-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/Workflow.java).
The business service sets the result of the assessment on the aggregate first
(`loanApproval.setRiskAcceptable(riskIsAcceptable)`), and then calls `riskAssessed`.

The pair for an asynchronous service task:

```java
@Component
@Transactional
public class Workflow {

  public static final String PARTNER_REJECTED = "partner-rejected";

  @Autowired
  private ProcessService<Aggregate> bpms;
  ...
  public void partnerApproved(
      final Aggregate loanApproval,
      final String taskId) {

    bpms.completeTask(loanApproval, taskId);

  }

  public void partnerRejected(
      final Aggregate loanApproval,
      final String taskId) {

    bpms.cancelTask(loanApproval, taskId, PARTNER_REJECTED);

  }

}
```

From the blueprint [`bpmn-async-task`](https://github.com/vanillabp-blueprints/bpmn-async-task-springboot),
file [`Workflow.java`](https://github.com/vanillabp-blueprints/bpmn-async-task-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/Workflow.java).

The two "cancel" methods do not throw the task away. They end it by raising the given BPMN error
code. So the workflow leaves the task through the matching error boundary event, not through the
regular sequence flow. Both pairs need a transaction of the application. The aggregate is saved
together with the answer, and a remote BPMS is told only after that transaction has committed. So
a rollback leaves the task open, and the BPMS is not told about work which was undone.

VanillaBP finds the BPMS which holds the task by itself. It asks the configured adapters in their
order of priority. If none of them knows the id, a `TaskNotFoundException` explains why: the id is
wrong or outdated, the task was completed long ago, or the workflow was canceled. A task which is
just completed already is not an error. VanillaBP logs it and does nothing, so an answer which
arrives twice does no harm.

A workflow can be suspended in its BPMS, for example by an operator. While it is suspended, the
BPMS refuses every answer to its tasks. If VanillaBP learns this before your transaction commits,
the call raises a `WorkflowSuspendedException`. Your transaction rolls back and the task stays
open, so make the same call again after the workflow is resumed. If the workflow is suspended after
your commit, you get no exception. VanillaBP keeps the answer and gives it to the BPMS once the
workflow is resumed, however long that takes. A workflow started by a call activity is not
suspended together with its caller, so its tasks can still be answered.

More about this, and about tasks which stay open for a long time, is on the page
[Workflow tasks](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#completing-and-canceling-asynchronous-tasks)
of the VanillaBP wiki.
