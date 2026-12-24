# Komodor AgentOps Resource Provider

The AgentOps Resource Provider lets you manage [Komodor AgentOps](https://komodor.com)
config-plane resources with Pulumi. It is a [bridged](https://github.com/pulumi/pulumi-terraform-bridge)
wrapper around the upstream Terraform provider
[`komodorio/terraform-provider-agentops`](https://github.com/komodorio/terraform-provider-agentops),
which is built on the Terraform Plugin Framework.

## Installing

The Node.js (JavaScript/TypeScript) SDK is published to npm:

```bash
npm install @phillipedwards/pulumi-agentops     # or: yarn add @phillipedwards/pulumi-agentops
```

The Python SDK is published to PyPI:

```bash
pip install pulumi-agentops
```

The Go SDK is published as a Go module:

```bash
go get github.com/phillipedwards/pulumi-agentops/sdk/go/agentops
```

Pulumi downloads the provider plugin from this repository's
[GitHub releases](https://github.com/phillipedwards/pulumi-agentops/releases) automatically.

The .NET SDK is not published to a package registry. See
[Local development](#local-development) to build it from source.

## Configuration

The following configuration points are available for the `agentops` provider:

- `agentops:apiKey` (environment: `AGENTOPS_API_KEY`) - AgentOps API key, sent as a Bearer
  token. Required. Marked secret.
- `agentops:endpoint` (environment: `AGENTOPS_ENDPOINT`) - AgentOps control-plane base URL.
  Defaults to `https://kaop.komodor.com`. Set it to your own URL when self-hosting.

## Example

```typescript
import * as agentops from "@phillipedwards/pulumi-agentops";

const policy = new agentops.Policy("deploy", {
    name: "deploy-policy",
    description: "Grants agent invocation capabilities",
    grants: JSON.stringify([{ capability: "agent.invoke", resource_type: "agent" }]),
});

const role = new agentops.Role("operator", {
    name: "operator",
    description: "Can invoke agents",
    policyIds: [policy.id],
});
```

## Local development

```bash
mise trust .config/mise.toml && mise install -y
PULUMI_HOME=$PWD/.pulumi pulumi plugin install converter terraform   # needed by tfgen
make tfgen        # generate schema.json + bridge-metadata.json
make provider     # build bin/pulumi-resource-agentops
make build_sdks   # generate and build all four SDKs
mise x -- make lint
```

To use the locally built provider, put `bin/pulumi-resource-agentops` on your `PATH` and run
`make install_nodejs_sdk` (or install `sdk/python/bin`) before `pulumi up`.

### Tracking upstream

The upstream provider is pinned in `provider/shim/go.mod`. To take a new version, bump it
there and in `provider/go.mod`, then re-run `make tfgen`.

`provider/shim` exists because the upstream constructor lives in an `internal` package. The
shim module declares itself under the upstream module path so Go's internal-import rule
permits the reference; `provider/go.mod` then `replace`s it with the local directory.

## Reference

Upstream resource documentation lives at
[registry.terraform.io/providers/komodorio/agentops](https://registry.terraform.io/providers/komodorio/agentops/latest/docs);
the bridge converts it into the generated SDK docs.
