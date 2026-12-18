# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **CloudFormation template repository** that defines an **API Gateway HTTP API** with a Lambda proxy integration and a route (default `GET /hello`). It deploys as a single root stack from `cloudformation/template.yaml`.

**Key characteristics:**

- One root template, no nested stacks
- Optional CI build path that creates its own Lambda function, role, stage, and permission
- Parameter-driven API name: `{ProjectName}-{ApiBaseName}-{AccountId}-{Environment}-{Region}[-{CiSuffix}]`
- GitHub Actions CI that delegates deployment to a reusable workflow
- AWS OIDC authentication for CI deployments

## Project Structure

```text
cloudformation/
├── template.yaml                 # Root template: HTTP API, integration, route, permission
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

Lint the template locally (cfn-lint is the tool CI-adjacent checks use):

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
    StageName=dev \
    LambdaFunctionArn=<existing-function-arn> \
  --region us-east-1
```

Omit `LambdaFunctionArn` for a CI build and set `CiSuffix` instead.

## Template Architecture

### Parameters

| Parameter | Default | Purpose |
| --- | --- | --- |
| `ProjectName` | `cfn-nstd` | Prefix for the API name |
| `ApiBaseName` | `hello-http-api` | Base name for the API |
| `Environment` | `devl` | Environment component of the API name |
| `StageName` | `dev` | Stage name used in the invoke URL |
| `RouteKey` | `GET /hello` | Route in the form `<METHOD> /<path>`; `$default` is not allowed |
| `LambdaFunctionArn` | `""` | Existing Lambda ARN. Must be non-empty when `CiSuffix` is empty |
| `ApiDescription` | `""` | API description, max 1024 characters |
| `CiSuffix` | `""` | When set, enables the CI path and is appended to the API name |

### Conditions and Rules

- `HasCiSuffix`: true when `CiSuffix` is non-empty. Gates the CI resources below.
- A `Rules` block requires `LambdaFunctionArn` when `CiSuffix` is empty. Rules cannot use the `Condition` function, so the rule compares `CiSuffix` directly.

### Resources

| Resource | Created when | Purpose |
| --- | --- | --- |
| `HttpApi` | Always | HTTP API; `Name` uses `!If [HasCiSuffix, ...]` |
| `LambdaIntegration` | Always | AWS_PROXY integration, payload format 2.0 |
| `HttpApiRoute` | Always | Route for `RouteKey` |
| `CiLambdaRole` | `HasCiSuffix` | Execution role for the CI function |
| `CiLambdaFunction` | `HasCiSuffix` | Python 3.12 hello-world function |
| `CiApiStage` | `HasCiSuffix` | Auto-deploying stage named by `StageName` |
| `InvokePermission` | `HasCiSuffix` | Lets API Gateway invoke the CI function |

`LambdaIntegration` uses the CI function ARN when `HasCiSuffix` is true and `LambdaFunctionArn` otherwise.

### Outputs

- `HttpApiId`, `HttpApiEndpoint`
- `HelloUrl`: `https://{ApiId}.execute-api.{Region}.{URLSuffix}/{StageName}/{path from RouteKey}`

### Metadata

Resources that carry architectural weight have `Metadata.com.aws.cloudformation.Context` with `why`, `trust`, and, where a violation breaks the system, `must`. When a rationale is not documented, `trust` is `{src: infer, conf: low, note: "rationale not documented"}`. Keep this block when adding or changing those resources.

### Known Constraints

- When `CiSuffix` is empty, the stage named by `StageName` must already exist on the API. The template does not create it, so `HelloUrl` returns 404 without it.
- `InvokePermission` exists only in CI builds. In a non-CI deploy, the external function in `LambdaFunctionArn` has no permission for API Gateway to invoke it unless one is created outside this stack.
- `PayloadFormatVersion` must stay `'2.0'` to match the Lambda response shape.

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
