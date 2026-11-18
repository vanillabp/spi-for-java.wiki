`ProcessService<A>` is the one bean your code calls to talk to a workflow. Its type parameter `A`
is the class of the [workflow aggregate](The-workflow-aggregate), so there is one bean per
workflow aggregate. Inject it where you need it:

```java
@Autowired
private ProcessService<Aggregate> bpms;
```

Every blueprint injects it in its class `Workflow`, and only there.

## Its operations

| Operation                                                                                 | What it does                                                  | Page                                                                                                 |
|-------------------------------------------------------------------------------------------|---------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| `startWorkflow(aggregate)`                                                                | saves the aggregate and starts a workflow                     | [Starting and ending workflows](Starting-and-ending-workflows#your-application-starts-it)            |
| `startWorkflowByMessage(aggregate, messageName)`                                          | the same, for a message start event                           | [Starting and ending workflows](Starting-and-ending-workflows#start-by-message)                      |
| `correlateMessage(aggregate, messageName)` and `(aggregate, messageName, correlationId)`  | wakes up the workflow which waits for the message             | [Messages and signals](Messages-and-signals#correlate-an-incoming-message)                           |
| `sendSignal(signalName)`                                                                  | broadcasts a signal within the workflow module                | [Messages and signals](Messages-and-signals#broadcast-a-signal)                                      |
| `aggregateChanged(aggregate)` and `(aggregate, taskId)`                                   | hands the shared values to the BPMS between the usual moments | [The workflow aggregate](The-workflow-aggregate#tell-the-bpms-that-the-aggregate-changed)            |
| `completeUserTask(aggregate, taskId)`, `cancelUserTask(aggregate, taskId, bpmnErrorCode)` | answers a user task                                           | [User tasks and asynchronous tasks](User-tasks-and-asynchronous-tasks#completing-asynchronous-tasks) |
| `completeTask(aggregate, taskId)`, `cancelTask(aggregate, taskId, bpmnErrorCode)`         | answers an asynchronous service task                          | [User tasks and asynchronous tasks](User-tasks-and-asynchronous-tasks#completing-asynchronous-tasks) |
| `getProcessDefinitions(aggregate, historyContext)`                                        | lists the process definitions a workflow uses                 | [Showing BPMN and history](Showing-BPMN-and-history)                                                 |
| `getBpmnXml(processDefinitionId)`                                                         | returns the BPMN XML of one process definition                | [Showing BPMN and history](Showing-BPMN-and-history)                                                 |
| `getWorkflowHistory(aggregate, historyContext)`                                           | returns what a workflow has done so far                       | [Showing BPMN and history](Showing-BPMN-and-history)                                                 |
| `getWorkflowModuleId()`                                                                   | names the workflow module of this bean                        | below                                                                                                |

Every operation which reaches a BPMS needs a transaction of the caller.

## The workflow module a service belongs to

```java
final var wired = context
    .getBeansOfType(ProcessService.class)
    .values()
    .stream()
    .map(ProcessService::getWorkflowModuleId)
    .collect(Collectors.toCollection(LinkedHashSet::new));
```

From the smoke test every blueprint ships, for example
[`ApplicationSmokeTest.java`](https://github.com/vanillabp-blueprints/module-single-springboot/blob/main/application/src/test/java/blueprint/application/ApplicationSmokeTest.java)
of the blueprint [`module-single`](https://github.com/vanillabp-blueprints/module-single-springboot).
It asks every `ProcessService` of the application for its workflow module, and checks that each
module on the classpath has one.

A `ProcessService` knows which
[workflow module](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules)
it was built for, and tells you. Applications ask for it where several modules share code, and the
code has to name the module it is working for right now: in a log line, or as the key of something
stored per module. It also answers the question "how far does a signal reach", because that is
exactly the scope of `sendSignal`.

## What the API throws

The API throws four exceptions, all of them unchecked.

* `WorkflowNotFoundException`, raised by `correlateMessage`, `aggregateChanged`,
  `getProcessDefinitions` and `getWorkflowHistory`: no configured BPMS knows a workflow for this
  aggregate. It never started, it ended long ago, or the id of the aggregate is not the one the
  workflow was started with.
* `TaskNotFoundException`, raised by `completeUserTask`, `cancelUserTask`, `completeTask` and
  `cancelTask`: no configured BPMS knows the given task. The id is wrong or outdated, the task was
  removed without being completed, or the workflow was canceled. A task which is just completed
  already is not an error: VanillaBP logs a warning and does nothing.
* `WorkflowSuspendedException`, raised by `completeUserTask`, `cancelUserTask`, `completeTask` and
  `cancelTask`: the workflow of the task is suspended in its BPMS. Your transaction rolls back and
  the task stays open. Make the same call again after the workflow is resumed. Not every BPMS can
  suspend a workflow. Camunda 7 can, and so can Camunda 8 from release line 8.10 on.
* `ProcessDefinitionNotFoundException`, raised by `getBpmnXml`: no configured BPMS can find this
  process definition id. The ids are opaque, and each adapter has its own namespace for them. So
  pass back what `getProcessDefinitions` reported, unchanged.

`TaskException` is not in this list, on purpose. The API does not raise it. Your own task method
throws it, and it is a [modelled business outcome](Wiring-a-task#what-a-task-method-may-throw),
not an error.

Each message names the adapters which were asked, in the order they were asked. So a failing call
says which BPMS was involved, and you need no debugger to find out.

The platform integration holds these promises with tests:
`TaskOperationsDispatchTest#unknownWorkflowRaisesGuidingException`,
`#unknownTaskRaisesGuidingException` and `#unknownUserTaskRaisesGuidingException` for
`WorkflowNotFoundException` and `TaskNotFoundException`,
`ViewerApiTest#unknownProcessDefinitionRaisesGuidingError` and
`#malformedProcessDefinitionIdRaisesGuidingError` for `ProcessDefinitionNotFoundException`, and
`TaskOperationsDispatchTest#completedTaskIsIdempotentNoOp` for the completed task, which logs a
warning and does nothing instead of throwing. Only a BPMS knows whether a workflow is suspended, so
the adapters hold the promise about `WorkflowSuspendedException`: `Camunda8SuspendedWorkflowIT` of
the Camunda 8 adapter and `Camunda7SuspendedWorkflowIT` of the Camunda 7 adapter.
