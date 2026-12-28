# Target: AWS Ops Agent (formerly AWS DevOps Agent)

Corgiro has two **targets**: the local CLI (an operator's AI agent on a
workstation, with a shell and a filesystem) and an **Agent Space** in AWS Ops
Agent (credentials resolved by the service, no Corgiro config or local files).
Every mode is written for the local CLI. This reference is the single source of
truth for running those same modes in an Agent Space.

It applies to both ways of running in an Agent Space:

- **Chat**: interactive. You can ask the operator questions.
- **Custom agent**: one prompt per run, often scheduled. Nobody is there to
  answer, so every question is replaced by its documented default, or the run
  stops and the artifact says what it needed.

**Precedence.** When running in an Agent Space, this reference overrides the
router, the mode, and any shared reference wherever they disagree. Everything it
does not mention applies unchanged: each mode's APIs, rubric, findings and
Risk Tiers, the fail-stop rules in `aws-version-lifecycle.md` and
`aws-pricing-grounding.md`, and the untrusted-metadata rules in `SKILL.md`.

## 1. Substitutions

Each local-CLI construct has an Agent Space equivalent. Apply the right-hand
column wherever a mode or shared reference names the left-hand one.

| The mode or reference says | In an Agent Space |
|---|---|
| `~/.corgiro/config.json`, `accessMode`, `authMethod`, stop if config is missing | Absent. Proceed without it. |
| `~/.corgiro/state/roster.json`, the `via` dispatch, `credential-resolution.md` | The Agent Space associations are the roster. See section 2. |
| Pre-flight checks: file permissions, SSO token freshness | Skip. The service holds the credentials. |
| `aws <service> <command> --profile <profile>` | `use_aws`, across every associated account (section 2) |
| `aws sts assume-role`, external ID, session names | Not used. The service assumes the member role. |
| Web fetch of an AWS documentation page | `verify_aws_claim` with its `url` parameter |
| `jq`, `python3`, `xargs -P`, shell loops | Your own reasoning over the API responses |
| `maxParallel` | Advisory only. Fan out breadth-first. |
| `defaultRegions: auto`, `fallbackRegions` | Region resolution, section 3 |
| Run directory `./<run_id>/`, per-account JSON, `plan.json` | Hold intermediate results in working memory. |
| `report-format.md`: HTML, CSS, logo data URI, `chmod`, `open` | One artifact, section 5 |
| Coverage reachability categories (`auth_expired`, `role_missing`, …) | `reachable`, `denied`, `not_associated` (section 2) |

`verify_aws_claim` returns a page truncated at a fixed length and cannot
paginate. When the fact you need lies past the cut-off, search for the specific
text (the engine version, the model ID) rather than fetching the same URL again.

## 2. Scope: every associated account

The scope of every run is **every account associated with this Agent Space**.
Read the list with `get_associations` at the start of the run and treat it as
the roster.

- Run each mode's per-account calls against every associated account.
- When you hand work to a sub-agent, put the full account list in its prompt.
  The sub-agent covers exactly the accounts it is given.
- The scope line of the artifact states how many accounts were associated, how
  many were reached, and names each one that was not.

Report each account as one of:

| Status | Meaning |
|---|---|
| `reachable` | at least one call in the account succeeded, including the Cost Explorer call used for region discovery |
| `denied` | the association exists but every call returned `AccessDenied` (role missing or trust broken) |
| `not_associated` | named in the request but not associated with this Agent Space |

These three statuses are the only ones. An account with no spend for the mode's
service is `reachable` with `0` in Regions checked, and its Notes say
"no `<service>` spend in the last 90 days".

## 3. Region resolution

Resolve the region list per account with **one method**: the first one that
works. Methodology names that method.

1. **Regions named in the request.** Use exactly those.
2. **Per-account Cost Explorer.** The primary method. Each member account can
   read its own spend, no payer access needed. One call per account at the
   `us-east-1` endpoint: `ce:GetCostAndUsage`, last 90 days, `MONTHLY`,
   `UnblendedCost`, grouped by `DIMENSION REGION`, filtered to the mode's
   `SERVICE`. Keep the regions with spend above zero. Regions already visible
   in spend data the mode has fetched (for example the `APS1` prefix of a
   usage type) count as this method; no separate call is needed.
3. **Payer-level Cost Explorer.** Only when the payer account is associated. The
   same query grouped by `LINKED_ACCOUNT` and `REGION` answers for the whole
   org in one call.
4. **Enabled regions.** `ec2:DescribeRegions` per account. Its default output is
   the enabled regions only, so a sweep over it raises no opt-in errors.
5. **Four-region sample.** `us-east-1`, `us-west-2`, `eu-west-1`,
   `ap-southeast-1`, as a last resort when the call budget is nearly spent.
   Methodology states that coverage was a sample.

Check exactly the regions the method returns, nothing more. A fixed sample
added on top of a spend-based list spends calls in regions with no spend, and
still misses a resource created yesterday in any other region. An account whose
spend shows no regions for the service is reported with 0 regions checked: that
is a result, not a gap.

An `AccessDenied` from Cost Explorer usually means the payer has disabled member
access to billing data: move to the next method on the first denial.

**Billing delay.** Billing lags resource creation by a day or two. That matters
only when the request is about resources created in the last few days, which
none of the modes in section 4 are. For such a request, use method 4 instead of
method 2 for that run.

Global and single-endpoint services skip region resolution and take one call
per account: IAM, S3 bucket listing, Route 53, CloudFront, Organizations and
Trusted Advisor (global); AWS Health, Cost Explorer and Savings Plans
(`us-east-1`).

## 4. Modes in an Agent Space

