# Plano Mestre de Implementação — Custom Ubuntu (Estilo Omarchy)

Este é o **plano central de execução** do repositório `custom_ubuntu`, dividido em **5 fases progressivas** para transformar o **Ubuntu 26.04.1 LTS (GNOME Shell 50.1 / Wayland — com opção de migração para Hyprland nativo)** em um ambiente de desenvolvimento rápido, *keyboard-first*, visualmente consistente e reprodutível — sem comprometer a estabilidade do sistema de trabalho.

> **Como usar este plano:** Execute uma fase por vez. Cada fase possui um arquivo dedicado de overview e acompanhamento em [`../tasks_custom_ubuntu_x/`](../tasks_custom_ubuntu_x/) e consulta a documentação técnica detalhada nos guias [`../01-*.md` até `../07-*.md`](../README.md).

---

## Visão Geral das Fases

| Fase | Foco | Risco ao Desktop | Overview & Tasks | Documentação Técnica |
| :--- | :--- | :---: | :--- | :--- |
| **Fase 1** | Base de Pacotes, Terminal, Shell e CLIs | Nenhum | [fase-01-terminal-shell-cli.md](../tasks_custom_ubuntu_x/fase-01-terminal-shell-cli.md) | [03-terminal-shell-cli.md](../03-terminal-shell-cli.md), [04-developer-tools.md](../04-developer-tools.md) |
| **Fase 2** | Developer Tools e Editores | Nenhum | [fase-02-developer-tools.md](../tasks_custom_ubuntu_x/fase-02-developer-tools.md) | [04-developer-tools.md](../04-developer-tools.md) |
| **Fase 3** | GNOME 50 Tiling, Atalhos e Produtividade | Baixo *(backup `dconf` antes)* | [fase-03-gnome-produtividade.md](../tasks_custom_ubuntu_x/fase-03-gnome-produtividade.md) | [01-gnome-tiling-workflow.md](../01-gnome-tiling-workflow.md), [05-productivity-system-glue.md](../05-productivity-system-glue.md) |
| **Fase 4** | Aparência Unificada, `theme-switch` e Dotfiles | Baixo | [fase-04-aparencia-dotfiles.md](../tasks_custom_ubuntu_x/fase-04-aparencia-dotfiles.md) | [02-appearance-theming.md](../02-appearance-theming.md), [06-dotfiles-backup-reproducibility.md](../06-dotfiles-backup-reproducibility.md) |
| **Fase 5** | Hyprland Nativo (`LinuxBeginnings/Ubuntu-Hyprland` `26.04`) | Baixo a Médio *(mantém GNOME como fallback)* | [fase-05-hyprland-setup.md](../tasks_custom_ubuntu_x/fase-05-hyprland-setup.md) | [07-hyprland-ubuntu-setup.md](../07-hyprland-ubuntu-setup.md) |

---

## Fase 1 — Base de Pacotes, Terminal, Shell e CLIs

**Objetivo:** Estabelecer a fundação de velocidade no terminal (onde ocorre a maior parte do fluxo de desenvolvimento) sem tocar na interface gráfica do GNOME.

### O que será configurado
1. **Homebrew no Linux (`brew`):** Instalado isoladamente em `/home/linuxbrew/.linuxbrew` para fornecer CLIs modernos sempre atualizados sem conflitar com o `apt`.
2. **Nerd Font (`JetBrainsMono Nerd Font`):** Instalada em `~/.local/share/fonts` para renderizar ícones, ligaduras e glifos corretamente em todo o terminal e prompt.
3. **Ghostty (`~/.config/ghostty/config`):** Já instalado na máquina; configurado com Nerd Font, tema OLED de alto contraste (`12-bit Rainbow`), padding limpo, opacidade/blur suaves, `window-decoration = false` e abertura direta no Zellij.
4. **Zsh + Plugins Leves + Starship (`~/.zshrc` e `~/.config/starship.toml`):**
   * `zsh-autosuggestions` e `zsh-syntax-highlighting` via `apt`.
   * Prompt `starship` configurado com preset minimalista/Nerd Font.
   * Histórico robusto (`50.000` linhas, deduplicado e compartilhado).
