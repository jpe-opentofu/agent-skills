# agent-skills

[Agent Skills](https://agentskills.io) for OpenTofu, for Claude Code, Codex and
Antigravity.

## Quick start

With [Agent Package Manager](https://microsoft.github.io/apm/):

```bash
apm install jpe-opentofu/agent-skills/packages/opentofu#v0
```

## Usage

A repository names the package in its `apm.yml` and commits the installed files.
The package brings the shared `core` package of
[`jpe-ai-agents/agent-skills`](https://github.com/jpe-ai-agents/agent-skills)
with it.

| Package | What it covers |
| --- | --- |
| `opentofu` | Write and test OpenTofu modules, handle state, run plans and applies in Terrakube; Terraform registry MCP server |

Skills:

- `terraform-skill`
- `opentofu`
- `terraform-test`
- `refactor-module`
- `terrakube-ops`

## Configuration

- **Version:** `#v0` follows the newest 0.x release. The lockfile that
  `apm install` writes records the exact commit.
- **Tools:** set `targets: [claude, codex]` in your own `apm.yml`.

## Contributing

Changes arrive by pull request. See [AGENTS.md](AGENTS.md).

## License

Apache-2.0. See [LICENSE](LICENSE). Third-party skills keep their own licenses.

---

> Part of a [larger ecosystem of repos](https://docs.jacobpevans.com).