| Mode | In an Agent Space |
|---|---|
| `rds-eol-analysis`, `eks-eol-analysis`, `elasticache-eol-analysis`, `bedrock-model-lifecycle`, `ec2-compute-review`, `iam-security-review`, `security-posture-review`, `health-event-analysis`, `cost-optimization-review`, `eks-ingress-migration` | Run, with the substitutions above. |
| `account-coverage` | Adapt: report each associated account with its section 2 status instead of probing profiles or assuming roles. |
| `ri-sp-coverage-analysis` | Payer-gated. When the payer account is not associated, the artifact states that and the mode stops, rather than reporting partial coverage. |
| `ask` | Chat only. Present the plan gate in the conversation and wait for approval. In a custom agent run, `ask` stops at the plan gate and the artifact reports that `ask` needs an operator. |
| `setup-corgiro`, `mode-builder` | Local CLI only. Say so, and point out that the Agent Space associations already provide access. |
| A mode not listed here | Run it with the substitutions above, and record in Methodology that it has no Agent Space entry in this table. |

Run one mode per invocation unless the request names several.

**When no mode is named in Chat**, write the full list of modes that run here
(every mode in the table above except the local-CLI-only ones), one per line
with its one-line purpose, in the message itself. Then ask which one to run as
a free-text question. A multiple-choice question shows only a few options, so
the list must be in the message text, where the operator sees all of them.

### Denied by design

The member role carries an explicit Deny on sensitive data-plane reads. These
calls fail, and the failure is the boundary working. Record the gap in
Methodology and continue; no mode needs them:

```
secretsmanager:GetSecretValue      s3:GetObject
ssm:GetParameter*                  dynamodb:GetItem / Query / Scan
kms:Decrypt                        ec2:GetConsoleOutput / GetConsoleScreenshot
logs:GetLogEvents / FilterLogEvents
lambda:GetFunction / GetFunctionConfiguration
apigateway:GET
```

## 5. Output: one artifact

Each run produces exactly one artifact, in Chat and in a custom agent alike,
created once at the end with `create_or_update_artifact`. Working notes and
partial inventories stay in working memory. The run is complete when the
artifact is published.

Title the artifact `<Report name> - <YYYY-MM-DD HH:MM> UTC`, using the run's
start time and the report name for the mode below. The artifact tool matches
existing artifacts by title, so a unique title is what makes every run create a
new artifact; never reuse another run's title.

| Mode | Report name |
|---|---|
| `rds-eol-analysis` | RDS End-of-Support Analysis |
| `eks-eol-analysis` | EKS End-of-Support Analysis |
| `elasticache-eol-analysis` | ElastiCache End-of-Support Analysis |
| `bedrock-model-lifecycle` | Bedrock Model Lifecycle |
| `ec2-compute-review` | EC2 Compute Review |
| `iam-security-review` | IAM Security Review |
| `security-posture-review` | Security Posture Review |
| `health-event-analysis` | Health Event Analysis |
| `cost-optimization-review` | Cost Optimization Review - `<service>` |
| `eks-ingress-migration` | EKS Ingress Migration Triage |
| `account-coverage` | Account Coverage |
| `ri-sp-coverage-analysis` | RI/SP Coverage Analysis |
| `ask` | Corgiro Ask - `<short question>` |
| a mode not listed | the mode's name in Title Case |

Example: `RDS End-of-Support Analysis - 2026-12-27 10:25 UTC`.

In Chat, the final reply is a short summary: the artifact title, the scope
line, and the headline result (finding counts per Risk Tier, or the top saving
for a cost mode). The findings themselves live in the artifact.

The artifact has a fixed opening, the mode's own body, and a fixed closing:

```
OPENING (every mode)
1  text        title, report date, scope (N of M accounts reached, N regions), one-line summary
2  data_table  Account Coverage: account, status (section 2), regions checked, resources found, notes

BODY (the mode's own report sections, in the order its MODE.md lists them)
   Modes that assign Risk Tiers render:
   -  chart       finding counts by Risk Tier
   -  text +      ## <Tier> findings, then a data_table of that tier's rows,
      data_table  one pair per tier that has findings, highest tier first
   -  data_table  Per-Account Breakdown
   -  text        ## Cost Impact     (when the mode has a cost dimension)
   -  data_table  Recommendations: prioritised action, owning account
   Other modes render each section their MODE.md defines as a text element,
   with its tables as data_table elements and its charts as chart elements.

CLOSING (every mode)
n  text        ## Methodology   (always present, always last before the close)
n  text        AI-generated. Review and validate before acting on these findings.
```

- A Risk Tier with no findings gets no header and no table.
- Every `data_table` and `chart` sets its `title` field to the name the layout
  gives it (`Account Coverage`, `Findings by Risk Tier`, `<Tier> findings`,
  `Per-Account Breakdown`, `Recommendations`), or to the section name its
  MODE.md uses.
- Risk Tier words (`Critical`, `High`, `Medium`, `Low`, `OK`, `Informational`)
  go in table cells as text; the artifact has no badge colours.
- Account IDs and ARNs appear in full, as plain text.
- **Methodology** states the APIs used; the scope covered (accounts, regions,
  date range); the region resolution method from section 3; every source URL
  behind a lifecycle date or price; and what was not covered, with the reason.
- Resource metadata is truncated to 256 characters per value as `SKILL.md`
  requires. HTML escaping does not apply, since nothing is rendered as HTML.

## 6. Budget

An invocation times out after one hour, and a custom agent runs one invocation
at a time. Inventory every account breadth-first, then deepen only where there
are findings. When the budget runs short, produce the artifact with what was
collected and mark it partial in the scope line and in Methodology.
