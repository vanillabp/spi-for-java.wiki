A message wakes up one workflow. A signal wakes up every workflow which waits for it. Neither of
them carries data to the BPMS. The page
[Message correlation](https://github.com/vanillabp/adapter-platform-integration/wiki/Message-correlation)
of the VanillaBP wiki says what happens underneath, and what each BPMS needs in the model.

## Correlate an incoming message

Some BPMN elements wait for external messages, for example receive tasks and message catch events.
The content of the message usually goes into the workflow aggregate, so the next tasks can use it.

The incoming message also wakes up the workflow, so it goes on with whatever comes after the
"sleeping" receive task. This is called message correlation. It is based on the name of the
message registered for the receive task.

*Important:* The content of the message is *never* sent to the BPMS. The workflow aggregate is the
single source of truth. BPMN logic (expressions, conditions) reads data from the workflow
aggregate, not from message payloads. So copy any data of the incoming message into the workflow
aggregate before you correlate the message:

```java
public void contractSigned(
    final String loanRequestId,
    final String signedBy) {

  final var loanApproval = loanApprovals
      .findById(loanRequestId)
      .orElseThrow(() -> new IllegalArgumentException("Unknown loan request '"
          + loanRequestId
          + "'"));

  if (loanApproval.getContractSignedBy() != null) {
    ...
    return;

  }

  loanApproval.setContractSignedBy(signedBy);

  workflow.contractSigned(loanApproval);
  ...
}
```

From the blueprint [`bpmn-message-correlation`](https://github.com/vanillabp-blueprints/bpmn-message-correlation-springboot),
file [`Service.java`](https://github.com/vanillabp-blueprints/bpmn-message-correlation-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/Service.java).
Then use the `ProcessService` to correlate the message:

```java
@Component
@Transactional
public class Workflow {

  @Autowired
  private ProcessService<Aggregate> bpms;

  public static final String CONTRACT_SIGNED = "ContractSigned";
  ...
  public void contractSigned(
      final Aggregate loanApproval) {

    bpms.correlateMessage(loanApproval, CONTRACT_SIGNED);

  }

}
```

From the same blueprint, file [`Workflow.java`](https://github.com/vanillabp-blueprints/bpmn-message-correlation-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/Workflow.java).

VanillaBP finds the workflow by the id of the aggregate, so no correlation key is modelled and none
is passed. If no configured BPMS knows the workflow, a `WorkflowNotFoundException` says so. The
message is not lost silently (`TaskOperationsDispatchTest#unknownWorkflowRaisesGuidingException`
of the platform integration, on both platforms).

If several receive tasks "wait" for the same message, pass a correlation id as the third
parameter: `correlateMessage(aggregate, messageName, correlationId)`. See
[Correlation ids](https://github.com/vanillabp/adapter-platform-integration/wiki/Message-correlation#correlation-ids-several-occurrences-of-the-same-message).

To start a new workflow by a message start event, use `startWorkflowByMessage` instead. See
[Starting and ending workflows](Starting-and-ending-workflows#start-by-message) and the blueprint
[`bpmn-message-start`](https://github.com/vanillabp-blueprints/bpmn-message-start-springboot).

## Broadcast a signal

A BPMN signal is a broadcast. Every element waiting for it reacts, and processes with a signal
start event are started by it. So `sendSignal` takes no workflow aggregate. Unlike a message, a
signal is not addressed to one workflow:

```java
@Component
@Transactional
public class Workflow {

  @Autowired
  private ProcessService<Aggregate> bpms;

  public static final String INTEREST_RATE_PUBLISHED = "InterestRatePublished";
  ...
  public void interestRatePublished() {

    bpms.sendSignal(INTEREST_RATE_PUBLISHED);

  }

}
```

From the blueprint [`bpmn-signals`](https://github.com/vanillabp-blueprints/bpmn-signals-springboot),
file [`Workflow.java`](https://github.com/vanillabp-blueprints/bpmn-signals-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/Workflow.java).
The blueprint runs a broadcast against several waiting workflows.

Pass the signal name as it is written in the model. VanillaBP adds the name scoping of the workflow
module. No payload travels with the signal, for the same reason a message carries none: the
workflow aggregate is the single source of truth. When the receiving workflows wake up, they have
to find whatever they need in the data of the application.

The broadcast is limited to the **workflow module** of the service you called. It reaches the
processes of that module, but not other modules. It is addressed with the tenant and client of
each adapter the module is deployed to. If the module prefixes its identifiers, the signal name
gets the prefix too. To reach several workflow modules, send the signal through the
`ProcessService` of each of them. Which modules are meant is a business decision.

Within the module, the signal reaches every BPMS the module is deployed to. That keeps a broadcast
complete while workflows move from one BPMS to another. Call it in a transaction. An embedded BPMS
broadcasts inside that transaction. For a remote BPMS, the outbox entry which carries the broadcast
is written in it. So a rollback takes the broadcast with it either way. A signal has nothing to
recognize a repetition by, so a redelivered entry may broadcast twice. Do not expect exactly-once
delivery.

A signal is not buffered either. It reaches whoever waits for it at that very moment. A workflow
which reaches its catch event a moment later gets nothing. If a delivery has to wait for its
recipient, correlate a message to that workflow instead. See
[Signals are not messages](https://github.com/vanillabp/adapter-platform-integration/wiki/Message-correlation#signals-are-not-messages).
