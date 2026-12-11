# 03 — Terminal, Shell e Ferramentas CLI Modernas

Esta é a camada responsável pela sensação de velocidade instantânea do Omarchy — e funciona de forma **idêntica** no Ubuntu 26.04. Como você já possui **Ghostty** e **Zsh** instalados, a base principal já está pronta.

---

## 1. Ghostty (Emulador de Terminal)

* **Status na máquina:** Já instalado (`/usr/bin/ghostty`).
* **O que é:** Terminal nativo escrito em Zig com renderização acelerada por GPU, suporte nativo a Wayland, ligaduras, imagens (Kitty graphics protocol — usado pelo Yazi) e baixíssima latência.
* **Arquivo de configuração:** `~/.config/ghostty/config`

### Configuração Recomendada (Estilo Omarchy)

```ini
# ~/.config/ghostty/config

# Tipografia
font-family = JetBrainsMono Nerd Font
font-size = 12
font-feature = +calt
font-feature = +liga

# Tema (alto contraste + fundo preto puro para monitores OLED / prevenção de burn-in)
theme = 12-bit Rainbow
# config-file = ?~/.config/themes/current/ghostty.conf

# Visual limpo sem barra de título pesada
window-decoration = false
window-padding-x = 12
window-padding-y = 10
background-opacity = 0.94
background-blur-radius = 20

# Cursor e conforto
cursor-style = block
cursor-style-blink = false
mouse-hide-while-typing = true
copy-on-select = clipboard
confirm-close-surface = false

# Atalhos úteis (além do Zellij)
keybind = ctrl+shift+r=reload_config

# Abrir cada nova janela do Ghostty diretamente em uma nova sessão do Zellij
command = /home/linuxbrew/.linuxbrew/bin/zellij
```

> **Dica (OLED):** O tema embutido **`12-bit Rainbow`** entrega fundo totalmente escuro com cores de alto contraste — ideal para evitar *burn-in* em telas OLED sem sacrificar legibilidade. Para listar outros temas embutidos no Ghostty, rode `ghostty +list-themes`.

---

## 2. Zellij (Multiplexador de Terminal)

* **O que é:** Alternativa moderna ao `tmux`, escrita em Rust. Permite dividir o terminal em múltiplos painéis, abas e sessões persistentes com barra de atalhos visível (curva de aprendizado muito menor que o `tmux`) e suporte a layouts declarativos em `.kdl`.
* **Equivalente no Omarchy/Omakub:** Usado como multiplexador padrão no Omakub e muito popular no Omarchy.
* **Instalação (via Homebrew — sempre atualizado):**
  ```bash
  brew install zellij
  ```
* **Arquivo de configuração:** `~/.config/zellij/config.kdl`

### Configuração Limpa (`~/.config/zellij/config.kdl`)

```kdl
theme "tokyo-night"
default_layout "compact"
pane_frames false
simplified_ui true
mouse_mode true
copy_command "wl-copy"
session_serialization true

ui {
    pane_frames {
        rounded_corners true
    }
}
```

### Atalhos Principais do Zellij
* `Ctrl + p` → Modo de painéis (`n` novo painel, `d` split abaixo, `r` split à direita, `x` fechar, `f` fullscreen no painel).
* `Ctrl + t` → Modo de abas (`n` nova aba, `r` renomear, `x` fechar).
* `Ctrl + o` → Modo de sessão (`d` detach — mantém processos rodando em segundo plano; `w` alternar entre sessões).
* `Ctrl + s` → Modo de busca/scroll no histórico do painel.
* `Alt + h/j/k/l` (ou setas) → Navegar rapidamente entre painéis sem precisar de prefixo.

### Layouts por Projeto (Produtividade Máxima com AstroNvim + AI CLI)
Você pode criar um layout em `~/.config/zellij/layouts/dev.kdl` para abrir **AstroNvim** + painel de **AI CLI (`claude`, `agy` ou `codex`)** + shell/git em 1 comando (`zellij --layout dev`):

```kdl
layout {
    tab name="code" focus=true {
        pane split_direction="vertical" {
            pane size="65%" command="nvim"
            pane size="35%" split_direction="horizontal" {
                pane name="ai-agent"   // rode aqui: claude, agy ou codex
                pane name="shell"
            }
        }
    }
    tab name="git" {
        pane command="lazygit"
    }
    tab name="ops" {
        pane command="btop"
    }
}
```

---

## 3. Zsh + Plugins Essenciais + Starship

* **Status na máquina:** Zsh já é seu shell padrão (`/usr/bin/zsh`).

### Plugins Recomendados para Zsh (Leves e Rápidos)

Em vez de carregar dezenas de plugins pesados do Oh My Zsh que deixam a abertura do terminal lenta, prefira instalar diretamente os 3 plugins que realmente fazem diferença:

```bash
sudo apt install -y zsh-autosuggestions zsh-syntax-highlighting
```

