Some business applications need to show the BPMN and the execution history of workflows. There are
open source tools for this (for example [bpmn.io](https://bpmn.io/)). You feed them with the BPMN
XML of a workflow and with its execution history. VanillaBP provides all the data a BPMN viewer
needs, with three methods of `ProcessService`:

1. **The process definitions used by a workflow:**

   ```java
   List<ProcessDefinition> getProcessDefinitions(
      A workflowAggregate,
      String historyContext) throws WorkflowNotFoundException;
   ```
2. **The BPMN XML of a process definition:**

   ```java
   InputStream getBpmnXml(String processDefinitionId) throws ProcessDefinitionNotFoundException;
   ```
3. **The execution history of a workflow:**

   ```java
   WorkflowHistory getWorkflowHistory(
       A workflowAggregate,
       String historyContext) throws WorkflowNotFoundException;
   ```

Together these parts give the complete BPMN XML and execution history of a workflow. The blueprint
calls all three:

```java
@Component
@Transactional
public class Workflow {

  @Autowired
  private ProcessService<Aggregate> bpms;
  ...
  public List<ProcessDefinition> processDefinitions(
      final Aggregate loanApproval,
      final String historyContext) {

    return bpms.getProcessDefinitions(loanApproval, historyContext);

  }

  public InputStream bpmnXml(
      final String processDefinitionId) {

    return bpms.getBpmnXml(processDefinitionId);

  }

  public WorkflowHistory history(
      final Aggregate loanApproval,
      final String historyContext) {

    return bpms.getWorkflowHistory(loanApproval, historyContext);

  }

}
```

From the blueprint [`bpmn-history-and-diagram`](https://github.com/vanillabp-blueprints/bpmn-history-and-diagram-springboot),
file [`Workflow.java`](https://github.com/vanillabp-blueprints/bpmn-history-and-diagram-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/Workflow.java).
The blueprint serves the three over HTTP.

## Showing the BPMN of a simple workflow

A simple workflow may have a single process definition. Call `getProcessDefinitions` with a
workflow aggregate and a null history context. It returns a list with exactly one process
definition. The returned `ProcessDefinition` has a process definition id (`id()`) and some
metadata about the process: the BPMN process id and the version of the BPMN which runs the
workflow. Use the process definition id to get the BPMN XML with `getBpmnXml`:

```java
@Override
public Resource diagram(
    final String loanRequestId,
    final String processDefinitionId) {

  final var definitionId = processDefinitionId != null
      ? processDefinitionId
      : loanApproval
          .getProcessDefinitions(loanRequestId, null)
          .getFirst()
          .id();

  return new InputStreamResource(loanApproval.getBpmnXml(definitionId));

}
```

From the same blueprint, file [`ApiController.java`](https://github.com/vanillabp-blueprints/bpmn-history-and-diagram-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/ApiController.java).
`loanApproval` is the business service of the blueprint. It loads the aggregate and calls the
`Workflow` class above.

The process definition id is an opaque string, so do not read anything into it. VanillaBP adds the
adapter which can find it to the own id of the BPMS. It does so because a workflow may run on any
configured BPMS, and `getBpmnXml` gets no aggregate to work it out from. Pass the id back
unchanged.

Users usually want to see the BPMN coloured by the current state of the workflow.
`getWorkflowHistory` provides the data for this. The `WorkflowHistory` holds the time the workflow
started, the time it ended (if it has ended), and the execution history of each element of the
workflow (`elementsHistory`).

The items in `elementsHistory` are sorted by the order in which they ran. Each
`WorkflowElementHistory` says when the element ran (start time, and end time if it has ended), and
whether there is an error or the element was canceled. Use the element id to find the right element
in the BPMN viewer and colour it. The attribute `elementType` names the kind of element as a
`WorkflowElementType` (`SERVICE_TASK`, `USER_TASK`, `EXCLUSIVE_GATEWAY` and so on). It is `UNKNOWN`
for a BPMS which does not report types in its history.

*Hint:* Whether the element history is available depends on the BPMS and its configuration. If it
is not available, the list is null. Which items are recorded also depends on the BPMS. Some record
only activities (like service tasks). Others also record the elements in between (like flow nodes
and gateways).

## Showing the BPMN of a complex workflow

Sometimes a BPMN process model gets too complex for a single process definition. Then you split it
into several process definitions, each in a BPMN file of its own, and use them in the main process
through [call activities](Call-activities). This builds a tree of process definitions.

Showing such workflows takes a bit more work. The viewer may let the user go down the tree by
clicking a call activity in the BPMN, which shows the BPMN model of that sub-process. There are two
cases:

1. The call activity has not run yet. The user expects to see the BPMN version of the sub-process
   which will run next.
2. The call activity has already run. The user expects to see the BPMN version of the sub-process
   which ran.

While a workflow runs for a long time, the software and the BPMN model may be updated, and with
them the sub-processes. So a sub-process which ran a while ago may differ from the one which will
run next.

`getProcessDefinitions` returns a list of process definitions. It includes all sub-processes, in
the version which will run in the future. The attribute `usedByElements` of each result is null
for the main process definition. For the others it holds the ids of all call activities which use
this definition.

You may want to show the model of a call activity, with the elements which already ran coloured.
For this, the `WorkflowElementHistory` returned by `getWorkflowHistory` has the attribute
`secondaryWorkflowHistoryContext` for each call activity which already ran. Use this value to go
down the tree of process definitions: call `getProcessDefinitions` with the history context of
that call activity, and you get the next level.

A viewer may show the path the user went down, with a link on each step back to the processes
above or to the main process.

What each BPMS reports, and what you get for an ended workflow or right after the start, is on the
page [Viewing workflows](https://github.com/vanillabp/adapter-platform-integration/wiki/Viewing-workflows)
of the VanillaBP wiki.
