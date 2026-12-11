# Custom Ubuntu — Stack "Omarchy-Style" sobre Ubuntu + GNOME

Guia completo e modular para transformar o **Ubuntu com GNOME** em um ambiente de desenvolvimento ultrarrápido, *keyboard-first*, visualmente coeso e reprodutível — inspirado na filosofia do **Omarchy** (Arch + Hyprland) e do **Omakub**, mas mantendo 100% da estabilidade do Ubuntu para uso diário profissional.

---

## Contexto e Stack Implementada

Configuração validada e aplicada no ambiente local:

| Componente | Estado / Implementação |
| :--- | :--- |
| **Sistema Operacional** | Ubuntu 26.04.1 LTS (*Resolute Raccoon*) |
| **Desktop Environment** | GNOME Shell 50.1 |
| **Servidor Gráfico** | Wayland puro (alternativas Wayland-nativas como `wl-clipboard`) |
| **Shell & Prompt** | Zsh (`/usr/bin/zsh`) + **Starship** + `zsh-autosuggestions` + `zsh-syntax-highlighting` |
| **Terminal & Multiplexador** | **Ghostty** (`theme = 12-bit Rainbow`, OLED alto contraste) + **Zellij** (layout `dev` + `wl-copy`) |
| **CLIs Modernas (Homebrew)** | `eza`, `bat`, `ripgrep`, `fd`, `fzf`, `zoxide`, `btop`, `lazygit`, `lazydocker`, `yazi`, `jq`, `gh`, `uv`, `stow` |
| **Runtimes & Editores** | **Mise** (`node`, `python`, `go`, `bun`), **Neovim + AstroNvim**, **VS Code** & **Cursor** (`Hohen-End` OLED), **Docker** |
| **AI Coding Agents CLI** | `claude` (Claude Code), `agy` (Antigravity CLI), `codex` |
| **GNOME Tiling & UI** | **Tiling Shell**, **Space Bar**, **Just Perfection**, **Blur my Shell**, **User Themes** (`custom-bar` `#000000`), **GPaste**, **Ulauncher v6**, **Flameshot** (`Alt + R`) |
| **Temas & Dotfiles** | Foco **OLED / prevenção de burn-in** (`12-bit Rainbow` no Ghostty, `Hohen-End` no VS Code/Cursor, Top Bar `#000000`); presets `oled-dark`, `tokyo-night` e `catppuccin-mocha` via `theme-switch` + **GNU Stow** em `Joaopsguimaraes/dotfiles` (privado) |

> **Nota sobre Wayland no Ubuntu 26.04 / GNOME 50:** Ferramentas legadas dependentes de X11 (como `xclip`, `xdotool`, `wmctrl` ou `rofi` clássico X11) devem ser evitadas. Toda a documentação abaixo prioriza alternativas **Wayland-nativas**.

---

## Como Restaurar o Backup em um Novo Ubuntu

Esta seção descreve como reconstruir todo o ambiente em uma instalação limpa do **Ubuntu (26.04+ / GNOME)** usando este guia e o repositório de backup (`Joaopsguimaraes/dotfiles`).

### 1. Instalar dependências base e GitHub CLI

Atualize o sistema, instale os pacotes essenciais via `apt` e configure o **Homebrew** + **GitHub CLI (`gh`)**:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential procps curl file git zsh wl-clipboard flameshot \
  zsh-autosuggestions zsh-syntax-highlighting \
  gnome-shell-extensions gnome-shell-extension-manager gnome-tweaks dconf-editor \
  adw-gtk3 papirus-icon-theme

# Definir Zsh como shell padrão
chsh -s "$(which zsh)"

# Instalar Homebrew no Linux
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"

