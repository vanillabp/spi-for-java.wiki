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

![Reuse as a participant](https://raw.githubusercontent.com/vanillabp/spi-for-java/main/readme/call-activity.png)

*Screenshot of [Camunda Modeler](https://camunda.com/en/download/modeler/)*

The pool is an ordinary process with its own workflow service. No blueprint shows this yet, so
here is an example written for this page:

```java
@Component
@WorkflowService(workflowAggregateClass = Payment.class)
public class ChargeAccount {
  ...
}
```
