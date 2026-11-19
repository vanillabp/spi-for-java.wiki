A workflow starts in one of two ways. Your application asks for it, or the BPMS starts it on its
own. This page shows the API for both, and the method which learns that a workflow has ended.
The page [Starting workflows](https://github.com/vanillabp/adapter-platform-integration/wiki/Starting-workflows)
of the VanillaBP wiki says what happens underneath, and what each BPMS supports.

## Your application starts it

There is a ready-to-use bean called `ProcessService`. It is generic, and its type parameter is the
class of the workflow aggregate. Inject it, and call `startWorkflow` with a new aggregate:

```java
@Component
@Transactional
public class Workflow {

  @Autowired
  private ProcessService<Aggregate> bpms;

  public void loanRequested(
      final Aggregate loanApproval) {

    bpms.startWorkflow(loanApproval);

  }

}
```

From the blueprint [`bpmn-service-task`](https://github.com/vanillabp-blueprints/bpmn-service-task-springboot),
file [`Workflow.java`](https://github.com/vanillabp-blueprints/bpmn-service-task-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/Workflow.java).
The class `Service` of the blueprint builds the aggregate and calls `loanRequested`. That is
usually the reaction to a business event, for example a user who clicks a button.

The aggregate is persisted and the workflow is started in the transaction of the caller. So a
workflow without its aggregate cannot happen. The method returns the persisted aggregate. Where the
persistence layer works that way (for example JPA), it is attached.

The `@Transactional` is on the class which calls `ProcessService`, and on no class with
`@WorkflowTask` methods. Starting a workflow needs a transaction of yours. A task method must not
have one. [Wiring a task](Wiring-a-task#the-transaction-is-vanillabps) says why.

### Start by message

If the process starts with a message start event instead of a plain start event, use
`startWorkflowByMessage(aggregate, messageName)`:

```java
@Component
@Transactional
public class Workflow {

  @Autowired
  private ProcessService<Aggregate> bpms;

  public static final String LOAN_REQUESTED = "LoanRequested";

  public void loanRequested(
      final Aggregate loanApproval) {

    bpms.startWorkflowByMessage(loanApproval, LOAN_REQUESTED);

  }

}
```

From the blueprint [`bpmn-message-start`](https://github.com/vanillabp-blueprints/bpmn-message-start-springboot),
file [`Workflow.java`](https://github.com/vanillabp-blueprints/bpmn-message-start-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/Workflow.java).

Only the *name* of the message reaches the BPMS. Put whatever the message carried on the aggregate
before the call. This is the same rule as for [correlating a
message](Messages-and-signals#correlate-an-incoming-message). The aggregate may be new or saved
already.

## A workflow nobody started through VanillaBP

Some workflows start without anybody asking VanillaBP. A timer start event fires. A signal start
event receives a broadcast. The condition of a conditional start event becomes true. Or somebody
with access to the BPMS starts the process directly. Then nobody gives VanillaBP an aggregate, so
your workflow service has to build one. Annotate a method with `@WorkflowStartedByBpms`:

```java
@Component("nightlyReviewTaskHandler")
@WorkflowService(
    workflowAggregateClass = Aggregate.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "nightly_review"))
public class WorkflowTaskHandler {

  @Autowired
  private Service nightlyReview;

  @WorkflowStartedByBpms
  public Aggregate reviewDue(
      final BpmsStartTrigger trigger) {

    return nightlyReview.reviewDue(trigger);

  }
  ...
}
```

From the blueprint [`bpmn-bpms-initiated-start`](https://github.com/vanillabp-blueprints/bpmn-bpms-initiated-start-springboot),
file [`nightlyreview/WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-bpms-initiated-start-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/nightlyreview/WorkflowTaskHandler.java).
The process has a timer start event and a signal start event, and the method serves both.

The aggregate you return names the workflow. The id of a workflow is the id of its workflow
aggregate, and you assign it. You do it here, or you let the persistence layer assign one on save.
VanillaBP then tells the BPMS about it.

The method may take a `BpmsStartTrigger` and process variables via `@TaskParam`, in any order. A
`@WorkflowTask` method gets its parameters the same way. The trigger says which kind of start
event fired (`NONE`, `MESSAGE`, `TIMER`, `SIGNAL` or `CONDITIONAL`), the name of the signal if it
was one, and the BPMN id of the start event. It carries no time. If the time matters, put it into
the model as an expression, read it as a `@TaskParam` and store it on your aggregate. The blueprint
does this in its task `reviewPendingApprovals`.

If one process has several start events and the aggregate differs per event, name the event in
`id`. Each start event then gets a method of its own, and VanillaBP calls only the method of the
event which fired:

```java
@WorkflowStartedByBpms(id = SCHEDULED_REVIEW)
public Aggregate reviewIsDue() {

  return portfolioReview.scheduled();

}

@WorkflowStartedByBpms(id = REVIEW_REQUESTED)
public Aggregate reviewWasRequested(
    final BpmsStartTrigger trigger) {

  return portfolioReview.requested(trigger.signalName());

}
```

From the blueprint [`bpmn-timer-start-event`](https://github.com/vanillabp-blueprints/bpmn-timer-start-event-springboot),
file [`portfolioreview/WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-timer-start-event-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/portfolioreview/WorkflowTaskHandler.java).
`SCHEDULED_REVIEW` and `REVIEW_REQUESTED` are constants of that class which hold the BPMN ids of
a timer start event and a signal start event. The method for the timer takes no parameter,
because `id` already says which event fired. Every start event which the BPMS fires on its own
needs a method, and an `id` which names no start event of the process stops the boot as well.
Do not add a method without `id` next to such methods. It serves every start event, so two
methods would serve one event.

A process which is never started past VanillaBP needs no such method. If one is started that way
anyway, VanillaBP refuses the start with a message which shows the method to write. The BPMS turns
the refusal into an incident. A workflow you started through `startWorkflow` never reaches the
method, because it already has its id and its aggregate.

Whether your BPMS can serve such a start at all, and how VanillaBP tells the two kinds of start
apart, is on the page
[Starting workflows](https://github.com/vanillabp/adapter-platform-integration/wiki/Starting-workflows#a-workflow-nobody-started-through-vanillabp).

## When a workflow ends

Annotate a method with `@WorkflowEnded`, and it is called when a workflow has finished. You do not
need a service task in front of every end event:

```java
@Component
@WorkflowService(
    workflowAggregateClass = Aggregate.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "loan_approval"))
public class WorkflowTaskHandler {
  ...
  @WorkflowEnded
  public void loanApprovalEnded(
      final Aggregate loanRequest,
      final WorkflowEnd end) {

    loanApproval.closed(loanRequest, end);

  }

}
```

From the blueprint [`bpmn-workflow-ended`](https://github.com/vanillabp-blueprints/bpmn-workflow-ended-springboot),
file [`WorkflowTaskHandler.java`](https://github.com/vanillabp-blueprints/bpmn-workflow-ended-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/WorkflowTaskHandler.java).

VanillaBP loads the workflow aggregate, calls the method and saves the aggregate. The annotation is
optional, and a model without it costs nothing: adapters add their listener only where such a
method exists. The method may take the aggregate and a `WorkflowEnd` in any order. `WorkflowEnd`
says when the workflow ended (`time()`) and which end event it reached (`endEventId()`), if the
BPMS reports one. Its `kind()` says whether the workflow `COMPLETED` or was `CANCELED` without
reaching an end event. An adapter whose BPMS cannot tell the two apart reports `COMPLETED` and
says so in its documentation, because a made-up difference would be worse than none.

Two things are worth knowing. The notification arrives **at least once**, so write the method in a
way that running it twice does no harm (idempotent). And whether it runs in the transaction which
ended the workflow depends on the BPMS. An embedded engine ends the workflow and calls the method
in one transaction. A remote BPMS sends the notification afterwards (`WorkflowEndedTest` of the
platform integration covers both, `embeddedBpmsJoinTheCallersTransaction` and
`withoutAMethodNothingHappens`). That the same notification may arrive twice is an assumption
about the BPMS, not something a test produces. If a BPMS acknowledged every notification exactly
once, the method would not need to be idempotent, and none of the supported ones does that. What a
BPMS can report about the kind of end also differs. See
[When a workflow ends](https://github.com/vanillabp/adapter-platform-integration/wiki/Starting-workflows#when-a-workflow-ends).

`@WorkflowStartedByBpms` and `@WorkflowEnded` both take a `version` attribute, like
`@WorkflowTask`. See [Versions of a process](Versions-of-a-process).