# Instalar gh e autenticar no GitHub
brew install gh
gh auth login
```

### 2. Clonar o repositório de dotfiles (backup)

```bash
gh repo clone Joaopsguimaraes/dotfiles ~/dotfiles
```

*(Caso utilize SSH diretamente: `git clone git@github.com:Joaopsguimaraes/dotfiles.git ~/dotfiles`)*

### 3. Restaurar pacotes CLI (`Brewfile`) e Runtimes (`mise`)

```bash
# Instalar todas as ferramentas CLI, GNU Stow, Zellij, Starship, Mise, etc.
brew bundle --file=~/dotfiles/packages/Brewfile

# Restaurar configuração global do Mise e instalar runtimes (Node, Python, Go, Bun)
mkdir -p ~/.config/mise
cp ~/dotfiles/packages/mise-global.toml ~/.config/mise/config.toml
mise install
```

### 4. Instalar a Nerd Font (`JetBrainsMono`)

Baixe e registre a fonte usada no Ghostty, Starship, GNOME e editores:

```bash
mkdir -p ~/.local/share/fonts
curl -fLo /tmp/JetBrainsMono.tar.xz \
  https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.tar.xz
tar -xf /tmp/JetBrainsMono.tar.xz -C ~/.local/share/fonts
fc-cache -fv
rm -f /tmp/JetBrainsMono.tar.xz
```

### 5. Aplicar os Dotfiles com GNU Stow

> **Atenção:** Se já existir um `~/.zshrc` ou arquivos padrão em `~/.config/` criados pela instalação limpa, faça backup ou remova-os antes de rodar o `stow` para evitar conflito de symlinks.

```bash
# Exemplo: guardar ~/.zshrc padrão antes do stow (se existir e não for symlink)
[ -f ~/.zshrc ] && [ ! -L ~/.zshrc ] && mv ~/.zshrc ~/.zshrc.pre-dotfiles

cd ~/dotfiles
stow zsh ghostty zellij starship flameshot themes custom-bar scripts
```

### 6. Restaurar extensões e configurações do GNOME (`dconf`)

1. Instale as extensões listadas em `~/dotfiles/packages/gnome-extensions.txt` (via **Extension Manager** ou `gnome-extensions`):
   * `tilingshell@ferrarodomenico.com` (*Tiling Shell*)
   * `space-bar@luchrioh` (*Space Bar*)
   * `just-perfection-desktop@just-perfection` (*Just Perfection*)
   * `blur-my-shell@aunetx` (*Blur my Shell*)
   * `GPaste@gnome-shell-extensions.gnome.org` (*GPaste*)
   * `user-theme@gnome-shell-extensions.gcampax.github.com` (*User Themes*, incluso em `gnome-shell-extensions`)
2. Carregue os dumps seletivos do `dconf` (inclui os atalhos personalizados como `Alt + R` → `/usr/bin/flameshot gui`, `Super + Return` → `ghostty`, `Super + Space` → `ulauncher-toggle`) e aplique o tema base:

```bash
dconf load /org/gnome/desktop/wm/keybindings/ < ~/dotfiles/gnome/wm-keybindings.ini
dconf load /org/gnome/shell/keybindings/ < ~/dotfiles/gnome/shell-keybindings.ini
dconf load /org/gnome/settings-daemon/plugins/media-keys/ < ~/dotfiles/gnome/custom-keybindings.ini
dconf load /org/gnome/shell/extensions/ < ~/dotfiles/gnome/extensions-settings.ini

# Aparência base e tema da Top Bar
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
gsettings set org.gnome.desktop.interface gtk-theme 'adw-gtk3-dark'
gsettings set org.gnome.desktop.interface icon-theme 'Papirus-Dark'
gsettings set org.gnome.desktop.interface monospace-font-name 'JetBrainsMono Nerd Font 11'
gsettings set org.gnome.shell.extensions.user-theme name 'custom-bar'
```

### 7. Restaurar extensões de Editores e aplicar Tema OLED *(Opcional)*

```bash
# VS Code (inclui lucassiqueira.hohen-end-dark-theme via Marketplace)
xargs -n 1 code --install-extension < ~/dotfiles/packages/vscode-extensions.txt

