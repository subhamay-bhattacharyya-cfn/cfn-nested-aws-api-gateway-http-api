# CloudFormation Nested Stack Template : API Gateway HTTP API

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/4319671c52cebfe13de5f01673b32091/raw/cfn-nested-aws-api-gateway-http-api.json)](https://gist.github.com/subhamay-bhattacharyya/4319671c52cebfe13de5f01673b32091)

---

## Overview

`cloudformation/template.yaml` is a root CloudFormation template that creates an **API Gateway HTTP API** (`AWS::ApiGatewayV2::Api`). The API's name is built from the project, base name, account, environment, and region, with an optional CI suffix.

The template creates only the API. It does not create a route, integration, stage, or Lambda function.

## Resources

| Resource | Type | Notes |
| --- | --- | --- |
| `HttpApi` | `AWS::ApiGatewayV2::Api` | HTTP API with CORS enabled for `GET`, `POST`, and `OPTIONS` from any origin |

## Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ProjectName` | String | `cfn-nstd` | Project name prefix. Lowercase letters, numbers, and hyphens; 1–20 characters |
| `ApiBaseName` | String | `hello-http-api` | Base name for the API. Lowercase letters, numbers, and hyphens; 1–40 characters |
| `Environment` | String | `devl` | Environment in the API name. One of `devl`, `test`, `prod` |
| `CiSuffix` | String | `""` | Optional suffix appended to the API name. Leave empty for non-CI deploys |
| `ApiDescription` | String | `Hello HTTP API created by CloudFormation` | Optional API description. Up to 1024 characters |

## API Name

**Without CI suffix:**

```bash
{ProjectName}-{ApiBaseName}-{AccountId}-{Environment}-{Region}
```

Example: `cfn-nstd-hello-http-api-123456789012-devl-us-east-1`

**With CI suffix:**

```bash
{ProjectName}-{ApiBaseName}-{AccountId}-{Environment}-{Region}-{CiSuffix}
```

## Outputs

- `HttpApiId` — ID of the HTTP API
- `HttpApiEndpoint` — Default `execute-api` endpoint of the HTTP API

## Deploy

Parameter values are in `cloudformation/parameters.json`. To deploy with explicit values:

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

To validate the template before deploying:

```bash
cfn-lint cloudformation/template.yaml
aws cloudformation validate-template --template-body file://cloudformation/template.yaml --region us-east-1
```

## Best Practices Implemented

- ✅ Parameter-driven API naming with account, environment, and region
- ✅ Environment restricted to `devl`, `test`, or `prod`
- ✅ Optional CI suffix for unique deployments
- ✅ Outputs for cross-stack references

## License

MIT
