---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

During Week 10 (November 16–20, 2026), I worked with the team to review integration requirements for the FCAJ Hackathon System's asynchronous flow, published the Backend 2 PoC worklogs (Weeks 6–9), and completed the First Cloud AI Journey Meetup report. Later in the week, I reviewed path-based routing on Application Load Balancer and refined our cost assumptions and cleanup sequence for the Workshop.

### Week 10 Objectives

- Clarify SQS message conventions, S3 paths, and environment variables for Python AI worker integration.
- Publish bilingual Backend 2 PoC worklogs (Weeks 6–9) and the Event 3 meetup report.
- Study ALB path-based routing and review cost assumptions, credit coverage, and cleanup steps.

### Completed Daily Worklog

| Day | Work Completed | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Reviewed Amazon SQS message conventions (including DLQs), S3 paths, and environment variables for the Python AI worker. Gathered Week 6–9 operational notes, CI runs, and Issues/PRs while redacting internal identifiers. | 11/16/2026 | 11/16/2026 | [Issue #17][issue17], [PR #24][pr24], [PR #28][pr28], [SQS dead-letter queues][dlq] |
| Tuesday | Drafted and published bilingual Week 6–9 worklogs for the Backend 2 PoC phase. Reviewed slide photos and the First Cloud AI Journey Meetup recording (October 24) to outline Event 3. | 11/17/2026 | 11/17/2026 | [Week 6 Worklog][c-w6], [Week 7 Worklog][c-w7], [Week 8 Worklog][c-w8], [Week 9 Worklog][c-w9], [Meetup recording][meetup] |
| Wednesday | Cross-checked all five meetup sessions against AWS documentation (AWS RAM, VPC Sharing, Security Agent, Bedrock AgentCore) and published the bilingual Event 3 page. | 11/18/2026 | 11/18/2026 | [Event 3 commit][c-ev3], [AWS RAM][ram], [VPC subnet sharing][vpc-share], [AWS Security Agent][sec-agent], [AgentCore Runtime][agentcore-rt], [AgentCore Memory][agentcore-mem] |
| Thursday | Reviewed ALB path-based routing and target-group metrics with the team through Nhat Nguyen's Blog 3 post, comparing the design against our single-target PoC ALB. | 11/19/2026 | 11/19/2026 | [Blog 3 Facebook post][fb-blog3], [ALB listener rules][alb-rules], [ALB path conditions][alb-path], [ALB CloudWatch metrics][alb-cw] |
| Friday | Reviewed Singapore PoC cost assumptions within the 200 USD AWS Credit (separating 160/730-hour EC2 runs from always-on RDS, ALB, and EBS) and outlined the Workshop cleanup sequence. | 11/20/2026 | 11/20/2026 | [AWS Pricing Calculator][calculator], [AWS Budgets][budgets], [Deleting a CloudFormation stack][cfn-delete] |

### Week 10 Achievements

- Aligned SQS message conventions, S3 path structures, and environment requirements for asynchronous AI worker integration.
- Consolidated and published four bilingual PoC worklogs (Weeks 6–9) and the bilingual Event 3 report.
- Compared ALB path-based routing against our PoC architecture and updated cost assumptions and cleanup steps for the Workshop.

### Lessons Learned

- Cross-checking documentation for Event 3 clarified how AWS RAM combines with IAM policies and Service Control Policies (SCPs) to bound effective permissions in shared subnets, and how ephemeral microVM state in AgentCore Runtime differs from asynchronously extracted cross-session memory. [AWS RAM][ram], [AgentCore Runtime][agentcore-rt], [AgentCore Memory][agentcore-mem]
- I learned that listener rule `priority` on an ALB only controls condition evaluation order rather than execution speed. Splitting target groups isolates load only when downstream compute and applications are separated, while shared databases can still remain a bottleneck. [ALB listener rules][alb-rules], [ALB path conditions][alb-path]
- Preparing for SQS/S3 integration showed that specifying message contracts and input assumptions early reduces repeated re-checks. For cost planning, the 200 USD AWS Credit covers PoC testing well, but separating active compute hours from always-on resources remains essential for accurate cleanup guidance. [SQS dead-letter queues][dlq], [AWS Budgets][budgets], [Deleting a CloudFormation stack][cfn-delete]

### Next Steps

- Coordinate with the team to finalize and complete the project in Week 11, package Backend 2 technical specifications for the Proposal and Workshop, and finalize the remaining technical blogs and end-of-internship evaluations.

[issue17]: https://github.com/nhatnhm1405/fcaj-hackathon-system/issues/17
[pr24]: https://github.com/nhatnhm1405/fcaj-hackathon-system/pull/24
[pr28]: https://github.com/nhatnhm1405/fcaj-hackathon-system/pull/28
[dlq]: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
[c-w6]: https://github.com/nauppnouv/fcj-workshop-template/commit/63f06b51fd502c6cb5e2159905e2555231367447
[c-w7]: https://github.com/nauppnouv/fcj-workshop-template/commit/dc81f5631743f39c728da699a180c975ac2d550a
[c-w8]: https://github.com/nauppnouv/fcj-workshop-template/commit/36e70ae61f5764c256aa4d7c9993226f1391bc58
[c-w9]: https://github.com/nauppnouv/fcj-workshop-template/commit/b5dca8d6ac4bf6e7f009964525164b409664ae57
[meetup]: https://www.youtube.com/watch?v=dJiP5890kTg
[c-ev3]: https://github.com/nauppnouv/fcj-workshop-template/commit/702a2213b08470ae4e5e78873435fd439601d6fa
[ram]: https://docs.aws.amazon.com/ram/latest/userguide/what-is.html
[vpc-share]: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-sharing.html
[sec-agent]: https://docs.aws.amazon.com/securityagent/latest/userguide/what-is.html
[agentcore-rt]: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-how-it-works.html
[agentcore-mem]: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-types.html
[fb-blog3]: https://www.facebook.com/share/p/1J4pG2kSVh/
[alb-rules]: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-rules.html
[alb-path]: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html#path-conditions
[alb-cw]: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html
[calculator]: https://calculator.aws/
[budgets]: https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
[cfn-delete]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html
