# Design notes: Corgiro on AWS Ops Agent

AWS Ops Agent was formerly AWS DevOps Agent; its APIs, CLI and CloudFormation
types still use the old name.

This document is for anyone changing the code in `ops-agent/`. It records why
each choice was made, including the ones that look arbitrary.

For deploying and running, see **[ops-agent.md](ops-agent.md)**.

## The flow

```
deploy-infra.sh    inputs -> pre-flight -> OU walk -> plan -> apply
                   template 1  corgiro-readonly-role.yaml  StackSet -> every account in scope
                   template 2  agent-space.yaml            stack    -> tooling account
validate.sh        read-only health check
deploy-assets.sh   skill (repo import) -> custom agent (prompt, skill, tools)
```

**Both templates are deployed by one script** because they share values that
must not drift, and CloudFormation cannot link them: `ROLE_NAME` is the role's
name in template 1 and `MemberRoleName` in template 2, and the walked account
list is template 1's deployment target and template 2's `MemberAccountIds`.
`Fn::ImportValue` is same-account only, StackSet instance stack names carry a
generated UUID, and the account list belongs to the OU, not to any stack.

**Assets are a script, not CloudFormation**, because `AWS::DevOpsAgent::Asset`
accepts only files or a zip, not a repository URL. The repository import is
API-only, and it is what makes re-sync possible.

## The templates

### One role template, two trust paths

The role template carries up to two trust statements, each switched on by one
parameter:

| `ToolingAccountId` | `AgentSpacePrimaryAccountId` | Result |
|---|---|---|
| set | empty | local CLI only |
| empty | set | AWS Ops Agent only |
| set | set | both targets on one role |
| empty | empty | rejected by the `AtLeastOneTrustPath` rule |

`deploy-infra.sh` only ever deploys the second row. The other combinations exist
for anyone deploying the template directly, and for `setup-corgiro`, which sets
the first.

**Prefer one trust path per role instance.** Two StackSets with distinct
`RoleName` values keeps CloudTrail attribution per consumer: the role ARN alone
tells you whether a call came from the CLI operator, whose session name carries
the operator identity, or from the agent. A shared role makes them
indistinguishable and also attaches `AIDevOpsAgentAccessPolicy` to the CLI path,
which does not need it.

Keeping one file rather than copying it into `ops-agent/` is deliberate:
`DataPlaneDeny` cannot drift between the two targets if there is only one
definition of it.

### `ArnLike` on `agentspace/*` rather than a pinned ARN

Prefer leaving the trust unpinned. `aws:SourceAccount` already blocks every
other AWS account, so pinning only guards against a second Agent Space inside
your own primary account. Restricting `aidevops:CreateAgentSpace` there is one
control instead of one per member account, and it survives the space being
recreated, which a pinned ARN does not. AWS itself provisions `ArnLike` with
`agentspace/*` for the Agent Space role its console creates.

Pinning is also inherently a second pass: the role must exist before an
association can reference it, and the space must exist before its ARN does.
That is why `PIN_AGENT_SPACE` is env-only rather than a prompt - a prompt would
offer an answer guaranteed to abort the very run that creates the space. The
post-apply output advertises it instead, where it is actually possible.

`PIN_AGENT_SPACE` derives the ARN from the stack output rather than accepting
one. There is then no ARN to copy and no way to pin to the wrong space.
`AGENT_SPACE_ARN` is not an input for the same reason: pinning the trust to a
space the stack does not own would mean the role does not trust the space that
actually assumes it, and the associations would break with nothing reporting
why.

### `DataPlaneDeny` is attached unmodified

The agent calls two denied actions during topology discovery, `apigateway:GET`
and `lambda:GetFunction`. No Corgiro mode uses either: the modes reach service
APIs directly rather than traversing the topology graph, which the AWS Ops Agent
documentation explicitly supports.

So the deny policy ports as-is, and the accepted cost is that topology is blind
to API Gateway and partially blind to Lambda.

`DataPlaneDeny` is load-bearing here rather than defence in depth. The service
applies a permission guardrail whose ceiling includes all of `ReadOnlyAccess`,
so without the explicit Deny the agent could read S3 object contents, DynamoDB
items and KMS plaintext.

**Its `Description` is effectively frozen.** For `AWS::IAM::ManagedPolicy`,
`Description` is replacement-only, and `ManagedPolicyName` is fixed at
`${RoleName}-DataPlaneDeny`. Rewording the description therefore makes
CloudFormation create a second policy with the same name, which fails with
`AlreadyExists` on every existing deployment. If the wording must change, drop
`ManagedPolicyName` so CloudFormation can generate unique names - and accept
that this itself replaces the policy once.

