# AGENTS.md — Custom Ubuntu (Ubuntu 26.04 LTS)

Este arquivo orienta agentes de IA (Claude Code, Antigravity, Codex, etc.) que atuam neste repositório sobre o propósito, a arquitetura e as convenções do projeto **Custom Ubuntu**.

---

## O que é este projeto

O **`custom_ubuntu`** é um repositório de documentação técnica, plano de implementação e runbooks reprodutíveis para transformar o **Linux Ubuntu 26.04 LTS (*Resolute Raccoon*)** em um ambiente de desenvolvimento de alta produtividade:

- **Filosofia:** *Keyboard-first*, minimalista, ultrarrápido e visualmente coeso — inspirado em stacks opinativas como **Omarchy** (Arch + Hyprland) e **Omakub**, porém construído sobre a estabilidade e o suporte de longo prazo do **Ubuntu 26.04** para uso profissional diário.
- **Dual-Session Wayland puro:** Mantém **Hyprland nativo** (tiling dinâmico via `LinuxBeginnings/Ubuntu-Hyprland` branch `26.04` + `Hyprland-Dots`) como ambiente principal de janelas e **GNOME Shell 50.1** (configurado com *Tiling Shell*, *Space Bar* e *Just Perfection*) como fallback seguro na tela de login (GDM).
- **Foco OLED & Ergonomia:** Identidade visual de alto contraste otimizada para telas OLED (preto absoluto `#000000` na barra/wallpaper, `12-bit Rainbow` no Ghostty, `Hohen-End` no VS Code/Cursor e `JetBrainsMono Nerd Font`), com troca rápida de paletas via `theme-switch`.
- **Reprodutível de ponta a ponta:** Tudo o que está documentado aqui foi pensado para reconstrução limpa em outra máquina Ubuntu 26.04+ com `apt` + `Brewfile` + `mise` + `GNU Stow` + `dconf`.

> **Separação de responsabilidades:** Este repositório (`custom_ubuntu`) armazena **guias, arquitetura, planos e checklists**. Os arquivos reais de configuração do sistema ficam versionados separadamente em `~/dotfiles` (`Joaopsguimaraes/dotfiles`, privado), aplicados via **GNU Stow**.

---

## Stack do Ambiente (Ubuntu 26.04 LTS)

| Camada | Implementação Padrão |
| :--- | :--- |
| **Sistema Operacional** | Ubuntu 26.04.1 LTS (*Resolute Raccoon*) — **Wayland puro** |
| **Sessões Gráficas** | **Hyprland** (`LinuxBeginnings/Ubuntu-Hyprland` `26.04` + Quickshell, Waybar, Rofi, SwayNC, Wallust) + **GNOME Shell 50.1** (fallback) |
| **Terminal & Multiplexador** | **Ghostty** (`theme = 12-bit Rainbow`) + **Zellij** (layout `dev` + `wl-copy`) |
| **Shell & Prompt** | **Zsh** (`/usr/bin/zsh`) + **Starship** + `zsh-autosuggestions` + `zsh-syntax-highlighting` |
| **Gerenciadores de Pacotes** | `apt` (base do SO) + **Homebrew no Linux** (`/home/linuxbrew/.linuxbrew`) para CLIs modernas |
| **CLIs Produtivas** | `eza`, `bat`, `ripgrep` (`rg`), `fd`, `fzf`, `zoxide`, `btop`, `lazygit`, `lazydocker`, `yazi`, `jq`, `gh`, `uv`, `stow` |
| **Runtimes & Containers** | **Mise** (`node`, `python`, `go`, `bun`) + **Docker Engine** (usuário no grupo `docker`) |
| **Editores & AI CLIs** | **Neovim + AstroNvim** (`/opt/nvim-linux-x86_64/bin`), **VS Code**, **Cursor** (`Hohen-End`), **Claude Code (`claude`)**, **Antigravity (`agy`)**, **Codex (`codex`)** |
| **Produtividade & Mídia** | `wl-clipboard` / `cliphist` / GPaste, **Flameshot** (`Alt + R`), Web Apps PWA (`--app=`) |
| **Temas & Fontes** | `JetBrainsMono Nerd Font`, `adw-gtk3-dark`, `Papirus-Dark`, presets `oled-dark`, `tokyo-night` e `catppuccin-mocha` via `theme-switch` |

---

## Mapa do Repositório

