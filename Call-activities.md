A BPMN model can be split up with a call activity. Your business code does not run it. The
workflow system reads it and starts another process instance, based on another BPMN.

There are two reasons why you may want to split a BPMN model into several smaller models.

## Decomposition: a call activity hides complexity

![Call activity](https://raw.githubusercontent.com/vanillabp/spi-for-java/main/readme/callactivity_propertiespanel.png)

*Screenshot of [Camunda Modeler](https://camunda.com/en/download/modeler/)*

Here the workflow aggregate of the root workflow is also used for the workflows started by call
activities. The reason: you could still put the content of the called BPMN into the parent BPMN,
for example as an embedded subprocess.

Both processes belong to the same workflow aggregate, and the aggregate has exactly one
`ProcessService` (that is what `ProcessService<Aggregate>` injects). So the called process is
declared as a *secondary* process of the class which declares the process to be started:

```java
@Component
@WorkflowService(
    workflowAggregateClass = Aggregate.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "loan_approval"),
    secondaryBpmnProcesses = @BpmnProcess(bpmnProcessId = "risk_assessment"))
public class WorkflowTaskHandler {

  @Autowired
  private Service loanApproval;

  @WorkflowTask
  public void retrieveCreditRating(
      final Aggregate loanRequest) {

    loanApproval.assessCreditRating(loanRequest);

  }

  ...
}
```

From the blueprint [`bpmn-call-activity-decomposition`](https://github.com/vanillabp-blueprints/bpmn-call-activity-decomposition-springboot),
file [`WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-call-activity-decomposition-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/WorkflowTaskHandler.java).
`retrieveCreditRating` is a task of `loan_approval`. The tasks of the called process
`risk_assessment` are in a class of their own, see below.

The handlers of the called process may be in a class of their own. That class declares the same
`bpmnProcess` and the same secondary process. VanillaBP wires the tasks of a process to the classes
which declare it, so a class without the secondary process would leave its tasks without a method,
and the start says so:

```java
@Component("riskAssessmentTaskHandler")
@WorkflowService(
    workflowAggregateClass = Aggregate.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "loan_approval"),
    secondaryBpmnProcesses = @BpmnProcess(bpmnProcessId = "risk_assessment"))
public class WorkflowTaskHandler {
  ...
  @WorkflowTask
  public void checkCollateral(
      final Aggregate loanRequest) {

    loanApproval.checkCollateral(loanRequest);

  }
  ...
}
```

From the blueprint [`bpmn-call-activity-decomposition`](https://github.com/vanillabp-blueprints/bpmn-call-activity-decomposition-springboot),
file [`riskassessment/WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-call-activity-decomposition-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/riskassessment/WorkflowTaskHandler.java).
The bean is named because the class of the calling process has the same simple name.

What does **not** work: two classes of one workflow aggregate which declare different processes as
their `bpmnProcess`. `startWorkflow` starts one process, and which one must not depend on the order
in which classes are found. VanillaBP reports this while the application starts (Quarkus: while it
is built), and names both classes and both processes.

The blueprint [`bpmn-process-sections`](https://github.com/vanillabp-blueprints/bpmn-process-sections-springboot)
shows another split of the same kind. An error which leaves a called process is covered on the page
[Workflow tasks](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#an-error-which-leaves-a-called-process)
of the VanillaBP wiki.

## Reuse: a call activity runs a section other processes use too

Here the called process is used by several parent processes, in different contexts. So it needs a
workflow aggregate of its own.

For this, the target process is not modelled as a call activity but as a collapsed pool. The BPMN
uses a service task instead of a call activity.

![Reuse as a participant](https://raw.githubusercontent.com/vanillabp-blueprints/bpmn-call-activity-reuse-springboot/main/docs/loan_approval.png)

*The loan approval of the blueprint [`bpmn-call-activity-reuse`](https://github.com/vanillabp-blueprints/bpmn-call-activity-reuse-springboot),
rendered from its BPMN file*

The pool is an ordinary process with its own workflow service:

```java
@Component("creditCheckTaskHandler")
@WorkflowService(
    workflowAggregateClass = Aggregate.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "credit_check"))
public class WorkflowTaskHandler {
  ...
}
```

From the blueprint [`bpmn-call-activity-reuse`](https://github.com/vanillabp-blueprints/bpmn-call-activity-reuse-springboot),
file [`creditcheck/WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-call-activity-reuse-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/creditcheck/WorkflowTaskHandler.java).
`Aggregate` is the workflow aggregate of the credit check, not the one of a caller. A loan
approval and an overdraft request both use this process.

The handler of the service task in the calling process starts the other process with
`startWorkflow` of its `ProcessService`. That runs in the transaction of the task, so both are
committed together. The calling process then waits at a message catch event. The last task of
the called process reports the result. In the blueprint it publishes an event, and each caller
listens for it, writes the result onto its own aggregate and correlates the message:

```java
@EventListener
public void onCreditChecked(
    final CreditChecked creditCheck) {

  if (!Service.CREDIT_CHECK_REQUESTER.equals(creditCheck.requestedBy())) {
    return;
  }

  loanApproval.creditChecked(creditCheck.caseId(), creditCheck.score());

}
```

From the blueprint [`bpmn-call-activity-reuse`](https://github.com/vanillabp-blueprints/bpmn-call-activity-reuse-springboot),
file [`CreditCheckedListener.java`](https://github.com/vanillabp-blueprints/bpmn-call-activity-reuse-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/CreditCheckedListener.java).
The called process does not call its callers back. Then it would have to know each of them.
It keeps who asked and for which case as plain values, and hands them back with the result.

The result has to come after the caller waits at its message event. The credit check of the
blueprint waits for an answer of its own first, so that is always the case. A called process
without a wait state may report within the transaction which started it, while nothing waits
yet. Then give the message a time to live, see
[Message correlation](https://github.com/vanillabp/adapter-platform-integration/wiki/Message-correlation#a-message-which-comes-before-the-workflow-waits-for-it)
in the VanillaBP wiki.
