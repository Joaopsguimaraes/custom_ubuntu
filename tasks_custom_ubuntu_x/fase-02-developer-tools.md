# Fase 02 — Overview: Developer Tools e Editores

> **Plano Mestre:** [src/PLAN.md — Fase 2](../src/PLAN.md#fase-2--developer-tools-e-editores)  
> **Guias de Referência:** [04-developer-tools.md](../04-developer-tools.md)  
> **Risco ao Desktop:** Nenhum (ferramentas de desenvolvimento e editores)

---

## Overview da Fase

Esta fase replica 100% da camada de desenvolvimento do Omarchy no Ubuntu adaptada às suas ferramentas reais. O foco é unificar runtimes no **Mise**, manter e alinhar seu **Neovim + AstroNvim** (já instalado em `/opt/nvim-linux-x86_64/bin`), integrar seus **AI Coding Agents CLI** (`claude`, `agy` e `codex`, já presentes em `~/.local/bin/`) ao fluxo de terminal/Zellij, alinhar **VS Code** e **Cursor** com a mesma fonte/tema e adicionar **`gh`** e **`uv`**.

---

## O Que Será Configurado (Resumo)

| Item | Onde Configura | Papel no Fluxo |
| :--- | :--- | :--- |
| **Mise** | `~/.config/mise/config.toml` + `~/.zshrc` | Gerenciador único de runtimes (Node, Python, Go, Bun, Ruby) global e por projeto |
| **Neovim + AstroNvim** *(já instalado)* | `/opt/nvim-linux-x86_64/bin` + `~/.config/nvim/` | Editor terminal completo (LSP/Mason, Treesitter, AstroCommunity, Neo-tree, `lazygit`) |
| **AI Coding Agents CLI** *(já instalados)* | `~/.local/bin/{claude,agy,codex}` | Desenvolvimento agêntico direto no terminal em paralelo ao AstroNvim e `lazygit` |
| **VS Code & Cursor** *(já instalados)* | `~/.config/{Code,Cursor}/User/settings.json` | Mesma Nerd Font, ligaduras, tema unificado e UI limpa (sem minimap/ruído) |
| **Docker Engine** *(já instalado)* | Grupo `docker` do usuário | Execução sem `sudo` + gerenciamento visual leve via `lazydocker` |
| **GitHub CLI (`gh`)** | `~/.config/gh/` | Criar/revisar PRs, clonar repos e acompanhar CI direto do terminal |
| **`uv`** | `~/.local/bin/uv` ou `brew` | Gerenciamento ultrarrápido de dependências e virtualenvs Python |

---

## Checklist de Execução (Tasks)

- [x] **2.1** Instalar o **Mise** e confirmar `eval "$(mise activate zsh)"` ativo no `~/.zshrc`
- [x] **2.2** Configurar versões globais padrão via Mise (`node@lts`, `python@3.13`, `go@latest`, `bun@latest` conforme necessidade)
- [x] **2.3** Validar sua instalação existente do **Neovim + AstroNvim** (`/opt/nvim-linux-x86_64/bin` no `PATH` + `:checkhealth` + `:AstroUpdate`) sem sobrescrever com outras distros
- [x] **2.4** Alinhar packs de linguagem e colorschemes no **AstroCommunity** (`lua/community.lua`) e LSPs/linters via `:Mason`
- [x] **2.5** Validar **AI CLIs** (`claude --version`, `agy --version`, `codex --version`) funcionando com o novo `~/.zshrc`, `mise` e painel dedicado no layout `zellij --layout dev`
- [x] **2.6** Alinhar `settings.json` do **VS Code** e do **Cursor** (fonte `JetBrainsMono Nerd Font`, ligaduras, tema e UI minimalista) e instalar as extensões de tema escolhidas
- [x] **2.7** Validar permissão do **Docker** sem `sudo` (`sudo usermod -aG docker "$USER"`) e testar `docker ps` + `lzd`
- [x] **2.8** Instalar e autenticar o **GitHub CLI** (`brew install gh && gh auth login`)
- [x] **2.9** Instalar o **`uv`** para projetos Python
- [ ] **2.10** *(Opcional)* Instalar **Zed** e ferramentas leves de API/DB (`xh`, `bruno` ou `lazysql`)

---

## Guia Rápido de Uso Diário

| Atalho / Comando | O que faz |
| :--- | :--- |
| `mise use node@22` | Fixa Node 22 no projeto atual (`mise.toml`) com troca automática ao entrar na pasta |
| `mise ls --current` | Mostra quais runtimes estão ativos no diretório atual |
| `v` (`nvim`) → `Space + f + f` | Busca fuzzy de arquivos no projeto dentro do AstroNvim |
| `nvim` → `Space + f + w` | Busca texto global no projeto usando `ripgrep` |
| `nvim` → `Space + g + g` (ou `Space + t + l`) | Abre `lazygit` flutuante dentro do AstroNvim |
| `claude` / `agy` / `codex` | Executa seu agente de IA no painel dedicado do Zellij + revisão de diff no `lg` |
| `gh pr create --fill` / `gh run watch` | Cria Pull Request preenchido / acompanha pipeline do GitHub Actions |
| `uv add <pkg>` / `uv run <cmd>` | Adiciona dependência Python e roda no virtualenv automático |

---

## Critério de Conclusão (DoD)

- [x] `mise --version` e `mise ls` exibem seus runtimes globais corretamente
- [x] `nvim` abre o **AstroNvim** sem erros no `:checkhealth` e reconhece LSP/Treesitter/AstroCommunity
- [x] `claude`, `agy` e `codex` respondem normalmente no Ghostty/Zellij com acesso aos runtimes do `mise`
- [x] VS Code e Cursor renderizam `JetBrainsMono Nerd Font` com ligaduras e o mesmo tema do Ghostty
- [x] `docker ps`, `gh auth status` e `uv --version` funcionam sem `sudo` e sem erros

---

**Navegação:** [← Fase 01](./fase-01-terminal-shell-cli.md) | [Plano Mestre](../src/PLAN.md) | [Fase 03 →](./fase-03-gnome-produtividade.md)
