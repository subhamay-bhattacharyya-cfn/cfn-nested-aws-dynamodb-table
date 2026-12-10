# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **CloudFormation template repository** that provides a reusable nested stack template for deploying a DynamoDB table with configurable streams, indexes, encryption, and capacity mode. The template is designed to be referenced by parent CloudFormation stacks.

**Key characteristics:**

- Nested CloudFormation template (referenced via `TemplateURL`)
- Parameterized table naming with account ID, environment, and region
- Optional DynamoDB Streams, TTL, point-in-time recovery, one LSI, and one GSI
- KMS encryption at rest by default (AWS-managed key `alias/aws/dynamodb` unless a KMS key is supplied)
- CI build and deployment via a reusable workflow
- Changelog and release generation from conventional commits (git-cliff)

## Project Structure

```text
cloudformation/
├── template.yaml                 # Nested template: DynamoDB table
├── parameters.json               # Parameter overrides used by CI for the stack
└── stack-config.json             # Stack name, template file, and parameter file used by CI

parameters/
├── parameters.json               # Annotated reference of all template parameters
├── dynamodb-dev.json             # Example parameters: development (devl)
├── dynamodb-staging.json         # Example parameters: staging
└── dynamodb-prod.json            # Example parameters: production

.github/workflows/
├── ci.yaml                       # Loads stack config, calls reusable CI build, changelog, release
├── create-branch.yaml            # Auto-create feature branches from issues
├── claude.yaml                   # Claude Code GitHub workflow
├── claude-code-review.yaml       # Claude Code review workflow
├── notify.yaml                   # Notification workflow
└── setup-environments.yaml       # GitHub environment setup

.env/
└── environments.yaml             # Environment-to-GitHub-environment mapping and regions

.claude/.skills/                  # Project skills and index
.devcontainer/devcontainer.json   # Dev container setup
.gitattributes                    # Line ending normalization
CHANGELOG.md                      # Generated changelog
README.md                         # Template documentation and usage examples
```

## Development Commands

### Commit with conventional commit format

```bash
npx cz commit
```

Use the `feat`, `fix`, or `chore` types. Only `feat` and `fix` commits affect the version.

## Key Architecture Concepts

### Nested Stack Pattern

This repo provides a **nested stack template**, referenced from parent/root CloudFormation stacks via `TemplateURL`. The template is self-contained and exports outputs for cross-stack references.

- **Parent stack** calls: `AWS::CloudFormation::Stack` with `TemplateURL` pointing to S3
- **Nested template** exposes values via the `Outputs` section, each with an `Export`
- Parent retrieves outputs via `!GetAtt NestedStack.Outputs.OutputKey`

Export names are scoped to the stack: `${AWS::StackName}-TableName`, `${AWS::StackName}-TableArn`, `${AWS::StackName}-StreamArn`.

### Table Naming Convention

Table names follow a deterministic pattern driven by parameters:

```bash
{ProjectName}-{TableBaseName}-{AccountId}-{Environment}-{Region}[-{CiSuffix}]
```

Example: `cfn-nested-dynamodb-table-123456789012-devl-us-east-1`

Index names reuse the same prefix with `-LSI1` or `-GSI1` appended.

This ensures:

- Uniqueness across AWS accounts and regions
- Environment isolation
- Consistent naming for infrastructure automation

### Parameter-Driven Configuration

The template is configured entirely through parameters. Conditions gate optional features:

- `HasCiSuffix`: appends `CiSuffix` to the table name when non-empty
- `HasSortKey`: adds a sort key only when `SortKeyName` is non-empty
- `IsProvisioned`: sets `ProvisionedThroughput` only when `BillingMode` is `PROVISIONED`
- `EnableStreamConfig`, `EnableTTLConfig`, `EnablePITRConfig`: toggle streams, TTL, and PITR
- `EnableLSI1` (requires a sort key), `EnableGSI1` (with optional GSI sort key): toggle indexes
- `HasCustomKmsKey`, `IsKmsKeyArn`, `IsKmsKeyAlias`: resolve the `KmsKey` value to an ARN, alias, or the default AWS-managed key

Boolean-style parameters are strings `'true'` / `'false'`, not CloudFormation `Boolean` types.

## Key Files to Understand

### `cloudformation/template.yaml`

**Purpose:** Creates a DynamoDB table with optional streams, indexes, TTL, PITR, and KMS encryption.

**Key inputs:**

- `ProjectName` (default: `cfn-nested`): table name prefix
- `TableBaseName` (default: `dynamodb-table`): base name component
- `Environment` (default: `devl`, allowed: `devl`, `test`, `prod`): environment label
- `CiSuffix` (default: empty): optional suffix for CI/CD unique deployments
- `KmsKey` (default: `SB-KMS`): key name, alias, or ARN; empty value is accepted by the pattern
- `BillingMode` (`PAY_PER_REQUEST` or `PROVISIONED`) with read/write capacity parameters
- `PartitionKeyName` / `PartitionKeyType`, optional `SortKeyName` / `SortKeyType`
- `EnableStreams` / `StreamViewType`, `EnablePointInTimeRecovery`, `EnableTTL` / `TTLAttributeName`
- `LSI1*` and `GSI1*` parameters for one local and one global secondary index

