---
title: "Blogs Posted"
date: 2026-11-19
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section compiles the three technical blog posts shared by team **NightFuryV** with the [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) community, including two articles written by me and one by a teammate. Each entry includes the full article, a link to the original Facebook post, and official AWS references.

### [Blog 1 - One SQS message: why can it send an email more than once?](3.1-Blog1/)

**Published:** October 22, 2026 · **Author:** Tran Vuong Quan · [Original Facebook post (Vietnamese)](https://www.facebook.com/share/p/1CJMAYWQBf/)

This article explains how Amazon SQS visibility timeout can allow a message to be processed again while a worker is still running. A 30-second timeout and a 45-second task illustrate the risk of duplicate emails, followed by practical considerations for timeout extension, idempotency, and dead-letter queues.

### [Blog 2 - Why can AWS Lambda still throttle requests when concurrency is below the quota?](3.2-Blog2/)

**Published:** October 30, 2026 · **Author:** Tran Vuong Quan · [Original Facebook post (Vietnamese)](https://www.facebook.com/share/p/1FuMTc6Dtk/)

This article examines why synchronous AWS Lambda invocations can still be throttled when estimated concurrency (600) remains below the account quota (1,000), highlighting the account-level requests-per-second limit (10× concurrency quota) along with reserved concurrency, burst scaling, and key CloudWatch metrics.

### [Blog 3 - Should product browsing and order placement share the same backend group during flash-sale peak hours?](3.3-Blog3/)

**Published:** November 19, 2026 · **Author:** Nhat Nguyen (NightFuryV team) · [Original Facebook post (Vietnamese)](https://www.facebook.com/share/p/1J4pG2kSVh/)

This article explores using Application Load Balancer path-based routing to separate product-browsing (`/products/*`) and checkout (`/orders/*`) traffic into dedicated EC2 target groups, while discussing application-level separation, shared database bottlenecks, and how to validate the setup with CloudWatch metrics.