* **zsh-autosuggestions:** sugere comandos completos em cinza conforme você digita, baseado no seu histórico (aceite com `→` ou `Ctrl + e`).
* **zsh-syntax-highlighting:** destaca comandos válidos em verde e comandos inexistentes/erros de sintaxe em vermelho em tempo real.

### Starship (Prompt Ultra-Rápido)

* **O que é:** Prompt cross-shell escrito em Rust. Mostra diretório atual, branch/status do Git, versões ativas de Node/Python/Go/Rust, tempo de execução de comandos lentos e código de saída de erros — tudo em milissegundos.
* **Instalação:**
  ```bash
  brew install starship
  ```
* **Presets prontos (zero esforço):**
  ```bash
  # Exemplos de presets oficiais limpos:
  starship preset nerd-font-symbols -o ~/.config/starship.toml
  # Ou minimalista:
  starship preset plain-text-symbols -o ~/.config/starship.toml
  # Ou estilo Tokyo Night:
  starship preset tokyo-night -o ~/.config/starship.toml
  ```

---

## 4. Pacote de Ferramentas CLI Modernas

Recomenda-se instalar todas via **Homebrew** (detalhado em [04-developer-tools.md](./04-developer-tools.md)) para obter versões recentes e nomes padronizados (`bat` em vez de `batcat`, `fd` em vez de `fdfind`):

```bash
brew install eza bat ripgrep fd fzf zoxide btop lazygit lazydocker yazi jq
sudo apt install -y wl-clipboard
```

Abaixo está o guia individual de cada ferramenta:

---

### 4.1 `eza` — Substituto Moderno do `ls`
* **O que faz:** Lista arquivos com cores semânticas, ícones de Nerd Font, status do Git integrado e visualização em árvore (`--tree`).
* **Comandos mais usados:**
  ```bash
  eza --icons --group-directories-first            # ls bonito
  eza -la --icons --git --group-directories-first  # ls -la com status Git
  eza --tree --level=2 --icons                     # árvore de 2 níveis
  ```

### 4.2 `bat` — Substituto Moderno do `cat`
* **O que faz:** Exibe arquivos com *syntax highlighting*, numeração de linhas, integração com Git (mostra linhas alteradas na margem) e paginação automática.
* **Nota Ubuntu (`apt` vs `brew`):** Se instalado via `apt`, o binário se chama `batcat`. Via `brew`, já se chama `bat`.
* **Comandos úteis:**
  ```bash
  bat README.md
  bat --theme="TwoDark" src/index.ts
  # Usar bat para colorir páginas de manual (man):
  export MANPAGER="sh -c 'col -bx | bat -l man -p'"
  ```

### 4.3 `ripgrep` (`rg`) — Substituto Ultra-Rápido do `grep`
* **O que faz:** Busca texto recursivamente respeitando automaticamente `.gitignore` (ignora `node_modules`, `.git`, `dist`, `target`), sendo ordens de grandeza mais rápido que `grep`.
* **Também usado por:** Neovim / **AstroNvim** (busca global `Space + f + w`).
* **Comandos úteis:**
  ```bash
  rg "useAuth"                   # busca no projeto inteiro
  rg -i "token" -g "*.ts"        # case-insensitive só em arquivos .ts
  rg --hidden "SECRET"           # inclui arquivos ocultos
  ```

### 4.4 `fd` — Substituto Amigável do `find`
* **O que faz:** Busca arquivos e diretórios com sintaxe intuitiva, cores e respeito automático ao `.gitignore`.
* **Nota Ubuntu (`apt` vs `brew`):** Via `apt`, o binário chama-se `fdfind`. Via `brew`, chama-se `fd`.
* **Comandos úteis:**
  ```bash
  fd config                      # encontra arquivos/pastas com "config" no nome
  fd -e md                       # encontra todos os arquivos .md
  fd -e log -x rm                # encontra .log e apaga cada um
  ```

### 4.5 `fzf` — Buscador Fuzzy Universal
* **O que faz:** Filtro interativo que transforma qualquer lista em busca instantânea. No Zsh, turbina seu histórico e navegação de arquivos.
* **Atalhos automáticos no Zsh (após ativar `source <(fzf --zsh)`):**
  * `Ctrl + R` → Busca fuzzy em todo o seu histórico de comandos.
  * `Ctrl + T` → Busca fuzzy de arquivos para inserir no comando atual.
  * `Alt + C` → Busca fuzzy de diretórios para fazer `cd`.
* **Superpoder combinado com `fd` e `bat`:** preview colorido de arquivos dentro do próprio `fzf`.

