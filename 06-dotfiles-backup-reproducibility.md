# 06 — Dotfiles, Backup e Reprodutibilidade

Um dos maiores diferenciais do Omarchy é que todo o sistema é **reprodutível**: se você trocar de notebook ou formatar o Ubuntu, recupera o ambiente inteiro em minutos. Este guia explica como versionar suas configurações e manter backups seguros do GNOME.

---

## 1. Gerenciamento de Dotfiles: GNU Stow vs. Chezmoi

Escolha **uma** das ferramentas abaixo para guardar suas configurações (`~/.zshrc`, `~/.config/ghostty`, `~/.config/zellij`, `~/.config/nvim`, `~/.config/starship.toml`, `~/.config/themes`) em um repositório Git privado ou público.

### Opção A — GNU Stow *(Mais Simples — Baseado em Symlinks)*
* **Como funciona:** Você cria uma pasta `~/dotfiles/` espelhando a estrutura do seu `$HOME`, e o `stow` cria symlinks automaticamente.
* **Instalação:**
  ```bash
  sudo apt install -y stow
  ```
* **Estrutura de exemplo:**
  ```text
  ~/dotfiles/
  ├── zsh/
  │   └── .zshrc
  ├── ghostty/
  │   └── .config/ghostty/config
  ├── zellij/
  │   └── .config/zellij/config.kdl
  ├── starship/
  │   └── .config/starship.toml
  ├── themes/
  │   └── .config/themes/...
  └── scripts/
      └── .local/bin/theme-switch
  ```
* **Uso diário:**
  ```bash
  cd ~/dotfiles
  stow zsh ghostty zellij starship themes scripts   # aplica todos os symlinks no ~
  stow -D ghostty                                   # remove apenas os symlinks do ghostty
  ```
* **Vantagem:** Editar `~/.zshrc` já edita diretamente o arquivo dentro de `~/dotfiles/` — basta dar `git commit` e `git push`.

> **Segurança ao versionar dotfiles (AI CLIs):** Nunca adicione ao Git pastas com tokens, chaves de API, cookies ou históricos de sessão de `~/.claude/`, `~/.codex/` ou `~/.gemini/`. Versione apenas arquivos declarativos limpos (como `~/.config/nvim`, skills customizadas ou templates sem credenciais) e mantenha um `.gitignore` restritivo no `~/dotfiles`.

### Opção B — Chezmoi *(Mais Poderoso — Templates e Secrets)*
* **Como funciona:** Gerencia um repositório dedicado (`~/.local/share/chezmoi`), suporta variáveis por máquina (ex: trabalho vs. pessoal), criptografia de secrets e scripts automáticos de bootstrap.
* **Instalação:**
  ```bash
  brew install chezmoi
  ```
* **Uso essencial:**
  ```bash
  chezmoi init                           # inicializa repositório
  chezmoi add ~/.zshrc                   # adiciona arquivo ao gerenciamento
  chezmoi add ~/.config/ghostty/config
  chezmoi diff                           # vê diferenças antes de aplicar
  chezmoi apply                          # aplica alterações no sistema
  chezmoi cd                             # abre o repo Git para commit/push
  ```

---

## 2. Exportar Lista de Pacotes (`Brewfile` + `apt` + `mise`)

Para recriar todas as ferramentas em uma instalação limpa do Ubuntu:

```bash
mkdir -p ~/dotfiles/packages

# 1. Exportar todos os pacotes do Homebrew
brew bundle dump --force --file=~/dotfiles/packages/Brewfile

# 2. Exportar extensões instaladas do GNOME
gnome-extensions list --enabled > ~/dotfiles/packages/gnome-extensions.txt

# 3. Exportar extensões do VS Code e Cursor
code --list-extensions > ~/dotfiles/packages/vscode-extensions.txt
cursor --list-extensions > ~/dotfiles/packages/cursor-extensions.txt

# 4. Exportar configuração global do Mise
cp ~/.config/mise/config.toml ~/dotfiles/packages/mise-global.toml 2>/dev/null || true
```

Em uma máquina nova, reinstalar os pacotes do Homebrew vira um único comando:

```bash
brew bundle --file=~/dotfiles/packages/Brewfile
```

---

## 3. Backup e Restauração do GNOME (`dconf`)

Todas as preferências do GNOME (atalhos `Super+1..6`, workspaces fixos, configurações das extensões *Tiling Shell*, *Space Bar*, *Just Perfection*, *Blur my Shell*, tema e fontes) ficam armazenadas no banco `dconf`.

### Salvar Backup (Completo ou Seletivo)

