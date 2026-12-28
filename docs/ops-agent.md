# Corgiro on AWS Ops Agent

Run Corgiro inside an AWS Ops Agent (formerly AWS DevOps Agent) Agent Space
instead of on a workstation.

This document is for the person deploying and running it. Why it is built this
way is in **[ops-agent-design.md](ops-agent-design.md)**. Running Corgiro
locally instead is covered in **[local.md](local.md)**.

## What gets created

```
Tooling Account
  operator app role                    humans, for the AWS Ops Agent web app
  Agent Space
  monitor association   -> the tooling account itself
  source association    -> member account A
  source association    -> member account B        (one per account in scope)

Every account in scope
  CorgiroReadOnlyRole-DevOpsAgent      ReadOnlyAccess
                                       + AIDevOpsAgentAccessPolicy
                                       + <RoleName>-DataPlaneDeny
                                       + inline AllowCreateServiceLinkedRoles

Agent Space assets
  skill         corgiro          imported from this repository
  custom agent  corgiro-agent    system prompt + skill + tools
```

The member role comes from the same `skills/corgiro/assets/corgiro-readonly-role.yaml`
that `setup-corgiro` deploys, so the read-only boundary is identical on both
targets.

## Prerequisites: a tooling account

One account, the **tooling account**, hosts the Agent Space and runs the
scripts. Before you deploy, it needs:

| # | What | How |
|---|---|---|
| 1 | CloudFormation StackSets delegated administrator, with Organizations trusted access for StackSets | [Register a delegated administrator](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-orgs-delegated-admin.html) |
| 2 | Organizations read, delegated by the management account | [Organizations resource-based delegation policy](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_delegate_policies.html) |
| 3 | A GitHub connection, in the region you will deploy to. Any connection can import from a public repository, so your own GitHub account is enough | [Connecting GitHub](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-cicd-pipelines-connecting-github.html) |
| 4 | A CLI profile with the permissions below | - |

### Permissions

Run the scripts with administrator access in the tooling account, or, for least
privilege, attach [`ops-agent/iam/deployer-policy.json`](../ops-agent/iam/deployer-policy.json)
to the profile's role. The member role in each account is created by the
StackSet execution role, not by your profile.

## Deploy

```bash
cd ops-agent
./scripts/deploy-infra.sh     # prompts for profile, region and target OUs
./scripts/deploy-assets.sh    # prompts for profile and region
```

| Script | Does |
|---|---|
| `deploy-infra.sh` | walks the OUs, deploys the member role by StackSet, then the Agent Space stack with one association per account |
| `deploy-assets.sh` | imports the skill into that Agent Space and creates or updates the custom agent |

Choose a region that supports AWS Ops Agent and holds the GitHub connection,
and give both scripts the same profile and region.