5. **Zellij (`~/.config/zellij/config.kdl` + layout `dev.kdl`):** Multiplexador moderno com cópia nativa no Wayland (`wl-copy`) e layout `dev.kdl` pronto para rodar **AstroNvim + painel de AI CLI (`claude`/`agy`/`codex`) + shell/git**.
6. **Stack CLI Moderna + Wayland Clipboard:**
   * `eza`, `bat`, `ripgrep` (`rg`), `fd`, `fzf`, `zoxide`, `btop`, `lazygit`, `lazydocker`, `yazi`, `jq` via `brew`.
   * `wl-clipboard` via `apt` para integração nativa do clipboard no Wayland.
   * Aliases modernos (`ls` → `eza`, `cat` → `bat`, `cd` → `z`, `lg` → `lazygit`, `lzd` → `lazydocker`, função `y` para `yazi`).

### Como deve ser utilizado no dia a dia
* **Navegação instantânea:** Use `z <parte-do-nome>` (ex: `z custom`) para pular direto para qualquer projeto e `zi` para escolher interativamente com `fzf`.
* **Histórico e arquivos sem esforço:** Pressione `Ctrl + R` para busca fuzzy de comandos antigos, `Ctrl + T` para inserir arquivos com preview colorido (`bat`) e `Alt + C` para entrar em diretórios.
* **Multitarefa no terminal:** Rode `zellij` (ou `zellij --layout dev`) para dividir painéis (`Ctrl + p`), criar abas (`Ctrl + t`) e manter sessões ativas em segundo plano (`Ctrl + o` → `d`).
* **Git, Docker e Arquivos sem sair do teclado:** Use `lg` para staging/commits/rebase visual no Git, `lzd` para logs e restart de containers, `y` para navegar em pastas com preview de imagens no Ghostty e `btop` para monitorar CPU/RAM.

---

## Fase 2 — Developer Tools e Editores

**Objetivo:** Padronizar o gerenciamento de runtimes de linguagens e unificar a experiência entre editor de terminal (Neovim) e editores GUI (VS Code / Cursor).

### O que será configurado
1. **Mise (`~/.config/mise/config.toml`):** Instalado e ativado no `~/.zshrc` (`eval "$(mise activate zsh)"`) para gerenciar globalmente e por projeto versões de Node.js, Python, Go, Bun, Ruby, etc., substituindo `nvm`, `pyenv` e `asdf`.
2. **Neovim + AstroNvim (já instalado em `/opt/nvim-linux-x86_64/bin`):** Preservar sua instalação atual do AstroNvim, alinhando packs de linguagem e temas via **AstroCommunity** (`lua/community.lua`) e LSPs/linters via `:Mason` (sem sobrescrever com LazyVim).
3. **AI Coding Agents CLI (`claude`, `agy`, `codex` — já instalados em `~/.local/bin/`):** Integrar os três agentes ao fluxo diário no Ghostty/Zellij (painel dedicado no layout `dev.kdl` + revisão imediata de diffs no `lazygit` + acesso automático aos runtimes do `mise`, `gh`, `rg` e `uv`).
4. **VS Code e Cursor (`settings.json`):** Já instalados na máquina; serão alinhados com a mesma Nerd Font (`JetBrainsMono Nerd Font`), ligaduras ativadas, tema correspondente ao do terminal, minimap desativado e interface limpa. *(Opcional: instalação do Zed).*
5. **Docker Engine (permissões e fluxo):** Garantir usuário no grupo `docker` (sem `sudo`) e uso combinado com `lazydocker`.
6. **GitHub CLI (`gh`) e `uv`:**
   * `gh` instalado via `brew` e autenticado via `gh auth login`.
   * `uv` instalado para gerenciamento ultrarrápido de projetos e virtualenvs Python.