# Cursor (instala extensões do Open VSX + pacote .vsix local do Hohen-End)
grep -v '^lucassiqueira\.hohen-end-dark-theme$' ~/dotfiles/packages/cursor-extensions.txt \
  | xargs -n 1 cursor --install-extension
cursor --install-extension ~/dotfiles/packages/vsix/lucassiqueira.hohen-end-dark-theme-1.1.2.vsix

# Aplicar tema OLED de alto contraste (Hohen-End no VS Code/Cursor + Top Bar #000000 + wallpaper #000000)
# Obs.: o Ghostty já aplica `theme = 12-bit Rainbow` diretamente em ~/.config/ghostty/config
theme-switch oled-dark
```

*(Reinicie a sessão gráfica — logout/login — para que o GNOME Shell carregue todas as extensões, fontes e atalhos restaurados.)*

> **Rollback de emergência:** Se alguma extensão causar travamento após atualização do GNOME, acesse um TTY (`Ctrl + Alt + F3`), rode `gsettings set org.gnome.shell disable-user-extensions true` e reinicie a sessão.

---

## Mapa da Documentação

Siga os arquivos na ordem abaixo para construir o ambiente de forma incremental e segura:

1. **[01-gnome-tiling-workflow.md](./01-gnome-tiling-workflow.md)**
   * Extensões de Tiling para GNOME 50 (*Tiling Shell*, *Forge*, *PaperWM*, *Tactile*).
   * Barra superior minimalista e workspaces estilo Waybar (*Space Bar*, *Just Perfection*, *Blur my Shell*).
   * Launchers rápidos (*Ulauncher*, *Albert*, *Vicinae*) e atalhos `gsettings` *keyboard-first*.
2. **[02-appearance-theming.md](./02-appearance-theming.md)**
   * Nerd Fonts (*JetBrainsMono* / *CaskaydiaMono*).
   * Paletas unificadas com foco **OLED / alto contraste** (`12-bit Rainbow` no Ghostty, `Hohen-End` no VS Code/Cursor) e alternativas (*Catppuccin*, *Tokyo Night*, *Kanagawa*, *Gruvbox*, *Rose Pine*).
   * Temas GTK4/GTK3/libadwaita e script `theme-switch` para trocar todo o visual do sistema de uma vez.
3. **[03-terminal-shell-cli.md](./03-terminal-shell-cli.md)**
   * Configuração do **Ghostty** (já instalado na máquina), **Zellij** e **Zsh + Starship**.
   * Referência completa das ferramentas CLI modernas: `eza`, `bat`, `ripgrep`, `fd`, `fzf`, `zoxide`, `btop`, `lazygit`, `lazydocker` e `yazi`.
4. **[04-developer-tools.md](./04-developer-tools.md)**
   * **Homebrew no Linux** (para binários sempre atualizados sem quebrar o `apt`).
   * **Mise** (substituto único para `nvm`, `pyenv`, `rbenv`, `gvm`, `asdf`).
   * **Neovim + AstroNvim** (já instalado), **AI Coding Agents CLI (`claude`, `agy`, `codex`)**, integração com **VS Code / Cursor / Zed**, **Docker Engine**, **GitHub CLI (`gh`)** e **uv**.
5. **[05-productivity-system-glue.md](./05-productivity-system-glue.md)**
   * Clipboard Manager (*Pano* / *Clipboard Indicator* + `wl-clipboard`).
   * Screenshots e anotações rápidas (**Flameshot** em `Alt + R` como ferramenta core + *GNOME nativo* / *Gradia*).
   * Web Apps / PWAs limpos sem barra de endereço (`--app=`) e scripts rápidos de produtividade.
6. **[06-dotfiles-backup-reproducibility.md](./06-dotfiles-backup-reproducibility.md)**
   * Gerenciamento de dotfiles com **GNU Stow** ou **Chezmoi**.
   * Backup completo das configurações do GNOME via `dconf`.
   * Checklist final de verificação e estratégia de rollback.
7. **[07-hyprland-ubuntu-setup.md](./07-hyprland-ubuntu-setup.md)**
   * Instalação e gestão do **Hyprland nativo no Ubuntu 26.04** seguindo **[LinuxBeginnings/Ubuntu-Hyprland (`26.04`)](https://github.com/LinuxBeginnings/Ubuntu-Hyprland/tree/26.04)** + `Hyprland-Dots` (**Quickshell**, Waybar, Rofi, SwayNC, Wallust).
   * Integração via `~/.config/hypr/UserConfigs/` com **Ghostty**, **Zsh + Starship**, atalhos `Super + 1..6` / `Alt + R`, estética OLED `#000000` e rollback seguro mantendo o GNOME como fallback.