## Setup is scripts only

Requiring `setup-corgiro` would mean running Corgiro locally in order to
configure the target whose purpose is not running locally.

## Input design

The rule: **prompt what genuinely varies per run, take everything else from the
environment, and derive anything the script can work out for itself.**

That yields three prompts in `deploy-infra.sh` (profile, region, target OUs),
plus the post-walk account narrowing and the apply confirmation. Two in
`deploy-assets.sh`. None in `validate.sh`, which is run from a runbook.

### Names are env-only

`STACKSET_NAME`, `STACK_NAME`, `AGENT_SPACE_NAME`, `ROLE_NAME`, and `AGENT_NAME`
are expert overrides. Their defaults are correct unless you are deliberately
running a second parallel deployment, and someone doing that knows to set them.
Each prompt was also a chance to type a `ROLE_NAME` that collides with Corgiro's
local-CLI role.

`STACK_NAME` and `AGENT_SPACE_NAME` stay **independent**, because they name
different things: one is a CloudFormation stack, the other is the Agent Space's
own label. Coupling their defaults would let a stack rename silently rename the
space.

The collision they can produce together is caught by a pre-flight instead. Space
names are **not unique** - the API accepts a second space with an existing name -
so a parallel deployment that overrode only `STACK_NAME` would quietly end up
with two spaces called the same thing. The check fails when a space already
carries the requested name and is not the one the target stack owns:

```
[FAIL] Agent Space  'corgiro-agent-space' already exists as <id>,
       which stack 'corgiro-agent-space-gf' does not own.
```

### `REGION` has no default

Deploying to the wrong region is the most expensive mistake available here. Both
scripts find their targets by name **within one region**, so a different region
does not collide with the existing deployment - it silently builds a second,
parallel one that the first is invisible from.

A shown default invites exactly that by being accepted unread, so the prompt
offers none. Blank takes the profile's own configured region, and if the profile
has none the script stops rather than guessing. Hardcoding a region was the
alternative, but this is a public sample and the port deliberately removed
environment-specific regions.

### Booleans take `yes` or `no`

One convention for `CONFIRM`, `NO_PROMPT` and `PIN_AGENT_SPACE`: `yes` or `no`,
any case, with `y`/`n` accepted as the short form the `[y/N]` prompts take.
Nothing else. `1/0`, `true/false` and `on/off` are rejected.

A lenient parser is the failure this prevents: if `CONFIRM=true` were read as
"no", the run would be a silent **dry run** that reports success and changes
nothing, leaving you believing you had deployed.

Validation runs **before** the tty test. `[ -t 0 ] && ! is_yes NO_PROMPT` would
short-circuit whenever stdin is not a terminal, which is exactly the CI case
where a mistyped value most needs catching.

Prompt answers are deliberately different: a prompt shows its options, so
anything other than `y` there simply means no, rather than stopping the run.
Only environment values are validated strictly, because they carry no visible
hint of what is acceptable.

### `CALL_AS` is detected, not asked

There are two valid values and the account decides which. `SELF` is correct only
from the management account; `DELEGATED_ADMIN` only from a registered delegated
administrator. The wrong value is not cosmetic - `describe-stack-set` reports
`StackSetNotFoundException` for a StackSet that plainly exists, so the script
would take the create path and then collide on the role name.

Identity decides `SELF`, and a probe decides `DELEGATED_ADMIN`. That asymmetry
is load-bearing: `list-stack-sets --call-as SELF` **succeeds from any account**,
returning an empty list, so probing it proves nothing. From a non-management
account `SELF` addresses that account's own self-managed StackSets, a different
and usually empty namespace - it would appear to work and target nothing.
`--call-as DELEGATED_ADMIN` does discriminate, because it fails unless the
account is registered.

It is not an input at all, because an override could only ever agree with the
detection: an explicit `SELF` would be accepted only when the caller is the
management account, which is exactly when detection picks `SELF`.

### The Agent Space is identified by its stack, not by an id

`deploy-assets.sh` reads `AgentSpaceId` from the output of the stack named by
`STACK_NAME`. It takes no `AGENT_SPACE_ID`: that would allow assets to land in a
space CloudFormation does not manage, with the stack outputs describing a
different space and nothing reporting the mismatch.