### Como deve ser utilizado no dia a dia
* **Troca automática de versões por projeto:** Ao entrar em um projeto com `mise.toml` (ou `.nvmrc`/`.python-version`), o `mise` troca automaticamente a versão da linguagem sem nenhum comando manual. Para fixar uma versão nova no projeto atual, rode `mise use node@22`.
* **Edição rápida e código no terminal (AstroNvim):** Use `v` (`nvim`) para edições rápidas ou sessões completas — `Space + f + f` busca arquivos, `Space + f + w` busca texto com `ripgrep`, `Space + e` abre o Neo-tree, `Space + g + g` (ou `Space + t + l`) abre o `lazygit` e `Space + f + t` troca o tema.
* **Desenvolvimento assistido por AI CLIs:** No layout `zellij --layout dev`, rode `claude`, `agy` ou `codex` no painel dedicado enquanto acompanha o código no AstroNvim; ao finalizar cada etapa, revise os diffs na aba `git` (`lazygit`) antes do commit.
* **Fluxo GitHub direto do terminal:** Crie PRs com `gh pr create --fill`, teste PRs de colegas com `gh pr checkout <num>` e acompanhe CI com `gh run watch`.
* **Projetos Python sem dor de cabeça:** Use `uv add <pacote>` e `uv run <comando>` sem precisar ativar `venv` manualmente.

---

## Fase 3 — GNOME 50 Tiling, Atalhos e Produtividade

**Objetivo:** Replicar a ergonomia *keyboard-first* e os espaços de trabalho limpos do Hyprland dentro do GNOME Shell 50.1 (Wayland), mantendo 100% da estabilidade nativa do Ubuntu.

### O que será configurado
1. **Backup preventivo do GNOME (`dconf`):** Snapshot salvo em `~/backups/gnome/` antes de qualquer alteração visual ou de extensões.
2. **Ferramentas de gestão do GNOME:** Instalação de `gnome-shell-extension-manager`, `gnome-tweaks` e `dconf-editor`.
3. **Extensões essenciais para GNOME 50:**
   * **Tiling (escolher apenas 1):** *Tiling Shell* (recomendada pela estabilidade e gaps/bordas personalizáveis) ou *Forge* / *PaperWM* / *Tactile*.
   * **Workspaces estilo Waybar:** *Space Bar* (indicadores `1..6` na barra superior).
   * **Limpeza e velocidade:** *Just Perfection* (esconder elementos redundantes + animações em *Fast/Fastest*) e auto-hide da Ubuntu Dock.
   * **Acabamento visual:** *Blur my Shell* (blur sutil no Overview e tela de bloqueio; manter o módulo **Panel** desativado para preservar a cor sólida custom da Top Bar configurada na Fase 4).
4. **Workspaces Fixos + Atalhos `gsettings`:**
   * 6 workspaces fixos (`dynamic-workspaces false`).
   * Liberação de `Super + 1..9` da Dock e mapeamento para alternar (`Super + 1..6`) e mover janelas (`Super + Shift + 1..6`).
   * Atalhos rápidos: `Super + Return` (Ghostty), `Super + Q` (fechar janela), `Super + F` (fullscreen), `Super + M` (maximizar), `Alt + Tab` isolado ao workspace atual.
5. **Launcher + Produtividade do Sistema:**
   * Launcher rápido (`Super + Space`) com *Vicinae*, *Ulauncher* ou *GNOME Overview* acelerado.
   * Clipboard Manager: *Pano* ou *Clipboard Indicator* (`Super + V`).
   * Screenshots & anotações no Wayland: **Flameshot** (`Alt + R` → `/usr/bin/flameshot gui`, config versionada em `~/dotfiles/flameshot/`) + capturador nativo GNOME (`Print`) para screencasts.
   * Web Apps (PWAs) limpos via script `~/.local/bin/webapp-create` (`--app=URL`) para apps web diários (WhatsApp, Gmail, Calendar, Notion).
   * Micro-scripts no Zsh: `proj` (abrir projetos em `~/studies-projects` via `fzf`), `fkill` (matar processos) e `gh-open`.

