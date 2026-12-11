# 04 — Developer Tools (Stack Idêntica ao Omarchy)

Enquanto no Arch o Omarchy usa `pacman`/AUR para manter ferramentas dev sempre atualizadas, no Ubuntu combinamos **`apt`** (base do sistema) + **Homebrew no Linux** (CLIs modernos) + **Mise** (runtimes e linguagens) + **Flatpak** (apps GUI opcionais). O resultado é o mesmo dinamismo do Arch sem jamais comprometer as bibliotecas do Ubuntu.

---

## 1. Homebrew no Linux (`brew`)

* **Por que usar no Ubuntu:** O `apt` prioriza estabilidade do sistema operacional, mantendo versões mais antigas de ferramentas como `neovim`, `zellij`, `lazygit`, `yazi` e `starship`. O Homebrew instala tudo isolado em `/home/linuxbrew/.linuxbrew` — sempre na última versão estável e sem `sudo`.
* **Pré-requisitos e Instalação:**
  ```bash
  sudo apt update
  sudo apt install -y build-essential procps curl file git

  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```
* **Ativar no Zsh:**
  ```bash
  echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> ~/.zshrc
  eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
  ```
* **Comandos do dia a dia:**
  ```bash
  brew install <pacote>          # instalar CLI
  brew update && brew upgrade    # atualizar todos os CLIs de uma vez
  brew bundle dump --file=~/Brewfile  # exportar lista para reprodutibilidade
  ```

---

## 2. Mise (`mise-en-place`) — Gerenciador Único de Runtimes

* **Equivalente no Omarchy:** É literalmente a ferramenta oficial usada pelo Omarchy para gerenciar linguagens e ferramentas por projeto.
* **O que substitui:** `nvm`, `fnm`, `pyenv`, `rbenv`, `gvm`, `sdkman`, `asdf` — tudo em um único binário escrito em Rust, muito mais rápido e sem poluir o startup do shell.
* **Instalação:**
  ```bash
  curl https://mise.run | sh
  # Ou via brew: brew install mise
  ```
* **Ativação no `~/.zshrc`:**
  ```zsh
  eval "$(mise activate zsh)"
  ```

### Uso Prático no Dia a Dia

```bash
# Instalar versões globais (padrão da máquina)
mise use --global node@lts
mise use --global python@3.13
mise use --global go@latest
mise use --global bun@latest

# Fixar versão específica DENTRO de um projeto (cria arquivo mise.toml)
cd ~/studies-projects/fullstack-finance-app-nextjs
mise use node@22

# Ver o que está ativo no diretório atual
mise ls --current

# Compatibilidade automática: o Mise também lê .nvmrc, .node-version, .python-version e .tool-versions!
```

### Exemplo de `mise.toml` em um Projeto (com Tasks e Env Vars)

Além de versões de linguagem, o Mise também substitui `Makefile` simples e `.env` de projeto:

```toml
[tools]
node = "22"
pnpm = "latest"

[env]
NODE_ENV = "development"

[tasks.dev]
description = "Sobe servidor de desenvolvimento"
run = "pnpm dev"
```

Rode com `mise run dev`.

---

## 3. Neovim + AstroNvim *(Já Instalado)*

* **Status na máquina:** Binário do **Neovim** já instalado em `/opt/nvim-linux-x86_64/bin` (exportado no `~/.zshrc`) usando a distribuição **AstroNvim**.
* **O que é:** **AstroNvim** é uma distribuição modular do Neovim (excelente alternativa ao LazyVim usado no Omarchy), equipada com LSP via Mason, Treesitter, Neo-tree, Telescope/Snacks, integração com `lazygit` e o ecossistema **AstroCommunity** para instalar packs de linguagens e temas em 1 linha.
* **Cuidado importante:** **Não** instale outro `neovim` por cima nem clone starters de outras distros em `~/.config/nvim` sem backup — mantenha seu binário em `/opt/nvim-linux-x86_64/bin` (ou migre conscientemente apenas se quiser padronizar updates via `brew`).
* **Packs de linguagem e temas no AstroNvim (`lua/community.lua`):**
  * Use o **AstroCommunity** para habilitar stacks completas (TypeScript/Next.js, Python, Go, Docker, Tailwind, JSON) e temas sincronizados com o sistema (`catppuccin`, `tokyonight`, `kanagawa`):
    ```lua
    -- Exemplo em ~/.config/nvim/lua/community.lua
    return {
      "AstroNvim/astrocommunity",
      { import = "astrocommunity.colorscheme.tokyonight-nvim" },
      { import = "astrocommunity.colorscheme.catppuccin" },
      { import = "astrocommunity.pack.typescript" },
      { import = "astrocommunity.pack.python" },
      { import = "astrocommunity.pack.tailwindcss" },
    }
    ```
  * Rode `:Mason` dentro do `nvim` para gerenciar LSPs, linters e formatters (`eslint`, `prettier`, `ruff`, `pyright`, `gopls`) e `:AstroUpdate` para atualizar o AstroNvim e plugins.
