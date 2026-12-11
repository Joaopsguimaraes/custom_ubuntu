# 05 — Productivity e "Cola" do Sistema

O que diferencia um desktop bonito de um ambiente realmente produtivo como o Omarchy são as pequenas utilidades integradas ao fluxo diário: histórico de clipboard, screenshots com anotação instantânea, Web Apps limpos (sem distrações do navegador) e menus/scripts de automação.

---

## 1. Clipboard Manager (Histórico de Área de Transferência)

No dia a dia de desenvolvimento, copiar tokens, URLs, comandos e snippets sem perder o item anterior economiza dezenas de alternâncias de janela por dia.

### Opção A — Extensão Pano *(Visual Rico — Estilo Raycast/Omarchy)*
* **O que faz:** Mostra um painel inferior elegante com preview de texto, código com syntax highlight, imagens, cores hexadecimais e links copiados.
* **Instalação:**
  1. Instale as dependências de banco/som no Ubuntu:
     ```bash
     sudo apt install -y gir1.2-gda-5.0 gir1.2-gsound-1.0
     ```
  2. Instale a extensão **Pano - Clipboard Manager** pelo **Extension Manager**.
  3. Atalho sugerido: `Super + V`.

### Opção B — Clipboard Indicator *(Ultra Leve e Sempre Compatível com GNOME 50)*
* **O que faz:** Menu enxuto na barra superior com busca instantânea, histórico configurável, itens fixados (*favorites*) e modo privado.
* **Por que escolher esta se o Pano der erro no GNOME 50:** Quase nunca quebra em atualizações do GNOME e consome praticamente zero memória.

### Ferramenta CLI para Clipboard no Wayland (`wl-clipboard`)
* Substitui o antigo `xclip` (que não funciona em Wayland puro):
  ```bash
  sudo apt install -y wl-clipboard

  # Exemplos úteis no terminal:
  cat ~/.ssh/id_ed25519.pub | wl-copy    # copia conteúdo direto para o clipboard
  wl-paste > rascunho.txt                # cola o clipboard em um arquivo
  ```
* Também é usada automaticamente pelo **Neovim**, **Zellij** e **Ghostty** para copiar/colar de forma transparente.

---

## 2. Screenshots e Anotações Rápidas

No Omarchy, você captura uma região, coloca uma seta/destaque/blur em dados sensíveis e já tem a imagem no clipboard em 3 segundos.

### Fluxo Core no Ubuntu 26.04 (Wayland + GNOME 50)

1. **Ferramenta principal — Flameshot (`Alt + R`):**
   * Ferramenta core do dia a dia para capturar região, desenhar setas/retângulos/texto, aplicar blur/pixelate em dados sensíveis, copiar para o clipboard e salvar automaticamente em `~/Pictures`.
   * **Instalação:**
     ```bash
     sudo apt install -y flameshot
     ```
   * **Atalho personalizado no GNOME (`Alt + R`):**
     Em **Configurações → Teclado → Ver e personalizar atalhos → Atalhos personalizados** (já salvo em `~/dotfiles/gnome/custom-keybindings.ini`):
     * **Nome:** `Flameshot Screenshot`
     * **Comando:** `/usr/bin/flameshot gui`
     * **Atalho:** `Alt + R` (`<Alt>r`)
   * **Configuração versionada (`~/.config/flameshot/flameshot.ini` via `stow flameshot`):**
     * `startupLaunch=true`, `saveAfterCopy=true`, `saveAsFileExtension=jpeg`, `savePath=~/Pictures`, `allowMultipleGuiInstances=true`, `showSelectionGeometry=3`.
   * *(No GNOME Wayland, na primeira execução do `/usr/bin/flameshot gui`, confirme a permissão no portal de captura de tela do GNOME.)*
2. **Complementos opcionais:**
   * **Captura/gravação nativa do GNOME (`Print`):** útil principalmente para **gravação de tela em vídeo (screencast)** nativa no Wayland.
   * **Gradia** (opcional, GTK4/libadwaita via Flatpak — adiciona padding/fundo gradiente para apresentações):
     ```bash
     sudo apt install -y flatpak
     flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
     flatpak install -y flathub be.alexandervanhee.gradia
     ```

---

## 3. Web Apps (PWAs Limpos — Marca Registrada do Omarchy/Omakub)

No Omarchy, ferramentas web como **WhatsApp, Gmail, Google Calendar, Notion, ChatGPT, Figma e YouTube** rodam em janelas dedicadas **sem abas, sem barra de endereço e com ícone próprio** — facilitando jogá-las no Workspace 4 ou 6 sem se misturarem com 30 abas de documentação.

