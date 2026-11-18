Usually a workflow needs data to do its job. This might be a customer id or an order id. For the
loan approval it is the requested amount and the credit rating retrieved for it. In VanillaBP this
data lives in an entity of your application, the *workflow aggregate*:

```java
@Entity
@Table(name = "LOAN_APPROVAL")
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
@NoSyncWithBPMS
public class Aggregate {

  @Id
  private String loanRequestId;

  @Column
  private Integer amount;

  @Column
  private Integer creditRating;

  @Column
  private String ratedBy;

  @Column
  private String rejectionReason;

}
```

From the blueprint [`bpmn-service-task`](https://github.com/vanillabp-blueprints/bpmn-service-task-springboot),
file [`model/Aggregate.java`](https://github.com/vanillabp-blueprints/bpmn-service-task-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/model/Aggregate.java).

This data belongs to exactly one workflow (a running instance of a BPMN process), and the workflow
has exactly this data. VanillaBP stores these values in an entity of its own for each workflow. In
domain-driven design (DDD) this whole tree is called *an aggregate*.

If you use JPA to persist the aggregate, the entity may be split up into several sub-entities
(many-to-many, one-to-many and many-to-one relations, and embedded objects). But the root of that
tree is the record connected to the workflow. You can also use another persistence technology
than JPA, for example MongoDB. The page
[Workflow aggregates](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#aggregate-persistence)
of the VanillaBP wiki lists what is supported.

## Natural ids

The aggregate above uses a natural id as its primary key: `loanRequestId`. So if the same process
is started twice for one natural key, the second start is found to be a duplicate and is rejected.

A natural id is a primary key which identifies exactly one business case. That might be an order
id, a trouble ticket id, or a checksum calculated from the attributes of the use case.

Choose this natural id with care. It is used to find duplicate requests, which can happen in a
distributed system which tolerates faults. You can also use an auto-increment value or a UUID, but
then duplicates are not found.

The id also addresses the workflow in every later call, because there is no technical workflow id
in this API. So the value has to exist before the workflow starts, and it must not change
afterwards. A key which the persistence layer hands out on flush is fine. A value the business
edits later is not, because the BPMS remembers the one it was given.

## No process variables

If you know a workflow system, you may know process variables. They store information the
workflow needs to make decisions, for example in sequence flow conditions. VanillaBP has no
process variables in its API. The workflow system [reads the workflow aggregate
instead](Wiring-an-expression).

Why we do not use process variables:

1. BPMN
   1. Process variables have no schema, so they are hard to document and to test.
   2. With process variables, the "contract" between your BPMN model and your code can become
      hard to see.
   3. There is no type safety for the information the process needs.
   4. The code and the process definition are tightly coupled.
2. Operation of workflows
   1. Old (historic) process variables have to be cleaned up, or they fill up your database. Even
      the clean-up itself costs database work.
   2. Process variables tend to clutter the execution context, because developers usually do not
      clean them up. The longer a process runs, the more unused variables are stored.
   3. For call activities, *all* process variables are copied by default, even the temporary and
      unused ones.
   4. Process variables may have complex types which change over time. Migrating such values is
      hard work.

Under the hood, a BPMS still needs the values its models read. VanillaBP writes them as process
variables whenever it talks to the BPMS for the workflow. You declare on the aggregate which
values those are, as the next section shows. No application code ever names a process variable.

## What the BPMS gets to see

An aggregate holds what the business case needs. A BPMS needs only the part which the model reads.
`@SyncWithBPMS` and `@NoSyncWithBPMS` say which part that is. Both work on the aggregate class, on
an attribute and on a getter, and the more specific declaration wins:

```java
@Entity
@Table(name = "LOAN_APPROVAL")
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
@NoSyncWithBPMS
public class Aggregate {

  @Id
  private String loanRequestId;

  @Column
  private Integer amount;

  @Column
  private String customerName;

  @Column
  private Integer creditRating;

  @Enumerated(EnumType.STRING)
  @Column
  private RiskClass riskClass;

  @Column
  private String outcome;

  @SyncWithBPMS
  public boolean isApprovableWithoutReview() {

    return riskClass == RiskClass.LOW;

  }

  @SyncWithBPMS
  public boolean isWorthAManualReview() {

    return riskClass == RiskClass.MEDIUM;

  }

}
```

From the blueprint [`bpmn-aggregate-decoupling`](https://github.com/vanillabp-blueprints/bpmn-aggregate-decoupling-springboot),
file [`model/Aggregate.java`](https://github.com/vanillabp-blueprints/bpmn-aggregate-decoupling-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/model/Aggregate.java).

Nothing is shared by default, because of `@NoSyncWithBPMS` on the class. The exception is the id,
which VanillaBP always shares. The two getters are shared, because they are the questions the
model asks. The name of the customer has no reason to leave the application, because no condition
reads it.

An attribute without either annotation behaves like its owner. The owner is the aggregate class,
or the attribute it belongs to (nested objects and collection elements included). The outermost
default belongs to the BPMS adapter, and every VanillaBP adapter shares everything. So an aggregate
without any annotation reaches its model completely, on an embedded engine as well as on a remote
one. A model can read the same attributes wherever it runs.

Declaring it anyway keeps a model portable. An embedded engine could read the aggregate live
instead. An application which relies on that takes the wrong branch on every remote BPMS, and
nobody notices. Declaring it also keeps the payload small and honest.

The VanillaBP wiki goes into the details: when the values are written, which types may travel, and
what the start checks about your expressions. See
[Fine-grained control over attributes synchronized to the BPMS](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms).

## Tell the BPMS that the aggregate changed

VanillaBP hands the shared state of the aggregate to the BPMS when it talks to it anyway: when a
workflow starts, when a `@WorkflowTask` method finishes, when a task is completed or canceled, and
when a message is correlated. Sometimes a change has to arrive between those moments. A
conditional event may wait for it, or a gateway may be evaluated before your next task runs.

In the blueprint [`bpmn-timer`](https://github.com/vanillabp-blueprints/bpmn-timer-springboot) the customer may withdraw while the workflow waits
for a timer. A gateway behind the timer reads `withdrawn`. The business code sets it and tells
`Workflow`:

```java
loanApproval.setWithdrawn(true);

workflow.loanWithdrawn(loanApproval);
```

From file [`Service.java`](https://github.com/vanillabp-blueprints/bpmn-timer-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/Service.java). `Workflow` tells the BPMS:

```java
public void loanWithdrawn(
    final Aggregate loanApproval) {

  bpms.aggregateChanged(loanApproval);

}
```

From the same blueprint, file [`Workflow.java`](https://github.com/vanillabp-blueprints/bpmn-timer-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/Workflow.java).
While the timer waits, VanillaBP does not talk to the BPMS for this workflow. Without the call
the gateway reads the value of the last push, `false`, and the workflow asks the partner
although the customer withdrew. The test of the blueprint proves the call on every BPMS.

This call does not decide WHAT is pushed. That stays the part of the aggregate shared with the
BPMS, see above. The call only says "look again", and the aggregate stays the single source of
truth.

The second overload chooses the scope. No blueprint uses it yet:

```java
bpms.aggregateChanged(loanApproval, taskId);
```

With a task id, the values go into the scope that task RUNS in: the process, an embedded
subprocess, or one iteration of a multi-instance embedded subprocess. Multi-instance work needs
this. Every iteration has a scope of its own, and a write for the whole workflow would let one
iteration overwrite the values of another. It is also the scope an event subprocess with a
conditional start event listens on. The task's own context is skipped on purpose. Values there
would serve a boundary event of that task, and they would be gone with the task.

It does **not** write the global scope of the workflow as well. So a gateway after the
multi-instance sees the older state, unless you also push globally. Pass the task id your
[`@TaskId`](User-tasks-and-asynchronous-tasks#the-task-id) parameter received.

Call it in a transaction, like every operation which reaches a BPMS. If the workflow has already
ended, the push does nothing except log a warning. If no BPMS knows the workflow, it raises a
`WorkflowNotFoundException`. In both cases the aggregate is saved. You can repeat a push without
harm, because the values are read when the push happens, not when it was scheduled.

What a BPMS does with the new values is up to the BPMS. Camunda 7 evaluates the conditions of
waiting conditional events again. Others just keep the values until something reads them. See
[Telling the BPMS that the aggregate changed](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#telling-the-bpms-that-the-aggregate-changed)
in the VanillaBP wiki.
