<div align="center">
  <img src="./docs/images/corgiro-logo.png" alt="Corgiro" width="120" />

# Corgiro - AWS Cloud Operation Skills

**An AWS TAM's operational playbook, one command away.**

[![License: MIT-0](https://img.shields.io/badge/License-MIT--0-yellow?style=flat-square)](LICENSE)
[![AWS Read-Only](https://img.shields.io/badge/AWS-Read--Only-blue?style=flat-square&logo=amazonaws)](#)
[![Type: Agent Skill](https://img.shields.io/badge/Type-Agent%20Skill-purple?style=flat-square)](#)

</div>

Corgiro is an AI agent skill for AWS multi-account cloud operations. One command sweeps your entire AWS Organization, read-only, and returns shareable reports.

Each sweep finds:

- **Account coverage gaps** - which accounts are reachable, newly added, or newly unreachable
- **AWS Health events** - org-wide risk assessment and pattern analysis
- **RDS / Aurora end-of-support** - risk-prioritized upgrade recommendations
- **Amazon EKS end-of-support** - Kubernetes version risk, upgrade paths, extended-support cost
- **ElastiCache end-of-support** - Redis OSS engine version risk, upgrade targets, Extended Support cost exposure
- **Security posture** - org-wide A-F scorecard across threat detection, identity, data protection, logging, network, and compliance
- **EC2 compute hygiene** - Assess EC2 fleet health across accounts in the organization. Evaluates instance generation, rightsizing
- **Cost optimization** - what drives spend by usage type, the levers available for that specific product grounded in AWS documentation and the Price List API, and which of them actually apply to your resources

Every call is read-only, and every check is grounded in AWS documentation, AWS best practices and real AWS TAM experience.

![Corgiro report sample](./docs/corgiro-report-sample.png)

## Choose where to run it

Corgiro runs the same analysis modes in two places.

| | AWS Ops Agent (formerly AWS DevOps Agent) | Local |
|---|---|---|
| Runs on | an Agent Space: Chat, or the `corgiro-agent` custom agent | your AI agent (Kiro CLI, Claude Code, Cursor, ...) on your workstation |
| Credentials | the service assumes a read-only member role in each account | your own sign-in: Identity Center access, or a read-only member role |
| Setup | deploy scripts in `ops-agent/` | `/corgiro setup-corgiro` |
| Interactive | yes in Chat; the custom agent takes one prompt per run | yes |
| Scheduled | yes, through the custom agent | no |
| Output | one AWS Ops Agent artifact per run | self-contained HTML and Markdown report |
| Quick start | [Quick start: AWS Ops Agent](#quick-start-aws-ops-agent) | [Quick start: Local](#quick-start-local) |
| Full guide | [docs/ops-agent.md](docs/ops-agent.md) | [docs/local.md](docs/local.md) |
| Design and access model | [docs/ops-agent-design.md](docs/ops-agent-design.md) | [docs/local-design.md](docs/local-design.md) |

**Pick AWS Ops Agent** to run sweeps on a schedule, or to give a team access without each operator installing anything. **Pick Local** to try Corgiro quickly: it needs only a skill install and a one-time setup.

## Quick start: AWS Ops Agent

### Prerequisites

A tooling account, which hosts the Agent Space and runs the scripts, with:

- CloudFormation StackSets delegated administrator ([AWS guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-orgs-delegated-admin.html))
- Organizations read access, delegated by the management account ([AWS guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_delegate_policies.html))
- A GitHub connection registered in the AWS Ops Agent console, in the region you will deploy to ([AWS guide](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-cicd-pipelines-connecting-github.html))

### Steps

1. Clone this repository:
   ```bash
   git clone https://github.com/aws-samples/sample-corgiro-aws-ops-skills.git
   cd sample-corgiro-aws-ops-skills/ops-agent
   ```
2. Deploy the read-only role and the Agent Space, and answer the prompts:
   ```bash
   ./scripts/deploy-infra.sh
   ```
   - **Profile:** the AWS CLI profile for the tooling account.
   - **Region:** where the Agent Space is created. It must support AWS Ops Agent and match the GitHub connection's region.
   - **Target OUs:** one or more OU IDs or the org root, comma-separated, including the OU that holds the tooling account.
3. Import the skill and create the custom agent, giving the same profile and region:
   ```bash
   ./scripts/deploy-assets.sh
   ```
4. Wait a few minutes, then in the Agent Space Chat type `/corgiro` to list the modes, or `/corgiro <mode>` to run one. For unattended or scheduled runs, run the `corgiro-agent` custom agent with the prompt `mode <mode>`.

## Quick start: Local

### Prerequisites

1. AWS CLI v2, signed in through IAM Identity Center or your SAML identity provider.
2. Node.js, for `npx`.
3. An AI agent that supports Agent Skills, such as Kiro CLI, Claude Code or Cursor.

### Steps

1. Install the skill (no clone needed):
   ```bash
   npx skills@latest add aws-samples/sample-corgiro-aws-ops-skills
   ```
2. In your AI agent, run the one-time setup. It asks which access option fits (A existing access, B org-wide, C join an existing deployment) and checks that option's prerequisites ([options](docs/local.md#set-up)):
   ```
   /corgiro setup-corgiro
   ```
3. Check which accounts are reachable:
   ```
   /corgiro account-coverage
   ```
4. Run any mode, for example:
   ```
   /corgiro rds-eol-analysis
   ```

## Modes

| Invocation | Where it runs | Description |
|---|---|---|
| [`/corgiro setup-corgiro`](skills/corgiro/modes/setup-corgiro/) | Local only | One-time multi-account setup. Choose **Option A** (use existing Identity Center access - no org changes) or **Option B** (org-wide cross-account access - trusted access, delegated admin, StackSet). Saves state to `~/.corgiro/`. |
| [`/corgiro account-coverage`](skills/corgiro/modes/account-coverage/) | Both (adapted on AWS Ops Agent) | Determine accounts in scope, probe reachability (SSO profile or AssumeRole), produce coverage report. |
| [`/corgiro health-event-analysis`](skills/corgiro/modes/health-event-analysis/) | Both | AWS Health Dashboard analysis across your org or assigned accounts - risk assessment, pattern analysis, HTML report. |
| [`/corgiro rds-eol-analysis`](skills/corgiro/modes/rds-eol-analysis/) | Both | RDS/Aurora end-of-support analysis - risk-prioritized report with upgrade recommendations. |
| [`/corgiro eks-eol-analysis`](skills/corgiro/modes/eks-eol-analysis/) | Both | Amazon EKS end-of-support analysis - Kubernetes version risk, upgrade paths, and extended support cost estimates. |
| [`/corgiro elasticache-eol-analysis`](skills/corgiro/modes/elasticache-eol-analysis/) | Both | ElastiCache end-of-support analysis - Redis OSS engine version risk across node-based, replication-group, and serverless caches, upgrade targets, and Extended Support cost exposure (Valkey and Memcached reported as no-published-EOL). |
| [`/corgiro ec2-compute-review`](skills/corgiro/modes/ec2-compute-review/) | Both | EC2 operational health assessment - instance type currency, Graviton eligibility, EBS optimization, security, CloudWatch utilization, and snapshot coverage. |
| [`/corgiro iam-security-review`](skills/corgiro/modes/iam-security-review/) | Both | Org-wide IAM security review - overly permissive policies/roles, IAM users with admin-equivalent access (direct, inline, or via group), stale or unused access keys, service-specific credentials (long-term Bedrock API keys, CodeCommit Git credentials), MFA gaps, password policy, root-account risks, automation/CI users on long-lived keys with keyless-auth remediation, Access Analyzer gaps, a credential inventory, and run-over-run credential changes. |
| [`/corgiro security-posture-review`](skills/corgiro/modes/security-posture-review/) | Both | Org-wide security posture scorecard (A-F) across six domains - threat detection (GuardDuty, Security Hub), identity and access (light summary), data protection (EBS/RDS encryption), logging and monitoring (CloudTrail, AWS Config), network security (internet-open security groups, public RDS/S3), and compliance - with a prioritized remediation roadmap. Defers deep IAM analysis to iam-security-review. |
| [`/corgiro bedrock-model-lifecycle`](skills/corgiro/modes/bedrock-model-lifecycle/) | Both | Bedrock model lifecycle analysis - identify deprecated or soon-to-be-deprecated models, which accounts still use them, and which inference profiles reference them. |
| [`/corgiro ri-sp-coverage-analysis`](skills/corgiro/modes/ri-sp-coverage-analysis/) | Both (AWS Ops Agent: payer account must be associated) | Reserved Instance and Savings Plans coverage analysis - spend decomposition, coverage, utilization, purchase recommendations, and expiring commitments across the org (payer-scoped). |
| [`/corgiro eks-ingress-migration`](skills/corgiro/modes/eks-ingress-migration/) | Both | Org-wide EKS ingress migration triage - discovers clusters across accounts/regions, detects EKS Auto Mode, and classifies each cluster's ingress exposure from AWS load balancer tags (NGINX front vs AWS Load Balancer Controller ALB vs Auto Mode managed) to prioritize migration off NGINX and point each at the right path (Gateway API + lbc-migrate toolkit, ALB/LBC Ingress, or AWS Transform/ATX). |
| [`/corgiro cost-optimization-review`](skills/corgiro/modes/cost-optimization-review/) | Both | Cost optimization driven by what actually costs money. Ranks spend by usage type from Cost Explorer, decodes each usage-type code against the Price List Query API rather than assuming what it means, researches that product's levers from AWS documentation, and confirms which apply against live resource configuration and metrics. Every recommendation carries its evidence, levers already implemented are reported as such, and where a premise cannot be verified the recommendation opens with the step that verifies it. |
| [`/corgiro ask <question>`](skills/corgiro/modes/ask/) | Both (AWS Ops Agent: Chat only) | Ad-hoc org-wide questions - plans read-only AWS CLI calls from your natural-language question, shows the plan for approval (accounts, regions, call budget), fans out across all reachable accounts, and answers inline from live API data. Save a good run as a permanent mode via `mode-builder`. |
| [`/corgiro mode-builder`](skills/corgiro/modes/mode-builder/) | Local only | Interactive workflow to create custom Corgiro modes for your org - ideation, AWS API discovery, drafting, validation, and testing. |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) - repository architecture, where new content belongs, and how to submit changes.

## Disclaimer

This repository provides sample code for educational and demonstration purposes only. It is not intended for direct production use without proper review, testing, and validation. Always test generated infrastructure artifacts (Terraform, Helm charts, kubectl commands) in non-production environments first. Use at your own risk - the authors are not responsible for any issues, damages, or losses that may result from using this code in production.

## License

This project is licensed under the MIT-0 License. See the LICENSE file.
