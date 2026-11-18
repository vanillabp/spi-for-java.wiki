Sometimes a BPMN model changes in a way older workflows cannot follow. Then you can tell VanillaBP
which versions of the process a method serves:

```java
@Component
@WorkflowService(
    workflowAggregateClass = Aggregate.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "loan_approval"))
public class WorkflowTaskHandler {

  @Autowired
  private Service loanApproval;

  @WorkflowTask(taskDefinition = "assessRisk", version = ">1")
  public void assessRiskAutomatically(
      final Aggregate loanRequest) {

    loanApproval.assessRiskAutomatically(loanRequest);

  }

}
```

From the blueprint [`bpmn-versioning`](https://github.com/vanillabp-blueprints/bpmn-versioning-springboot),
file [`WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-versioning-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/WorkflowTaskHandler.java).
The method serves every version after the first one. The method for version 1 serves the same
task definition. It is in a class of its own, see [A range for a whole class](#a-range-for-a-whole-class)
below. The blueprint deploys a second version of the model while workflows of the first one
still run.

The version is the version of the deployed process **definition**, as the BPMS counts it. Camunda 7
and Camunda 8 count integers upwards per BPMN process id. It is not a version your application
makes up. Instead of that number, a boundary may name a **version tag** given in the model
(`camunda:versionTag` in Camunda 7, `zeebe:versionTag` in Camunda 8). Teams usually put their
release name there.

Valid formats:

* missing attribute or `'*'`: every version
* `'3'`: only version "3"
* `'release-2024'`: every version tagged that way
* `'1-3'` or `'v1.0..v2.0'`: a range, both boundaries included
* `'<3'` / `'<=3'`, `'>3'` / `'>=3'`: open ended. With `=` the boundary is included, without it
  the boundary is excluded

Ranges accept `..` as well as `-` as their separator. Use `..` whenever a boundary is a version tag
which contains a `-`. "Greater" and "less" mean the order of deployment. For a BPMS which counts
versions upwards, that is the numeric order.

`@WorkflowStartedByBpms` and `@WorkflowEnded` have the same attribute, with the same meaning.

Two things are worth knowing. Several methods may serve one BPMN element if their versions do not
overlap. Overlapping ranges are a mistake, and VanillaBP reports it when the application starts,
naming both methods. And a BPMS which does not report the version of a process serves only methods
without a version.

## A range for a whole class

Sometimes a change is so big that a whole class of handlers belongs to the old model. Then declare
the range on the process, not on every method. `@BpmnProcess(version = ...)` is the fallback of all
three method annotations:

```java
@Component
@WorkflowService(
    workflowAggregateClass = Aggregate.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "loan_approval", version = "1"))
public class WorkflowTaskHandlerOfVersion1 {

  @Autowired
  private Service loanApproval;

  @WorkflowTask(taskDefinition = "assessRisk")
  public void assessRiskManually(
      final Aggregate loanRequest) {

    loanApproval.assessRiskManually(loanRequest);

  }

}
```

From the blueprint [`bpmn-versioning`](https://github.com/vanillabp-blueprints/bpmn-versioning-springboot),
file [`WorkflowTaskHandlerOfVersion1.java`](https://github.com/vanillabp-blueprints/bpmn-versioning-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/WorkflowTaskHandlerOfVersion1.java).
The method names no version, so it serves version 1, the range of its class. The method for
the later versions stays in `WorkflowTaskHandler` and names its range itself. When no workflow
runs on version 1 any more, the class is deleted as a whole.

A method which names its own range keeps it exactly as written, even if it reaches outside the
range of its class. The two are not intersected. A range you cannot read off the annotation in
front of you is worse than a repeated one. Every declaration carries its own version, also the
entries of `secondaryBpmnProcesses`. So a method which serves elements of two processes inherits
the range of each process separately. Two classes may declare the same process, one per generation
of the model, if their ranges do not overlap. That is what this is for.

There is one surprise. A method which INHERITS a range is as restricted as a method which names
one. So a BPMS which reports no version reaches neither of them. To serve such a delivery, you need
a method whose class names no version either.

## Renaming a BPMN process

Renaming the BPMN process itself is the one refactoring which reaches into the BPMS. It is the
second reason why `secondaryBpmnProcesses` exists. The old id stays in the BPMS, with every version
ever deployed under it and with the workflows still running on them. So name it as a secondary
process, together with the versions the BPMS still holds under it. Then the methods of your class
keep serving those workflows until the last of them ends. Again an example written for this page:

```java
@WorkflowService(
        workflowAggregateClass = OrderApproval.class,
        bpmnProcess = @BpmnProcess(bpmnProcessId = "OrderApproval"),
        secondaryBpmnProcesses = @BpmnProcess(bpmnProcessId = "order_approval", version = "1-3"))
```

The BPMS counts each id from 1. So the versions of the old id and of the new one are different
models with the same numbers. The
[recipe for a rename](https://github.com/vanillabp/adapter-platform-integration/wiki/Renaming-a-BPMN-process)
in the VanillaBP wiki goes through it step by step, including what the application says on the
next start.

What each BPMS can tell about versions, and which versions your start deploys, is on the page
[Workflow tasks](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#versions-of-a-process)
of the VanillaBP wiki.
