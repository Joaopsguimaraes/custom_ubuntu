# Fase 01 — Overview: Base de Pacotes, Terminal, Shell e CLIs

> **Plano Mestre:** [src/PLAN.md — Fase 1](../src/PLAN.md#fase-1--base-de-pacotes-terminal-shell-e-clis)  
> **Guias de Referência:** [03-terminal-shell-cli.md](../03-terminal-shell-cli.md) | [04-developer-tools.md](../04-developer-tools.md#1-homebrew-no-linux-brew) | [02-appearance-theming.md](../02-appearance-theming.md#1-tipografia-nerd-fonts)  
> **Risco ao Desktop:** Nenhum (atua apenas em terminal e pacotes de usuário)

---

## Overview da Fase

Esta fase constrói a base de velocidade no terminal sem alterar nada na interface do GNOME. Ela aproveita o **Ghostty** e o **Zsh** que já estão instalados no seu Ubuntu 26.04 e adiciona o **Homebrew no Linux**, **Nerd Fonts**, **Starship**, **Zellij** e a suíte de **CLIs modernas em Rust/Go** com suporte nativo ao clipboard do Wayland (`wl-clipboard`).

---

## O Que Será Configurado (Resumo)

| Item | Onde Configura | Papel no Fluxo |
| :--- | :--- | :--- |
| **Homebrew (`brew`)** | `/home/linuxbrew/.linuxbrew` | Instala e atualiza CLIs modernos sem depender de versões antigas do `apt` |
| **JetBrainsMono Nerd Font** | `~/.local/share/fonts/` | Garante ícones e ligaduras no Ghostty, Starship, `eza`, `yazi` e Neovim |
| **Ghostty** *(já instalado)* | `~/.config/ghostty/config` | Terminal GPU Wayland limpo, sem decoração pesada e com tema escuro |
| **Zsh + Plugins + Starship** | `~/.zshrc`, `~/.config/starship.toml` | Autocomplete de histórico, destaque de sintaxe e prompt informativo rápido |
| **Zellij** | `~/.config/zellij/config.kdl` e `layouts/dev.kdl` | Painéis, abas e sessões persistentes integradas ao `wl-copy` |
| **CLIs Modernas + `wl-clipboard`** | `brew` + `apt` + aliases no `~/.zshrc` | `eza`, `bat`, `rg`, `fd`, `fzf`, `zoxide`, `btop`, `lazygit`, `lazydocker`, `yazi`, `jq` |

---

## Checklist de Execução (Tasks)

- [x] **1.1** Instalar dependências base (`build-essential procps curl file git wl-clipboard`) via `apt`
- [x] **1.2** Instalar o **Homebrew no Linux** e ativar `brew shellenv` no `~/.zshrc`
- [x] **1.3** Baixar e instalar **JetBrainsMono Nerd Font** (ou *CaskaydiaMono*) e rodar `fc-cache -fv`
- [x] **1.4** Instalar plugins leves do Zsh (`zsh-autosuggestions`, `zsh-syntax-highlighting`) via `apt`
- [x] **1.5** Instalar via `brew`: `starship zellij eza bat ripgrep fd fzf zoxide btop lazygit lazydocker yazi jq`
- [x] **1.6** Criar `~/.config/ghostty/config` (fonte, tema, padding, opacidade, `window-decoration = false`)
- [x] **1.7** Gerar preset do Starship em `~/.config/starship.toml`
- [x] **1.8** Criar `~/.config/zellij/config.kdl` (com `copy_command "wl-copy"`) e layout `~/.config/zellij/layouts/dev.kdl`
- [x] **1.9** Aplicar o bloco completo no `~/.zshrc` (histórico, `fzf` com `fd`/`bat`, `zoxide`, aliases e função `y()`)
- [x] **1.10** Abrir uma nova janela do Ghostty e validar ícones, prompt, aliases e atalhos

---

## Guia Rápido de Uso Diário

| Atalho / Comando | O que faz |
| :--- | :--- |
| `z <nome>` / `zi` | Pula para qualquer diretório frequente / seletor interativo `fzf` |
| `Ctrl + R` | Busca fuzzy em todo o histórico de comandos do Zsh |
| `Ctrl + T` / `Alt + C` | Busca fuzzy de arquivos (preview com `bat`) / diretórios |
| `ll` / `lt` | Lista detalhada com Git (`eza`) / árvore de 2 níveis |
| `lg` / `lzd` / `btop` | Interfaces TUI para Git, Docker e monitor de sistema |
| `y` | Abre o Yazi (com preview de imagens no Ghostty) e entra na pasta ao sair |
| `zellij --layout dev` | Sobe workspace de terminal pronto com editor, shell e `lazygit` |

---

## Critério de Conclusão (DoD)

- [x] `brew --version`, `starship --version` e `zellij --version` respondem sem erros
- [x] Ícones de pastas/Git aparecem corretamente no `ll` e no prompt Starship (sem `□`)
- [x] `Ctrl + R` abre o filtro do `fzf` e `wl-copy` copia texto do terminal para o clipboard do GNOME

---

**Navegação:** [Plano Mestre](../src/PLAN.md) → **Próxima:** [Fase 02 — Developer Tools](./fase-02-developer-tools.md)