Both scripts show a plan and ask before applying. Any prompt can be answered in
advance with an environment variable (see [Parameters](#parameters)), for
example `TOOLING_PROFILE=<profile> REGION=<region> ./scripts/deploy-assets.sh`.
For unattended runs, set `CONFIRM=yes` and `NO_PROMPT=yes`; without a terminal
and without `CONFIRM=yes` they stop after the plan.

### Scoping

| Input | Controls |
|---|---|
| `TARGET_OU_IDS` | the accounts Corgiro covers: OU IDs or the org root (`r-xxxx`), comma-separated. Child OUs are included |
| `MEMBER_ACCOUNT_IDS` | optional. Set it only to cover specific accounts within those OUs |

### Parameters

Both scripts take `TOOLING_PROFILE` and refuse to run without it.

| | `deploy-infra.sh` | `deploy-assets.sh` |
|---|---|---|
| `TOOLING_PROFILE` | required | required |
| `REGION` | blank = the profile's region | same |
| `TARGET_OU_IDS` | required | - |
| `MEMBER_ACCOUNT_IDS` | prompted after the OU walk | - |
| `STACK_NAME` | `corgiro-agent-space` | `corgiro-agent-space` |
| `STACKSET_NAME` | `corgiro-readonly-devops-agent` | - |
| `AGENT_SPACE_NAME` | `corgiro-agent-space` | - |
| `ROLE_NAME` | `CorgiroReadOnlyRole-DevOpsAgent` | - |
| `AGENT_NAME` | - | `corgiro-agent` |
| `SKILL_URL` | - | the `main` branch of this repository |
| `PIN_AGENT_SPACE` | `yes` on a second run narrows the role trust to this space | - |
| `MAX_CONCURRENT` | `10` accounts at a time | - |
| `CONFIRM` | `yes` applies without asking | same |
| `NO_PROMPT` | `yes` disables prompts | same |

- **`REGION`:** if the profile has no region either, the script stops. A wrong
  region silently builds a second deployment.
- **Booleans** take `yes` or `no` (or `y`/`n`). Anything else stops the run.
- **Names** (`STACK_NAME`, `STACKSET_NAME`, `AGENT_SPACE_NAME`, `ROLE_NAME`,
  `AGENT_NAME`) are never prompted. Change them only to run a second, parallel
  deployment, and then set `STACK_NAME` and `AGENT_SPACE_NAME` both.
- **`SKILL_URL`** must name a ref without a slash, because the importer reads the
  first segment after `tree/` as the ref. For a fork or unmerged changes, use a
  branch name without `/` or a full commit SHA:
  `https://github.com/<owner>/<repo>/tree/<sha>/skills/corgiro`.

## Run

Wait a few minutes after `deploy-assets.sh`: a newly imported skill is not
loadable at once. Every run ends with one artifact in the Agent Space.

All modes run here except `setup-corgiro` and `mode-builder`, which are local
only. `ask` runs in Chat only, and `ri-sp-coverage-analysis` needs the
management account to be associated.

### In Chat

Type `/corgiro <mode>`, or `/corgiro` alone to list the modes. Chat can ask you
questions during the run.

### With the custom agent

Use `corgiro-agent` for unattended and scheduled runs. It cannot ask questions,
so it uses each mode's defaults, and it runs one invocation at a time.

Open **Agents** > `corgiro-agent` > **Run with prompt** and enter `mode <mode>`,
or ask Chat `Run corgiro-agent, mode <mode>`.

> [!WARNING]
> **Use Run with prompt, not Run Now.** Without a mode in the prompt, the agent
> only lists the modes and asks which to run. It cannot receive an answer, so
> the run ends without a report.

**To schedule it**, open **Agents** > `corgiro-agent` > **Triggers**, choose
**+**, and set:

- **Trigger type:** Schedule
- **Expression:** for example `cron(0 2 1 * ? *)`, 02:00 UTC on the 1st of each month. Prefer `cron` over `rate` so reports stay comparable month to month
- **User prompt:** `mode <mode>`, for example `mode rds-eol-analysis`

See [Configuring triggers](https://docs.aws.amazon.com/devopsagent/latest/userguide/custom-agents-executing-custom-agents.html#configuring-triggers).

## Maintain

| Task | How |
|---|---|
| Pick up a new Corgiro version | re-run `deploy-assets.sh`. It re-syncs the skill from `SKILL_URL` and updates the custom agent in place |
| Add or remove accounts | re-run `deploy-infra.sh`. It covers the accounts currently in the target OUs, or only those you list in `MEMBER_ACCOUNT_IDS`. An account removed from the list loses its association, but keeps the read-only role until it leaves the target OUs |

### Remove everything

> [!CAUTION]
> **This cannot be undone.** Deleting the Agent Space stack deletes the Agent
> Space and all of its investigations, memories, artifacts and history.

1. Delete the Agent Space stack. It has termination protection, so turn that
   off first:

   ```bash
   aws cloudformation update-termination-protection \
     --stack-name corgiro-agent-space --no-enable-termination-protection
   aws cloudformation delete-stack --stack-name corgiro-agent-space
   ```

2. Delete the role from every account: the StackSet's instances, then the
   StackSet once the instance count reaches 0:

   ```bash
   aws cloudformation delete-stack-instances \
     --stack-set-name corgiro-readonly-devops-agent --call-as DELEGATED_ADMIN \
     --deployment-targets OrganizationalUnitIds=<ou-id> \
     --regions <region> --no-retain-stacks
   aws cloudformation delete-stack-set \
     --stack-set-name corgiro-readonly-devops-agent --call-as DELEGATED_ADMIN
   ```

Use the same profile and region as the deploy, and the names you set if you
changed the defaults.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Unrecognized resource types: [AWS::DevOpsAgent::AgentSpace, ...]` or `Could not connect to the endpoint URL: https://cp.aidevops.<region>...` | the region does not support AWS Ops Agent |
| `[FAIL] Organizations cannot read the organization` | the tooling account has no Organizations read (prerequisite 2) |
| `[FAIL] The Tooling Account ... is not in any OU under ...` | add the OU that holds the tooling account to `TARGET_OU_IDS` |
| `[FAIL] StackSet admin ...` | the tooling account is not a StackSets delegated administrator (prerequisite 1) |
| `StackSet operation FAILED` with per-account detail | the script prints each account's status and AWS reason. `CANCELLED` accounts were never attempted. Fix the cause and re-run; accounts that succeeded keep the role |
| `OperationInProgressException` | another operation on the StackSet is running, for example from the console. Wait and re-run |
| An association stuck at `pending-confirmation` | the account has no role. Re-run `deploy-infra.sh` |
| `StackSetNotFoundException` for a StackSet you can see in the console | wrong region. The scripts find everything by name within one region |
| `deploy-assets.sh` cannot find the stack | it was given a different profile or region from `deploy-infra.sh` |
| `A policy called <role>-DataPlaneDeny already exists` | the policy `Description` in the role template was edited, which forces a replacement |
| `No GitHub access is configured for the repository's host` | no GitHub connection in this region (prerequisite 3). Register it and re-run `deploy-assets.sh` |
| `GitHub repository or path not found` | `SKILL_URL` names a branch containing `/`. Use a SHA |
| A run skips or denies an account, or a mode fails on an AWS call | run `./scripts/validate.sh` with the same region and a read-only profile. It shows each association's status (should be `valid`) and the agent's denied calls over the last hour. Denials other than `apigateway:GET` and `lambda:GetFunction` mean the deny policy blocks something a mode needs |
| `Skill not found` on the first run | the skill was imported moments ago. Wait a few minutes |
| The Agent Space stack updates on every run | expected: its `AWS::LanguageExtensions` transform makes it look changed each time |

## Known trade-offs

| Accepted | Consequence |
|---|---|
| Topology is blind to API Gateway and partly to Lambda | the deny policy blocks the calls topology discovery makes. No Corgiro mode uses topology |
| Topology discovery cannot be disabled | the service makes its own API calls in every associated account, outside Corgiro's rate limits |
| No per-operator CloudTrail attribution | CloudTrail shows the agent's role session, not the person who started the run |
| No self-contained HTML report | output is an AWS Ops Agent artifact: text, charts and tables, without Corgiro's report styling |
| The Agent Space is for Corgiro only | the member role, and its deny on `logs:GetLogEvents` and `logs:FilterLogEvents`, applies to every agent in the space. An incident-investigation agent added to it would be blind to logs |

### Security Hub findings

With AWS Foundational Security Best Practices enabled, expect two MEDIUM
findings per stack. Both are about stack hygiene, not the role or the agent.

| Control | Checks | StackSet instance stacks | Agent Space stack |
|---|---|---|---|
| CloudFormation.4 | stack has an IAM service role | not fixable | fixable with a deployment role |
| CloudFormation.3 | termination protection enabled | not fixable | already enabled by the script |

StackSets expose neither setting for instance stacks; AWS Control Tower's own
baseline stacks fail both too. Suppress or accept them.