**Key outputs:**

- `TableName`: table name (exported as `${AWS::StackName}-TableName`)
- `TableArn`: table ARN (exported as `${AWS::StackName}-TableArn`)
- `StreamArn`: stream ARN, only when streams are enabled (exported as `${AWS::StackName}-StreamArn`)

**Features:**

- `DeletionPolicy` and `UpdateReplacePolicy` are both `Delete`: the table is removed on stack delete or replacement, so take care with production data
- Server-side encryption is always enabled (KMS)
- Tags: `Environment` and `ManagedBy=CloudFormation`

### `cloudformation/stack-config.json`

Tells CI which stack name, template, and parameter file to use:

- `stackName`: `dynamodb-table-nested-stack-template`
- `templateFile`: `cloudformation/template.yaml`
- `parameterFile`: `cloudformation/parameters.json`

### `parameters/`

- `parameters.json` documents every parameter with a `Description`. Keep it in sync when the template adds or changes a parameter.
- `dynamodb-{dev,staging,prod}.json` are environment examples in the `ParameterKey` / `ParameterValue` format used by `aws cloudformation deploy --parameter-overrides`.

**Known inconsistency:** the template allows `devl`, `test`, `prod` for `Environment`, but `parameters/parameters.json` describes `devl, stag, prod`. Reconcile these before adding new environment values.

### `.github/workflows/ci.yaml`

**Triggered on:**

- Manual `workflow_dispatch`
- Pushes to `main`, `feature/**`, and `bug/**` that touch `cloudformation/**` or `ci.yaml`
- Pull requests to `main` that touch `cloudformation/**`

**Jobs:**

1. **load-config:** reads `cloudformation/stack-config.json` and writes a step summary
2. **ci-build:** calls the reusable workflow `subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf` (`ci.yaml@main`) with environment `ci`
3. **generate-changelog:** on `main` only, runs git-cliff, commits `CHANGELOG.md` with `[skip ci]`
4. **create-release:** on `main` only, runs `subhamay-bhattacharyya-gha/create-release-action`

Environment variables and OIDC credentials are supplied through the reusable workflow and the GitHub `ci` environment.

## Testing & Validation

**Manual template validation:**

```bash
aws cloudformation validate-template --template-body file://cloudformation/template.yaml
```

**Manual stack deployment:**

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name dynamodb-table-nested-stack-template \
  --parameter-overrides ProjectName=cfn-nested Environment=devl TableBaseName=dynamodb-table \
  --region us-east-1
```

`--parameter-overrides` takes `KEY=VALUE` pairs. The JSON files in `parameters/` use the `ParameterKey` / `ParameterValue` array format used by `aws cloudformation create-stack --parameters file://...`, so they are not passed to `deploy`. The CI workflow runs the full build for pushes and PRs that change `cloudformation/**`.

## AWS Credentials & Environment Variables

**Environment mapping (`.env/environments.yaml`):**

- `ci` and `devl` map to the GitHub environment `AWS-CFN-TEMPLATES`
- Region: `us-east-1`

**OIDC setup:** CI uses AWS OIDC for keyless auth. The GitHub OIDC provider must trust the role configured for the environment.

## Conventional Commits & Release Flow

This repo uses conventional commits. Commit types:

- `feat: add support for X`: MINOR release
- `fix: correct behavior of Y`: PATCH release
- `BREAKING CHANGE:` footer: MAJOR release
- `chore: update deps`, `docs: clarify README`: no release

Changelog and release creation run only on pushes to `main`, after `ci-build` succeeds. Feature branches use the same commit format; releases happen on merge to main.

## When Modifying the Template

1. **Edit `cloudformation/template.yaml`**
2. **Update `parameters/parameters.json`** and any `parameters/dynamodb-*.json` files when parameters are added or renamed
3. **Update `cloudformation/parameters.json`** if the default CI parameters need to change
4. **Validate locally** with `aws cloudformation validate-template`
5. **Create a PR** with a conventional commit message (e.g., `feat: add encryption key parameter`)
6. **CI validates and deploys** via the reusable workflow
7. **Merge to main** → changelog and release are generated

## Dev Container

Defined in `.devcontainer/devcontainer.json`. Use via VS Code: `code --remote-container-url <repo-url>`

## Current Branch

Main branch is the release branch. Feature work branches from here and merges back via PR. Branch naming follows: `{type}/CFN-{issue-number}-{slug}` (e.g., `feature/CFN-42-add-encryption`).
