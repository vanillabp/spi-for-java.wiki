Your business code starts a workflow or correlates a message, usually because of a business event
(for example a user clicks a button). Wiring a process, a task or an expression is different. It
connects BPMN elements to your software components, and here the workflow system starts the
action. So the engine needs markers which tell it where to find the code to run.

The binding uses names, in an aspect-oriented style. It is based on the BPMN process id:

![BPMN Process ID](https://raw.githubusercontent.com/vanillabp/spi-for-java/main/readme/process_propertiespanel.png)

*Screenshot of [Camunda Modeler](https://camunda.com/en/download/modeler/)*

## BPMN-first approach

If the BPMN file is given and its process id is not the class name, map the class with the
`bpmnProcess` attribute of `@WorkflowService`:

```java
@Component
@WorkflowService(
    workflowAggregateClass = Aggregate.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "loan_approval"))
public class WorkflowTaskHandler {
  ...
}
```

From the blueprint [`bpmn-service-task`](https://github.com/vanillabp-blueprints/bpmn-service-task-springboot),
file [`WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-service-task-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/WorkflowTaskHandler.java).
Every blueprint wires its process this way.

The attribute `workflowAggregateClass` is mandatory. It names the class used as the
[workflow aggregate](The-workflow-aggregate) of this workflow.

## Software-first approach

Developers may use BPMN and a BPMN engine to make their software easier to read and to maintain,
because it takes a lot of coding away. In this case the class may be written first.

Use the class name as the process id in the BPMN. Then `@WorkflowService` without `bpmnProcess` is
all it takes. No blueprint uses this, so here is an example written for this page:

```java
@Component
@WorkflowService(workflowAggregateClass = LoanApproval.class)
public class LoanApprovalService {
  ...
}
```

The BPMN then carries `LoanApprovalService` as its process id, and nothing else is needed.

## Several classes for one process

If the class gets too big because the workflow has many tasks, you can annotate several classes
with the same `@WorkflowService` annotation. Just do not wire a task twice. If a method is wired
twice anyway, this is found at startup and reported with an exception.

Put the annotation on the class which holds the `@WorkflowTask` methods. An interface with the
annotation is refused. So is an annotation of your own which contains it. The message names the
type and the classes which brought it in. The reason: Java does not inherit a method annotation
from an interface. So the handlers you wrote would not be the ones VanillaBP finds, and Spring
Boot and Quarkus would not even find the same ones. If several classes should share one
declaration, put it on a common superclass. A superclass is inherited, and that works.

One workflow aggregate belongs to one process, the one `startWorkflow` starts. A second process
of the same aggregate is declared as a secondary process, see [Call activities](Call-activities).
What the start checks about all this is on the page
[Workflow tasks](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#wiring-validation-at-startup)
of the VanillaBP wiki.
