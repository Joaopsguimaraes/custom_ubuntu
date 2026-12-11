# Fase 04 — Overview: Aparência Unificada, `theme-switch` e Dotfiles

> **Plano Mestre:** [src/PLAN.md — Fase 4](../src/PLAN.md#fase-4--aparência-unificada-theme-switch-e-dotfiles)  
> **Guias de Referência:** [02-appearance-theming.md](../02-appearance-theming.md) | [06-dotfiles-backup-reproducibility.md](../06-dotfiles-backup-reproducibility.md)  
> **Risco ao Desktop:** Baixo (estética, scripts de tema e versionamento em Git)

---

## Overview da Fase

Esta última fase fecha o ciclo do "Omarchy pessoal no Ubuntu": unifica a estética em todas as camadas (GNOME 50, GTK3/GTK4, ícones, wallpaper, Ghostty, Zellij, `btop`, Neovim e VS Code/Cursor), automatiza a troca de tema em um único comando (`theme-switch` / `theme-pick`) e versiona toda a configuração em Git com **GNU Stow** ou **Chezmoi** + dumps de pacotes e `dconf`.

---

## O Que Será Configurado (Resumo)

| Item | Onde Configura | Papel no Fluxo |
| :--- | :--- | :--- |
| **Aparência Base GNOME 50** | `gsettings` + `apt` | `prefer-dark`, `accent-color` nativo, `adw-gtk3-dark`, ícones `Papirus-Dark` e renderização de fontes |
| **Top Bar Custom (`User Themes`)** | `~/.local/share/themes/custom-bar/gnome-shell/gnome-shell.css` | Sobrescreve o `#131313` padrão do Yaru para **preto absoluto `#000000`** (ou cor por tema via `gnome-shell-panel.css`) |
| **Biblioteca de Temas** | `~/.config/themes/<tema>/` + symlink `current` | Armazena paletas completas (**`oled-dark`** com `12-bit Rainbow` + `Hohen-End`, além de *Tokyo Night* e *Catppuccin Mocha*) com seus wallpapers |
| **Script `theme-switch`** | `~/.local/bin/theme-switch` + função `theme-pick` | Alterna wallpaper, accent color do GNOME, cor da Top Bar, Ghostty, VS Code e Cursor de uma única vez |
| **Dotfiles (Stow ou Chezmoi)** | `~/dotfiles/` (repositório Git) | Mantém `~/.zshrc`, `~/.config/*` e scripts sincronizados e portáveis |
| **Manifestos & Dumps** | `~/dotfiles/packages/` e `~/dotfiles/gnome/` | `Brewfile`, listas de extensões (GNOME/Code/Cursor), `mise-global.toml` e dumps `dconf` |

---

## Checklist de Execução (Tasks)

- [x] **4.1** Configurar modo escuro, fonte monospace (`JetBrainsMono Nerd Font 11`), `accent-color` nativo do GNOME 50, tema `adw-gtk3-dark` e ícones `Papirus-Dark`
- [x] **4.2** Instalar `gnome-shell-extensions`, habilitar **User Themes**, criar `~/.local/share/themes/custom-bar/gnome-shell/gnome-shell.css` (preto absoluto `#000000 !important` herdando `Yaru-dark`) e aplicar via `gsettings set org.gnome.shell.extensions.user-theme name 'custom-bar'`
- [x] **4.3** Organizar wallpapers minimalistas por paleta em `~/Pictures/Wallpapers/`
- [x] **4.4** Criar estrutura `~/.config/themes/` com paletas completas (`oled-dark` para monitores OLED com `12-bit Rainbow` + `Hohen-End`, além de `tokyo-night` e `catppuccin-mocha`, incluindo `gnome-shell-panel.css`)
- [x] **4.5** Criar e tornar executável o script `~/.local/bin/theme-switch` (com reload automático do `user-theme` no Wayland) e adicionar `theme-pick()` com `fzf` no `~/.zshrc`
- [x] **4.6** Apontar `~/.config/ghostty/config` para `config-file = ?~/.config/themes/current/ghostty.conf` e testar troca de tema em tempo real
- [x] **4.7** Escolher e instalar **GNU Stow** (`sudo apt install -y stow`) ou **Chezmoi** (`brew install chezmoi`) *(GNU Stow instalado via Homebrew)*
- [x] **4.8** Estruturar repositório Git `~/dotfiles` com todas as configs (`zsh`, `ghostty`, `zellij`, `starship`, `themes`, `custom-bar`, `scripts`)
- [x] **4.9** Exportar `Brewfile`, lista de extensões GNOME/VS Code/Cursor, `mise-global.toml` e dumps seletivos `dconf` (`wm-keybindings`, `shell-keybindings`, `custom-keybindings`, `extensions-settings`)
- [x] **4.10** Fazer commit inicial e enviar `~/dotfiles` para um repositório remoto no GitHub (`gh repo create dotfiles --private --source=. --push`)

---

## Guia Rápido de Uso Diário

| Comando | O que faz |
| :--- | :--- |
| `theme-switch oled-dark` | Aplica wallpaper `#000000`, Top Bar `#000000`, `Hohen-End` no VS Code/Cursor e `12-bit Rainbow` no Ghostty (ideal para telas OLED) |
| `theme-pick` | Abre seletor interativo via `fzf` para escolher o tema |
| `gsettings set org.gnome.shell.extensions.user-theme name '' && gsettings set org.gnome.shell.extensions.user-theme name 'custom-bar'` | Recarrega imediatamente o CSS da Top Bar no Wayland após editar `#000000` ou cores custom |
| `Ctrl + Shift + R` *(no Ghostty)* | Recarrega imediatamente as novas cores após rodar `theme-switch` |
| `cd ~/dotfiles && stow <modulo>` | Aplica symlinks de um módulo de configuração (se usar GNU Stow) |
| `brew bundle dump --force --file=~/dotfiles/packages/Brewfile` | Atualiza o snapshot de pacotes CLI instalados |
| `gsettings set org.gnome.shell disable-user-extensions true` | Comando de rollback rápido via TTY (`Ctrl + Alt + F3`) caso uma extensão quebre após update |

---

## Critério de Conclusão (DoD)

- [x] Top Bar exibindo **preto absoluto (`#000000`)** (ou cor custom configurada) via `User Themes` sem conflito com o *Blur my Shell*
- [x] `theme-switch` alterna entre pelo menos 2 paletas atualizando GNOME, Top Bar, Ghostty, VS Code e Cursor sem erros
- [x] Todas as configurações críticas estão versionadas no Git em `~/dotfiles` (e enviadas para o remoto)
- [x] `Brewfile`, listas de extensões e dumps `dconf` estão salvos para reconstrução completa do ambiente

---

**Navegação:** [← Fase 03](./fase-03-gnome-produtividade.md) | [Plano Mestre](../src/PLAN.md) | [Fase 05 →](./fase-05-hyprland-setup.md) | [README Principal](../README.md)
