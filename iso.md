# ISO 27001:2022 Gap Analysis Report

**Generated:** 2026-04-13 19:15 UTC
**AWS Account:** 568363950874
**Region:** us-east-1

---

## Executive Summary

**Compliance Score: 5.3% (Grade F)**

| Metric | Count |
|--------|-------|
| Total Controls Assessed | 31 |
| Passing | 1 |
| Failing | 18 |
| Partial | 0 |
| Requires Policy | 8 |
| Not Assessed | 4 |

### By Theme

| Theme | Passing | Failing |
|-------|---------|---------|
| Organizational (A.5) | 1 | 6 |
| People (A.6) | 0 | 1 |
| Technological (A.8) | 0 | 11 |

---

## Control Status

| Control | Title | Theme | Status | Pass | Fail | SOC 2 Equivalent |
|---------|-------|-------|--------|------|------|-----------------|
| A.5.1 | Policies for information security | Organizational | POLICY | 0 | 0 | CC1.1, CC5.1 |
| A.5.10 | Acceptable use of information and assets | Organizational | POLICY | 0 | 0 | CC1.1, CC2.1 |
| A.5.12 | Classification of information | Organizational | POLICY | 0 | 0 | CC6.7 |
| A.5.15 | Access control | Organizational | FAIL | 10 | 1 | CC6.1 |
| A.5.16 | Identity management | Organizational | FAIL | 0 | 18 | CC6.2 |
| A.5.17 | Authentication information | Organizational | FAIL | 2 | 3 | CC6.1, CC6.3 |
| A.5.18 | Access rights | Organizational | FAIL | 2 | 3 | CC6.3 |
| A.5.19 | Information security in supplier relationships | Organizational | POLICY | 0 | 0 | CC9.1 |
| A.5.2 | Information security roles and responsibilities | Organizational | POLICY | 0 | 0 | CC1.1 |
| A.5.23 | Information security for use of cloud services | Organizational | FAIL | 59 | 5 | CC6.1, CC6.6, CC6.7, CC7.1 |
| A.5.24 | Information security incident management planning and preparation | Organizational | PASS | 1 | 0 | CC7.1, CC7.2 |
| A.5.29 | Information security during disruption | Organizational | N/A | 0 | 0 | CC9.1 |
| A.5.30 | ICT readiness for business continuity | Organizational | FAIL | 34 | 13 | CC9.1 |
| A.5.8 | Information security in project management | Organizational | N/A | 0 | 0 | CC8.1 |
| A.6.1 | Screening | People | POLICY | 0 | 0 | - |
| A.6.3 | Information security awareness, education and training | People | POLICY | 0 | 0 | CC2.1 |
| A.6.5 | Responsibilities after termination or change of employment | People | FAIL | 0 | 1 | CC6.3 |
| A.8.1 | User endpoint devices | Technological | POLICY | 0 | 0 | - |
| A.8.12 | Data leakage prevention | Technological | FAIL | 43 | 48 | CC6.6, CC6.7 |
| A.8.15 | Logging | Technological | FAIL | 0 | 21 | CC7.1 |
| A.8.16 | Monitoring activities | Technological | FAIL | 1 | 1 | CC7.2 |
| A.8.20 | Networks security | Technological | FAIL | 2 | 42 | CC6.6 |
| A.8.21 | Security of network services | Technological | FAIL | 2 | 49 | CC6.6, CC6.7 |
| A.8.24 | Use of cryptography | Technological | FAIL | 47 | 30 | CC6.7 |
| A.8.25 | Secure development lifecycle | Technological | N/A | 0 | 0 | CC8.1 |
| A.8.26 | Application security requirements | Technological | FAIL | 1 | 1 | CC7.1 |
| A.8.28 | Secure coding | Technological | N/A | 0 | 0 | CC8.1 |
| A.8.3 | Information access restriction | Technological | FAIL | 43 | 11 | CC6.2, CC6.7 |
| A.8.32 | Change management | Technological | FAIL | 0 | 2 | CC8.1 |
| A.8.5 | Secure authentication | Technological | FAIL | 10 | 1 | CC6.1 |
| A.8.9 | Configuration management | Technological | FAIL | 0 | 2 | CC7.1, CC8.1 |

---

## Failing Controls — Detail

### A.5.15: Access control

**Theme:** Organizational
**Status:** FAIL (1 failing, 10 passing)
**SOC 2 Equivalent:** CC6.1

**Guidance:** Enforce strong authentication: MFA for all users, robust password policy, secured root/admin accounts.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `arn:aws:iam::568363950874:account-password-policy` | high | The AWS account has no custom password policy. The default policy is weak and does not meet SOC 2 re... |

---

### A.5.16: Identity management

**Theme:** Organizational
**Status:** FAIL (18 failing, 0 passing)
**SOC 2 Equivalent:** CC6.2