### Como Criar Web Apps no Ubuntu (Modo Manual Limpo com `.desktop`)

Qualquer navegador baseado em Chromium (Chrome, Brave, Chromium) suporta o flag `--app=URL`.

Crie uma pequena função ou script `~/.local/bin/webapp-create`:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Uso: webapp-create "WhatsApp" "https://web.whatsapp.com" "whatsapp"
APP_NAME="${1:?Informe o nome do app}"
APP_URL="${2:?Informe a URL}"
ICON_NAME="${3:-web-browser}"
BROWSER="${BROWSER_BIN:-google-chrome}" # ou chromium / brave-browser

SLUG="$(echo "$APP_NAME" | tr '[:upper:] ' '[:lower:]-')"
DESKTOP_FILE="$HOME/.local/share/applications/webapp-${SLUG}.desktop"

mkdir -p "$HOME/.local/share/applications"

cat > "$DESKTOP_FILE" <<EOF
[Desktop Entry]
Version=1.0
Name=$APP_NAME
Comment=Web App para $APP_NAME
Exec=$BROWSER --app=$APP_URL --class=WebApp-$SLUG
Icon=$ICON_NAME
Terminal=false
Type=Application
Categories=Network;WebApp;
StartupWMClass=WebApp-$SLUG
EOF

chmod +x "$DESKTOP_FILE"
update-desktop-database "$HOME/.local/share/applications" 2>/dev/null || true
echo "Web App criado: $DESKTOP_FILE"
```

Depois de criado, basta apertar `Super` (ou `Super + Space`), digitar `WhatsApp` e abrir como aplicativo nativo!

### Alternativa GUI
* **WebApp Manager** (do Linux Mint — pacote `.deb` compatível com Ubuntu) oferece uma interface gráfica simples para criar/remover esses arquivos `.desktop` e baixar favicons automaticamente.

---

## 4. Notas, Documentação e Foco

* **Obsidian** (Markdown local, atalhos rápidos, suporta temas Catppuccin/Tokyo Night e sincronização via Git).
  * Instalação via Flatpak: `flatpak install -y flathub md.obsidian.Obsidian`
* **Typora** ou **Zettlr** — editores Markdown minimalistas (Typora é destaque no Omakub/Omarchy).
* **Espanso** *(Text Expander multiplataforma com suporte a Wayland)* — expande abreviações como `:email`, `:date`, `:shrug` em qualquer aplicativo:
  * Muito semelhante ao `.XCompose` / snippets rápidos do Omarchy.

---

## 5. Micro-Scripts de Produtividade no Terminal (`~/.local/bin/`)

O Omarchy brilha nos pequenos scripts que ligam suas ferramentas. Alguns exemplos úteis para adicionar ao seu `~/.zshrc` ou `~/.local/bin/`:

### Abrir qualquer projeto do `~/studies-projects` em 2 segundos (`proj`)

```zsh
# Adicione no ~/.zshrc
proj() {
  local dir
  dir=$(fd --type d --max-depth 2 . ~/studies-projects | fzf --prompt="Projeto > " --preview 'eza --tree --level=2 --icons {}')
  if [[ -n "$dir" ]]; then
    cd "$dir"
    echo "Entrou em: $dir"
  fi
}
```

### Matar processos travados visualmente com `fzf` (`fkill`)

```zsh
fkill() {
  local pid
  pid=$(ps -ef | sed 1d | fzf -m --prompt="Matar processo > " | awk '{print $2}')
  if [[ -n "$pid" ]]; then
    echo "$pid" | xargs kill -${1:-9}
  fi
}
```

### Abrir rapidamente repositórios do seu GitHub (`gh-open`)

```zsh
gh-open() {
  local repo
  repo=$(gh repo list --limit 100 --json nameWithOwner -q '.[].nameWithOwner' | fzf --prompt="GitHub Repo > ")
  [[ -n "$repo" ]] && gh repo view --web "$repo"
}
```

### Gerenciar Wi-Fi e Bluetooth pelo Terminal (Estilo Omarchy)
* **Wi-Fi rápido:** `nmtui` (já vem instalado no Ubuntu via NetworkManager).
* **Bluetooth TUI:** `bluetui` (disponível via `cargo install bluetui` ou binário release) ou `bluetoothctl`.
* **Áudio TUI:** `wiremix` ou `pulsemixer` (`sudo apt install -y pulsemixer`).