* **Atalhos fundamentais do AstroNvim (`<Space>` é a tecla Leader):**
  * `Space + f + f` → Buscar arquivo no projeto
  * `Space + f + w` → Buscar texto em todo o projeto (usa `ripgrep`)
  * `Space + e` → Abrir/fechar árvore de arquivos (Neo-tree)
  * `Space + g + g` (ou `Space + t + l`) → Abrir `lazygit` flutuante dentro do Neovim
  * `Space + l + a` → Code Actions (LSP quick fix, imports)
  * `g + d` → Ir para definição
  * `Space + f + t` → Trocar colorscheme com preview ao vivo

---

## 3.1 AI Coding Agents CLI (`claude`, `agy`, `codex`) *(Já Instalados)*

Assim como o Omarchy trata agentes de IA no terminal como parte central do fluxo de engenharia, você já possui os três principais agentes instalados em `~/.local/bin/`:

| Agente | Comando | Localização Detectada | Uso Principal no Fluxo |
| :--- | :--- | :--- | :--- |
| **Claude Code** | `claude` | `~/.local/bin/claude` | Refatorações profundas, arquitetura, debugging e PRs no terminal |
| **Antigravity CLI** | `agy` | `~/.local/bin/agy` | Fluxo agêntico integrado com skills, workflows e subagentes |
| **Codex CLI** | `codex` | `~/.local/bin/codex` | Geração rápida, revisões pontuais e automação de tarefas de código |

### Como Integrar os AI CLIs ao Seu Workflow Estilo Omarchy
1. **Painel Dedicado no Zellij (`zellij --layout dev`):**
   * Mantenha o **AstroNvim** à esquerda (`65%`) e o painel `ai-agent` à direita (`35%`) rodando `claude`, `agy` ou `codex`. Assim você acompanha as edições em tempo real sem sair do Ghostty.
2. **Revisão Instantânea com `lazygit` (`lg`):**
   * Sempre que um agente terminar uma tarefa, alterne para a aba `git` do Zellij (ou `Space + g + g` no AstroNvim) para revisar o diff linha a linha, fazer stage parcial ou reverter trechos com segurança.
3. **Alinhamento de `PATH` e Runtimes (`mise` + `uv` + `gh`):**
   * Garanta `~/.local/bin` antes no `PATH` do `~/.zshrc` para que os agentes sempre encontrem as versões corretas de Node/Python ativadas pelo `mise` e consigam executar `gh`, `rg`, `fd` e `uv` diretamente.
4. **Segurança no Versionamento (Dotfiles):**
   * **Nunca** versione tokens, históricos privados ou credenciais de `~/.claude`, `~/.codex` ou `~/.gemini` no Git — versionar apenas configurações declarativas/skills públicas quando desejar.

---

## 4. Editores GUI: VS Code, Cursor e Zed