`validate.sh` reads the same stack output rather than taking the first result of
`list-agent-spaces`, which is arbitrary once an account holds more than one
space. It exits non-zero when it cannot read it, so "I could not check" is not
mistakeable for "it is fine".

`SKILL_NAME` is hardcoded rather than parameterised. It is the **lookup key**
that finds an existing skill, and it is owned by the `name:` field in
`SKILL.md` - a different value cannot rename anything, only fail to match and
create a duplicate.

## Shell rules for this directory

**A failed query is not an empty result.** Never redirect stderr to `/dev/null`
on a call whose result drives a decision. Capture it, check the status, and fail
with the AWS error text. Otherwise "no permission" reads as "no OUs", "no such
service in this region" reads as "no Agent Space with that name", and the script
half-deploys instead of stopping.

| Call | Misread as | Actually |
|---|---|---|
| `list-organizational-units-for-parent` | this OU has no children | no permission to enumerate |
| `list-assets` | no such asset | cannot reach the Agent Space |
| `list-agent-spaces` | no space has that name | the region has no such service |
| `describe-organization` | no management account | no Organizations read |

**Define helpers above their first use.** On macOS `/usr/bin/say` is the
text-to-speech command, so calling the script's `say` before it is defined exits
0 with no output and `set -e` never fires.

**Use `printf '%s\n'`, not `printf '%s'`**, when feeding `read`. Without the
trailing newline `read` returns EOF on the last line and the loop skips it.

## StackSet operations

**A StackSet runs one operation at a time.** `update-stack-set` followed
immediately by `create-stack-instances` returns `OperationInProgressException`,
so the wait is a reusable function called between operations rather than once at
the end.

The script generates its own `--operation-id` rather than reading one back. That
lets it poll the operation it started, instead of whatever `--max-results 1`
reports as newest, which could be an auto-deployment or someone in the console.
AWS also treats the id as an idempotency token, so a retry with the same id does
not double-apply.

Checking N member accounts for a pre-existing role is impossible - the member
role trusts only `aidevops.amazonaws.com`, so nothing can assume into them to
look. So there is deliberately no role-name collision pre-flight. AWS already
reports per account, and the script's job is to surface that: on `FAILED` or
`STOPPED` it prints each account's status and reason, and on timeout it exits
non-zero rather than reporting success, which would have let template 2 create
associations for roles that may not exist.

**`update-stack-set` only touches instances that already exist.** It does not
create them for accounts newly in scope, so widening the scope needs an explicit
`create-stack-instances` for the difference. The script diffs in-scope accounts
against accounts holding an instance and creates the remainder, with the same
`INTERSECTION` targeting the create path uses - passing explicit accounts is
required for correctness, because bare OU targeting would re-widen a deployment
that `MEMBER_ACCOUNT_IDS` had deliberately narrowed.

**Concurrency uses `SOFT_FAILURE_TOLERANCE`.** Under the default
`STRICT_FAILURE_TOLERANCE`, actual concurrency is
`min(MaxConcurrentCount, FailureToleranceCount + 1)`, so `FailureToleranceCount=0`
would force one account at a time, a few minutes each.
`SOFT_FAILURE_TOLERANCE` decouples them: concurrency stays at
`MaxConcurrentCount` while `FailureToleranceCount=0` still stops the operation
on the first failure. The cost is that up to `MAX_CONCURRENT` accounts are
attempted before the stop rather than exactly one, which is acceptable for a
read-only role because each account independently succeeds or rolls back.

**All scripts `export AWS_PAGER=""`.** AWS CLI v2 otherwise pipes output such
as `{"OperationId": "..."}` through `less`, which blocks the script like a hang.

**Dry runs cannot catch any of these.** Elided commands never contend for the
StackSet lock, never collide on a resource name, and never reach an unsupported
region. Any test suite for this directory needs an apply mode against a scratch
OU, not just dry runs.

## Two IAM and CloudFormation constraints

Neither is caught by `validate-template`, which also reports only
`CAPABILITY_AUTO_EXPAND` for the Agent Space template because it cannot see past
the `AWS::LanguageExtensions` transform. `CAPABILITY_NAMED_IAM` is still
required at deploy time.

**IAM rejects newlines in a policy or role `Description`.** The field is
validated against `[\p{L}\p{M}\p{Z}\p{S}\p{N}\p{P}]*`, which excludes control
characters, and a YAML folded block containing a blank line folds to a literal
newline. Keep every IAM `Description` a single paragraph under 1000 characters.

**CloudFormation caps the template `Description` at 1024 characters**, enforced
during transform processing rather than by `validate-template`. An over-long
description validates cleanly and then fails at create time.

