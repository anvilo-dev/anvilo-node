<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anvilo-dev/anvilo-node/main/.github/assets/banner-dark.svg">
  <img alt="Anvilo Node for Kubernetes" src="https://raw.githubusercontent.com/anvilo-dev/anvilo-node/main/.github/assets/banner-light.svg" width="100%">
</picture>

Anvilo Node runs coding agents in your Kubernetes cluster. Each run gets its own pods, which are deleted when it ends.

| Package | Contents |
| --- | --- |
| `ghcr.io/anvilo-dev/charts/anvilo-node` | The Helm chart you install |
| `ghcr.io/anvilo-dev/node` | The image the chart runs, for `linux/amd64` and `linux/arm64` |

## Install

In Anvilo, open **Settings → Runtimes → Self-hosted**, choose **Add a machine → Kubernetes**, and run the command it gives you. It includes a one-time code for your workspace.

You need:

- The Business plan or above
- Kubernetes 1.36 or later, with user namespaces
- A network plugin that enforces network policies
- Helm, and permission to create a namespace and its roles

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anvilo-dev/anvilo-node/main/.github/assets/how-it-works-dark.svg">
  <img alt="Connect, claim a ticket, run the agent, control its access through the gate, then push the work and delete the pods" src="https://raw.githubusercontent.com/anvilo-dev/anvilo-node/main/.github/assets/how-it-works-light.svg" width="100%">
</picture>

- **Least privilege.** The chart asks for no cluster-wide permissions.
- **Credentials stay apart.** A separate gate pod holds them and is the run's only way out.
- **Checked first.** The node takes no tickets until network rules hold and your tests pass in the cluster.

Runs start in an [Anvilo Stack Image](https://github.com/anvilo-dev/anvilo-stack-images) or an image of your own.

## Configure

To list every setting, replace `<version>` with your release:

```sh
helm show values oci://ghcr.io/anvilo-dev/charts/anvilo-node --version <version>
```

## Verify

Both packages are signed with Anvilo's release key. The image also has a signed SBOM for each platform.

```sh
curl -fsSL https://downloads.anvilo.io/agent/keys/2026.pub -o anvilo-release.pub
cosign verify --key anvilo-release.pub ghcr.io/anvilo-dev/charts/anvilo-node:<version>
cosign verify --key anvilo-release.pub ghcr.io/anvilo-dev/node:<version>
```

## Support

Email [support@anvilo.io](mailto:support@anvilo.io). Report vulnerabilities through our [security policy](https://github.com/anvilo-dev/anvilo-node/blob/main/SECURITY.md), not a public issue.

## License

The files in this repository are licensed under the [Apache License 2.0](https://github.com/anvilo-dev/anvilo-node/blob/main/LICENSE). That doesn't cover the published packages: Anvilo's software in them is covered by your agreement with Anvilo, and third-party software keeps its own license.
