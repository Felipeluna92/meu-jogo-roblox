# meu-jogo-roblox

Jogo de farm para Roblox, com o ciclo **lançar semente → planta atrai animal → pegar e correr → outros tentam roubar**.

O design completo está em [`docs/superpowers/specs/2026-11-28-jogo-farm-lancar-design.md`](docs/superpowers/specs/2026-11-28-jogo-farm-lancar-design.md).

## Continuar no Claude Code (no seu PC)

1. Clone este repositório e abra o Claude Code dentro da pasta.
2. Instale as ferramentas (uma vez só):
   - Plugins: `/plugin install roblox-dev@anthropic-plugin-directory` e `/plugin install lua-lsp@anthropic-plugin-directory`
   - ForgeMCP (assets): `claude mcp add --scope user --transport http forgegui https://forgegui.com/mcp` e depois `/mcp` para fazer login
   - MCP do Roblox Studio: no Studio, ative o servidor MCP (Assistant / MCP settings) e conecte ao Claude Code
3. Peça ao Claude: *"Leia o design em docs/superpowers/specs e vamos resolver as decisões em aberto"*.
