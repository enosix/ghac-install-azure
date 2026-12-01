# Install Azure CLI

Installs the Azure CLI and `jq`, then optionally logs in to Azure.

The install is skipped when `az` and `jq` are already on the runner, as on GitHub-hosted Ubuntu runners. Otherwise the action installs them from the Microsoft apt repository, which needs a Debian or Ubuntu release that Microsoft publishes packages for (Debian 13 is not yet supported). It uses `sudo` when it does not run as root.

## Inputs

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `client-id` | No | | Client ID of the Entra app or managed identity. Logs in with OIDC. |
| `tenant-id` | No | | Tenant ID, for OIDC login. |
| `subscription-id` | No | | Subscription ID, for OIDC login. |
| `creds` | No | | Service principal credentials as JSON. Logs in with a client secret. Takes precedence over `client-id`. |
| `allow-no-subscriptions` | No | `false` | Let the login succeed when the identity has no subscriptions. |

With neither `client-id` nor `creds`, the action only installs the CLI.

## Usage

### OIDC (recommended)

The job needs `id-token: write`, and the Entra app needs a federated credential for the workflow's subject.

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - uses: enosix/ghac-install-azure@<commit-sha> # <version>
    with:
      client-id: ${{ vars.AZURE_CLIENT_ID }}
      tenant-id: ${{ vars.AZURE_TENANT_ID }}
      subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
```

### Client secret

```yaml
steps:
  - uses: enosix/ghac-install-azure@<commit-sha> # <version>
    with:
      creds: ${{ secrets.AZURE_CREDENTIALS }}
```

`creds` is the JSON that `azure/login` accepts: `clientId`, `clientSecret`, `tenantId` and, optionally, `subscriptionId`.

### Install only

```yaml
steps:
  - uses: enosix/ghac-install-azure@<commit-sha> # <version>
```

## Releases

The `Test and Tag` workflow tests the action on every pull request. Each merge to `main` creates a patch release. Put `[minor]` or `[major]` in the merge commit message for a larger bump. Pin the action to a release's commit SHA, for example with [pinact](https://github.com/suzuki-shunsuke/pinact).