### Como deve ser utilizado no dia a dia
* **Disciplina de Workspaces Fixos:** Mantenha cada tipo de atividade sempre no mesmo número (ex: `1` Terminal/Zellij, `2` Cursor/VS Code, `3` Navegador/Docs, `4` Comunicação/PWAs, `5` Docker/DB, `6` Notas/Música) e navegue instantaneamente com `Super + 1..6`.
* **Organização de janelas sem mouse:** Encaixe janelas com os atalhos da extensão de tiling escolhida, feche com `Super + Q` e chame o terminal em qualquer tela com `Super + Return`.
* **Apps Web sem poluição de abas:** Abra WhatsApp, Gmail ou Notion pelo launcher (`Super` / `Super + Space`) como janelas isoladas e jogue-as no Workspace 4.
* **Clipboard e Capturas:** Use `Super + V` para recuperar qualquer trecho/imagem copiada recentemente e `Alt + R` (**Flameshot**) para capturar, anotar e copiar/salvar screenshots em segundos (`Print` para screencasts nativos).

---

## Fase 4 — Aparência Unificada, `theme-switch` e Dotfiles

**Objetivo:** Unificar o visual entre todas as camadas (GNOME, GTK, Ghostty, Zellij, Neovim, VS Code/Cursor, `btop` e wallpapers) e tornar todo o ambiente versionado e replicável em qualquer máquina Ubuntu nova.

### O que será configurado
1. **Visual Base do GNOME 50 + Top Bar em Cor Custom (`User Themes`):**
   * `color-scheme 'prefer-dark'`, `accent-color` nativo do GNOME 50, tema GTK3 `adw-gtk3-dark`, ícones `Papirus-Dark` e renderização otimizada da fonte `JetBrainsMono Nerd Font`.
   * Extensão oficial **User Themes** (`gnome-shell-extensions`) carregando o tema mínimo `~/.local/share/themes/custom-bar/gnome-shell/gnome-shell.css` (herdando o `Yaru-dark` e sobrescrevendo `#panel` e `#panel:overview` para **preto absoluto `#000000`** ou qualquer cor hexadecimal por tema).
2. **Biblioteca de Temas (`~/.config/themes/`):**
   * Criação de paletas completas incluindo **`oled-dark`** (padrão para telas OLED: `12-bit Rainbow` no Ghostty, `Hohen-End` no VS Code/Cursor, Top Bar e wallpaper em `#000000`), além de `tokyo-night` e `catppuccin-mocha`, cada uma contendo `ghostty.conf`, `zellij.kdl`, `btop.theme`, `astroui-theme.txt`, `gnome-shell-panel.css`, `vscode-theme.txt`, `gnome-accent.txt` e `wallpaper.svg`.
   * Symlink `~/.config/themes/current` apontando para o tema ativo.
3. **Script `~/.local/bin/theme-switch` (+ função `theme-pick` com `fzf`):**
   * Troca simultaneamente o symlink do tema, wallpaper do GNOME, accent color, cor custom da Top Bar (recarregando `user-theme` instantaneamente no Wayland), Ghostty e tema do VS Code/Cursor.
4. **Versionamento de Dotfiles (GNU Stow ou Chezmoi):**
   * Repositório Git `~/dotfiles` organizando todas as configs (`zsh`, `ghostty`, `zellij`, `starship`, `themes`, `scripts`).
5. **Snapshots de Reprodutibilidade:**
   * Exportação de `Brewfile`, lista de extensões do GNOME/VS Code/Cursor, `mise-global.toml` e dumps seletivos do `dconf` (atalhos e configurações de extensões).

