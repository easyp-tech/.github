# EasyP

Open-source tooling for [Protocol Buffers](https://protobuf.dev): one CLI to lint `.proto` files, catch breaking changes, manage dependencies and generate code, and a service that runs the code-generation plugins so nobody has to install them.

```sh
brew install easyp-tech/tap/easyp
curl -fsSL https://easyp.tech/install.sh | sh
```

[Documentation](https://easyp.tech/docs) · [Installation](https://easyp.tech/docs/introduction/install) · [Plugin Registry](https://plugins.easyp.tech) · [Roadmap](https://easyp.tech/en/roadmap) · [Telegram](https://t.me/easyptech)

## Start here

| Repository | What it is |
|---|---|
| [easyp](https://github.com/easyp-tech/easyp) | The CLI: linter (44 rules), compiler-backed breaking-change detector (69 rules), code generator, Git-native MVS package manager (`protobuf.mod` / `protobuf.lock`, `easyp.yaml`, `easyp.gen.yaml`) and `easyp-mcp`. |
| [service](https://github.com/easyp-tech/service) | gRPC service that runs protobuf plugins for developers and CI, powering [plugins.easyp.tech](https://plugins.easyp.tech). Ships as an image, a Helm chart and binaries. |
| [actions](https://github.com/easyp-tech/actions) | Cross-platform GitHub Actions (`setup`, `validate-config`, `lint`, `breaking`, `generate`) and GitLab CI templates and components. |
| [docs](https://github.com/easyp-tech/docs) | Source of [easyp.tech](https://easyp.tech), in English and Russian. |

## Compilers and plugins

| Repository | What it is |
|---|---|
| [easyprotoc](https://github.com/easyp-tech/easyprotoc) | Pure-Go Protocol Buffers compiler (`proto2`, `proto3`, Editions 2023) with `protoc` descriptor parity, powering EasyP v1. |
| [protoc-gen-mcp](https://github.com/easyp-tech/protoc-gen-mcp) | Generates MCP servers (tools, prompts, resources, OAuth, MCP Apps UI) from `.proto` files for Go, Python, TypeScript, Java, Kotlin and Swift. |
| [server](https://github.com/easyp-tech/server) | Legacy self-hosted module proxy for `buf mod update` (superseded by native Git modules in EasyP v1 and [service](https://github.com/easyp-tech/service)). |

## For AI agents

| Repository | What it is |
|---|---|
| [skills](https://github.com/easyp-tech/skills) | Claude Code plugin marketplace with the skills below. |
| [protobuf-expert-skill](https://github.com/easyp-tech/protobuf-expert-skill) | Teaches an agent to write `.proto` files and configure EasyP. |
| [protoc-gen-mcp-skill](https://github.com/easyp-tech/protoc-gen-mcp-skill) | Teaches an agent to build MCP servers with `protoc-gen-mcp`. |

## Contributing

Issues and pull requests are welcome in every repository. Questions go to the [Telegram chat](https://t.me/easyptech). The CLI, compilers and plugins are Apache-2.0; `service` is under the Elastic License 2.0.
