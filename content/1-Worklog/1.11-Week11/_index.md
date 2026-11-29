---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

During Week 11 (November 23–27, 2026), I worked with team NightFuryV to lock the final scope, complete the FCAJ Hackathon System project, and hand over Backend 2 deployment, verification, and cleanup documentation for our Proposal and Workshop. In parallel, I updated Event 3, published bilingual versions of Blog 2 and Blog 3, normalized worklog weights, and completed Self-Evaluation and Feedback.

### Week 11 Objectives

- Complete the FCAJ Hackathon System project with team NightFuryV and align the Proposal and Workshop structure for final submission.
- Hand over Backend 2 deployment steps, verification checks, and resource cleanup sequence.
- Update Event 3, publish bilingual editions of Blog 2 and Blog 3, and complete Self-Evaluation and Feedback.

### Completed Daily Worklog

| Day | Work Completed | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Received final report guidelines (`11/30/2026`). Locked the final project completion scope with NightFuryV and assigned Proposal and Workshop tasks aligned with AWS Well-Architected criteria. | 11/23/2026 | 11/23/2026 | [Project repository][repo], [AWS Well-Architected Framework][wa] |
| 3 | Reviewed Backend 2 infrastructure and completed Proposal and Workshop handover notes covering GitHub Actions → ECR digest → SSM/EC2, ALB/ACM HTTPS, SQS/DLQ, and `lower_case_table_names` on RDS MySQL 8.4. | 11/24/2026 | 11/24/2026 | [PR #24][pr24], [PR #28][pr28], [ECR pull by digest][ecr], [SSM Run Command][ssm], [ACM DNS validation][acm], [RDS for MySQL][mysql] |
| 4 | Signed off on integrated components with the team to complete the project and finalized the cleanup order (ALB, EC2, RDS, versioned S3, ECR, CloudFormation). Reordered the Event 3 opening and added an attendance photo. | 11/25/2026 | 11/25/2026 | [Event 3 update][c-ev3-fix], [Emptying an S3 bucket][s3-empty], [Deleting a CloudFormation stack][cfn-delete] |
| 5 | Verified Blog 2 (Lambda concurrency, RPS limits, CloudWatch metrics) and Blog 3 (ALB path conditions, target-group metrics) against AWS documentation; cross-reviewed finalized project docs. | 11/26/2026 | 11/26/2026 | [Blog 2 Facebook post][fb-blog2], [Lambda concurrency][lambda-conc], [Lambda CloudWatch metrics][lambda-cw], [Blog 3 Facebook post][fb-blog3], [ALB CloudWatch metrics][alb-cw] |
| 6 | Updated homepage group (`NightFuryV`) and internship dates (`09/14/2026 – 12/14/2026`). Published bilingual Blog 2 and Blog 3, normalized Worklog weights, and completed Self-Evaluation and Feedback. | 11/27/2026 | 11/27/2026 | [Homepage update][c-home], [Blog 2–3 and evaluation commit][c-batch], [Auto Scaling with ELB][asg-elb] |

**Weekend note (11/28):** Synchronized the group label display across the English and Vietnamese homepages ([commit `293e5a0`][c-group1], [commit `5862b74`][c-group2]).

### Week 11 Achievements

- Completed the FCAJ Hackathon System project with team NightFuryV and delivered Backend 2 documentation for the Proposal and Workshop.
- Updated the Event 3 layout and attendance photo, and published bilingual Blog 2 and Blog 3 posts with diagrams.
- Updated homepage metadata, normalized all 12 worklog navigation weights, and completed the bilingual Self-Evaluation and Feedback pages.

### Lessons Learned

- Re-checking Blog 2 confirmed a key nuance: even when estimated concurrency stays below the Regional quota, synchronous requests are throttled if the incoming rate exceeds the account-level RPS limit (`10 × concurrency quota`). Because throttled requests are excluded from `Invocations` and `Errors`, monitoring `Throttles` and `ConcurrentExecutions` directly in CloudWatch is essential. [Lambda concurrency][lambda-conc], [Lambda CloudWatch metrics][lambda-cw]
- I learned that unlike running an internal PoC, a reproducible Workshop guide must state prerequisites, placeholder parameters, and the exact deletion order for dependent resources — such as emptying S3 object versions or deleting ECR images before stack deletion — to avoid leftover charges. [Emptying an S3 bucket][s3-empty], [Deleting a CloudFormation stack][cfn-delete]
- Completing the project with the team highlighted three areas to improve: broadening cloud architecture knowledge beyond the services I directly built, adding buffer time for environment dependencies in asynchronous AI worker testing, and locking down API and queue contracts earlier. [AWS Well-Architected Framework][wa], [Auto Scaling with ELB][asg-elb]

### Next Steps

- Run a final check across all bilingual links, images, and formatting on the report before the `11/30/2026` submission deadline; execute the team's AWS resource cleanup plan and update the Week 12 worklog afterward.

[repo]: https://github.com/nhatnhm1405/fcaj-hackathon-system
[wa]: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
[pr24]: https://github.com/nhatnhm1405/fcaj-hackathon-system/pull/24
[pr28]: https://github.com/nhatnhm1405/fcaj-hackathon-system/pull/28
[ecr]: https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-pull-ecr-image.html
[ssm]: https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html
[acm]: https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html
[mysql]: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MySQL.KnownIssuesAndLimitations.html
[c-ev3-fix]: https://github.com/nauppnouv/fcj-workshop-template/commit/78e4aec224a0a4abcc5581f6150f242fa7abd6d6
[s3-empty]: https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html
[cfn-delete]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html
[fb-blog2]: https://www.facebook.com/share/p/1FuMTc6Dtk/
[lambda-conc]: https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html
[lambda-cw]: https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html
[fb-blog3]: https://www.facebook.com/share/p/1J4pG2kSVh/
[alb-cw]: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html
[c-home]: https://github.com/nauppnouv/fcj-workshop-template/commit/83bf1b850a3c968460444a6bc564b144489ddec0
[c-batch]: https://github.com/nauppnouv/fcj-workshop-template/commit/07fbb8071e8f32554205f36a4ffd4e158b48b557
[asg-elb]: https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-load-balancer.html
[c-group1]: https://github.com/nauppnouv/fcj-workshop-template/commit/293e5a02e70d23536fd1d8233d2740809e85001c
[c-group2]: https://github.com/nauppnouv/fcj-workshop-template/commit/5862b74de303baa2b7aec76bc2d5d046564f2624
