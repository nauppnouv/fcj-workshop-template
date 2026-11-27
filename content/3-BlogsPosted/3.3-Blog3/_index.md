---
title: "Blog 3 - Application Load Balancer"
date: 2026-11-19
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Should product browsing and order placement share the same backend group during flash-sale peak hours?

- **Published:** November 19, 2026.
- **Author:** Nhat Nguyen (NightFuryV team member).
- **Original post:** [View the Facebook post](https://www.facebook.com/share/p/1J4pG2kSVh/).
- **Original post language:** Vietnamese. The article below is an English translation.

In an earlier post, I discussed a case where a website already had a Load Balancer and extra EC2 instances yet remained slow due to a database bottleneck. This time, let us look at peak traffic from another angle: during a flash sale, some users are only browsing products while others are placing orders—should both types of requests be handled by the same backend group?

**The problem:** An e-commerce site launches a flash sale. Users visit product pages simultaneously, refresh repeatedly, and click to place orders. Traffic surges, but not every request performs the same work: some users are only checking prices, while others are creating orders. If both flows compete on the same busy backend group, shoppers who have already selected an item may still face long waits at checkout. Beyond simply adding more servers, can we separate these two flows and allocate resources according to each workload's needs?

Consider a hypothetical setup: a single Application Load Balancer (ALB) remains in front, but behind it sit two separate EC2 groups. The `Catalog` group handles product browsing, while the `Orders` group handles creating and viewing orders. Each group in the diagram shows two EC2 instances for illustration rather than a count sized from production load.

![Diagram showing an Application Load Balancer using path-based listener rules to route requests to separate Catalog and Orders target groups.](/images/blogs/alb-path-based-routing.jpg)

### How does one ALB know which group should receive a request?

An ALB can route traffic based on the URL path, known as **path-based routing**. For example, a request to `/products/123` is routed to the `Catalog` group, whereas `/orders/create` goes to the `Orders` group. Users still access the same website through a single ALB, while requests are directed to the backend group responsible for that feature.

In the AWS Management Console, this is configured through **listener rules**. The HTTPS listener on port `443` receives incoming requests: a rule matching `/products/*` forwards traffic to the `Catalog` target group, while a rule matching `/orders/*` forwards traffic to the `Orders` target group. Simply put, a target group is the set of backend targets that receive requests. The ALB selects the target group based on the matching rule and distributes requests across targets within that group.

One detail is easy to misunderstand: rule **priority** only determines the order in which conditions are evaluated, with lower numbers evaluated first. It does not mean order requests are processed faster than product-browsing requests. In this illustrative diagram, unmatched paths fall through to a default action returning `404`; a real application should configure a default action suited to its remaining routes.

### What do we gain from separating them?

If the `Catalog` group becomes busy because many shoppers keep browsing and refreshing product pages, we can add EC2 capacity specifically to `Catalog` instead of scaling order-processing instances as well. If Auto Scaling is introduced later, each functional group can use its own Auto Scaling group and scaling policy. That requires additional design—creating two target groups alone does not make the ALB scale instances automatically.

Separation must also exist at the application layer. If the exact same EC2 instances running the entire monolithic backend are registered in both target groups, both flows still share the same compute resources. In the model examined here, the two groups run on separate EC2 instances and each group's application handles its respective paths. Changing listener rules alone does not split a backend into two independent parts.

Splitting backend groups also does not guarantee that every checkout succeeds during a flash sale. If both groups still depend on the same overloaded database or downstream service, they can still affect each other. Concerns such as inventory checks and preventing duplicate orders when users click repeatedly must still be handled in the application and data layers.

Furthermore, maintaining more backend groups means managing additional deployments, configurations, and infrastructure resources. For a small website without clear load contention, splitting too early can add operational complexity without proportionate benefit.

### How could we validate this model?

To test whether this approach helps in practice, I would run two scenarios: first ramp up product-browsing requests alone, then sustain that load while sending order-creation requests. By observing `TargetResponseTime` and `HTTPCode_Target_5XX_Count` per target group alongside application logs and successful order counts, we could verify whether isolating the groups keeps checkout more stable. At present, this post analyzes the architectural model and does not include load-test results.

What stands out to me is how an ALB lets us steer different request types to purpose-fitted backend groups—yet deciding *when* and *how far* to split still depends on how the application works and where the real bottleneck lies. When a website starts slowing down during peak hours, would you add servers across the whole backend first or identify which feature generates most of the load?

References:

- [Listener rules for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-rules.html)
- [Condition types for listener rules: Path conditions](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html#path-conditions)
- [CloudWatch metrics for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)
- [Use Elastic Load Balancing with EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html)

#AWS #LoadBalancing #ApplicationLoadBalancer #EC2 #AutoScaling #CloudWatch #AWSStudyGroupVN
