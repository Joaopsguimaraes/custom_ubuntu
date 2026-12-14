# Fase 05 — Overview: Hyprland Nativo no Ubuntu 26.04 (`LinuxBeginnings/Ubuntu-Hyprland`)

> **Plano Mestre:** [src/PLAN.md — Fase 5](../src/PLAN.md#fase-5--hyprland-nativo-no-ubuntu-2604-linuxbeginningsubuntu-hyprland)  
> **Guia de Referência:** [07-hyprland-ubuntu-setup.md](../07-hyprland-ubuntu-setup.md) | [Ubuntu-Hyprland (branch `26.04`)](https://github.com/LinuxBeginnings/Ubuntu-Hyprland/tree/26.04)  
> **Risco ao Desktop:** Baixo a Médio *(mantém a sessão GNOME 50 como fallback seguro na tela de login; fazer backup antes de rodar `./install.sh`)*

---

## Overview da Fase

Esta fase adiciona e configura o **Hyprland** no **Ubuntu 26.04 LTS** seguindo o instalador automatizado **[LinuxBeginnings/Ubuntu-Hyprland (branch `26.04`)](https://github.com/LinuxBeginnings/Ubuntu-Hyprland/tree/26.04)** e os dotfiles centralizados (`LinuxBeginnings/Hyprland-Dots`). O objetivo é obter uma gestão de janelas e workspaces superior — tiling dinâmico nativo em Wayland, Quickshell/Waybar, Rofi, SwayNC e regras declarativas em `~/.config/hypr/UserConfigs/` — preservando integralmente sua stack atual (**Ghostty**, **Zellij**, **Zsh + Starship**, **Mise**, **AstroNvim**, **Cursor/VS Code**, **Flameshot** e estética **OLED `#000000`**).

---

## O Que Será Configurado (Resumo)

| Item | Onde Configura | Papel no Fluxo |
| :--- | :--- | :--- |
| **Backup Preventivo** | `~/backups/pre-hyprland-YYYY-MM-DD/` | Protege `~/.zshrc`, `~/.config/{ghostty,zellij,flameshot,themes,mise}`, `starship.toml` e `dconf` antes do instalador |
| **Instalador `Ubuntu-Hyprland` (`26.04`)** | `~/Ubuntu-Hyprland/` (`./install.sh`) | Instala Hyprland, **Quickshell**, Waybar, Rofi, SwayNC, Wallust, SWWW e dependências do Ubuntu 26.04 |
| **Dotfiles Base (`Hyprland-Dots`)** | `~/.config/hypr/`, `~/.config/waybar/`, `~/.config/quickshell/` | Layout base modular, scripts utilitários e cheat sheet de atalhos (`KeyHints.sh`) |
| **Apps Padrão do Usuário** | `~/.config/hypr/UserConfigs/01-UserDefaults.conf` | Define **Ghostty** (`$term = ghostty`), navegador, gerenciador de arquivos e editor padrão |
| **Atalhos Keyboard-First** | `~/.config/hypr/UserConfigs/UserKeybinds.conf` | Alinha `Super + Return`, `Super + Space`, `Super + 1..6`, `Super + Q/F/M`, `Super + V` e `Alt + R` (Flameshot) |
| **Monitores e Regras de Janelas** | `~/.config/hypr/UserConfigs/{Monitors,WindowRules}.conf` | Resolução/escala dos monitores + regras para Flameshot e Web Apps (`WebApp-*`) no Workspace 4 |
| **Estética OLED & GTK** | `UserDecorations.conf`, Waybar/Quickshell, `nwg-look` | Wallpaper `#000000`, `adw-gtk3-dark`, `Papirus-Dark`, `JetBrainsMono Nerd Font 11` e bordas limpas |
| **Versionamento & Preset** | `~/dotfiles/hypr/` (GNU Stow) | Versiona `UserConfigs/` + `ubuntu-hyprland-preset.sh` para reinstalação limpa e reproduzível |

---

## Checklist de Execução (Tasks)

- [x] **5.1** Salvar backup preventivo em `~/backups/pre-hyprland-$(date +%F)/` (`~/.zshrc`, `~/.config/{ghostty,zellij,flameshot,themes,mise}`, `starship.toml` e `dconf dump /`) *(salvo em `~/backups/pre-hyprland-2026-12-11/`)*
- [x] **5.2** Verificar pré-requisitos de GPU/sistema: atualizar `apt` (`sudo apt update && sudo apt upgrade -y`) e, **se usar NVIDIA**, remover/desativar o driver `nouveau` antes do instalador *(Intel Iris Xe + NVIDIA MX350 com `nvidia-driver-580`, `nvidia-drm.modeset=1` ativo no boot e `nouveau` na blacklist)*
- [x] **5.3** Clonar a branch **`26.04`** em `~/Ubuntu-Hyprland` (`git clone --depth=1 -b 26.04 https://github.com/LinuxBeginnings/Ubuntu-Hyprland.git ~/Ubuntu-Hyprland`) e dar permissão de execução ao `install.sh`
- [x] **5.4** Revisar `install-scripts/01-hypr-pkgs.sh` (`packages.sh`, sem alterar `00-dependencies.sh`) e decidir entre manter o **GDM** (recomendado para dual-session com GNOME) ou migrar para **SDDM** *(GDM mantido automaticamente pelo instalador; `~/Ubuntu-Hyprland/preset.sh` preparado)*
- [x] **5.5** Executar `./install.sh` **como usuário normal (nunca com `sudo`/`root`)**, marcando **Hyprland + Quickshell + Dotfiles (`Hyprland-Dots`) + GTK Themes + Bluetooth** e **desmarcando `zsh`/Oh-My-Zsh** para preservar o `~/.zshrc` atual *(Hyprland `0.57.2` via PPA + Quickshell + Waybar + Rofi + SwayNC + awww + wallust + dotfiles instalados com 0 falhas)*
- [x] **5.6** Inspecionar `~/Ubuntu-Hyprland/Install-Logs/` para confirmar ausência de erros críticos, reiniciar e logar na sessão **Hyprland** *(logs verificados com 0 falhas, Hyprland `0.57.2` rodando sem erros no `hyprctl configerrors`)*
- [x] **5.7** Configurar `~/.config/hypr/UserConfigs/user_defaults.lua` (`term = "ghostty"`, `browser`, `files`, `edit`/`visual`) e `~/.config/hypr/UserConfigs/monitors.lua` (via `hyprctl monitors all`) *(aplicados via GNU Stow + teclado `br,us` com `Alt + Shift` e acentos via `GTK_IM_MODULE=simple` + `~/.XCompose`)*
- [x] **5.8** Configurar `~/.config/hypr/UserConfigs/user_keybinds.lua` e `user_window_rules.lua` (atalhos `Super + Return`, `Super + Space`, `Super + 1..6`, `Super + Q/F/M`, `Super + V` com `cliphist`, `Alt + R` para Flameshot e regras para `flameshot` e `WebApp-*`) *(aplicados via GNU Stow)*
- [x] **5.9** Alinhar estética OLED / alto contraste (`nwg-look` com `adw-gtk3-dark` + `Papirus-Dark` + `JetBrainsMono Nerd Font 11`, wallpaper `#000000`, Waybar/Quickshell escuros e `user_decorations.lua`) *(paleta OLED preto & cinza aplicada nas bordas, layout `TOP-OLED-Laptop` com RAM visível collapsed ao lado da rede, sem temperatura, clima exclusivo Anápolis-GO [default] ↔ Curitiba-PR ao clicar via `WaybarWeatherToggle.sh` + `OLED-Monochrome.css` na Waybar, Rofi, SwayNC, wallpaper `oled-black.png` e Ghostty `12-bit Rainbow`)*
- [x] **5.10** Versionar `~/.config/hypr/UserConfigs/` e seu `preset.sh` em `~/dotfiles/hypr/` via GNU Stow, testar `hyprctl reload` e fazer `git commit && git push`
- [x] **5.11** Aplicar hardening pós-instalação (`07-hyprland-ubuntu-setup.md` §4.5): mascarar `hyprpaper.service`, fixar `global_theme` (`base16-grayscale-dark`) para o Wallust com wallpaper OLED, isolar `swaync`/`hypridle` ao Hyprland (`GSK_RENDERER=ngl`) via drop-ins do systemd e executar `sudo bash ~/dotfiles/hypr/hyprland-system-fixes.sh` (AppArmor `notify-send`, GDM, `nm-applet` e limpeza de `/var/crash/`)

---

## Guia Rápido de Uso Diário

| Atalho / Comando | O que faz |
| :--- | :--- |
| `Super + Return` | Abre **Ghostty** (`12-bit Rainbow` + Zellij) instantaneamente |
| `Super + Space` | Abre o launcher (**Rofi** / **Quickshell**) |
| `Super + 1..6` / `Super + Shift + 1..6` | Alterna ou move a janela focada entre os workspaces `1..6` |
| `Super + H / J / K / L` | Move o foco entre janelas tiled (e `Super + Shift + H/J/K/L` move a janela) |
| `Super + Q` / `Super + F` / `Super + Shift + F` | Fecha janela / Tela cheia / Alterna modo flutuante |
| `Super + V` | Abre histórico do clipboard Wayland (`cliphist` + `rofi` + `wl-copy`) |
| `Alt + R` | Abre **Flameshot** para captura e anotação (ou `grim` + `slurp` + `swappy`) |
| `Super + /` *(ou `Super + H` padrão)* | Abre o cheat sheet de atalhos do `Hyprland-Dots` (`KeyHints.sh`) |
| `hyprctl reload` / `hyprctl monitors all` | Recarrega configs em tempo real / Lista monitores conectados |
| `./uninstall.sh --dry-run` *(em `~/Ubuntu-Hyprland`)* | Simula remoção limpa caso deseje desinstalar o pacote do Hyprland |

---

## Critério de Conclusão (DoD)

- [x] Sessão **Hyprland** inicia normalmente a partir do login manager (com **Ubuntu/GNOME** ainda disponível como fallback)
- [x] **Quickshell** / **Waybar**, **Rofi**, **SwayNC** e **Ghostty** (`$term = ghostty`) funcionam sem erros nos logs (`~/Ubuntu-Hyprland/Install-Logs/`)
- [x] `~/.zshrc` original (Starship, Homebrew, Mise, fzf, zoxide) permanece intacto e funcional dentro do Ghostty no Hyprland
- [x] Workspaces `1..6`, atalhos de foco/fechamento, clipboard (`Super + V`) e screenshots (`Alt + R`) respondem conforme configurado
- [x] Personalizações em `~/.config/hypr/UserConfigs/` e `preset.sh` estão versionados no repositório `~/dotfiles` via GNU Stow

---

**Navegação:** [← Fase 04](./fase-04-aparencia-dotfiles.md) | [Plano Mestre](../src/PLAN.md) | [README Principal](../README.md)