* **Status na máquina:** **VS Code** (`/usr/bin/code`) e **Cursor** (`/usr/bin/cursor`) já estão instalados.
* **Como integrá-los à estética e velocidade do Omarchy:**
  1. **Mesma fonte e tema OLED de alto contraste** em `~/.config/Code/User/settings.json` e `~/.config/Cursor/User/settings.json`:
     ```json
     {
       "editor.fontFamily": "'JetBrainsMono Nerd Font', monospace",
       "editor.fontLigatures": true,
       "editor.fontSize": 14,
       "terminal.integrated.fontFamily": "'JetBrainsMono Nerd Font'",
       "workbench.colorTheme": "Hohen-End",
       "window.titleBarStyle": "custom",
       "editor.minimap.enabled": false,
       "breadcrumbs.enabled": false,
       "editor.cursorSmoothCaretAnimation": "on"
     }
     ```
  2. **Extensão de tema OLED (`Hohen-End`):** Instale **`lucassiqueira.hohen-end-dark-theme`** (*"High contrast theme with black background, very nice for oled screens. Based on monokai + Pitch black"*) tanto no **VS Code** quanto no **Cursor** para manter o mesmo visual totalmente escuro e de alto contraste do Ghostty (`12-bit Rainbow`):
     ```bash
     # VS Code (disponível no VS Code Marketplace)
     code --install-extension lucassiqueira.hohen-end-dark-theme

     # Cursor (como o Open VSX não hospeda essa extensão, instale a partir do .vsix salvo nos dotfiles)
     cursor --install-extension ~/dotfiles/packages/vsix/lucassiqueira.hohen-end-dark-theme-1.1.2.vsix
     ```
     *(Opcionalmente, mantenha também *Tokyo Night* e *Catppuccin for VSCode* instalados se quiser alternar paletas com o `theme-switch` do guia 02.)*
  3. **Opcional — Zed Editor:** Editor escrito em Rust, acelerado por GPU, abertura instantânea (ótimo meio-termo entre Neovim e VS Code):
     ```bash
     curl -f https://zed.dev/install.sh | sh
     ```

---

## 5. Docker Engine + Docker Compose + `lazydocker`

* **Status na máquina:** `docker` já está instalado (`/usr/bin/docker`).
* **Boas práticas para manter a leveza estilo Omarchy:**
  * Prefira o **Docker Engine nativo** + plugin `docker compose` (evite Docker Desktop no Linux, pois roda uma VM extra consumindo RAM ociosa).
  * Garanta que seu usuário esteja no grupo `docker` para rodar comandos sem `sudo`:
    ```bash
    sudo usermod -aG docker "$USER"
    # Faça logout/login ou rode: newgrp docker
    ```
  * Use **`lazydocker`** (`lzd`) no Ghostty para inspecionar logs, reiniciar serviços do Compose e limpar imagens sem precisar de interface pesada.

---

## 6. GitHub CLI (`gh`)

* **O que faz:** Permite criar repositórios, abrir/revisar Pull Requests, checar pipelines do GitHub Actions e clonar repos direto do terminal — sem tirar a mão do teclado.
* **Instalação e Autenticação:**
  ```bash
  brew install gh
  gh auth login
  ```
* **Comandos de alta produtividade:**
  ```bash
  gh repo clone usuario/repo     # clona usando sua auth configurada
  gh pr create --fill            # cria PR preenchido a partir dos commits
  gh pr checkout 42              # baixa a branch da PR #42 para testar local
  gh pr status                   # resumo das suas PRs e revisões pendentes
  gh run watch                   # acompanha o CI/CD ao vivo no terminal
  ```

---

## 7. `uv` (Ecossistema Python Ultra-Rápido em Rust)

* **O que faz:** Substitui `pip`, `pip-tools`, `venv`, `virtualenv` e `poetry` sendo de 10x a 100x mais rápido. Também presente na stack padrão do Omarchy.
* **Instalação:**
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  # Ou via brew: brew install uv
  ```
* **Uso essencial:**
  ```bash
  uv init meu-projeto            # cria projeto Python moderno com pyproject.toml
  uv add fastapi pydantic        # instala dependências e gera uv.lock
  uv run pytest                  # executa no virtualenv automático sem ativar nada
  uvx ruff check .               # roda ferramentas CLI Python isoladas (tipo npx)
  ```

---

## 8. Bancos de Dados e APIs no Terminal ou Leves

Para manter o consumo de memória baixo e o fluxo rápido:

* **HTTP / APIs:**
  * **Bruno** (open-source, salva collections em arquivos locais no Git — muito mais leve que Postman) ou **xh** (`brew install xh`, substituto colorido do `curl`).
* **Bancos de Dados:**
  * **pgcli** / **mycli** (clientes SQL no terminal com autocomplete) ou **Beekeeper Studio** / **DBeaver** (GUI) ou **Lazysql** (`brew install lazysql`, TUI estilo LazyGit para PostgreSQL/MySQL/SQLite).
