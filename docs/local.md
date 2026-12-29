# Corgiro locally

Corgiro runs in your own AI agent (Kiro CLI, Claude Code, Cursor, ...) and
drives the AWS CLI on your workstation. Every call is read-only and made as an
identity your organization issued.

This document is for the person installing and running it. How access works,
what bounds it, and how a run fans out across accounts are in
**[local-design.md](local-design.md)**.

## Requirements

- AWS CLI v2, signed in through IAM Identity Center, or an external SAML IdP
  (Entra ID, Okta, ...) for Options B and C
- Node.js, for `npx`
- An AI agent that supports Agent Skills, such as Kiro CLI, Claude Code or
  Cursor

## Install

```bash
# Interactive: detects your AI agents and asks where to install
npx skills@latest add aws-samples/sample-corgiro-aws-ops-skills

# Globally for Kiro CLI
npx skills@latest add aws-samples/sample-corgiro-aws-ops-skills -g -a kiro-cli -y

# Local development (symlink)
ln -s "$PWD/skills/corgiro" ~/.kiro/skills/corgiro
```

## Set up

Open your agent and run the one-time setup:

```
/corgiro setup-corgiro
```

It asks you to choose an access option, then writes its state to `~/.corgiro/`.

| Option | Choose when | Sign-in | Prerequisites | What setup changes |
|---|---|---|---|---|
| **A** Existing access | you want Corgiro to use the accounts you are already assigned | Identity Center | a read-only permission set (`ReadOnlyAccess`, `ViewOnlyAccess` or `SecurityAudit`) in each account | nothing in the org |
| **B** Org-wide | you administer the org and want every account covered, including future ones | Identity Center or SAML IdP | a tooling account registered as delegated administrator for CloudFormation StackSets, and for the services the modes read (Health, Config, Security Hub, GuardDuty, Access Analyzer, Resource Explorer); Cost Explorer enabled; a Business, Enterprise On-Ramp or Enterprise Support plan | deploys `CorgiroReadOnlyRole` to every account by StackSet, from the tooling account |
| **C** Join an existing deployment | someone already set up Option B, and you are an additional operator | Identity Center or SAML IdP | an assignment to the existing `CorgiroOperator` permission set or IdP role | nothing in the org |

Every mode behaves the same under any option. What each option grants is in
[local-design.md](local-design.md#the-two-axes).

## Run a sweep

Check which accounts are reachable, then run any mode:

```
/corgiro account-coverage
/corgiro rds-eol-analysis
```

Each run writes a self-contained HTML and Markdown report. Run
`account-coverage` again whenever accounts are added, so new or unreachable
accounts are flagged.

## Remove it

Delete `~/.corgiro/`. For Option B, also remove the StackSet; see
[Revoking access](local-design.md#revoking-access).
