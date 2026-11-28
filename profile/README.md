<p>
  <a href="https://easyp.tech"><img src="https://raw.githubusercontent.com/easyp-tech/.github/main/profile/logo.svg" alt="EasyP" height="56"></a>
</p>

# EasyP

Open-source tooling for [Protocol Buffers](https://protobuf.dev): one CLI to lint `.proto` files, catch breaking changes, manage dependencies and generate code, and a service that runs the code-generation plugins so nobody has to install them.

```sh
brew install easyp-tech/tap/easyp
```

[Documentation](https://easyp.tech/docs) · [Installation](https://easyp.tech/docs/introduction/install) · [Telegram](https://t.me/easyptech)

## Start here

| Repository | What it is |
|---|---|
| [easyp](https://github.com/easyp-tech/easyp) | The CLI: linter, breaking-change detector, code generator and Git-based package manager, configured in one `easyp.yaml`. |
| [service](https://github.com/easyp-tech/service) | gRPC service that runs protobuf plugins for developers and CI. Ships as an image, a Helm chart and binaries. |
| [actions](https://github.com/easyp-tech/actions) | GitHub Actions for `easyp lint` and `easyp breaking`. |
| [docs](https://github.com/easyp-tech/docs) | Source of [easyp.tech](https://easyp.tech), in English and Russian. |

## Compilers and plugins

| Repository | What it is |
|---|---|
| [easyprotoc](https://github.com/easyp-tech/easyprotoc) | Protocol Buffers compiler in Go. Writes the same descriptor sets as `protoc`. Experimental. |
| [protoc-gen-mcp](https://github.com/easyp-tech/protoc-gen-mcp) | Generates MCP servers (tools, prompts, resources) from `.proto` files for Go, Python, Kotlin, Java and TypeScript. |
| [server](https://github.com/easyp-tech/server) | Self-hosted module registry that the `buf` CLI can use for `buf mod update`. |

## For AI agents

| Repository | What it is |
|---|---|
| [skills](https://github.com/easyp-tech/skills) | Claude Code plugin marketplace with the skills below. |
| [protobuf-expert-skill](https://github.com/easyp-tech/protobuf-expert-skill) | Teaches an agent to write `.proto` files and configure EasyP. |
| [protoc-gen-mcp-skill](https://github.com/easyp-tech/protoc-gen-mcp-skill) | Teaches an agent to build MCP servers with `protoc-gen-mcp`. |

## Contributing

Issues and pull requests are welcome in every repository. Questions go to the [Telegram chat](https://t.me/easyptech). The CLI, compilers and plugins are Apache-2.0; `service` is under the Elastic License 2.0.
