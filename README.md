# Pulumi GitHub Auth Actions

Pulumi's GitHub Auth Actions automatically generates and exchanges GitHub's 
OpenID Connect tokens for Pulumi Access Tokens, making them available to 
your workflows and removing the need to hardcode credentials in your repos.

- [Documentation](https://www.pulumi.com/docs/pulumi-cloud/oidc/client/)

## Getting Started

```yaml
name: Pulumi

on:
  push:
    branches:
      - master
permissions:
  id-token: write
  contents: read

jobs:
  up:
    name: Preview
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pulumi/auth-actions@v2
        with:
          organization: contoso
          requested-token-type: urn:pulumi:token-type:access_token:organization
      - uses: pulumi/actions@v5
        with:
          command: preview
          stack-name: org-name/stack-name
```

> Note that specific permissions are required for the action to be able to request
> an id-token. For more info see the [GitHub documentation](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect#adding-permissions-settings)

This will check out the existing directory, then fetch a Pulumi access token
for the `contoso` organization and run `pulumi preview`.

## Choosing what the token can do

Pulumi Cloud issues the token according to the authorization policy of the OIDC
issuer you registered for GitHub. The workflow only says which type of token it
wants; the policy decides what that token is allowed to do.

For an organization access token, select a **Role** in the policy that matches
the workflow:

1. In Pulumi Cloud, go to **Settings → Access Management → OIDC Issuers** and
   select the issuer for GitHub.
1. Add a policy with **Decision** set to **Allow** and **Token type** set to
   **Organization**.
1. Select the **Role** the token should have. Pick the role with the least
   access the workflow needs. For example, a workflow that only runs
   `pulumi preview` needs less than one that runs `pulumi up`.
1. Add rules for the `aud` and `sub` claims so that only your repositories
   match, then save.

Every token issued through that policy carries the selected role, so use a
separate policy for workflows that need different access.

See [Configuring OpenID Connect for GitHub](https://www.pulumi.com/docs/administration/guides/oidc-issuers/github/)
for the full setup and [Roles](https://www.pulumi.com/docs/administration/concepts/rbac/roles/)
for what each role allows.

## Configuration

The action can be configured with the following arguments:

- `organization` - The organization it will be exchanging tokens for.

- `requested-token-type` - The type of token it will request, one of:
    - urn:pulumi:token-type:access_token:organization
    - urn:pulumi:token-type:access_token:team
    - urn:pulumi:token-type:access_token:personal

- `scope` (optional) - The scope to use when requesting the Pulumi access token, 
    according to the token type:
    - For personal access tokens: `user:USER_NAME`
    - For team access tokens: `team:TEAM_NAME`
    - For organization access tokens: no scope is required. The token gets
      the role selected in the [authorization policy](#choosing-what-the-token-can-do).

- `token-expiration` (optional) - The token expiration in seconds requested. It 
    is up to the Pulumi authorization server to grant or reduce it.

- `export-environment-variables` (optional) - By default the action will export
    the `PULUMI_ACCESS_TOKEN` environment variable. If `false`, it will only return 
    the token through the action's outputs.

- `cloud-url` (optional) - By default the action will try to authenticate Pulumi with 
[Pulumi Cloud](https://app.pulumi.com/). If you need to specify an alternative backend, 
you can do it via this argument.
