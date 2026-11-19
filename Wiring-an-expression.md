Expressions are used in two main cases:

1. A path has to be chosen (exclusive gateway, inclusive gateway, conditional flows)

   ![Sequence flow condition](https://raw.githubusercontent.com/vanillabp/spi-for-java/main/readme/expression_propertiespanel.png)

   *Screenshot of [Camunda Modeler](https://camunda.com/en/download/modeler/)*

2. A value has to be calculated (for example a number of business days as a timer definition)

   ![Timer expression](https://raw.githubusercontent.com/vanillabp/spi-for-java/main/readme/timer_propertiespanel.png)

   *Screenshot of [Camunda Modeler](https://camunda.com/en/download/modeler/)*

The expression in the BPMN reads the value from the [workflow aggregate](The-workflow-aggregate).
It uses a getter, or the named field if there is no getter. A getter can also compute the result
on the fly:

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
  @SyncWithBPMS
  private Integer amount;

  @Column
  private Integer creditRating;

  @Column
  private String ratingBand;
  ...
  @SyncWithBPMS
  public boolean isRatedAcceptable() {

    return "acceptable".equals(ratingBand);

  }

  @SyncWithBPMS
  public boolean isRatedForManualReview() {

    return "review".equals(ratingBand);

  }

}
```

From the blueprint [`bpmn-gateways`](https://github.com/vanillabp-blueprints/bpmn-gateways-springboot),
file [`model/Aggregate.java`](https://github.com/vanillabp-blueprints/bpmn-gateways-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/model/Aggregate.java).
The gateways of its model read `ratedAcceptable`, `ratedForManualReview` and `amount >= 10000`.

A getter is worth it: the model asks a question (`ratedAcceptable`) instead of comparing values
itself. The data behind the answer can still change. So `ratingBand` can become an enum or three
columns later, and neither the BPMN nor a running workflow notices.

A getter may also calculate the value of a timer:

```java
  public static final int LARGE_LOAN = 10000;

  public static final String COOL_OFF_PERIOD = "PT10S";

  public static final String COOL_OFF_PERIOD_OF_A_LARGE_LOAN = "PT20S";
  ...
  @SyncWithBPMS
  public String getCoolOffPeriod() {

    return amount >= LARGE_LOAN ? COOL_OFF_PERIOD_OF_A_LARGE_LOAN : COOL_OFF_PERIOD;

  }
```

From the blueprint [`bpmn-timer`](https://github.com/vanillabp-blueprints/bpmn-timer-springboot),
file [`model/Aggregate.java`](https://github.com/vanillabp-blueprints/bpmn-timer-springboot/blob/main/loan-approval/src/main/java/blueprint/workflowmodule/loanapproval/model/Aggregate.java).
Its cool-off timer reads `${coolOffPeriod}` on Camunda 7 and `=coolOffPeriod` on Camunda 8. A
large loan gives the customer twice as long to withdraw. The rule is Java, so it can change,
for example to count business days, and the BPMN stays the same.

The BPMS does not call the getter when the workflow reaches the timer. It reads the value
VanillaBP wrote at the last sync point, in this blueprint at the end of the task right before
the timer. A value worked out from the amount is still right then. A getter which counts from
`Instant.now()` is as old as that sync point, so let it count from a point in time the
aggregate stores.

There is no magic behind this. VanillaBP writes the values of your workflow aggregate, getters
included, as process variables whenever it talks to the BPMS for the workflow. The BPMS evaluates
the expression against those variables. Which values reach the BPMS at all is decided by
`@SyncWithBPMS` and `@NoSyncWithBPMS`, see
[What the BPMS gets to see](The-workflow-aggregate#what-the-bpms-gets-to-see). How a deadline gets
into a timer is on the page [Timers](https://github.com/vanillabp/adapter-platform-integration/wiki/Timers)
of the VanillaBP wiki.
