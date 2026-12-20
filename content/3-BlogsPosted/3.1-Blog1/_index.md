---
title: "Integrating Amazon ElastiCache for Redis with DynamoDB using AWS Lambda"
date: 2026-12-20T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
aliases:
  - "/3-blogstranslated/3.1-blog1/"
---

[View the post in AWS Study Group VN](https://www.facebook.com/groups/660548818043427/posts/2376810173083941/) · [Photo on Facebook](https://www.facebook.com/photo?fbid=1737262281148239&set=gm.2376810173083941&idorvanity=660548818043427&locale=vi_VN)

## Why does a serverless solution still need EC2?

One detail in [Nir Mashkowski’s AWS Database Blog article](https://aws.amazon.com/blogs/database/the-serverless-way-integrating-amazon-elasticache-with-other-aws-services/) caught my attention. The diagram puts an EC2 instance between Amazon ElastiCache and AWS Lambda. If Lambda writes the data to DynamoDB, what does EC2 do?

The answer lies in the way Redis announces a change. I compared the Go code running on EC2 and in Lambda with the results shown in the AWS article.

### 1. Why move data from Redis to DynamoDB?

Suppose a retailer wants to know what shoppers put in their carts, including those who left without buying anything. Looking only at completed orders would leave out those selections.

In the AWS example, the application uses Redis to handle frequent cart updates. The author uses DynamoDB to keep records available for analysis after a shopping session ends. That leaves a design question. When should the application copy the data?

### 2. Solution architecture

![An EC2 listener receives Redis notifications from ElastiCache and invokes Lambda to write the data to DynamoDB.](../../../static/images/3-BlogsPosted/3.1-Blog1/aws-elasticache-architecture.jpg)

Figure 1. ElastiCache and DynamoDB integration. [Image by Nir Mashkowski, AWS Database Blog](https://d2908q01vomqb2.cloudfront.net/887309d048beef83ad3eabf2a79a64a389ab1c9f/2020/10/30/Capture-1.jpg).

The program on EC2 subscribes to Redis notifications so it can respond to changes without periodically scanning the entire dataset.

| Component | Responsibility |
| --- | --- |
| Amazon ElastiCache for Redis | Store the data and publish notifications for configured operations. |
| Amazon EC2 | Run a Go program that maintains the connection, reads changed data and invokes Lambda. |
| AWS Lambda | Receive the payload and call the DynamoDB `PutItem` API. |
| Amazon DynamoDB | Store items for later queries. |

EC2 maintains the subscription. Lambda handles individual writes. The write step is serverless. The operator still needs to monitor the listener on EC2 and restart it if it stops.

### 3. What happens after HSET?

A Redis hash stores field-value pairs under a single key. Consider a cart with the key `cart:42`.

```redis
HSET cart:42 sku B01 quantity 1
```

This command stores product code `B01` and quantity `1`. The sample code then takes three steps to copy the data to DynamoDB.

**Step 1. Receive the key name**

The [AWS SAM template](https://github.com/nirmash/dynamo-lambda-blog/blob/master/template.yaml) sets `notify-keyspace-events` to `EA`. In database 0, Redis can publish this change on the `__keyevent@0__:hset` channel. The message contains only `cart:42`. The product code and quantity are still in Redis.

**Step 2. Read the hash and invoke Lambda**

In the [Go listener](https://github.com/nirmash/redis-listener-blog/blob/master/main.go), `PubSubListen` calls `PSubscribe` to subscribe to notifications. The program checks the operation and matches the key name against a rule in the [configuration file](https://github.com/nirmash/redis-listener-blog/blob/master/functionCfg) to select a Lambda function.

When a key matches, `LambdaInvoke` runs `HGETALL` to read its fields. Here is an illustrative payload for the cart.

```json
{
  "id": "cart:42",
  "obj_name": "cart:42",
  "body": "{\"sku\":\"B01\",\"quantity\":\"1\"}"
}
```

The `body` field holds a JSON string. This explains why the Redis fields appear together in a single column in the DynamoDB screenshot below.

**Step 3. Write an item to DynamoDB**

The [Go Lambda function](https://github.com/nirmash/dynamo-lambda-blog/blob/master/dynamo-go/main.go) converts the payload to DynamoDB attributes and calls `PutItem`. It reads the table name from the `DYNAMO_TABLE_NAME` environment variable. The SAM template defines `id` as the table’s only primary key attribute.

### 4. Comparing the input and output in the AWS example

The author uses two keys, `person1` and `person2`. Each hash has a `firstName` and a `lastName` field.

![Two HSET commands create the person1 and person2 hashes in Redis.](../../../static/images/3-BlogsPosted/3.1-Blog1/aws-redis-hset.jpg)

Figure 2. Sample writes in the Redis CLI. [Image from the AWS Database Blog](https://d2908q01vomqb2.cloudfront.net/887309d048beef83ad3eabf2a79a64a389ab1c9f/2020/10/30/Integrating-Amazon-ElastiCache-with-other-AWS-services-The-serverless-way-9.jpg).

![The DynamoDB table contains two items with the same IDs as the Redis keys. Each body holds the two name fields.](../../../static/images/3-BlogsPosted/3.1-Blog1/aws-dynamodb-items.jpg)

Figure 3. Corresponding items in DynamoDB. [Image from the AWS Database Blog](https://d2908q01vomqb2.cloudfront.net/887309d048beef83ad3eabf2a79a64a389ab1c9f/2020/10/30/Integrating-Amazon-ElastiCache-with-other-AWS-services-The-serverless-way-10.jpg).

Compare the key names in Figure 2 with the `id` column in Figure 3. Two distinct keys produced two separate items. What would happen if the same key changed twice?

### 5. Can one item tell us the full history?

Suppose the first write for `cart:42` has completed. The shopper then increases the quantity from 1 to 3.

```redis
HSET cart:42 quantity 3
```

The next invocation uses the same `id`, `cart:42`. When primary keys match, [DynamoDB PutItem](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_PutItem.html) replaces the previous item. If the two writes finish in that order, the table contains one item with a quantity of 3.

That distinction matters for reporting. I can read the latest stored quantity from the item. To count how many times a shopper changed it, I would store each event separately, perhaps using the cart ID as a partition key and a unique event ID as a sort key.

There is a second limitation. If the shopper changes the quantity twice before the listener runs its first `HGETALL`, both reads could return 3. Adding a sort key in DynamoDB cannot recover the earlier value of 1. For a complete history, I would capture each value when the application makes the change.

### 6. Practical considerations

- Disconnected listener. [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/) does not replay messages missed during a disconnection. If the system needs replay, I would consider writing events to Redis Streams at the application level.
- Deleted keys. The sample handles `HSET`. Deleting a Redis key does not remove the corresponding DynamoDB item in this implementation. The team needs a retention policy for those records.
- Reusing the template. The article dates from 2020. Its SAM template specifies the deprecated Lambda runtime `go1.x`. A new deployment would require an updated build and a supported runtime such as `provided.al2023`. See the [AWS Lambda guide for Go](https://docs.aws.amazon.com/lambda/latest/dg/lambda-golang.html).

### Conclusion

Before choosing an integration, I would ask whether the report needs the last stored cart state or every change a shopper made. Those goals require different ways of collecting data. The distinction starts as early as the moment the listener receives a notification and reads the Redis key.

This article analyzes the source code and the original author’s results. The `cart:42` example illustrates the behavior and has not been run in a separate AWS environment.

### References

- [Nir Mashkowski, Integrating Amazon ElastiCache with other AWS services: The serverless way, AWS Database Blog, November 11, 2020](https://aws.amazon.com/blogs/database/the-serverless-way-integrating-amazon-elasticache-with-other-aws-services/)
- [Go listener on EC2](https://github.com/nirmash/redis-listener-blog) · [AWS SAM template and Lambda function](https://github.com/nirmash/dynamo-lambda-blog)
- [Redis Keyspace Notifications](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/) · [Amazon DynamoDB PutItem](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_PutItem.html)
