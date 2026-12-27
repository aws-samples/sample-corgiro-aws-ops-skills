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

Want the deeper explanation of how it works? See [docs/what-is-corgiro.md](docs/what-is-corgiro.md).

Reviewing Corgiro before you approve it? [docs/how-corgiro-accesses-your-account.md](docs/how-corgiro-accesses-your-account.md) covers the access model in full — the three setup paths, the IAM boundary and its explicit deny list, the external ID, session limits, auditability, and how to revoke.

![Corgiro report sample](./docs/corgiro-report-sample.png)

## Quickstart

> Corgiro runs in two places. The Quickstart below is the **local** path: the
> skill in your own AI agent, sweeping the org from your workstation. It can
> also run unattended inside an **AWS Ops Agent** (formerly AWS DevOps Agent) Agent Space - see
> [Running on AWS Ops Agent](#running-on-aws-ops-agent).

### Install the skill

```bash
npx skills@latest add aws-samples/sample-corgiro-aws-ops-skills
```

The CLI will detect your installed AI agents and prompt you to choose where to install.

### Setup Corgiro

Open your agent and run the one-time setup:

```
/corgiro setup-corgiro
```

### Run a sweep

Check which accounts are reachable:

```
/corgiro account-coverage
```

## Modes

| Invocation                                                                      | Description                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`/corgiro setup-corgiro`](skills/corgiro/modes/setup-corgiro/)                 | One-time multi-account setup. Choose **Option A** (use existing Identity Center access — no org changes) or **Option B** (org-wide cross-account access — trusted access, delegated admin, StackSet). Saves state to `~/.corgiro/`. |
| [`/corgiro account-coverage`](skills/corgiro/modes/account-coverage/)           | Determine accounts in scope, probe reachability (SSO profile or AssumeRole), produce coverage report.                                                                                                                               |
| [`/corgiro health-event-analysis`](skills/corgiro/modes/health-event-analysis/) | AWS Health Dashboard analysis across your org or assigned accounts — risk assessment, pattern analysis, HTML report.                                                                                                                |
| [`/corgiro rds-eol-analysis`](skills/corgiro/modes/rds-eol-analysis/)           | RDS/Aurora end-of-support analysis — risk-prioritized report with upgrade recommendations.                                                                                                                                          |
| [`/corgiro eks-eol-analysis`](skills/corgiro/modes/eks-eol-analysis/)           | Amazon EKS end-of-support analysis — Kubernetes version risk, upgrade paths, and extended support cost estimates.                                                                                                                   |
| [`/corgiro elasticache-eol-analysis`](skills/corgiro/modes/elasticache-eol-analysis/) | ElastiCache end-of-support analysis — Redis OSS engine version risk across node-based, replication-group, and serverless caches, upgrade targets, and Extended Support cost exposure (Valkey and Memcached reported as no-published-EOL). |
| [`/corgiro ec2-compute-review`](skills/corgiro/modes/ec2-compute-review/)       | EC2 operational health assessment — instance type currency, Graviton eligibility, EBS optimization, security, CloudWatch utilization, and snapshot coverage.                                                                        |
| [`/corgiro iam-security-review`](skills/corgiro/modes/iam-security-review/)     | Org-wide IAM security review — overly permissive policies/roles, IAM users with admin-equivalent access (direct, inline, or via group), stale or unused access keys, service-specific credentials (long-term Bedrock API keys, CodeCommit Git credentials), MFA gaps, password policy, root-account risks, automation/CI users on long-lived keys with keyless-auth remediation, Access Analyzer gaps, a credential inventory, and run-over-run credential changes.                       |
| [`/corgiro security-posture-review`](skills/corgiro/modes/security-posture-review/) | Org-wide security posture scorecard (A-F) across six domains — threat detection (GuardDuty, Security Hub), identity and access (light summary), data protection (EBS/RDS encryption), logging and monitoring (CloudTrail, AWS Config), network security (internet-open security groups, public RDS/S3), and compliance — with a prioritized remediation roadmap. Defers deep IAM analysis to iam-security-review. |
| [`/corgiro bedrock-model-lifecycle`](skills/corgiro/modes/bedrock-model-lifecycle/) | Bedrock model lifecycle analysis — identify deprecated or soon-to-be-deprecated models, which accounts still use them, and which inference profiles reference them.                                                              |
| [`/corgiro ri-sp-coverage-analysis`](skills/corgiro/modes/ri-sp-coverage-analysis/) | Reserved Instance and Savings Plans coverage analysis — spend decomposition, coverage, utilization, purchase recommendations, and expiring commitments across the org (payer-scoped).                                             |
| [`/corgiro eks-ingress-migration`](skills/corgiro/modes/eks-ingress-migration/)     | Org-wide EKS ingress migration triage — discovers clusters across accounts/regions, detects EKS Auto Mode, and classifies each cluster's ingress exposure from AWS load balancer tags (NGINX front vs AWS Load Balancer Controller ALB vs Auto Mode managed) to prioritize migration off NGINX and point each at the right path (Gateway API + lbc-migrate toolkit, ALB/LBC Ingress, or AWS Transform/ATX).                       |
| [`/corgiro cost-optimization-review`](skills/corgiro/modes/cost-optimization-review/) | Cost optimization driven by what actually costs money. Ranks spend by usage type from Cost Explorer, decodes each usage-type code against the Price List Query API rather than assuming what it means, researches that product's levers from AWS documentation, and confirms which apply against live resource configuration and metrics. Every recommendation carries its evidence, levers already implemented are reported as such, and where a premise cannot be verified the recommendation opens with the step that verifies it. |
| [`/corgiro ask <question>`](skills/corgiro/modes/ask/)                          | Ad-hoc org-wide questions — plans read-only AWS CLI calls from your natural-language question, shows the plan for approval (accounts, regions, call budget), fans out across all reachable accounts, and answers inline from live API data. Save a good run as a permanent mode via `mode-builder`. |
| [`/corgiro mode-builder`](skills/corgiro/modes/mode-builder/)                   | Interactive workflow to create custom Corgiro modes for your org — ideation, AWS API discovery, drafting, validation, and testing.                                                                                                  |