### 4.6 `zoxide` — Substituto Inteligente do `cd`
* **O que faz:** Aprende quais diretórios você mais acessa (*frecency*) e permite pular para qualquer projeto de qualquer lugar digitando apenas parte do nome.
* **Uso no dia a dia:**
  ```bash
  z custom            # pula direto para ~/studies-projects/custom_ubuntu
  z finance           # pula para ~/studies-projects/fullstack-finance-app-nextjs
  zi                  # abre seletor interativo com fzf de todos os diretórios visitados
  ```

### 4.7 `btop` — Monitor de Sistema em Tempo Real
* **O que faz:** Substituto visual do `htop`/`top` com gráficos de CPU por núcleo, RAM, discos, rede, processos e suporte a mouse/temas (Catppuccin, Tokyo Night, Kanagawa).
* **Uso:** Rode `btop` no terminal. Aperte `Esc` ou `m` para abrir o menu e trocar o tema/layout; `/` para filtrar processos; `k` para encerrar um processo.

### 4.8 `lazygit` — Interface Terminal Completa para Git
* **O que faz:** Permite fazer stage por linha/hunk, commits, rebase interativo, stash, cherry-pick, resolver conflitos e inspecionar diffs sem decorar flags obscuras — e com velocidade absurda.
* **Atalhos essenciais dentro do `lazygit`:**
  * `Space` → stage/unstage arquivo ou linha
  * `c` → commit
  * `P` / `p` → push / pull
  * `b` → gerenciar branches
  * `a` → stage/unstage tudo
  * `?` → ajuda completa de atalhos

### 4.9 `lazydocker` — Interface Terminal para Docker e Compose
* **O que faz:** Dashboard interativo no terminal para visualizar containers, logs em tempo real, uso de CPU/RAM, volumes, imagens e executar shell/restart com uma tecla.
* **Uso:** Rode `lazydocker` (ou alias `lzd`). Aperte `l` para logs, `r` para reiniciar container, `d` para remover, `e` para abrir shell dentro do container.

### 4.10 `yazi` — Gerenciador de Arquivos no Terminal (com Preview de Imagens)
* **O que faz:** File manager ultrarrápido escrito em Rust com navegação estilo Vim (`h/j/k/l`), preview de código colorido, PDFs e **imagens reais dentro do Ghostty**.
* **Função recomendada para mudar de pasta ao sair (`y`):**
  Adicione a função `y()` no `.zshrc` (abaixo) para que, ao fechar o Yazi com `q`, seu terminal já caia na pasta onde você estava navegando.

---

## 5. Bloco Completo Recomendado para `~/.zshrc`

Adicione este bloco organizado ao seu `~/.zshrc` após instalar o Homebrew e as ferramentas:

```zsh
# --- PATHs e Homebrew (preservando Neovim /opt e AI CLIs em ~/.local/bin) ---
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
export PATH="$HOME/.local/bin:/opt/nvim-linux-x86_64/bin:$PATH"
export EDITOR="nvim"

# --- Histórico robusto do Zsh ---
HISTFILE=~/.zsh_history
HISTSIZE=50000
SAVEHIST=50000
setopt HIST_IGNORE_DUPS HIST_IGNORE_ALL_DUPS HIST_SAVE_NO_DUPS SHARE_HISTORY

# --- Plugins leves do Zsh ---
[[ -f /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh ]] && \
  source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh
[[ -f /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh ]] && \
  source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh

# --- Ferramentas interativas ---
command -v starship >/dev/null && eval "$(starship init zsh)"
command -v zoxide   >/dev/null && eval "$(zoxide init zsh)"
command -v mise     >/dev/null && eval "$(mise activate zsh)"
command -v fzf      >/dev/null && source <(fzf --zsh)

# --- FZF usando fd e bat como preview ---
export FZF_DEFAULT_COMMAND='fd --type f --strip-cwd-prefix --hidden --follow --exclude .git'
export FZF_CTRL_T_COMMAND="$FZF_DEFAULT_COMMAND"
export FZF_CTRL_T_OPTS="--preview 'bat -n --color=always --line-range :300 {}'"
export FZF_ALT_C_COMMAND='fd --type d --strip-cwd-prefix --hidden --follow --exclude .git'
export FZF_ALT_C_OPTS="--preview 'eza --tree --level=2 --icons --color=always {}'"

# --- Aliases modernos ---
alias ls='eza --icons --group-directories-first'
alias ll='eza -la --icons --git --group-directories-first'
alias lt='eza --tree --level=2 --icons'
alias cat='bat --paging=never'
alias lg='lazygit'
alias lzd='lazydocker'
alias v='nvim'
alias cd='z'

# --- Yazi com mudança de diretório ao sair ---
function y() {
  local tmp="$(mktemp -t "yazi-cwd.XXXXXX")" cwd
  yazi "$@" --cwd-file="$tmp"
  if cwd="$(command cat -- "$tmp")" && [ -n "$cwd" ] && [ "$cwd" != "$PWD" ]; then
    builtin cd -- "$cwd"
  fi
  rm -f -- "$tmp"
}
```
