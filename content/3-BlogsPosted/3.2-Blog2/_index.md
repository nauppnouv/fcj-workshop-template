---
title: "Blog 2 - AWS Lambda Concurrency"
date: 2026-10-30
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Why can AWS Lambda still throttle requests when concurrency is below the quota?

- **Published:** October 30, 2026.
- **Original post:** [View the Facebook post](https://www.facebook.com/share/p/1FuMTc6Dtk/).
- **Original post language:** Vietnamese. The article below is an English translation.

While studying AWS Lambda, I came across an interesting case in the AWS documentation: concurrency demand stays well below the account quota, yet incoming requests can still be throttled.

The reason is that Lambda enforces limits on both concurrent executions and requests per second (RPS).

Concurrency is the number of invocations running at the same time. It can be estimated with the formula:

> **Concurrency ≈ requests per second × average execution duration in seconds**

![Diagram showing initialization, invocation lifecycle, and concurrent requests over time in AWS Lambda.](/images/blogs/lambda-concurrency-timeline.jpg)

Image source: [AWS Documentation](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html).

Suppose a function is invoked synchronously, receives 30,000 requests per second, and takes an average of 20 ms to process each request.

The concurrency required to serve the entire workload is:

> **30,000 × 0.02 = 600 concurrent executions.**

If the account concurrency quota in that Region is 1,000, 600 concurrent executions appears to fit comfortably within capacity. Why, then, are requests still rejected?

**There is another limit: requests per second.**

For synchronous invocations, Lambda enforces an account-level requests-per-second limit equal to **10 times the concurrency quota** within the same AWS Region.

With a concurrency quota of 1,000, the corresponding RPS limit is 10,000 requests per second. A demand of 30,000 requests per second exceeds that limit even though the calculated concurrency is only 600.

Note that 600 is the estimated demand if every request were accepted. Once part of the traffic is throttled, the actual observed concurrency may be lower.

### Does raising the quota solve everything?

In this example, increasing the concurrency quota to at least 3,000 raises the account-level request rate limit to 30,000 requests per second.

However, several other factors still need to be checked:

- Whether the function has **reserved concurrency** configured, which both guarantees and caps concurrency for that function.
- Whether traffic spikes faster than the function's scaling rate.
- How much concurrency other functions in the same Region are consuming or have reserved.

Requesting a quota increase should therefore go hand in hand with identifying the exact cause of throttling.

### Which CloudWatch metrics should we check?

A practical starting point includes:

- `ConcurrentExecutions`: the number of function instances processing events concurrently.
- `Throttles`: the number of invocation requests that were throttled.
- `Duration`: the time your function code spends processing an event.
- `Invocations`: the number of times your function code is actually invoked.

One easy detail to miss: throttled requests are counted neither in `Invocations` nor in `Errors`. Seeing a low `Errors` count alone is not enough to conclude that Lambda is accepting all incoming traffic.

Key takeaway: **when evaluating Lambda capacity, examine concurrency, requests per second, and traffic burst rate together.**

References:

- [AWS Lambda — Understanding concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)
- [AWS Lambda — CloudWatch metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)

#AWS #AWSStudyGroup #FCAJ #AWSLambda #Serverless #CloudWatch