- [`README.md`](./README.md) — Visão geral da stack, comparativo Omarchy vs. Ubuntu 26.04 e guia passo a passo de restauração em uma instalação limpa.
- [`src/PLAN.md`](./src/PLAN.md) — Plano mestre estruturado em **5 fases progressivas** (do terminal de risco zero até o Hyprland nativo).
- **Guias técnicos modulares:**
  - [`01-gnome-tiling-workflow.md`](./01-gnome-tiling-workflow.md) — Tiling no GNOME 50, extensões, launcher e atalhos `gsettings`.
  - [`02-appearance-theming.md`](./02-appearance-theming.md) — Nerd Fonts, paletas OLED/escuras, GTK/libadwaita, Top Bar custom e `theme-switch`.
  - [`03-terminal-shell-cli.md`](./03-terminal-shell-cli.md) — Ghostty, Zellij, Zsh + Starship e stack CLI moderna.
  - [`04-developer-tools.md`](./04-developer-tools.md) — Homebrew no Linux, Mise, AstroNvim, AI CLIs, VS Code/Cursor, Docker, `gh` e `uv`.
  - [`05-productivity-system-glue.md`](./05-productivity-system-glue.md) — Clipboard Wayland, Flameshot (`Alt + R`), Web Apps (PWAs) e micro-scripts.
  - [`06-dotfiles-backup-reproducibility.md`](./06-dotfiles-backup-reproducibility.md) — GNU Stow, dumps seletivos `dconf`, rollback e checklist final.
  - [`07-hyprland-ubuntu-setup.md`](./07-hyprland-ubuntu-setup.md) — Hyprland nativo no Ubuntu 26.04, `UserConfigs`, estética OLED e hardening pós-instalação.
- **Checklists por fase ([`tasks_custom_ubuntu_x/`](./tasks_custom_ubuntu_x/)):**
  - `fase-01-terminal-shell-cli.md` até `fase-05-hyprland-setup.md` — Overviews, tarefas verificáveis (`- [x]` / `- [ ]`) e cola de atalhos/comandos do dia a dia.

---

## Diretrizes para Agentes

Ao propor melhorias, corrigir problemas ou adicionar documentação neste repositório, siga estas regras:

1. **Wayland-first no Ubuntu 26.04:** Priorize sempre ferramentas nativas de Wayland (`wl-clipboard`, `cliphist`, `hyprctl`, `gsettings`, `dconf`, `awww`/`hyprlock`). Evite sugerir utilitários legados dependentes de X11 (`xclip`, `xdotool`, `wmctrl`, `rofi` X11 clássico).
2. **Preserve a stack já validada:**
   - **Neovim:** Manter **AstroNvim** (nunca instruir sobrescrever com LazyVim ou outra distro).
   - **Shell:** Manter **Zsh + Starship** com plugins leves via `apt` e `~/.zshrc` gerenciado pelo GNU Stow (nunca instalar Oh-My-Zsh por cima).
   - **Hyprland:** Concentrar personalizações em `~/.config/hypr/UserConfigs/` para preservar compatibilidade com atualizações do `Hyprland-Dots`, mantendo o **GNOME 50** intacto como sessão fallback no GDM.
   - **Atalhos core:** Manter consistência entre GNOME e Hyprland (`Super + Return` → Ghostty, `Super + Space` → Launcher, `Super + 1..6` → Workspaces fixos, `Super + Q/F/M` → gerenciamento de janelas, `Super + V` → clipboard, `Alt + R` → Flameshot).
   - **Estética padrão:** Respeitar o perfil **OLED `#000000`** / alto contraste como padrão visual.
3. **Segurança e reprodutibilidade:**
   - Sempre inclua etapas de backup preventivo (`~/backups/`, `dconf dump`) e estratégia de rollback antes de mudanças com risco à sessão gráfica.
   - Nunca instrua executar o `./install.sh` do `Ubuntu-Hyprland` com `sudo`/`root`.
   - Evite comandos destrutivos sem checagem prévia (ex.: conflitos de symlink antes do `stow`, validação de `hyprctl configerrors` após editar configs do Hyprland).
4. **Sincronização da documentação:** Ao atualizar qualquer componente, atalho ou correção de sistema, verifique se os arquivos relacionados permanecem coerentes (`01`–`07`, `README.md`, `src/PLAN.md` e o arquivo correspondente em `tasks_custom_ubuntu_x/`).
5. **Idioma e commits:**
   - Escreva toda a documentação em **português brasileiro (pt-BR)**, de forma objetiva, modular e com comandos prontos para copiar/executar.
   - Siga o padrão de **Conventional Commits** adotado no histórico do repositório (ex.: `docs(hypr): ...`, `docs(fase-05): ...`, `docs: ...`).