---

## Comparativo Rápido: Omarchy vs. Nossa Stack no Ubuntu

| Camada | Omarchy (Arch + Hyprland) | Nossa Stack (Ubuntu 26.04 + GNOME 50) |
| :--- | :--- | :--- |
| **Window Manager** | Hyprland (tiling nativo) | GNOME 50 + **Tiling Shell** ou **Forge** |
| **Barra / Workspaces** | Waybar / Quickshell | Top Bar limpa (**Just Perfection** + **Space Bar**) |
| **Launcher (`Super+Space`)** | Walker / Rofi | **Ulauncher** / **Vicinae** / GNOME Overview otimizado |
| **Terminal** | Ghostty / Alacritty / Foot | **Ghostty** (já instalado) |
| **Multiplexador** | Zellij / Tmux | **Zellij** |
| **Shell & Prompt** | Bash/Zsh + Starship | **Zsh** (já padrão) + **Starship** |
| **Pacotes Atualizados** | `pacman` + AUR | `apt` (base) + **Homebrew (`brew`)** + **Flatpak** |
| **Runtimes Dev** | **Mise** | **Mise** (idêntico) |
| **Editor Terminal** | **Neovim + LazyVim** | **Neovim + AstroNvim** (já instalado) |
| **AI Coding Agents CLI** | Agentes CLI integrados | **Claude Code (`claude`)**, **Antigravity (`agy`)**, **Codex (`codex`)** (já instalados) |
| **Editores GUI** | VS Code / Cursor / Zed | **VS Code** & **Cursor** (já instalados) + **Zed** |
| **Troca de Tema** | Menu Omarchy (symlinks) | Script `~/.local/bin/theme-switch` (mesmo princípio) |

---

## Plano de Execução e Tasks por Fase

* **Plano Mestre Completo:** **[src/PLAN.md](./src/PLAN.md)** — detalha o que será configurado e como utilizar cada camada em todas as 5 fases.
* **Overviews e Checklists por Fase (`tasks_custom_ubuntu_x/`):**
  1. **[Fase 01 — Base de Pacotes, Terminal, Shell e CLIs](./tasks_custom_ubuntu_x/fase-01-terminal-shell-cli.md)** *(0 risco ao desktop)*
  2. **[Fase 02 — Developer Tools e Editores](./tasks_custom_ubuntu_x/fase-02-developer-tools.md)** *(0 risco ao desktop)*
  3. **[Fase 03 — GNOME 50 Tiling, Atalhos e Produtividade](./tasks_custom_ubuntu_x/fase-03-gnome-produtividade.md)** *(fazer backup `dconf` antes)*
  4. **[Fase 04 — Aparência Unificada, `theme-switch` e Dotfiles](./tasks_custom_ubuntu_x/fase-04-aparencia-dotfiles.md)** *(versionamento e reprodutibilidade)*
  5. **[Fase 05 — Hyprland Nativo no Ubuntu 26.04 (`LinuxBeginnings/Ubuntu-Hyprland`)](./tasks_custom_ubuntu_x/fase-05-hyprland-setup.md)** *(gestão nativa de janelas em Wayland mantendo GNOME como fallback)*
