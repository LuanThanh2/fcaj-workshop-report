---
title: "Verifying an order"
date: 2026-12-20T00:00:00+07:00
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### Layer 1 · Read-only checks

```bash
cd "$APP" || exit 1
kubectl config current-context
./verify.sh
kubectl -n default get ingress retail-store-http-ip-mode \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}{"\n"}'
```

On 20 December 2026 all five Deployments reported 1/1, the UI reached four backends, Catalog listed 12 products and the home page returned 200. The script checks availability and configured providers without placing an order.

### Layer 2 · Confirm a transaction

1. Record the queue count with the command below before checkout. Open the current ALB hostname over HTTP and start an isolated test cart.
2. Choose Aqua Ace GT if still available. Add one unit and compare the matching cart in DynamoDB → Explore items. Prefer a query on the test customer using `idx_global_customerId`.
3. Enter Checkout and use synthetic delivery and payment data. Confirm that the session retains the same cart.
4. Submit once, record the test ID and retrieve it through Orders. Compare it with the UI and reopen the cart. Repeat the SQS attribute query.

```bash
QUEUE_URL=$(terraform -chdir="$DATA" output -raw orders_sqs_queue_url)
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --region us-east-1 \
  --attribute-names ApproximateNumberOfMessages
```

**Test results.** The team connected to the UI through `kubectl port-forward`. DynamoDB and the Redis checkout session each recorded one item. After checkout, Orders returned exactly one order matching the confirmation ID and the cart quantity dropped to zero. The [approximate number of available SQS messages](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueAttributes.html) rose from zero to one. This metric alone cannot confirm the message contents or whether a consumer processed it.

#### Look up the order ID through the Orders API

Use the full ID from the confirmation screen. The command requires `services/proxy` permission and reads the order list locally before `jq` filters it. Run it only in an isolated lab with authorized synthetic data.

```bash
set -o pipefail
kubectl config current-context
read -r -p 'Order ID: ' ORDER_ID
kubectl -n default get --raw \
  '/api/v1/namespaces/default/services/http:orders:http/proxy/orders' |
  jq --arg id "$ORDER_ID" '
    if ($id | length) == 0 then error("Missing order ID")
    else [.[] | select(.id == $id)] | length end'
```

Expect `1`. If you see no match, check the ID and current EKS cluster before submitting another order.

### Layer 3 · Check capacity

Inspect all namespaces in K9s. The demo used 35 slots across 30 system and five application Pods. The five optional manifests in `04_Verification_Pods` passed server dry-run only. Avoid applying the entire stage 05 folder recursively. Capture node capacity, Healthy targets and the matching order with identifiers masked.