## The skill knows its target

The rules for running in an Agent Space live in the skill, in
`skills/corgiro/references/target-devops-agent.md`, and the custom agent prompt
only points at them. Step 0 in `SKILL.md` loads that reference when the
skill detects an Agent Space.

Keeping the rules in the skill means a new mode inherits them automatically,
and the reference's per-mode table says how an unlisted mode is handled. Rules
in the prompt instead would drift from the skill every time a mode is added. The
local path is unaffected: the reference applies only when step 0 detects an
Agent Space.

Two consequences to keep in mind:

- **The skill is imported from a repository URL**, so a change to the reference
  reaches the agent only after the skill is re-synced from a ref that contains
  it. The importer reads the first path segment after `tree/` as the ref, so a
  branch name containing `/` fails with "repository or path not found"; use a
  commit SHA or a branch name without a slash for testing.
- **The import takes the whole directory.** `setup-corgiro` and `mode-builder`
  ship into the Agent Space even though they are local-CLI only. The reference
  tells the agent to decline them; excluding the files would need a zip upload
  instead of the repository import, which loses re-sync.

## The custom agent's tools

The console only configures tools through Chat; the API accepts them in
`custom_agent` metadata, which is how `deploy-assets.sh` sets them.

### Two different sets of tool names

AWS does not publish the tool list. The authoritative set of **selectable**
names is the `toolbox_list_tools` manifest, visible in any execution's
`tool_manifest` journal record. The `tool_name` values in journal records are
**runtime** names, and several have no selectable equivalent:

| Journal `tool_name` | Selectable name |
|---|---|
| `list_associations` | `get_associations` |
| `generate_artifact` | `create_or_update_artifact` |
| `skill_read`, `read_skill_resource` | `get_skill_resource` |
| `gather_context` | none, built in |
| `ask_user` | none, built in |

### Tool selection

The manifest offers well over a hundred tools. Do not select all: it contains
write tools that act on systems the AWS deny policy does not protect
(`retry_jenkins_build`, `post_github_pr_comment`, `create_github_issue`,
`upload_skill`, `delete_memory`), every tool schema consumes context needed for
skill content, and irrelevant tools give the agent plausible-looking wrong paths.

#### Start with these seven

```
use_aws                        AWS API access
get_associations               account scope discovery
verify_aws_claim               fetch AWS docs for end-of-support dates
create_or_update_artifact      the report
get_skill_resource             read the attached skill
get_skill_resource_manifest
list_skills_metadata
```

Artifact creation is documented as built in for all custom agents, so
`create_or_update_artifact` may be redundant. Harmless to include.

#### Add per mode, if something is visibly missing

```
list_resources                              inventory
list_resources_by_type
list_resource_details
list_resource_history
get_account_cloudformation_stacks
lookup_cloudtrail_events                    access-key recency (iam-security-review)
trusted_advisor_list_recommendations        overlaps ec2-compute-review
trusted_advisor_get_recommendation_details
```

#### Deliberately exclude

Everything GitHub, GitLab, Jenkins, ArgoCD, Azure DevOps, PagerDuty, ServiceNow,
Dynatrace and Prometheus. Also `use_kubectl`, `use_azure`, `execute_dql_query`,
and every `retry_*`, `post_*`, `create_*` other than the artifact one,
`upload_*` and `delete_*`.

`query_cloudwatch_logs` is pointless here: the deny policy blocks
`logs:GetLogEvents` and `logs:FilterLogEvents` underneath it.

`get_cloud_resource_topology` is not needed either, since every Corgiro mode
reaches service APIs directly rather than traversing the graph.

`run_subagent` is a judgement call. A sub-agent given one account will return a
confident answer about one account, and the scope rule in the skill's
`references/target-devops-agent.md` constrains it, but excluding the tool removes
the failure mode entirely at the cost of parallelism.

### Memory stores: attach none

> A new custom agent starts with no memory stores attached, so it has no memory
> access until you attach one.

Leave it that way. Corgiro should read live APIs, not the topology Understanding
memory, which would add context and tempt the agent to answer from the graph.

## Known gaps

| Gap | Note |
|---|---|
| No automated tests | they need an apply mode against a scratch OU; dry runs miss every StackSet constraint above |
| Triggers not handled | `Condition` and `Action` are create-only, so there is no update path for a schedule. `create-trigger` always creates, and re-running would stack duplicates. Handling it properly means listing and deleting first. The shape is documented in a comment in `deploy-assets.sh` |
