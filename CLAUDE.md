# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **CloudFormation template repository** that defines a single **API Gateway HTTP API** (`AWS::ApiGatewayV2::Api`). It deploys as a single root stack from `cloudformation/template.yaml`.

**Key characteristics:**

- One root template with one resource, `HttpApi`
- No nested stacks, routes, integrations, stages, or Lambda functions
- Parameter-driven API name: `{ProjectName}-{ApiBaseName}-{AccountId}-{Environment}-{Region}[-{CiSuffix}]`
- GitHub Actions CI that delegates deployment to a reusable workflow
- AWS OIDC authentication for CI deployments

## Project Structure

```text
cloudformation/
├── template.yaml                 # Root template: HTTP API resource, parameters, outputs
├── parameters.json               # Parameter values used for deploys
└── stack-config.json             # Stack name, template path, parameter file path (read by CI)

.env/
└── environments.yaml             # GitHub environments (ci, devl) and region (us-east-1)

.github/workflows/
├── ci.yaml                       # Loads stack config and calls the reusable CI build workflow
├── claude.yaml                   # Claude Code on issues and PR comments
├── claude-code-review.yaml       # Claude Code review on pull requests
├── create-branch.yaml            # Creates a branch when an issue is assigned
├── notify.yaml                   # Notifications on PR and issue open
└── setup-environments.yaml       # Sets up AWS environments (manual)

.devcontainer/
└── devcontainer.json             # Dev container (Node.js 20, GitHub Copilot extension)

CHANGELOG.md                      # Generated from commit history
README.md                         # Usage and parameter documentation
```

## Development Commands

Lint the template locally:

```bash
cfn-lint cloudformation/template.yaml
```

Validate against AWS (requires valid credentials):

```bash
aws cloudformation validate-template \
  --template-body file://cloudformation/template.yaml \
  --region us-east-1
```

Deploy manually:

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-aws-api-gateway-http-api-stack \
  --parameter-overrides \
    ProjectName=cfn-nstd \
    ApiBaseName=hello-http-api \
    Environment=devl \
  --region us-east-1
```

Add `CiSuffix=<value>` to the overrides for a CI build.

## Template Architecture

### Parameters

| Parameter | Default | Purpose |
| --- | --- | --- |
| `ProjectName` | `cfn-nstd` | Prefix for the API name. Lowercase letters, numbers, hyphens; 1–20 characters |
| `ApiBaseName` | `hello-http-api` | Base name for the API. Lowercase letters, numbers, hyphens; 1–40 characters |
| `Environment` | `devl` | Environment component of the API name. `AllowedValues`: `devl`, `test`, `prod` |
| `CiSuffix` | `""` | Appended to the API name when non-empty |
| `ApiDescription` | `Hello HTTP API created by CloudFormation` | API description, max 1024 characters |

### Conditions

- `HasCiSuffix`: true when `CiSuffix` is non-empty. Used by `HttpApi` to choose the name.

### Resources

| Resource | Type | Notes |
| --- | --- | --- |
| `HttpApi` | `AWS::ApiGatewayV2::Api` | `ProtocolType: HTTP`; CORS allows `GET`, `POST`, `OPTIONS` from any origin; `Name` uses `!If [HasCiSuffix, ...]` |

### Outputs

- `HttpApiId`: the API ID
- `HttpApiEndpoint`: the default `execute-api` endpoint

### Metadata

Resources that carry architectural weight have `Metadata.com.aws.cloudformation.Context` with `why`, `trust`, and, where a violation breaks the system, `must`. When a rationale is not documented, `trust` is `{src: infer, conf: low, note: "rationale not documented"}`. Keep this block when adding or changing those resources. `HttpApi` currently has this block.

### Known Constraints

- The template creates no routes, integrations, or stages. The API has no invocable paths until those are added to the template or created separately.
- `Environment` is restricted to `devl`, `test`, and `prod`. Changing the allowed values requires updating the parameter definition and the README.

## CI/CD

**`.github/workflows/ci.yaml`**

- **Triggers:** manual `workflow_dispatch`; pushes to `main`, `feature/**`, `bug/**` that touch `cloudformation/**` or the workflow itself; pull requests to `main` that touch `cloudformation/**`.
- **Config:** the `load-config` job reads `cloudformation/stack-config.json` for `stackName`, `templateFile`, and `parameterFile`.
- **Build:** the `ci-build` job calls a reusable workflow (`subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf`) with the `ci` environment.
- **After build (main only):** `generate-changelog` runs git-cliff and commits `CHANGELOG.md`; `create-release` creates a GitHub release.

Note: `generate-changelog` references `cliff.toml`, which is not in this repository. Add it or the job will fail.

**Environments:** `.env/environments.yaml` maps the `ci` and `devl` environments to the `AWS-CFN-TEMPLATES` GitHub environment, with region `us-east-1`. CI authenticates with AWS OIDC through the reusable workflow; the GitHub OIDC provider must trust the role it assumes.

## Commits and Releases

Use conventional commit prefixes (`feat:`, `fix:`, `docs:`, `chore:`). The changelog is generated from commit history, and the release job runs on `main`.

Branch naming for work items: `{type}/CFN-{issue-number}-{slug}` (for example, `feature/CFN-42-add-encryption`). The `create-branch` workflow creates branches when issues are assigned.

## Dev Container

- Node.js 20 feature
- GitHub Copilot extension

Open via VS Code: `code --remote-container-url <repo-url>`

## Current Branch

`main` is the release branch. Feature work branches from `main` and merges back through a pull request.
