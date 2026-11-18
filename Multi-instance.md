![Multi-instance](https://raw.githubusercontent.com/vanillabp/spi-for-java/main/readme/multi-instance.png)

*Screenshot of [Camunda Modeler](https://camunda.com/en/download/modeler/)*

Multi-instance executions usually create a lot of process variables automatically:

1. The current element of the collection
2. The index of the current element
3. The total number of elements

To keep the values small which a BPMS has to serialize:

1. Iterate over a collection of ids the aggregate shares, or use `loop-cardinality` to define the
   number of iterations.
2. Don't hand the BPMS collections of complex objects.
3. If the collection changes while the workflow runs, use the attribute `completionCondition`.
4. Fetch what an iteration works on from the aggregate, based on the element or the index passed
   to the method.

The last item matters most. If the process engine handles the collection to get the current
element, this may not be done in the most efficient way. The engine does not know the details of
the data behind it (usually the workflow aggregate). So it is better to fetch the element in the
method the iteration is used for.

## Tasks

With multi-instance, a task method can get the current element (for tasks based on a collection),
the number of the current iteration and the total number of elements. To say which values you
want, add method parameters annotated with one of these annotations:

* `@MultiInstanceElement` to pass the current element
* `@MultiInstanceIndex` to pass the index of the current iteration, counted from zero
* `@MultiInstanceTotal` to pass the total number of iterations

Each of them names the BPMN id of the multi-instance element it asks about, because a method may
be inside more than one iteration at once:

```java
@Slf4j
@Component
@WorkflowService(
    workflowAggregateClass = Aggregate.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "loan_approval"))
public class WorkflowTaskHandler {

  private static final String REQUEST_PARTNER_OFFER = "ServiceTask_RequestPartnerOffer";
  ...
  @WorkflowTask
  public void requestPartnerOffer(
      final Aggregate loanRequest,
      @MultiInstanceElement(REQUEST_PARTNER_OFFER) final String partnerId,
      @MultiInstanceIndex(REQUEST_PARTNER_OFFER) final int index,
      @MultiInstanceTotal(REQUEST_PARTNER_OFFER) final int total) {

    log.info(
        "Asking partner {} of {} for loan approval '{}'",
        index + 1,
        total,
        loanRequest.getLoanRequestId());

    loanApproval.requestPartnerOffer(loanRequest, partnerId, index);

  }
  ...
}
```

From the blueprint [`bpmn-multi-instance-task`](https://github.com/vanillabp-blueprints/bpmn-multi-instance-task-springboot),
file [`WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-multi-instance-task-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/WorkflowTaskHandler.java).

A task based on a cardinality has no element to pass. So it asks for the index and fetches what it
needs itself:

```java
@WorkflowTask
public void sendContractCopy(
    final Aggregate loanRequest,
    @MultiInstanceIndex(SEND_CONTRACT_COPY) final int index) {

  loanApproval.sendContractCopy(loanRequest, index);

}
```

From the blueprint [`bpmn-multi-instance-task`](https://github.com/vanillabp-blueprints/bpmn-multi-instance-task-springboot),
file [`WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-multi-instance-task-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/WorkflowTaskHandler.java).
The business code reads the recipient of the copy from the aggregate by the index. The number of
iterations comes from a getter of the aggregate annotated `@SyncWithBPMS`, `getContractCopies()`.
Camunda 7 reads it as `loopCardinality`. Camunda 8 has no `loopCardinality`, so its model builds a
list of that length with FEEL, `inputCollection="=for copy in 1..contractCopies return copy"`.

## Embedded subprocesses

For a multi-instance embedded subprocess, the tasks inside that subprocess use the iteration. A
task inside such a subprocess asks about its iteration by naming the BPMN id of the subprocess. It
does so whether it is multi-instance itself or not:

```java
@WorkflowTask
public void summariseRegion(
    final Aggregate loanRequest,
    @MultiInstanceElement(IterationResolver.ASSESS_REGION) final String regionId,
    @MultiInstanceIndex(IterationResolver.ASSESS_REGION) final int index,
    @MultiInstanceTotal(IterationResolver.ASSESS_REGION) final int total) {
  ...
  loanApproval.summariseRegion(loanRequest, regionId, index);

}
```

From the blueprint [`bpmn-multi-instance-subprocess`](https://github.com/vanillabp-blueprints/bpmn-multi-instance-subprocess-springboot),
file [`WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-multi-instance-subprocess-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/WorkflowTaskHandler.java).
`IterationResolver.ASSESS_REGION` is the BPMN id `SubProcess_AssessRegion`.

## Nested multi-instance activities

A process can have more than one multi-instance context active at a time:

* a multi-instance task within a multi-instance embedded subprocess
* a multi-instance task within a multi-instance call activity
* a task within a multi-instance call activity within a multi-instance embedded subprocess
* and so on

For these cases, name a `MultiInstanceElementResolver` bean in the annotation
`@MultiInstanceElement`:

```java
@WorkflowTask
public void requestPartnerOffer(
    final Aggregate loanRequest,
    @MultiInstanceElement(resolverBean = IterationResolver.class) final Iteration iteration) {
  ...
  loanApproval.requestPartnerOffer(loanRequest, iteration.regionId(), iteration.partnerId());

}
```

A bean which implements the interface `MultiInstanceElementResolver` turns the current
multi-instance context into one object for the business method. This hides the complexity, and you
can reuse it for other tasks in the same BPMN context. The resolver names the elements it wants to
get and builds one value out of them:

```java
@Component
public class IterationResolver implements MultiInstanceElementResolver<Aggregate, Iteration> {

  static final String ASSESS_REGION = "SubProcess_AssessRegion";

  static final String REQUEST_PARTNER_OFFER = "ServiceTask_RequestPartnerOffer";

  @Override
  public Collection<String> getNames() {

    return List.of(ASSESS_REGION, REQUEST_PARTNER_OFFER);

  }

  @Override
  public Iteration resolve(
      final Aggregate loanApproval,
      final Map<String, MultiInstance<Object>> multiInstances) {

    final var region = multiInstances.get(ASSESS_REGION);
    final var partner = multiInstances.get(REQUEST_PARTNER_OFFER);

    return new Iteration(
        (String) region.getElement(), region.getIndex(), region.getTotal(), (String) partner.getElement(), partner
            .getIndex(), partner.getTotal());

  }

}
```

```java
public record Iteration(
                        String regionId,
                        int regionIndex,
                        int regions,
                        String partnerId,
                        int partnerIndex,
                        int partners) {
}
```

From the same blueprint, files [`IterationResolver.java`](https://github.com/vanillabp-blueprints/bpmn-multi-instance-subprocess-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/IterationResolver.java)
and [`Iteration.java`](https://github.com/vanillabp-blueprints/bpmn-multi-instance-subprocess-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/Iteration.java).

The key of the map is the BPMN id of the multi-instance element. The map is sorted from the
outermost iteration to the innermost one. Each entry tells the element, the index and the total of
its level. In this example, the region of the multi-instance embedded subprocess and the partner of
the multi-instance task inside it become one value, which says what the pair means.

A multi-instance embedded subprocess has a scope per iteration. If a task changes a value the
model reads in that scope, push it with the task id, see
[Tell the BPMS that the aggregate changed](The-workflow-aggregate#tell-the-bpms-that-the-aggregate-changed).