## Running on AWS Ops Agent

The same modes can run inside an [AWS Ops Agent](https://aws.amazon.com/devops-agent/) (formerly AWS DevOps Agent)
Agent Space instead of on your workstation. Useful when you want the sweeps to
run unattended, or without every operator installing the skill locally.

| | Local (Quickstart above) | AWS Ops Agent |
|---|---|---|
| Runs | your AI agent, on your workstation | an Agent Space: Chat (`/corgiro <mode>`), or the custom agent on demand or scheduled |
| Credentials | you assume the member role | the service assumes it per account |
| Setup | `/corgiro setup-corgiro` | the scripts in `devops-agent/` |
| Output | self-contained HTML report | one AWS Ops Agent artifact per run, timestamped |

Setup is script-based rather than a Corgiro mode, so you do not need to run
Corgiro locally in order to configure it:

```bash
cd devops-agent

# member role (StackSet) + Agent Space + associations
TOOLING_PROFILE=<profile> TARGET_OU_IDS=<ou-or-root-id> ./scripts/deploy-infra.sh

# skill + custom agent
TOOLING_PROFILE=<profile> ./scripts/deploy-assets.sh
```

Both are dry run by default and show a plan before asking to apply.

The member role is the same `corgiro-readonly-role.yaml` the local path uses,
deployed with its Agent Space parameters set, so the read-only boundary and its
explicit deny list are identical on both paths.

Full instructions, prerequisites and trade-offs: **[devops-agent/README.md](devops-agent/README.md)**.
Why it is built that way: **[devops-agent/DESIGN.md](devops-agent/DESIGN.md)**.

## Install

```bash
# Install the skill (interactive)
npx skills@latest add aws-samples/sample-corgiro-aws-ops-skills

# Install globally for Kiro CLI
npx skills@latest add aws-samples/sample-corgiro-aws-ops-skills -g -a kiro-cli -y

# Local development (symlink)
ln -s "$PWD/skills/corgiro" ~/.kiro/skills/corgiro
```

## Requirements

- AWS CLI v2 configured with IAM Identity Center (SSO)
- `~/.corgiro/config.json` (created by `setup-corgiro`)

For **Option B** (org-wide cross-account access) additionally:

- A dedicated tooling account with delegated admin for Health, Security Hub, GuardDuty, Config
- `CorgiroReadOnlyRole` deployed to member accounts via StackSet

Run `/corgiro setup-corgiro` to set up either path. For what each path grants and how it is bounded, see [How Corgiro accesses your AWS accounts](docs/how-corgiro-accesses-your-account.md).

## Repo Layout

```
skills/
└── corgiro/
    ├── SKILL.md                          ← router (single command)
    ├── references/
    │   ├── cross-account-defaults.md     ← shared config defaults
    │   ├── credential-resolution.md      ← per-account credential dispatch
    │   ├── aws-version-lifecycle.md      ← EOL date scraping reference
    │   ├── aws-pricing-grounding.md      ← usage-type decode + price grounding
    │   ├── target-devops-agent.md        ← how modes run in an Agent Space
    │   └── report-format.md              ← shared report structure + theme
    ├── assets/
    │   ├── corgiro-readonly-role.yaml    ← CloudFormation template (Option B)
    │   ├── report-theme.css              ← shared report styling
    │   ├── corgiro-logo.png              ← logo (96×96 source)
    │   └── corgiro-logo.datauri          ← logo as data URI (inlined into reports)
    └── modes/
        ├── setup-corgiro/
        │   ├── MODE.md                   ← router: choose Option A or B
        │   └── references/
        │       ├── option-a-identity-center.md
        │       └── option-b-cross-account.md
        ├── account-coverage/
        │   └── MODE.md
        ├── health-event-analysis/
        │   ├── MODE.md
        │   └── references/
        │       └── ...
        ├── bedrock-model-lifecycle/
        │   └── MODE.md
        ├── eks-ingress-migration/
        │   └── MODE.md
        ├── cost-optimization-review/
        │   ├── MODE.md
        │   └── references/
        │       ├── access-pattern.md     ← CE source tiers + credential rules
        │       └── step-2…6-*.md         ← scope, spend, decode, research, confirm
        ├── mode-builder/
        │   ├── MODE.md
        │   └── references/
        │       ├── mode-template.md
        │       └── validation-checklist.md
        └── ...                           ← more modes

devops-agent/                             ← AWS Ops Agent target (optional)
├── README.md                             ← setup, prerequisites, trade-offs
├── DESIGN.md                             ← design rationale, for contributors
├── cloudformation/
│   └── agent-space.yaml                  ← Agent Space + account associations
├── custom-agent/
│   ├── corgiro-agent-prompt.md           ← custom agent system prompt
│   └── SETUP.md                           ← creating it by hand, tool selection
└── scripts/
    ├── deploy-infra.sh                   ← member role (StackSet) + Agent Space
    ├── deploy-assets.sh                  ← skill + custom agent
    └── validate.sh                       ← read-only verification
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) — repository architecture, where new content belongs, and how to submit changes.

## Disclaimer

This repository provides sample code for educational and demonstration purposes only. It is not intended for direct production use without proper review, testing, and validation. Always test generated infrastructure artifacts (Terraform, Helm charts, kubectl commands) in non-production environments first. Use at your own risk — the authors are not responsible for any issues, damages, or losses that may result from using this code in production.

## License

This project is licensed under the MIT-0 License. See the LICENSE file.
