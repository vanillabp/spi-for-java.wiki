Like [wiring a process](Wiring-a-process), the task binding uses names. It works for service
tasks, send tasks, business rule tasks and user tasks.

![Task definition](https://raw.githubusercontent.com/vanillabp/spi-for-java/main/readme/task_propertiespanel.png)

*Screenshot of [Camunda Modeler](https://camunda.com/en/download/modeler/)*

The `@WorkflowTask` annotation marks the method which is responsible for a BPMN task:

```java
@Component
@WorkflowService(
    workflowAggregateClass = Aggregate.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "loan_approval"))
public class WorkflowTaskHandler {

  @Autowired
  private Service loanApproval;

  @WorkflowTask
  public void retrieveCreditRating(
      final Aggregate loanRequest,
      @TaskParam("ratingProvider") final String provider) {

    loanApproval.assessCreditRating(loanRequest, provider);

  }

}
```

From the blueprint [`bpmn-service-task`](https://github.com/vanillabp-blueprints/bpmn-service-task-springboot),
file [`WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-service-task-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/WorkflowTaskHandler.java).

## Software-first approach

Without attributes, the BPMN task definition has to carry the name of the method, here
`retrieveCreditRating`, as in the screenshot above. Most blueprints wire their tasks this way.

## BPMN-first approach

If the BPMN is given and its name does not match the name of the method, map it with the
attribute `taskDefinition`:

```java
@WorkflowTask(taskDefinition = "assessRisk", version = ">1")
public void assessRiskAutomatically(
    final Aggregate loanRequest) {

  loanApproval.assessRiskAutomatically(loanRequest);

}
```

From the blueprint [`bpmn-versioning`](https://github.com/vanillabp-blueprints/bpmn-versioning-springboot),
file [`WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-versioning-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/WorkflowTaskHandler.java).
The attribute `version` is explained in [Versions of a process](Versions-of-a-process).

Or wire the task by its BPMN id. An id is unique within the process, so it picks exactly one
element, even where a model uses one task definition for several elements. One method may also
serve several BPMN elements, because the annotation is repeatable. The compiler collects the
annotations in the container `@WorkflowTasks`. Both ways may be mixed on one method:

```java
@WorkflowTask(taskDefinition = "sendApprovalLetter")
@WorkflowTask(id = "ServiceTask_SendRejectionLetter")
public void informCustomer(
    final Aggregate loanRequest) {

  loanApproval.informCustomer(loanRequest);

}
```

From the blueprint [`bpmn-service-task`](https://github.com/vanillabp-blueprints/bpmn-service-task-springboot),
file [`WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-service-task-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/WorkflowTaskHandler.java).
The model of the blueprint sends a letter after each outcome. Its two letter tasks carry the task
definitions `sendApprovalLetter` and `sendRejectionLetter`, and one method serves both.

## The workflow aggregate as argument

Each workflow has an entity record as its [workflow aggregate](The-workflow-aggregate). So whenever
a task method is called, it gets one parameter: the workflow aggregate with the values of the
current workflow.

Task methods return no value. They work on the data of the workflow aggregate, and they store new
data there if needed. So just change the field values of the aggregate. VanillaBP saves it after
the method returns.

## Values the model maps into the task

A BPMN task may carry an input mapping. With it a model hands a task a value which the aggregate
does not hold. A parameter annotated with `@TaskParam` picks up such a value, like
`@TaskParam("ratingProvider")` in the example above.

This is the only way a value comes *into* your code without passing the aggregate. It is a value of
the model. So the model may point the task at another rating provider, and the code does not
change.

The parameter may be a `String`, any of the number types, a `Boolean` or `Object`. VanillaBP
converts what the BPMS reported into the type you declared. A number is converted only if the
conversion keeps the number as it is. So a `BigDecimal` of `120.50` reaches a `Double` parameter as
`120.5`. The same value bound to an `int` does not arrive as `120`. Instead the task ends with a
message which names the value and the type. Declare the parameter as `Object` if you want to see
the value the way your BPMS sent it. The [README of the migration
adapter](https://github.com/vanillabp/adapter-platform-integration/blob/main/migration-adapter/README.md)
lists the pairs. Some declarations are reported when the application starts, and you confirm them
once in the configuration. See
[What a `@TaskParam` may be declared as](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#what-a-taskparam-may-be-declared-as).

## The transaction is VanillaBP's

VanillaBP loads the aggregate, calls the method and saves the aggregate, all in one transaction of
its own. Do not declare a transaction of your own on a workflow service class or on a
`@WorkflowTask` method. It would join the transaction of VanillaBP. As soon as a `TaskException`
passes, it would mark the transaction rollback-only. Then everything the method wrote is thrown
away, although the workflow takes the BPMN error path. VanillaBP does not let that happen
unnoticed: it refuses to start and names the method. Methods which call `ProcessService` do need
their own transaction, so annotate those instead.

A bean further down the call chain may have a transaction annotation. Then tell it not to roll back
for a `TaskException`, as the business service of the blueprint does in the next section.

## What a task method may throw

A task method can end badly in two ways, and the BPMN reacts differently to each of them:

```java
@Transactional(noRollbackFor = TaskException.class)
public void assessCreditRating(
    final Aggregate loanApproval,
    final String provider) {

  if (loanApproval.getCreditRating() != null) {

    log.info(
        "Loan approval '{}' is rated already, nothing to do",
        loanApproval.getLoanRequestId());
    return;

  }

  final var rating = creditRatings.rate(
      provider,
      loanApproval.getLoanRequestId(),
      loanApproval.getAmount());

  loanApproval.setCreditRating(rating);
  loanApproval.setRatedBy(provider);
  ...
  if (rating < properties.getMinimumRating()) {

    loanApproval.setRejectionReason("rating "
        + rating
        + " is below the minimum of "
        + properties.getMinimumRating());
    ...
    throw new TaskException(LOAN_REJECTED);

  }

}
```

From the blueprint [`bpmn-service-task`](https://github.com/vanillabp-blueprints/bpmn-service-task-springboot),
file [`Service.java`](https://github.com/vanillabp-blueprints/bpmn-service-task-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/Service.java).
The task method `retrieveCreditRating` above calls it.

A `TaskException` is not a failure. It names a BPMN error code, here `loan-rejected`, and the
workflow leaves the task through the matching error boundary event. Everything the method wrote
onto the aggregate **is committed** on the way out, including the rejection reason. If a model has a
separate error name and error code, use the second constructor, which takes both
(`new TaskException("Loan rejected", "loan-rejected")`). You read them with `getErrorName()` and
`getErrorCode()`.

Every other exception is a technical failure. Here it is the exception the rating client throws
when the provider does not answer. Nothing is committed, and the BPMS retries the way it always
does. The model and the method decide together which of the two happened. That is why the
transaction has to stay with VanillaBP.

The first thing the method does is check whether there is a rating already. A remote BPMS may
deliver the same task more than once. So write a task method in a way that it can run again, and
let the state of the aggregate decide what is left to do.

The blueprint runs all three outcomes. [`bpmn-error-escalation`](https://github.com/vanillabp-blueprints/bpmn-error-escalation-springboot)
shows what a model does with the error afterwards. How often a failed task is tried, and how
VanillaBP handles a repeated delivery, is on the page
[Workflow tasks](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#what-happens-when-my-handler-throws)
of the VanillaBP wiki.