**Guidance:** Manage identities through groups/roles with least privilege. No direct policy attachments or overprivileged RBAC assignments.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `arn:aws:iam::568363950874:user/Gowtham` | medium | IAM user 'Gowtham' has policies attached directly: IAMUserChangePassword, PowerUserAccess. Best prac... |
| `arn:aws:iam::568363950874:user/Kasthuri` | medium | IAM user 'Kasthuri' has policies attached directly: IAMUserChangePassword. Best practice is to assig... |
| `8363950874:user/manikandan.d@virtualansoftware.com` | medium | IAM user 'manikandan.d@virtualansoftware.com' has policies attached directly: AmazonEC2FullAccess, A... |
| `arn:aws:iam::568363950874:user/Monish` | medium | IAM user 'Monish' has policies attached directly: IAMUserChangePassword, AmazonS3FullAccess. Best pr... |
| `arn:aws:iam::568363950874:user/Murali` | medium | IAM user 'Murali' has policies attached directly: IAMUserChangePassword. Best practice is to assign ... |
| `arn:aws:iam::568363950874:user/Sneha` | medium | IAM user 'Sneha' has policies attached directly: IAMUserChangePassword. Best practice is to assign p... |
| `arn:aws:iam::568363950874:user/Sonali` | medium | IAM user 'Sonali' has policies attached directly: IAMUserChangePassword. Best practice is to assign ... |
| `:568363950874:user/vignesh.v@virtualansoftware.com` | medium | IAM user 'vignesh.v@virtualansoftware.com' has policies attached directly: S3FullAccessToDevDoculanS... |
| `arn:aws:iam::568363950874:user/Gowtham` | high | IAM user 'Gowtham' has admin-level policies: PowerUserAccess, AdministratorAccess (via group 'docula... |
| `arn:aws:iam::568363950874:user/Kasthuri` | high | IAM user 'Kasthuri' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). Th... |
| `8363950874:user/manikandan.d@virtualansoftware.com` | high | IAM user 'manikandan.d@virtualansoftware.com' has admin-level policies: AdministratorAccess (via gro... |
| `arn:aws:iam::568363950874:user/Monish` | high | IAM user 'Monish' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). This... |
| `arn:aws:iam::568363950874:user/Murali` | high | IAM user 'Murali' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). This... |
| `arn:aws:iam::568363950874:user/Saravana` | high | IAM user 'Saravana' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). Th... |
| `arn:aws:iam::568363950874:user/Shailesh` | high | IAM user 'Shailesh' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). Th... |
| `arn:aws:iam::568363950874:user/Sneha` | high | IAM user 'Sneha' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). This ... |
| `arn:aws:iam::568363950874:user/Sonali` | high | IAM user 'Sonali' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). This... |
| `:568363950874:user/vignesh.v@virtualansoftware.com` | high | IAM user 'vignesh.v@virtualansoftware.com' has admin-level policies: AdministratorAccess (via group ... |

---

### A.5.17: Authentication information

**Theme:** Organizational
**Status:** FAIL (3 failing, 2 passing)
**SOC 2 Equivalent:** CC6.1, CC6.3

**Guidance:** Password policy meets complexity standards, access keys and service principal credentials are rotated regularly.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `arn:aws:iam::568363950874:account-password-policy` | high | The AWS account has no custom password policy. The default policy is weak and does not meet SOC 2 re... |
| `rtualansoftware.com/accesskey/AKIAYIVJBUMNKPCOQYVG` | high | Access key AKIAYIVJBUMNKPCOQYVG for user 'vignesh.v@virtualansoftware.com' was created 191 days ago ... |
| `rtualansoftware.com/accesskey/AKIAYIVJBUMNPMOEI35K` | high | Access key AKIAYIVJBUMNPMOEI35K for user 'vignesh.v@virtualansoftware.com' was created 196 days ago ... |

---

### A.5.18: Access rights

**Theme:** Organizational
**Status:** FAIL (3 failing, 2 passing)
**SOC 2 Equivalent:** CC6.3

**Guidance:** Review access quarterly, remove inactive users and stale guests, rotate keys. Use /review-access for formal reviews.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `rtualansoftware.com/accesskey/AKIAYIVJBUMNKPCOQYVG` | high | Access key AKIAYIVJBUMNKPCOQYVG for user 'vignesh.v@virtualansoftware.com' was created 191 days ago ... |
| `rtualansoftware.com/accesskey/AKIAYIVJBUMNPMOEI35K` | high | Access key AKIAYIVJBUMNPMOEI35K for user 'vignesh.v@virtualansoftware.com' was created 196 days ago ... |
| `arn:aws:iam::568363950874:user/Saravana` | medium | IAM user 'Saravana' was last active 183 days ago (via console login). Inactive accounts should be re... |

---

### A.5.23: Information security for use of cloud services

**Theme:** Organizational
**Status:** FAIL (5 failing, 59 passing)
**SOC 2 Equivalent:** CC6.1, CC6.6, CC6.7, CC7.1

**Guidance:** This is the catch-all cloud security control. Your full Shasta scan covers this comprehensively across AWS and Azure.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `arn:aws:iam::568363950874:account-password-policy` | high | The AWS account has no custom password policy. The default policy is weak and does not meet SOC 2 re... |
| `sg-029eccd0a963a3f7b` | high | Security group 'demo-v1-doculan-security_gfroup' (sg-029eccd0a963a3f7b) allows inbound access from t... |
| `sg-0a365a3fc6c7864e1` | high | Security group 'dev-v1-doculan-security_gfroup' (sg-0a365a3fc6c7864e1) allows inbound access from th... |
| `arn:aws:cloudtrail:us-east-1:568363950874` | critical | No CloudTrail trails exist in this account. CloudTrail is essential for logging all API activity — w... |
| `arn:aws:config:us-east-1:568363950874` | high | AWS Config has no recorders in any of the 18 enabled region(s). Config continuously records resource... |

---

### A.5.30: ICT readiness for business continuity

**Theme:** Organizational
**Status:** FAIL (13 failing, 34 passing)
**SOC 2 Equivalent:** CC9.1

**Guidance:** Verify backup retention, test restoration, document RTO/RPO in BCP.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `arn:aws:s3:::dev-doculan-storage-backup-ap-south-1` | medium | Bucket 'dev-doculan-storage-backup-ap-south-1' does not have versioning enabled (status: Suspended).... |
| `arn:aws:s3:::dev-doculan-storage-backup-eu-west-1` | medium | Bucket 'dev-doculan-storage-backup-eu-west-1' does not have versioning enabled (status: Suspended). ... |
| `arn:aws:s3:::dev-doculan-storage-backup-sa-east-1` | medium | Bucket 'dev-doculan-storage-backup-sa-east-1' does not have versioning enabled (status: Suspended). ... |
| `arn:aws:s3:::dev-doculan-storage-backup-us-east-1` | medium | Bucket 'dev-doculan-storage-backup-us-east-1' does not have versioning enabled (status: Suspended). ... |
| `arn:aws:s3:::dev-doculan-storage-eu-west-1` | medium | Bucket 'dev-doculan-storage-eu-west-1' does not have versioning enabled (status: Suspended). Without... |
| `arn:aws:s3:::dev-doculan-storage-us-east-1` | medium | Bucket 'dev-doculan-storage-us-east-1' does not have versioning enabled (status: Suspended). Without... |
| `arn:aws:s3:::dev-v5-doculan-storage-us-east-1` | medium | Bucket 'dev-v5-doculan-storage-us-east-1' does not have versioning enabled (status: Disabled). Witho... |
| `arn:aws:s3:::dev-v6-doculan-storage-us-east-1` | medium | Bucket 'dev-v6-doculan-storage-us-east-1' does not have versioning enabled (status: Disabled). Witho... |
| `arn:aws:s3:::doculan-app-storage-dev-backup` | medium | Bucket 'doculan-app-storage-dev-backup' does not have versioning enabled (status: Suspended). Withou... |
| `rn:aws:s3:::doculan-app-storage-dev-mongodb-backup` | medium | Bucket 'doculan-app-storage-dev-mongodb-backup' does not have versioning enabled (status: Disabled).... |
| `arn:aws:s3:::doculan-certificate-dev` | medium | Bucket 'doculan-certificate-dev' does not have versioning enabled (status: Disabled). Without versio... |
| `arn:aws:s3:::integration-testing-logs-codebuild` | medium | Bucket 'integration-testing-logs-codebuild' does not have versioning enabled (status: Disabled). Wit... |
| `arn:aws:s3:::sonali-doculan-migration-us-east-1` | medium | Bucket 'sonali-doculan-migration-us-east-1' does not have versioning enabled (status: Disabled). Wit... |

---

### A.6.5: Responsibilities after termination or change of employment

**Theme:** People
**Status:** FAIL (1 failing, 0 passing)
**SOC 2 Equivalent:** CC6.3

**Guidance:** Revoke access within 24 hours of termination. Access review catches lingering accounts.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `arn:aws:iam::568363950874:user/Saravana` | medium | IAM user 'Saravana' was last active 183 days ago (via console login). Inactive accounts should be re... |

---

### A.8.12: Data leakage prevention

**Theme:** Technological
**Status:** FAIL (48 failing, 43 passing)
**SOC 2 Equivalent:** CC6.6, CC6.7

**Guidance:** Block public storage access, enforce SSL/TLS, keep databases private.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `arn:aws:s3:::automation-doculan-us-east-1` | medium | Bucket 'automation-doculan-us-east-1' has no bucket policy, so SSL-only access is not enforced. Non-... |
| `arn:aws:s3:::demo-doculan-log-archive` | medium | Bucket 'demo-doculan-log-archive' has a policy but does not deny non-SSL requests. Data could be tra... |
| `arn:aws:s3:::demo-doculan-storage-backup-us-east-1` | medium | Bucket 'demo-doculan-storage-backup-us-east-1' has no bucket policy, so SSL-only access is not enfor... |
| `arn:aws:s3:::demo-doculan-storage-us-east-1` | medium | Bucket 'demo-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. No... |
| `1-doculan-backend-my-codepipeline-artifacts-bucket` | medium | Bucket 'demo-v1-doculan-backend-my-codepipeline-artifacts-bucket' has no bucket policy, so SSL-only ... |
| `-doculan-frontend-my-codepipeline-artifacts-bucket` | medium | Bucket 'demo-v1-doculan-frontend-my-codepipeline-artifacts-bucket' has no bucket policy, so SSL-only... |
| `arn:aws:s3:::deployment-platform-config` | high | Bucket 'deployment-platform-config' has no public access block configuration. Without this, the buck... |
| `arn:aws:s3:::deployment-platform-config` | medium | Bucket 'deployment-platform-config' has a policy but does not deny non-SSL requests. Data could be t... |
| `arn:aws:s3:::dev-doculan-backup-us-east-1` | medium | Bucket 'dev-doculan-backup-us-east-1' has no bucket policy, so SSL-only access is not enforced. Non-... |
| `arn:aws:s3:::dev-doculan-library-storage-us-east-1` | medium | Bucket 'dev-doculan-library-storage-us-east-1' has a policy but does not deny non-SSL requests. Data... |
| `arn:aws:s3:::dev-doculan-log-archive` | medium | Bucket 'dev-doculan-log-archive' has a policy but does not deny non-SSL requests. Data could be tran... |
| `arn:aws:s3:::dev-doculan-mani-us-east-1` | medium | Bucket 'dev-doculan-mani-us-east-1' has no bucket policy, so SSL-only access is not enforced. Non-en... |
| `arn:aws:s3:::dev-doculan-storage-backup-ap-south-1` | medium | Bucket 'dev-doculan-storage-backup-ap-south-1' has no bucket policy, so SSL-only access is not enfor... |
| `arn:aws:s3:::dev-doculan-storage-backup-eu-west-1` | medium | Bucket 'dev-doculan-storage-backup-eu-west-1' has no bucket policy, so SSL-only access is not enforc... |
| `arn:aws:s3:::dev-doculan-storage-backup-sa-east-1` | medium | Bucket 'dev-doculan-storage-backup-sa-east-1' has no bucket policy, so SSL-only access is not enforc... |
| `arn:aws:s3:::dev-doculan-storage-backup-us-east-1` | medium | Bucket 'dev-doculan-storage-backup-us-east-1' has no bucket policy, so SSL-only access is not enforc... |
| `arn:aws:s3:::dev-doculan-storage-eu-west-1` | medium | Bucket 'dev-doculan-storage-eu-west-1' has no bucket policy, so SSL-only access is not enforced. Non... |
| `arn:aws:s3:::dev-doculan-storage-monish` | medium | Bucket 'dev-doculan-storage-monish' has no bucket policy, so SSL-only access is not enforced. Non-en... |
| `arn:aws:s3:::dev-doculan-storage-us-east-1` | medium | Bucket 'dev-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. Non... |
| `1-doculan-backend-my-codepipeline-artifacts-bucket` | medium | Bucket 'dev-v1-doculan-backend-my-codepipeline-artifacts-bucket' has no bucket policy, so SSL-only a... |
| `-doculan-frontend-my-codepipeline-artifacts-bucket` | medium | Bucket 'dev-v1-doculan-frontend-my-codepipeline-artifacts-bucket' has no bucket policy, so SSL-only ... |
| `arn:aws:s3:::dev-v1-doculan-storage-ap-south-1` | medium | Bucket 'dev-v1-doculan-storage-ap-south-1' has no bucket policy, so SSL-only access is not enforced.... |
| `:aws:s3:::dev-v1-doculan-storage-backup-ap-south-1` | medium | Bucket 'dev-v1-doculan-storage-backup-ap-south-1' has no bucket policy, so SSL-only access is not en... |
| `n:aws:s3:::dev-v1-doculan-storage-backup-eu-west-1` | medium | Bucket 'dev-v1-doculan-storage-backup-eu-west-1' has no bucket policy, so SSL-only access is not enf... |
| `n:aws:s3:::dev-v1-doculan-storage-backup-sa-east-1` | medium | Bucket 'dev-v1-doculan-storage-backup-sa-east-1' has no bucket policy, so SSL-only access is not enf... |
| `n:aws:s3:::dev-v1-doculan-storage-backup-us-east-1` | medium | Bucket 'dev-v1-doculan-storage-backup-us-east-1' has no bucket policy, so SSL-only access is not enf... |
| `arn:aws:s3:::dev-v1-doculan-storage-eu-west-1` | medium | Bucket 'dev-v1-doculan-storage-eu-west-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `arn:aws:s3:::dev-v1-doculan-storage-sa-east-1` | medium | Bucket 'dev-v1-doculan-storage-sa-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `arn:aws:s3:::dev-v1-doculan-storage-us-east-1` | medium | Bucket 'dev-v1-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `n:aws:s3:::dev-v2-doculan-storage-backup-us-east-1` | medium | Bucket 'dev-v2-doculan-storage-backup-us-east-1' has no bucket policy, so SSL-only access is not enf... |
| `arn:aws:s3:::dev-v2-doculan-storage-us-east-1` | medium | Bucket 'dev-v2-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `arn:aws:s3:::dev-v3-doculan-storage-us-east-1` | medium | Bucket 'dev-v3-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `arn:aws:s3:::dev-v4-doculan-storage-us-east-1` | medium | Bucket 'dev-v4-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `arn:aws:s3:::dev-v5-doculan-storage-us-east-1` | medium | Bucket 'dev-v5-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `arn:aws:s3:::dev-v6-doculan-storage-us-east-1` | medium | Bucket 'dev-v6-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `n:aws:s3:::doculan-app-storage-demo-mongodb-backup` | medium | Bucket 'doculan-app-storage-demo-mongodb-backup' has no bucket policy, so SSL-only access is not enf... |
| `arn:aws:s3:::doculan-app-storage-dev` | medium | Bucket 'doculan-app-storage-dev' has no bucket policy, so SSL-only access is not enforced. Non-encry... |
| `arn:aws:s3:::doculan-app-storage-dev-backup` | medium | Bucket 'doculan-app-storage-dev-backup' has no bucket policy, so SSL-only access is not enforced. No... |
| `arn:aws:s3:::doculan-app-storage-dev-mongodb` | medium | Bucket 'doculan-app-storage-dev-mongodb' has no bucket policy, so SSL-only access is not enforced. N... |
| `rn:aws:s3:::doculan-app-storage-dev-mongodb-backup` | medium | Bucket 'doculan-app-storage-dev-mongodb-backup' has no bucket policy, so SSL-only access is not enfo... |
| `arn:aws:s3:::doculan-certificate-dev` | medium | Bucket 'doculan-certificate-dev' has no bucket policy, so SSL-only access is not enforced. Non-encry... |
| `arn:aws:s3:::doculan-migration-testing-us-east-1` | medium | Bucket 'doculan-migration-testing-us-east-1' has no bucket policy, so SSL-only access is not enforce... |
| `arn:aws:s3:::doculan-migration-v1-us-east-1` | medium | Bucket 'doculan-migration-v1-us-east-1' has no bucket policy, so SSL-only access is not enforced. No... |
| `arn:aws:s3:::integration-testing-logs` | medium | Bucket 'integration-testing-logs' has a policy but does not deny non-SSL requests. Data could be tra... |
| `arn:aws:s3:::integration-testing-logs-codebuild` | medium | Bucket 'integration-testing-logs-codebuild' has no bucket policy, so SSL-only access is not enforced... |
| `arn:aws:s3:::monish-genai` | medium | Bucket 'monish-genai' has no bucket policy, so SSL-only access is not enforced. Non-encrypted HTTP r... |
| `arn:aws:s3:::shailesh-doculan-migration-us-east-1` | medium | Bucket 'shailesh-doculan-migration-us-east-1' has no bucket policy, so SSL-only access is not enforc... |
| `arn:aws:s3:::sonali-doculan-migration-us-east-1` | medium | Bucket 'sonali-doculan-migration-us-east-1' has no bucket policy, so SSL-only access is not enforced... |

---

### A.8.15: Logging

**Theme:** Technological
**Status:** FAIL (21 failing, 0 passing)
**SOC 2 Equivalent:** CC7.1

**Guidance:** CloudTrail / Activity Log for API activity, VPC / NSG flow logs for network traffic. Minimum 1 year retention.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `vpc-00b6436f0253e7b73` | high | VPC vpc-00b6436f0253e7b73 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-053d0ca230cae3144` | high | VPC vpc-053d0ca230cae3144 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-07e7f64ff4f1b2123` | high | VPC vpc-07e7f64ff4f1b2123 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-06bdacfaa505a91bc` | high | VPC vpc-06bdacfaa505a91bc does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-0a93aff8d051e7259` | high | VPC vpc-0a93aff8d051e7259 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-0284e515b7b9e22f1` | high | VPC vpc-0284e515b7b9e22f1 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-08835dea343ecf8f7` | high | VPC vpc-08835dea343ecf8f7 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-0c67a4db215ddcaed` | high | VPC vpc-0c67a4db215ddcaed does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-02fb4443aca8c4464` | high | VPC vpc-02fb4443aca8c4464 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-0e24dd94623d981db` | high | VPC vpc-0e24dd94623d981db does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-02fe7a828611ce9f2` | high | VPC vpc-02fe7a828611ce9f2 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-05a3ee8f752128090` | high | VPC vpc-05a3ee8f752128090 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-089b4c7cc83fa72b0` | high | VPC vpc-089b4c7cc83fa72b0 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-097463bf84b9cb8c9` | high | VPC vpc-097463bf84b9cb8c9 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-03cb64458f19c0855` | high | VPC dev-doculan-vpc (vpc-03cb64458f19c0855) does not have flow logs enabled. Flow logs record networ... |
| `vpc-05fb1ffb069888c90` | high | VPC demo-doculan-vpc (vpc-05fb1ffb069888c90) does not have flow logs enabled. Flow logs record netwo... |
| `vpc-08e5b25c751dc89a5` | high | VPC vpc-08e5b25c751dc89a5 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-0caf1dcd21648c275` | high | VPC vpc-0caf1dcd21648c275 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-051411faedb6322e2` | high | VPC vpc-051411faedb6322e2 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `vpc-0c97a76a086a3551a` | high | VPC vpc-0c97a76a086a3551a does not have flow logs enabled. Flow logs record network traffic metadata... |
| `arn:aws:cloudtrail:us-east-1:568363950874` | critical | No CloudTrail trails exist in this account. CloudTrail is essential for logging all API activity — w... |

---

### A.8.16: Monitoring activities

**Theme:** Technological
**Status:** FAIL (1 failing, 1 passing)
**SOC 2 Equivalent:** CC7.2

**Guidance:** GuardDuty / Defender for ML-based threat detection. Review and respond to all findings.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `63950874:detector/e6ce5729cb32e531638cdda30659be0a` | medium | GuardDuty has detected 161 active threat(s) in us-east-1. Top finding types: Recon:EC2/PortProbeUnpr... |

---

### A.8.20: Networks security

**Theme:** Technological
**Status:** FAIL (42 failing, 2 passing)
**SOC 2 Equivalent:** CC6.6

**Guidance:** Restrict security groups / NSGs, enable flow logs, lock down default rules.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `vpc-00b6436f0253e7b73` | high | VPC vpc-00b6436f0253e7b73 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-0ff6177764cba2524` | medium | The default security group (sg-0ff6177764cba2524) in VPC vpc-00b6436f0253e7b73 has inbound rules con... |
| `vpc-053d0ca230cae3144` | high | VPC vpc-053d0ca230cae3144 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-0edbf9a24f9c1a34b` | medium | The default security group (sg-0edbf9a24f9c1a34b) in VPC vpc-053d0ca230cae3144 has inbound rules con... |
| `vpc-07e7f64ff4f1b2123` | high | VPC vpc-07e7f64ff4f1b2123 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-0c16686e9d0fc324b` | medium | The default security group (sg-0c16686e9d0fc324b) in VPC vpc-07e7f64ff4f1b2123 has inbound rules con... |
| `vpc-06bdacfaa505a91bc` | high | VPC vpc-06bdacfaa505a91bc does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-03279b558b11dad39` | medium | The default security group (sg-03279b558b11dad39) in VPC vpc-06bdacfaa505a91bc has inbound rules con... |
| `vpc-0a93aff8d051e7259` | high | VPC vpc-0a93aff8d051e7259 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-0714aa6e4e124bf9d` | medium | The default security group (sg-0714aa6e4e124bf9d) in VPC vpc-0a93aff8d051e7259 has inbound rules con... |
| `vpc-0284e515b7b9e22f1` | high | VPC vpc-0284e515b7b9e22f1 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-0c98b316b89057a65` | medium | The default security group (sg-0c98b316b89057a65) in VPC vpc-0284e515b7b9e22f1 has inbound rules con... |
| `vpc-08835dea343ecf8f7` | high | VPC vpc-08835dea343ecf8f7 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-020ff60fa27e636d9` | medium | The default security group (sg-020ff60fa27e636d9) in VPC vpc-08835dea343ecf8f7 has inbound rules con... |
| `vpc-0c67a4db215ddcaed` | high | VPC vpc-0c67a4db215ddcaed does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-00886af0cf48d7e72` | medium | The default security group (sg-00886af0cf48d7e72) in VPC vpc-0c67a4db215ddcaed has inbound rules con... |
| `vpc-02fb4443aca8c4464` | high | VPC vpc-02fb4443aca8c4464 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-0f5a89946fcfae0f2` | medium | The default security group (sg-0f5a89946fcfae0f2) in VPC vpc-02fb4443aca8c4464 has inbound rules con... |
| `vpc-0e24dd94623d981db` | high | VPC vpc-0e24dd94623d981db does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-07c3f7ea6147f577b` | medium | The default security group (sg-07c3f7ea6147f577b) in VPC vpc-0e24dd94623d981db has inbound rules con... |
| `vpc-02fe7a828611ce9f2` | high | VPC vpc-02fe7a828611ce9f2 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-0551485a00e96ef59` | medium | The default security group (sg-0551485a00e96ef59) in VPC vpc-02fe7a828611ce9f2 has inbound rules con... |
| `vpc-05a3ee8f752128090` | high | VPC vpc-05a3ee8f752128090 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-0dfa08728233fe1a9` | medium | The default security group (sg-0dfa08728233fe1a9) in VPC vpc-05a3ee8f752128090 has inbound rules con... |
| `vpc-089b4c7cc83fa72b0` | high | VPC vpc-089b4c7cc83fa72b0 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-08fcfd26dac07a021` | medium | The default security group (sg-08fcfd26dac07a021) in VPC vpc-089b4c7cc83fa72b0 has inbound rules con... |
| `vpc-097463bf84b9cb8c9` | high | VPC vpc-097463bf84b9cb8c9 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-088c17ef08f2ec760` | medium | The default security group (sg-088c17ef08f2ec760) in VPC vpc-097463bf84b9cb8c9 has inbound rules con... |
| `sg-029eccd0a963a3f7b` | high | Security group 'demo-v1-doculan-security_gfroup' (sg-029eccd0a963a3f7b) allows inbound access from t... |
| `sg-0a365a3fc6c7864e1` | high | Security group 'dev-v1-doculan-security_gfroup' (sg-0a365a3fc6c7864e1) allows inbound access from th... |
| `vpc-03cb64458f19c0855` | high | VPC dev-doculan-vpc (vpc-03cb64458f19c0855) does not have flow logs enabled. Flow logs record networ... |
| `vpc-05fb1ffb069888c90` | high | VPC demo-doculan-vpc (vpc-05fb1ffb069888c90) does not have flow logs enabled. Flow logs record netwo... |
| `vpc-08e5b25c751dc89a5` | high | VPC vpc-08e5b25c751dc89a5 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-0f54f96b46875de26` | medium | The default security group (sg-0f54f96b46875de26) in VPC vpc-03cb64458f19c0855 has inbound rules con... |
| `sg-01d0c54f29b891e40` | medium | The default security group (sg-01d0c54f29b891e40) in VPC vpc-05fb1ffb069888c90 has inbound rules con... |
| `sg-03921f01a8b90ef98` | medium | The default security group (sg-03921f01a8b90ef98) in VPC vpc-08e5b25c751dc89a5 has inbound rules con... |
| `vpc-0caf1dcd21648c275` | high | VPC vpc-0caf1dcd21648c275 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-0cf12cda69710511b` | medium | The default security group (sg-0cf12cda69710511b) in VPC vpc-0caf1dcd21648c275 has inbound rules con... |
| `vpc-051411faedb6322e2` | high | VPC vpc-051411faedb6322e2 does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-02d72f61e10765b8e` | medium | The default security group (sg-02d72f61e10765b8e) in VPC vpc-051411faedb6322e2 has inbound rules con... |
| `vpc-0c97a76a086a3551a` | high | VPC vpc-0c97a76a086a3551a does not have flow logs enabled. Flow logs record network traffic metadata... |
| `sg-0e905225e659c2f0a` | medium | The default security group (sg-0e905225e659c2f0a) in VPC vpc-0c97a76a086a3551a has inbound rules con... |

---

### A.8.21: Security of network services

**Theme:** Technological
**Status:** FAIL (49 failing, 2 passing)
**SOC 2 Equivalent:** CC6.6, CC6.7

**Guidance:** Enforce TLS everywhere. Restrict network service access to known sources.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `sg-029eccd0a963a3f7b` | high | Security group 'demo-v1-doculan-security_gfroup' (sg-029eccd0a963a3f7b) allows inbound access from t... |
| `sg-0a365a3fc6c7864e1` | high | Security group 'dev-v1-doculan-security_gfroup' (sg-0a365a3fc6c7864e1) allows inbound access from th... |
| `arn:aws:s3:::automation-doculan-us-east-1` | medium | Bucket 'automation-doculan-us-east-1' has no bucket policy, so SSL-only access is not enforced. Non-... |
| `arn:aws:s3:::demo-doculan-log-archive` | medium | Bucket 'demo-doculan-log-archive' has a policy but does not deny non-SSL requests. Data could be tra... |
| `arn:aws:s3:::demo-doculan-storage-backup-us-east-1` | medium | Bucket 'demo-doculan-storage-backup-us-east-1' has no bucket policy, so SSL-only access is not enfor... |
| `arn:aws:s3:::demo-doculan-storage-us-east-1` | medium | Bucket 'demo-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. No... |
| `1-doculan-backend-my-codepipeline-artifacts-bucket` | medium | Bucket 'demo-v1-doculan-backend-my-codepipeline-artifacts-bucket' has no bucket policy, so SSL-only ... |
| `-doculan-frontend-my-codepipeline-artifacts-bucket` | medium | Bucket 'demo-v1-doculan-frontend-my-codepipeline-artifacts-bucket' has no bucket policy, so SSL-only... |
| `arn:aws:s3:::deployment-platform-config` | medium | Bucket 'deployment-platform-config' has a policy but does not deny non-SSL requests. Data could be t... |
| `arn:aws:s3:::dev-doculan-backup-us-east-1` | medium | Bucket 'dev-doculan-backup-us-east-1' has no bucket policy, so SSL-only access is not enforced. Non-... |
| `arn:aws:s3:::dev-doculan-library-storage-us-east-1` | medium | Bucket 'dev-doculan-library-storage-us-east-1' has a policy but does not deny non-SSL requests. Data... |
| `arn:aws:s3:::dev-doculan-log-archive` | medium | Bucket 'dev-doculan-log-archive' has a policy but does not deny non-SSL requests. Data could be tran... |
| `arn:aws:s3:::dev-doculan-mani-us-east-1` | medium | Bucket 'dev-doculan-mani-us-east-1' has no bucket policy, so SSL-only access is not enforced. Non-en... |
| `arn:aws:s3:::dev-doculan-storage-backup-ap-south-1` | medium | Bucket 'dev-doculan-storage-backup-ap-south-1' has no bucket policy, so SSL-only access is not enfor... |
| `arn:aws:s3:::dev-doculan-storage-backup-eu-west-1` | medium | Bucket 'dev-doculan-storage-backup-eu-west-1' has no bucket policy, so SSL-only access is not enforc... |
| `arn:aws:s3:::dev-doculan-storage-backup-sa-east-1` | medium | Bucket 'dev-doculan-storage-backup-sa-east-1' has no bucket policy, so SSL-only access is not enforc... |
| `arn:aws:s3:::dev-doculan-storage-backup-us-east-1` | medium | Bucket 'dev-doculan-storage-backup-us-east-1' has no bucket policy, so SSL-only access is not enforc... |
| `arn:aws:s3:::dev-doculan-storage-eu-west-1` | medium | Bucket 'dev-doculan-storage-eu-west-1' has no bucket policy, so SSL-only access is not enforced. Non... |
| `arn:aws:s3:::dev-doculan-storage-monish` | medium | Bucket 'dev-doculan-storage-monish' has no bucket policy, so SSL-only access is not enforced. Non-en... |
| `arn:aws:s3:::dev-doculan-storage-us-east-1` | medium | Bucket 'dev-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. Non... |
| `1-doculan-backend-my-codepipeline-artifacts-bucket` | medium | Bucket 'dev-v1-doculan-backend-my-codepipeline-artifacts-bucket' has no bucket policy, so SSL-only a... |
| `-doculan-frontend-my-codepipeline-artifacts-bucket` | medium | Bucket 'dev-v1-doculan-frontend-my-codepipeline-artifacts-bucket' has no bucket policy, so SSL-only ... |
| `arn:aws:s3:::dev-v1-doculan-storage-ap-south-1` | medium | Bucket 'dev-v1-doculan-storage-ap-south-1' has no bucket policy, so SSL-only access is not enforced.... |
| `:aws:s3:::dev-v1-doculan-storage-backup-ap-south-1` | medium | Bucket 'dev-v1-doculan-storage-backup-ap-south-1' has no bucket policy, so SSL-only access is not en... |
| `n:aws:s3:::dev-v1-doculan-storage-backup-eu-west-1` | medium | Bucket 'dev-v1-doculan-storage-backup-eu-west-1' has no bucket policy, so SSL-only access is not enf... |
| `n:aws:s3:::dev-v1-doculan-storage-backup-sa-east-1` | medium | Bucket 'dev-v1-doculan-storage-backup-sa-east-1' has no bucket policy, so SSL-only access is not enf... |
| `n:aws:s3:::dev-v1-doculan-storage-backup-us-east-1` | medium | Bucket 'dev-v1-doculan-storage-backup-us-east-1' has no bucket policy, so SSL-only access is not enf... |
| `arn:aws:s3:::dev-v1-doculan-storage-eu-west-1` | medium | Bucket 'dev-v1-doculan-storage-eu-west-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `arn:aws:s3:::dev-v1-doculan-storage-sa-east-1` | medium | Bucket 'dev-v1-doculan-storage-sa-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `arn:aws:s3:::dev-v1-doculan-storage-us-east-1` | medium | Bucket 'dev-v1-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `n:aws:s3:::dev-v2-doculan-storage-backup-us-east-1` | medium | Bucket 'dev-v2-doculan-storage-backup-us-east-1' has no bucket policy, so SSL-only access is not enf... |
| `arn:aws:s3:::dev-v2-doculan-storage-us-east-1` | medium | Bucket 'dev-v2-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `arn:aws:s3:::dev-v3-doculan-storage-us-east-1` | medium | Bucket 'dev-v3-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `arn:aws:s3:::dev-v4-doculan-storage-us-east-1` | medium | Bucket 'dev-v4-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `arn:aws:s3:::dev-v5-doculan-storage-us-east-1` | medium | Bucket 'dev-v5-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `arn:aws:s3:::dev-v6-doculan-storage-us-east-1` | medium | Bucket 'dev-v6-doculan-storage-us-east-1' has no bucket policy, so SSL-only access is not enforced. ... |
| `n:aws:s3:::doculan-app-storage-demo-mongodb-backup` | medium | Bucket 'doculan-app-storage-demo-mongodb-backup' has no bucket policy, so SSL-only access is not enf... |
| `arn:aws:s3:::doculan-app-storage-dev` | medium | Bucket 'doculan-app-storage-dev' has no bucket policy, so SSL-only access is not enforced. Non-encry... |
| `arn:aws:s3:::doculan-app-storage-dev-backup` | medium | Bucket 'doculan-app-storage-dev-backup' has no bucket policy, so SSL-only access is not enforced. No... |
| `arn:aws:s3:::doculan-app-storage-dev-mongodb` | medium | Bucket 'doculan-app-storage-dev-mongodb' has no bucket policy, so SSL-only access is not enforced. N... |
| `rn:aws:s3:::doculan-app-storage-dev-mongodb-backup` | medium | Bucket 'doculan-app-storage-dev-mongodb-backup' has no bucket policy, so SSL-only access is not enfo... |
| `arn:aws:s3:::doculan-certificate-dev` | medium | Bucket 'doculan-certificate-dev' has no bucket policy, so SSL-only access is not enforced. Non-encry... |
| `arn:aws:s3:::doculan-migration-testing-us-east-1` | medium | Bucket 'doculan-migration-testing-us-east-1' has no bucket policy, so SSL-only access is not enforce... |
| `arn:aws:s3:::doculan-migration-v1-us-east-1` | medium | Bucket 'doculan-migration-v1-us-east-1' has no bucket policy, so SSL-only access is not enforced. No... |
| `arn:aws:s3:::integration-testing-logs` | medium | Bucket 'integration-testing-logs' has a policy but does not deny non-SSL requests. Data could be tra... |
| `arn:aws:s3:::integration-testing-logs-codebuild` | medium | Bucket 'integration-testing-logs-codebuild' has no bucket policy, so SSL-only access is not enforced... |
| `arn:aws:s3:::monish-genai` | medium | Bucket 'monish-genai' has no bucket policy, so SSL-only access is not enforced. Non-encrypted HTTP r... |
| `arn:aws:s3:::shailesh-doculan-migration-us-east-1` | medium | Bucket 'shailesh-doculan-migration-us-east-1' has no bucket policy, so SSL-only access is not enforc... |
| `arn:aws:s3:::sonali-doculan-migration-us-east-1` | medium | Bucket 'sonali-doculan-migration-us-east-1' has no bucket policy, so SSL-only access is not enforced... |

---

### A.8.24: Use of cryptography

**Theme:** Technological
**Status:** FAIL (30 failing, 47 passing)
**SOC 2 Equivalent:** CC6.7

**Guidance:** Encrypt everything at rest (S3/Storage, EBS/Disks, RDS/SQL) using KMS/Key Vault. Encrypt in transit with TLS.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `ec2:af-south-1:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in af-south-1. New EBS volumes will be created unencrypted unl... |
| `ap-northeast-1:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in ap-northeast-1. New EBS volumes will be created unencrypted... |
| `ap-northeast-2:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in ap-northeast-2. New EBS volumes will be created unencrypted... |
| `ap-northeast-3:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in ap-northeast-3. New EBS volumes will be created unencrypted... |
| `ec2:ap-south-1:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in ap-south-1. New EBS volumes will be created unencrypted unl... |
| `ap-southeast-1:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in ap-southeast-1. New EBS volumes will be created unencrypted... |
| `ap-southeast-2:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in ap-southeast-2. New EBS volumes will be created unencrypted... |
| `2:ca-central-1:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in ca-central-1. New EBS volumes will be created unencrypted u... |
| `2:eu-central-1:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in eu-central-1. New EBS volumes will be created unencrypted u... |
| `ec2:eu-north-1:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in eu-north-1. New EBS volumes will be created unencrypted unl... |
| `:ec2:eu-west-1:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in eu-west-1. New EBS volumes will be created unencrypted unle... |
| `:ec2:eu-west-2:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in eu-west-2. New EBS volumes will be created unencrypted unle... |
| `:ec2:eu-west-3:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in eu-west-3. New EBS volumes will be created unencrypted unle... |
| `:ec2:sa-east-1:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in sa-east-1. New EBS volumes will be created unencrypted unle... |
| `:ec2:us-east-1:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in us-east-1. New EBS volumes will be created unencrypted unle... |
| `:ec2:us-east-2:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in us-east-2. New EBS volumes will be created unencrypted unle... |
| `:ec2:us-west-1:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in us-west-1. New EBS volumes will be created unencrypted unle... |
| `:ec2:us-west-2:568363950874:ebs-default-encryption` | high | EBS encryption by default is disabled in us-west-2. New EBS volumes will be created unencrypted unle... |
| `vol-0103ad3dbc9929526` | high | EBS volume vol-0103ad3dbc9929526 (8 GB, attached to i-09b8d346c25d24fbd) is not encrypted. Data at r... |
| `vol-0a5229a666447c670` | high | EBS volume vol-0a5229a666447c670 (75 GB, attached to i-05b642d3bcba415e3) is not encrypted. Data at ... |
| `vol-0e289d3523c6f71c1` | high | EBS volume vol-0e289d3523c6f71c1 (8 GB, attached to i-06302cfaf1bba027e) is not encrypted. Data at r... |
| `vol-05cbaafdd7ca46b5e` | high | EBS volume vol-05cbaafdd7ca46b5e (75 GB, attached to i-06cb246228724c7c1) is not encrypted. Data at ... |
| `vol-004284a5607d9e09a` | high | EBS volume vol-004284a5607d9e09a (75 GB, attached to i-0f77eaec802cab7d2) is not encrypted. Data at ... |
| `vol-026c969f8ff994376` | high | EBS volume vol-026c969f8ff994376 (75 GB, attached to i-0ce78885fd7372585) is not encrypted. Data at ... |
| `vol-0c45b5d33c4a52109` | high | EBS volume vol-0c45b5d33c4a52109 (8 GB, attached to i-0cbddd75ff25a4a95) is not encrypted. Data at r... |
| `vol-0c22df9aa2a1721c7` | high | EBS volume vol-0c22df9aa2a1721c7 (8 GB, attached to i-0763a8104c53ac665) is not encrypted. Data at r... |
| `vol-073400ac69b3697f8` | high | EBS volume vol-073400ac69b3697f8 (8 GB, attached to i-05a8375726c8db2a4) is not encrypted. Data at r... |
| `vol-0fd12851ceda51d75` | high | EBS volume vol-0fd12851ceda51d75 (8 GB, attached to i-0418aa0b51997760e) is not encrypted. Data at r... |
| `vol-00249fd56357c04eb` | high | EBS volume vol-00249fd56357c04eb (8 GB, attached to i-0a2e32b2f06726a5f) is not encrypted. Data at r... |
| `vol-06f73280bd63e54eb` | high | EBS volume vol-06f73280bd63e54eb (8 GB, attached to i-0e338dad0a1a94db4) is not encrypted. Data at r... |

---

### A.8.26: Application security requirements

**Theme:** Technological
**Status:** FAIL (1 failing, 1 passing)
**SOC 2 Equivalent:** CC7.1

**Guidance:** AWS Inspector scans for vulnerabilities. SBOM tracks dependencies.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `arn:aws:inspector2:us-east-1:568363950874:findings` | critical | AWS Inspector has found 176 critical and 4402 high severity vulnerabilities across your resources. T... |

---

### A.8.3: Information access restriction

**Theme:** Technological
**Status:** FAIL (11 failing, 43 passing)
**SOC 2 Equivalent:** CC6.2, CC6.7

**Guidance:** Least privilege enforced through IAM/RBAC. Storage public access blocked. No admin policies on regular users.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `arn:aws:iam::568363950874:user/Gowtham` | high | IAM user 'Gowtham' has admin-level policies: PowerUserAccess, AdministratorAccess (via group 'docula... |
| `arn:aws:iam::568363950874:user/Kasthuri` | high | IAM user 'Kasthuri' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). Th... |
| `8363950874:user/manikandan.d@virtualansoftware.com` | high | IAM user 'manikandan.d@virtualansoftware.com' has admin-level policies: AdministratorAccess (via gro... |
| `arn:aws:iam::568363950874:user/Monish` | high | IAM user 'Monish' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). This... |
| `arn:aws:iam::568363950874:user/Murali` | high | IAM user 'Murali' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). This... |
| `arn:aws:iam::568363950874:user/Saravana` | high | IAM user 'Saravana' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). Th... |
| `arn:aws:iam::568363950874:user/Shailesh` | high | IAM user 'Shailesh' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). Th... |
| `arn:aws:iam::568363950874:user/Sneha` | high | IAM user 'Sneha' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). This ... |
| `arn:aws:iam::568363950874:user/Sonali` | high | IAM user 'Sonali' has admin-level policies: AdministratorAccess (via group 'doculan-dev-role'). This... |
| `:568363950874:user/vignesh.v@virtualansoftware.com` | high | IAM user 'vignesh.v@virtualansoftware.com' has admin-level policies: AdministratorAccess (via group ... |
| `arn:aws:s3:::deployment-platform-config` | high | Bucket 'deployment-platform-config' has no public access block configuration. Without this, the buck... |

---

### A.8.32: Change management

**Theme:** Technological
**Status:** FAIL (2 failing, 0 passing)
**SOC 2 Equivalent:** CC8.1

**Guidance:** CloudTrail / Activity Log logs all API changes. Config / Policy tracks configuration drift. Your Change Management Policy documents the process.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `arn:aws:cloudtrail:us-east-1:568363950874` | critical | No CloudTrail trails exist in this account. CloudTrail is essential for logging all API activity — w... |
| `arn:aws:config:us-east-1:568363950874` | high | AWS Config has no recorders in any of the 18 enabled region(s). Config continuously records resource... |

---

### A.8.5: Secure authentication

**Theme:** Technological
**Status:** FAIL (1 failing, 10 passing)
**SOC 2 Equivalent:** CC6.1

**Guidance:** MFA on all accounts, strong password policy, no shared credentials.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `arn:aws:iam::568363950874:account-password-policy` | high | The AWS account has no custom password policy. The default policy is weak and does not meet SOC 2 re... |

---

### A.8.9: Configuration management

**Theme:** Technological
**Status:** FAIL (2 failing, 0 passing)
**SOC 2 Equivalent:** CC7.1, CC8.1

**Guidance:** AWS Config / Azure Policy records resource configurations. CloudTrail / Activity Log logs all changes.

**Findings:**

| Resource | Severity | Description |
|----------|----------|-------------|
| `arn:aws:cloudtrail:us-east-1:568363950874` | critical | No CloudTrail trails exist in this account. CloudTrail is essential for logging all API activity — w... |
| `arn:aws:config:us-east-1:568363950874` | high | AWS Config has no recorders in any of the 18 enabled region(s). Config continuously records resource... |

---


## Controls Requiring Policy Documents

| Control | Title | Guidance |
|---------|-------|----------|
| A.5.1 | Policies for information security | Requires a documented information security policy approved by leadership. Use /policy-gen to generate the foundation. |
| A.5.10 | Acceptable use of information and assets | Your Acceptable Use Policy covers this. Ensure all employees acknowledge it. |
| A.5.12 | Classification of information | Your Data Classification Policy defines Confidential/Internal/Public levels. |
| A.5.19 | Information security in supplier relationships | Your Vendor Management Policy covers supplier security. Maintain an active vendor inventory. |
| A.5.2 | Information security roles and responsibilities | Define who is responsible for security: CISO/security lead, system owners, data custodians. For small teams, one person may hold multiple roles. |
| A.6.1 | Screening | Background checks before hiring. Document the process in HR procedures. |
| A.6.3 | Information security awareness, education and training | Security awareness training at onboarding + annual refresher. Use your e-learning portal. |
| A.8.1 | User endpoint devices | Require disk encryption, screen locks, and endpoint protection on all company devices. MDM integration recommended. |

Use `/policy-gen` to generate the required policy documents.

---

## SOC 2 Cross-Reference

If you are also pursuing SOC 2, the following controls overlap:

| ISO 27001 | SOC 2 | Status | Fixing one fixes both |
|-----------|-------|--------|----------------------|
| A.5.15 (Access control) | CC6.1 | FAIL | Yes |
| A.5.16 (Identity management) | CC6.2 | FAIL | Yes |
| A.5.17 (Authentication information) | CC6.1, CC6.3 | FAIL | Yes |
| A.5.18 (Access rights) | CC6.3 | FAIL | Yes |
| A.5.23 (Information security for use o) | CC6.1, CC6.6, CC6.7, CC7.1 | FAIL | Yes |
| A.5.24 (Information security incident ) | CC7.1, CC7.2 | PASS | Yes |
| A.5.30 (ICT readiness for business con) | CC9.1 | FAIL | Yes |
| A.6.5 (Responsibilities after termina) | CC6.3 | FAIL | Yes |
| A.8.12 (Data leakage prevention) | CC6.6, CC6.7 | FAIL | Yes |
| A.8.15 (Logging) | CC7.1 | FAIL | Yes |
| A.8.16 (Monitoring activities) | CC7.2 | FAIL | Yes |
| A.8.20 (Networks security) | CC6.6 | FAIL | Yes |
| A.8.21 (Security of network services) | CC6.6, CC6.7 | FAIL | Yes |
| A.8.24 (Use of cryptography) | CC6.7 | FAIL | Yes |
| A.8.26 (Application security requireme) | CC7.1 | FAIL | Yes |
| A.8.3 (Information access restriction) | CC6.2, CC6.7 | FAIL | Yes |
| A.8.32 (Change management) | CC8.1 | FAIL | Yes |
| A.8.5 (Secure authentication) | CC6.1 | FAIL | Yes |
| A.8.9 (Configuration management) | CC7.1, CC8.1 | FAIL | Yes |

---

*Report generated by Shasta — AWS Compliance Automation*