### Como deve ser utilizado no dia a dia
* **Trocar o visual do sistema inteiro em 2 segundos:** Rode `theme-switch catppuccin-mocha` (ou `theme-pick` para escolher interativamente com `fzf`) — a Top Bar, o wallpaper, o accent do GNOME e o VS Code/Cursor atualizam automaticamente (no Ghostty, recarregue com `Ctrl + Shift + R`). Para manter a barra sempre em **preto absoluto (`#000000`)**, basta manter `#000000 !important` no `gnome-shell-panel.css` (ou omitir a sobrescrita por tema).
* **Manter o ambiente sempre sincronizado no Git:** Sempre que ajustar um alias, atalho ou tema, faça `git commit` e `git push` no seu repositório `~/dotfiles` (e atualize o `Brewfile`/dumps `dconf` periodicamente).
* **Reconstrução ou Rollback rápido:** Em uma máquina nova, rode `brew bundle` + `stow` + `dconf load`. Em caso de problema com alguma extensão após update do GNOME, use o comando de emergência `gsettings set org.gnome.shell disable-user-extensions true` via TTY (`Ctrl + Alt + F3`).

---

## Fase 5 — Hyprland Nativo no Ubuntu 26.04 (`LinuxBeginnings/Ubuntu-Hyprland`)

**Objetivo:** Migrar a gestão de janelas e workspaces para o **Hyprland** (Wayland tiling nativo) usando o instalador modular **[LinuxBeginnings/Ubuntu-Hyprland (branch `26.04`)](https://github.com/LinuxBeginnings/Ubuntu-Hyprland/tree/26.04)** + `Hyprland-Dots` (**Quickshell**, Waybar, Rofi, SwayNC, Wallust), mantendo toda a stack de terminal/dev já configurada e o GNOME 50 disponível como fallback na tela de login.

### O que será configurado
1. **Backup Preventivo Pré-Hyprland (`~/backups/pre-hyprland-*/`):** Snapshot do `~/.zshrc`, configs em `~/.config/` (`ghostty`, `zellij`, `flameshot`, `themes`, `mise`, `starship.toml`) e `dconf` antes de executar o instalador.
2. **Instalação via `LinuxBeginnings/Ubuntu-Hyprland` (`-b 26.04`):**
   * Clone manual da branch `26.04` em `~/Ubuntu-Hyprland` e execução de `./install.sh` como usuário padrão (nunca como `sudo`/`root`), com verificação prévia de NVIDIA/`nouveau` se aplicável.
   * Seleção no checklist `whiptail` (ou `--preset`): **Hyprland + Quickshell + `Hyprland-Dots` + GTK Themes + Bluetooth**, mantendo **`zsh`/Oh-My-Zsh desmarcado** (para preservar o `~/.zshrc` atual) e **GDM nativo** (ou SDDM opcional).
3. **Camada de Customização Isolada (`~/.config/hypr/UserConfigs/`):**
   * `01-UserDefaults.conf`: definição de `$term = ghostty`, navegador, gerenciador de arquivos e editor.
   * `UserKeybinds.conf`: alinhamento aos atalhos do fluxo (`Super + Return`, `Super + Space`, `Super + 1..6`, `Super + H/J/K/L`, `Super + Q/F/M`, `Super + V` via `cliphist` e `Alt + R` para Flameshot).
   * `Monitors.conf` e `WindowRules.conf`: configuração de monitores (`hyprctl monitors all`) e regras para Flameshot e PWAs (`WebApp-*` no Workspace 4).
4. **Alinhamento Visual OLED & Versionamento:**
   * Consistência com o perfil **OLED `#000000`** (`nwg-look` com `adw-gtk3-dark` + `Papirus-Dark` + `JetBrainsMono Nerd Font 11`, Waybar/Quickshell escuros e `UserDecorations.conf`).
   * Versionamento de `~/.config/hypr/UserConfigs/` e `ubuntu-hyprland-preset.sh` em `~/dotfiles/hypr/` via GNU Stow.

### Como deve ser utilizado no dia a dia
* **Gestão nativa sem fricção:** Navegue entre os workspaces `1..6` (`Super + 1..6`), mova foco e janelas com `Super + H/J/K/L` e recarregue ajustes instantaneamente com `hyprctl reload`.
* **Fallback e manutenção seguros:** Caso precise voltar ao GNOME, basta selecionar **Ubuntu (GNOME)** na tela de login; para diagnósticos consulte `~/Ubuntu-Hyprland/Install-Logs/` e, se desejar remover, use `./uninstall.sh --dry-run` no repositório clonado.
