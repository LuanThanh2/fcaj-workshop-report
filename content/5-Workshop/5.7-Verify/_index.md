---
title: "Testing and validation"
date: 2026-12-20T00:00:00+07:00
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### Step 1. Check the store before placing an order

From folder `05`, check all five deployments. Append `/topology` to the storefront URL from section 5.6 to see the health of the four internal services.

{{< lab-commands "verify" "Check the deployments and product count" >}}

On 20 December 2026, the home page returned HTTP 200, the catalog contained 12 products and [Topology](http://retail-store-http-ip-mode-1259408925.us-east-1.elb.amazonaws.com/topology) showed 4/4 services HEALTHY.

Before placing an order, open **Amazon SQS → Queues → retail-dev-orders-queue**. Record the number of available messages for comparison after checkout.

{{< lab-commands "sqs" "Read the available message count" >}}

### Step 2. Choose a product and add it to the cart

Open [Retail Store](http://retail-store-http-ip-mode-1259408925.us-east-1.elb.amazonaws.com/) in a separate browser session, select **Explore** and click the Aqua Ace GT car.

![Select Aqua Ace GT in the product catalog](../../../static/images/5-Workshop/retail-store/guide-choose.png)

Leave Quantity at 1, select **Add to Loadout** once and open the cart icon at the top right.

![Quantity, Add to Loadout and the cart icon before adding the item](../../../static/images/5-Workshop/retail-store/guide-add.png)

Loadout is the shopping cart. Check that the car name and quantity match our selection.

To compare the cart with its stored data, open **DynamoDB → Tables → Items**. Under Indexes, check the index name from section 5.5 and select **Explore table items** at the top right.

![The Indexes tab and Explore table items button for the Items table](../../../static/images/5-Workshop/retail-store/guide-dynamodb-query.png)

If the test customer ID is available, choose **Query**, select `idx_global_customerId` and enter the `customerId` for this session. Check the quantity of the product just added. Limit the query to the test cart.

### Step 3. Confirm the order

1. Return to the cart and select **Start Equipment Requisition** to begin checkout.
2. Enter a fictional address, choose delivery and review the item. Use test payment details only.
3. Select **Purchase** once. Save the order ID from the confirmation page.

> If the page is slow, check for the order and inspect logs before retrying to avoid a duplicate purchase.

### Step 4. Match the ID with Orders

In the private lab, enter the full ID at the prompt. This check requires `services/proxy` access and reads the order list before filtering by ID.

{{< lab-commands "order" "Look up the order through the Orders API" >}}

The image below shows the order lookup result and the number of items left in the cart.

![Orders returned one matching order and the DynamoDB cart quantity returned to zero](../../../static/images/5-Workshop/retail-store/guide-result.png)

- The first line shows exactly 1 order matching the confirmation ID.
- The second line shows the DynamoDB cart quantity returned to 0.

Earlier, the cart and the Checkout session read from Redis each held one item. Repeat the SQS check from step 1. The available message count rose from 0 to 1 during our test. This is an [approximate count](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueAttributes.html). Confirming processing of a specific event requires evidence from the consumer.

<details>
<summary>Testing through the internal UI service</summary>

The team also tested the transaction by forwarding a port to the UI service. To repeat that path, open a second terminal with the same kubeconfig, run the command below and use `http://127.0.0.1:8080/` throughout the session. Press **Ctrl+C** to stop. Measure the ALB separately in step 5.

{{< lab-commands "forward" "Forward a local port to UI for internal testing" >}}

</details>

### Step 5. Read logs and measure response times

In K9s, select the default namespace, type `:pods`, select a checkout Pod and press **l** for logs. Compare orders logs over the same period. For a missing order, check the PostgreSQL connection and SQS publishing errors.

{{< lab-commands "logs" "Read recent logs and cluster events" >}}

Now measure the home page through the ALB. Send five requests with a one-second pause between them.

{{< lab-commands "latency" "Time five requests from the workstation" >}}

![The five requests through the ALB took 837, 872, 824, 766 and 766 milliseconds](../../../static/images/5-Workshop/retail-store/guide-latency-en.svg)

All five returned HTTP 200. The median was 824 ms. The client measurement includes connection time and downloading the response. These five requests describe this test run only.

### Step 6. Monitor the application in CloudWatch

After testing the storefront in the browser, we can check how many requests the ALB received each minute.

In CloudWatch, open **Metrics → Classic metrics**. On the Browse tab, select ApplicationELB.

![Open Classic metrics and choose ApplicationELB on the Browse tab](../../../static/images/5-Workshop/retail-store/guide-cw-browse.png)

Choose **Per AppELB Metrics**. Find `retail-store-http-ip-mode` in the LoadBalancer column and select the RequestCount row.

![Selecting RequestCount for the Retail Store ALB](../../../static/images/5-Workshop/retail-store/guide-cw-alb.png)

Open **Graphed metrics**. Set Statistic to Sum, Period to 1 minute and choose the time range. Each point represents the requests counted during one minute.

![The ALB RequestCount graph shows one-minute sums and a peak of 13 requests](../../../static/images/5-Workshop/retail-store/guide-cw-requests.png)

In the three hours shown, the busiest minute was 08:11 UTC, or 15:11 in Vietnam, on 20 December 2026, with 13 requests. The graph covers all traffic through the ALB in that window, including requests beyond the five measurements in step 5.

Select the corresponding metric in the same list to examine response times or application errors.

| Question | Metric | Statistic |
| --- | --- | --- |
| How many requests did the ALB route? | `RequestCount` | Sum |
| How long until the target starts sending headers? | `TargetResponseTime` | Average |
| How many 5xx errors did the target return? | `HTTPCode_Target_5XX_Count` | Sum |

Optional exercise. To detect consecutive unhealthy readings, open **Alarms → Create alarm**. Choose `UnHealthyHostCount` for this ALB and target group. Set Minimum > 0, a one-minute period, 2 out of 2 periods and missing data set to `missing`.

Name the alarm retail-ui-unhealthy. Review costs before creation. Compare History with **EC2 → Target Groups → Targets**. This is a suggested configuration. We did not record an alarm firing during the test.

After saving evidence with private details removed, we can [clean up resources](../5.8-Cleanup/_index.md).
