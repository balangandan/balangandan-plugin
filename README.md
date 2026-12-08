# Balangandan — plugin para agentes

Conecta sua conta [Balangandan](https://balangandan.com.br) ao seu agente pelo MCP
remoto `https://balangandan.com.br/api/mcp` (OAuth no navegador) e instala a skill
`balangandan`. Instalar o plugin não concede acesso à conta: a autorização acontece
no navegador e pode ser revogada em **Conexões MCP** no site.

Connects your Balangandan account to your agent through the remote MCP server
(browser OAuth) and installs the `balangandan` skill. Installing grants no access
by itself; you authorize (and revoke) it on the website.

## Instalação / Install

**Claude (claude.ai / app)** — Customize → Connectors → + Add → Add custom connector;
nome `Balangandan`, URL `https://balangandan.com.br/api/mcp`, depois **Connect**.
Com a skill: Customize → Plugins → Add marketplace → `balangandan/balangandan-plugin`.

**Claude Code**

```sh
claude plugin marketplace add balangandan/balangandan-plugin && claude plugin install balangandan@balangandan
```

Depois abra `/mcp`, selecione `plugin:balangandan:balangandan` e autentique.
Só o MCP / MCP only:
`claude mcp add --transport http --scope user balangandan https://balangandan.com.br/api/mcp && claude mcp login balangandan`.

**Codex**

```sh
codex mcp add balangandan --url https://balangandan.com.br/api/mcp && codex mcp login balangandan
```

Com a skill / with the skill: `codex plugin marketplace add balangandan/balangandan-plugin && codex plugin add balangandan@balangandan && codex mcp login balangandan`.

**Antigravity**

```sh
agy plugin install https://github.com/balangandan/balangandan-plugin
```

**opencode**

```sh
opencode mcp add balangandan --url https://balangandan.com.br/api/mcp --global && opencode mcp auth balangandan
```

**Outros agentes / other agents** (Cursor, VS Code, Windsurf, Zed e outros; inclusive Claude Code só com o MCP)

```sh
npx add-mcp https://balangandan.com.br/api/mcp --name balangandan -g
```

**Cursor** — em `~/.cursor/mcp.json`, dentro de `mcpServers`:
`"balangandan": {"url": "https://balangandan.com.br/api/mcp"}`.

## Conteúdo / Contents

| Caminho | Cliente |
| --- | --- |
| `.claude-plugin/`, `.mcp.json` | Claude Code, claude.ai |
| `plugin.json`, `mcp.json`, `.codex-plugin/`, `.agents/plugins/marketplace.json` | Codex |
| `plugin.json`, `mcp_config.json` | Antigravity |
| `skills/balangandan/` | todos / all |

Este repositório é gerado a partir de `agent-plugins/balangandan/` no repositório
do produto. Não edite aqui. / Generated; do not edit here.
