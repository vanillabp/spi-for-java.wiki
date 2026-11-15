This wiki describes the SPI for Java of VanillaBP 2.0, the current major version. For VanillaBP 1,
read the [README of release 1.1.0](https://github.com/vanillabp/spi-for-java/blob/1.1.0/README.md).
The wiki does not keep older versions. Each one stays in git with the release it belongs to.

The SPI for Java is the API your business code is written against: a few annotations, one service
and some value types. This wiki says what each of them does. How you set VanillaBP up in an
application is a different question. The [VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)
answers it: workflow modules, aggregate persistence, configuration, and the platform you run on
(Spring Boot or Quarkus). It also links to the wiki of each BPMS adapter. The pages here link to
it wherever a topic goes on over there.

## Every example is a blueprint

Every example in this wiki is about approving a loan. A customer asks for an amount, a credit
rating is retrieved, partners are asked for an offer, and the request is decided. The
[VanillaBP blueprints](https://github.com/vanillabp-blueprints) implement this business case, one
pattern per repository.

Most code snippets on these pages are taken from a blueprint, and a link under the snippet leads
to the file. The blueprint compiles this code and runs it in its integration tests. So the snippet
is code which works today. Some topics have no blueprint yet. There the example is written into
the page, and the page says so.

The blueprints name their classes after the role they play. Each blueprint holds exactly one
workflow, so there is no need for more:

| Class in a blueprint  | What it is                                                                            |
|-----------------------|---------------------------------------------------------------------------------------|
| `Aggregate`           | the workflow aggregate, an entity which holds the data of one workflow                |
| `Workflow`            | the bean which calls `ProcessService`: it starts workflows and answers tasks          |
| `WorkflowTaskHandler` | the bean annotated with `@WorkflowService`: its methods do the work of the BPMN tasks |
| `Service`             | the business service: it does the work, and it knows nothing about processes          |

The process id (`loan_approval`), the message names, the task names and the attributes of the
aggregate are the same in every blueprint.

## Pages

1. [The workflow aggregate](The-workflow-aggregate)<br>
   The entity which holds the data of a workflow, its natural id, and which part of it the BPMS
   gets to see.
1. [Starting and ending workflows](Starting-and-ending-workflows)<br>
   `startWorkflow`, the start by message, the start nobody asked VanillaBP for, and the
   notification that a workflow ended.
1. [Wiring a process](Wiring-a-process)<br>
   How `@WorkflowService` connects a class to a BPMN process.
1. [Wiring a task](Wiring-a-task)<br>
   How `@WorkflowTask` connects a method to a BPMN task, what the method gets and what it may
   throw.
1. [Wiring an expression](Wiring-an-expression)<br>
   How a condition or a timer in the model reads your aggregate.
1. [Messages and signals](Messages-and-signals)<br>
   Waking up one workflow with a message, and many with a signal.
1. [Versions of a process](Versions-of-a-process)<br>
   Methods which serve only some versions of a BPMN process.
1. [Call activities](Call-activities)<br>
   A process split into several BPMN models.
1. [Multi-instance](Multi-instance)<br>
   What a task learns about the iteration it runs in.
1. [User tasks and asynchronous tasks](User-tasks-and-asynchronous-tasks)<br>
   Tasks which stay open until your application answers them.
1. [The process service](The-process-service)<br>
   Every operation of `ProcessService` in one place, and the exceptions they throw.
1. [Showing BPMN and history](Showing-BPMN-and-history)<br>
   What a BPMN viewer needs, and how to get it.

What the SPI is, why it exists and which adapters implement it is on the
[landing page of the repository](https://github.com/vanillabp/spi-for-java#readme).
