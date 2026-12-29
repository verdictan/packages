![Verdictan shield](https://verdictan.com/brand/logo-128.png)

# Verdictan

[Verdictan](https://verdictan.com/) is a self-hosted AI gateway.
It applies policies to model requests, routes traffic to providers, and records decisions.

## Install the CLI

[Download a release](https://github.com/verdictan/packages/releases) for Linux or macOS.
You can also install the CLI from [PyPI](https://pypi.org/project/verdictan/) or the [Arch User Repository](https://aur.archlinux.org/packages/verdictan-bin).

Check the installed version.

```sh
verdictan --version
```

See the [CLI reference](https://verdictan.com/docs/cli/overview/) for commands and options.

## Run the gateway

The container image supports Linux on AMD64.
Use the same version for the [Helm chart](https://github.com/orgs/verdictan/packages/container/package/charts%2Fverdictan) and the image.

| Registry | Image |
| --- | --- |
| [GitHub](https://github.com/orgs/verdictan/packages/container/package/verdictan) | `ghcr.io/verdictan/verdictan` |
| [Amazon ECR Public](https://gallery.ecr.aws/e4s9g0x9/verdictan) | `public.ecr.aws/e4s9g0x9/verdictan` |

1. [Install the gateway](https://verdictan.com/docs/install-gateway/).
2. [Connect an MCP client](https://verdictan.com/docs/api/mcp/).

## Linux package repositories

The [package repositories](https://verdictan.com/packages) contain signed APT and RPM packages.

- APT supports Debian and Ubuntu on `amd64`. Use the `stable` suite and the `main` component.
- RPM supports CentOS, RHEL, Fedora, and Amazon Linux 2023 on `x86_64`.
