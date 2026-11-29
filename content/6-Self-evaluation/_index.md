---
title: "Self-Assessment"
date: 2026-11-27
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my internship at **Amazon Web Services Viet Nam Company Limited** (**Workforce Bootcamp - First Cloud AI Journey**) from **09/14/2026** to **12/14/2026**, I worked with team **NightFuryV** and was responsible for **Backend 2** on the **FCAJ Hackathon System** (**SEAL Hackathon Management System**) project.

The early stage was genuinely challenging for both me and the team. Facing a wide range of AWS services (and combining that many cloud services in one system for the first time) made it hard at first just to understand what each service did and when to use it. The most demanding part of the journey was working through the overall architecture together as a team before setting up the environment.

Once I gained a clearer grasp of how the core components fit together, I applied them directly to configuring and verifying our project infrastructure:

- **Setting up PoC services:** Configured and audited resources in the Singapore Region, including static frontend delivery via CloudFront with a private S3 bucket (OAC), job and result queues in Amazon SQS with Dead-Letter Queues (DLQs), application file storage on Amazon S3, and an Application Load Balancer (ALB) paired with an HTTPS certificate in AWS Certificate Manager (ACM) validated via DNS.
- **Building the CI/CD and release flow:** Set up GitHub Actions workflows to build Docker images, push them to Amazon ECR, and deploy them onto Amazon EC2 via AWS Systems Manager (SSM) pinned by image digest so running containers could always be traced back to an exact source revision.
- **Checking database compatibility and IAM permissions before deployment:** Compared the MySQL 8.0 dump against application mappings to catch table-name case-sensitivity risks (`lower_case_table_names`) ahead of connecting to a private Amazon RDS for MySQL 8.4 instance; separated IAM permissions for four team members, EC2 runtime roles, and GitHub Actions OIDC authentication.

Looking back objectively at my internship period, I evaluate myself across the following criteria:

| No. | Criteria | Description | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge & skills** | Understanding of the field, applying knowledge in practice, proficiency with tools, work quality | ☐ | ✅ | ☐ |
| 2 | **Ability to learn** | Ability to absorb new knowledge and learn quickly | ✅ | ☐ | ☐ |
| 3 | **Proactiveness** | Taking initiative, seeking out tasks without waiting for instructions | ✅ | ☐ | ☐ |
| 4 | **Sense of responsibility** | Completing tasks on time and ensuring quality | ✅ | ☐ | ☐ |
| 5 | **Discipline** | Adhering to schedules, rules, and work processes | ✅ | ☐ | ☐ |
| 6 | **Progressive mindset** | Willingness to receive feedback and improve oneself | ✅ | ☐ | ☐ |
| 7 | **Communication** | Presenting ideas and reporting work clearly | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | Working effectively with colleagues and participating in teams | ✅ | ☐ | ☐ |
| 9 | **Professional conduct** | Respecting colleagues, partners, and the work environment | ✅ | ☐ | ☐ |
| 10 | **Problem-solving skills** | Identifying problems, proposing solutions, and showing creativity | ☐ | ✅ | ☐ |
| 11 | **Contribution to project/team** | Work effectiveness, innovative ideas, recognition from the team | ✅ | ☐ | ☐ |
| 12 | **Overall** | General evaluation of the entire internship period | ✅ | ☐ | ☐ |

### Needs Improvement

- **Broadening foundational cloud architecture knowledge:** While I handled the services directly assigned to my scope well, I still do not know every surrounding AWS option in depth, which made early group discussions on overall architecture difficult.
- **Estimating integration testing effort:** When working with asynchronous SQS/S3 flows connected to the AI worker, my time estimates for end-to-end integration testing fell short due to environment dependencies and input-data edge cases.
- **Clarifying technical contracts earlier in team communication:** Defining API expectations, queue message schemas, and handoff conditions more explicitly upfront with teammates would reduce back-and-forth revisions during integration.