```bash
mkdir -p ~/dotfiles/gnome

# Backup seletivo (recomendado para versionar no Git — limpo e legível)
dconf dump /org/gnome/desktop/wm/keybindings/ > ~/dotfiles/gnome/wm-keybindings.ini
dconf dump /org/gnome/shell/keybindings/ > ~/dotfiles/gnome/shell-keybindings.ini
dconf dump /org/gnome/settings-daemon/plugins/media-keys/ > ~/dotfiles/gnome/custom-keybindings.ini
dconf dump /org/gnome/shell/extensions/ > ~/dotfiles/gnome/extensions-settings.ini

# Backup completo de emergência (antes de testar extensões novas)
dconf dump / > ~/backups/gnome/dconf-full-$(date +%F).ini
```

### Restaurar Backup (Rollback Seguro)

```bash
# Restaurar apenas configurações das extensões
dconf load /org/gnome/shell/extensions/ < ~/dotfiles/gnome/extensions-settings.ini

# Restaurar atalhos
dconf load /org/gnome/desktop/wm/keybindings/ < ~/dotfiles/gnome/wm-keybindings.ini
dconf load /org/gnome/shell/keybindings/ < ~/dotfiles/gnome/shell-keybindings.ini

# Emergência: resetar extensões se alguma causar travamento no GNOME 50
gsettings set org.gnome.shell disable-user-extensions true
```

> **Dica de emergência (TTY):** Se alguma extensão quebrar a interface gráfica após um update do GNOME, pressione `Ctrl + Alt + F3`, faça login no terminal texto e rode `gsettings set org.gnome.shell disable-user-extensions true`, depois volte ao login gráfico (`Ctrl + Alt + F1` ou `sudo reboot`).

---

## 4. Checklist Final de Verificação do Ambiente

Use este checklist conforme for aplicando as fases descritas no [README.md](./README.md):

### Fase 1 — Terminal, Shell e CLIs
- [ ] Homebrew instalado e ativo no `~/.zshrc` (`brew --version`)
- [ ] Nerd Font instalada e visível no `fc-list`
- [ ] Ghostty configurado em `~/.config/ghostty/config` usando Nerd Font + tema escolhido
- [ ] Zsh carregando `zsh-autosuggestions`, `zsh-syntax-highlighting` e `starship`
- [ ] Zellij instalado e configurado com `wl-copy`
- [ ] CLIs instalados e respondendo: `eza`, `bat`, `rg`, `fd`, `fzf`, `zoxide`, `btop`, `lazygit`, `lazydocker`, `yazi`, `wl-copy`
- [ ] `Ctrl + R` abrindo busca fuzzy do `fzf` no histórico

### Fase 2 — Developer Tools
- [ ] Mise instalado e ativo no Zsh (`mise --version`)
- [ ] Runtimes principais instalados via `mise use --global` (ex: Node, Python, Go)
- [ ] Neovim + AstroNvim abrindo sem erros (`/opt/nvim-linux-x86_64/bin` no `PATH` + `:checkhealth`)
- [ ] AI CLIs (`claude`, `agy`, `codex`) funcionando no Ghostty/Zellij
- [ ] VS Code e Cursor com a mesma Nerd Font e tema do terminal
- [ ] `gh auth status` autenticado no GitHub
- [ ] `uv --version` e `docker ps` funcionando sem `sudo`

### Fase 3 — GNOME 50 & Produtividade
- [ ] Backup inicial do `dconf` salvo antes das alterações
- [ ] `Extension Manager` e `GNOME Tweaks` instalados
- [ ] **1** extensão de tiling ativa (*Tiling Shell*, *Forge*, *PaperWM* ou *Tactile*)
- [ ] *Space Bar* e *Just Perfection* ativos (barra limpa e animações rápidas)
- [ ] 6 workspaces fixos e atalhos `Super + 1..6`, `Super + Q`, `Super + Return` funcionando
- [ ] Clipboard manager ativo (*Pano* ou *Clipboard Indicator*)
- [ ] Web Apps essenciais criados (ex: WhatsApp, Gmail, Calendar, Notion)

### Fase 4 — Aparência & Reprodutibilidade
- [ ] Top Bar customizada com **User Themes** (`~/.local/share/themes/custom-bar/gnome-shell/gnome-shell.css`, preto absoluto `#000000` ou cor por tema)
- [ ] Pasta `~/.config/themes/` configurada com pelo menos 2 temas completos (incluindo `gnome-shell-panel.css`)
- [ ] Script `~/.local/bin/theme-switch` testado e funcional (atualizando também a Top Bar)
- [ ] Dotfiles versionados no Git via **GNU Stow** ou **Chezmoi**
- [ ] `Brewfile` e dumps `dconf` salvos no repositório
