# 02 — Appearance, Fontes e Sincronização de Temas

O Omarchy chama atenção não por efeitos exagerados, mas por **consistência visual total**: mesma família de fonte, mesma paleta de cores em todo lugar (terminal, barra, bordas, GTK, Neovim, VS Code/Cursor) e troca de tema com um único comando.

---

## 1. Tipografia: Nerd Fonts

Ferramentas como **Starship**, **eza**, **AstroNvim**, **Yazi** e **btop** dependem de glifos extras presentes nas **Nerd Fonts**. Sem elas, ícones aparecem como quadrados quebrados (`□`).

### Fontes Recomendadas
* **JetBrainsMono Nerd Font** — excelente legibilidade, ligaduras limpas (padrão muito amado em setups dev).
* **CaskaydiaMono Nerd Font** (Cascadia Code) — padrão do Omakub/Omarchy, traço moderno e suave.
* **GeistMono Nerd Font** ou **Iosevka Nerd Font** — ótimas alternativas minimalistas/condensadas.

### Instalação Limpa no Ubuntu

```bash
mkdir -p ~/.local/share/fonts

# Exemplo com JetBrainsMono Nerd Font (substitua por CascadiaMono se preferir)
curl -fLo /tmp/JetBrainsMono.tar.xz \
  https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.tar.xz

mkdir -p ~/.local/share/fonts/JetBrainsMono
tar -xf /tmp/JetBrainsMono.tar.xz -C ~/.local/share/fonts/JetBrainsMono
rm /tmp/JetBrainsMono.tar.xz

# Atualizar cache de fontes do sistema
fc-cache -fv

# Verificar instalação
fc-list | grep -i "JetBrainsMono" | head -n 5
```

### Aplicar Fontes no GNOME (Interface + Monospace)

```bash
# Fonte monospace padrão do sistema
gsettings set org.gnome.desktop.interface monospace-font-name 'JetBrainsMono Nerd Font 11'

# Opcional: melhorar renderização de fontes em telas HiDPI/FullHD
gsettings set org.gnome.desktop.interface font-antialiasing 'rgba'
gsettings set org.gnome.desktop.interface font-hinting 'slight'
```

---

## 2. Paletas de Cores Consistentes (Foco OLED — Alto Contraste & Preto Absoluto)

> **Nota para Monitores OLED (Prevenção de Burn-in):** Em telas OLED, pixels em **preto absoluto (`#000000`)** ficam fisicamente desligados, reduzindo drasticamente o risco de retenção de imagem (*burn-in*) em barras fixas, terminais e editores abertos por horas. Por isso, a configuração ativa deste ambiente prioriza **temas totalmente escuros com alto contraste**:
> * **Ghostty:** `12-bit Rainbow` (tema embutido de alto contraste com fundo preto puro).
> * **VS Code & Cursor:** `Hohen-End` (extensão `lucassiqueira.hohen-end-dark-theme`, baseado em Monokai + *Pitch Black* para OLED).
> * **GNOME Top Bar & Wallpaper:** Preto absoluto `#000000` via `custom-bar` (*User Themes*) + preset `oled-dark`.

Escolha **2 ou 3 paletas oficiais** (mantendo `oled-dark` como padrão para telas OLED e outras como fallback):

| Paleta | Estilo | Ideal para |
| :--- | :--- | :--- |
| **OLED High Contrast (`12-bit Rainbow` + `Hohen-End`)** *(Ativo)* | Preto absoluto (`#000000`) com sintaxe de alto contraste | **Monitores OLED** (prevenção de burn-in + máxima legibilidade) |
| **Catppuccin Mocha** | Escuro suave, pastel aconchegante | Uso prolongado dia/noite (maior suporte de ecossistema) |
| **Tokyo Night** | Azul-noite vibrante com acentos ciano/roxo | Estética moderna estilo Omarchy/Hyprland |
| **Kanagawa (Wave)** | Inspirado em gravura japonesa, baixo cansaço visual | Longas sessões de leitura de código |
| **Gruvbox Dark** | Quente, retrô, alto contraste sem cansar | Quem prefere tons terrosos/âmbar |
| **Rosé Pine** | Sofisticado, roxo/rosa dessaturado | Minimalismo elegante |
| **Catppuccin Latte** *(Light)* | Claro suave de baixo brilho | Ambientes muito iluminados / luz solar direta |

---

## 3. Aparência do GNOME (GTK4 / libadwaita / GTK3)

No GNOME 50, a maioria dos apps modernos usa **GTK4 + libadwaita**, enquanto alguns apps mais antigos usam **GTK3**.

### Modo Escuro e Accent Color Nativo (GNOME 50)

O GNOME 50 possui suporte nativo a **accent colors** sem precisar de hacks pesados:

```bash
# Ativar modo escuro global
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'

# Escolher cor de destaque nativa do GNOME:
# Opções: 'blue', 'teal', 'green', 'yellow', 'orange', 'red', 'pink', 'purple', 'slate'
gsettings set org.gnome.desktop.interface accent-color 'blue'
```

### Tema GTK3 + Ícones + Cursor
1. **adw-gtk3** — faz aplicativos GTK3 antigos parecerem nativos do libadwaita/GNOME 50:
   ```bash
   sudo apt install -y adw-gtk3-theme || true
   ```
   *(Caso não exista no apt, baixe a release em [github.com/lassekongo83/adw-gtk3](https://github.com/lassekongo83/adw-gtk3) e extraia em `~/.local/share/themes/`.)*
2. **Ícones:** **Papirus-Dark** (`sudo apt install -y papirus-icon-theme`) ou **Tela Circle**.
3. **Cursor:** **Bibata Modern Classic** (muito limpo e minimalista).
4. **Habilitar temas de usuário no GNOME Shell:** Instale a extensão **User Themes** pelo *Extension Manager* se quiser customizar também o estilo da Top Bar via CSS.

### Aplicar via `gsettings`

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'adw-gtk3-dark'
gsettings set org.gnome.desktop.interface icon-theme 'Papirus-Dark'
```

---

## 3.1 Personalização da Top Bar do Ubuntu (Preto Absoluto `#000000` e Cores Custom)

Por padrão no Ubuntu 26.04, o tema do GNOME Shell (`Yaru-dark`) força a barra superior para cinza-chumbo (`#131313 !important` em `/usr/share/gnome-shell/theme/Yaru-dark/gnome-shell.css`). A forma mais estável, leve e integrável ao `theme-switch` para aplicar **preto absoluto (`#000000`)** ou qualquer cor hexadecimal é usar a extensão oficial **User Themes** com um CSS mínimo que herda todo o resto do Yaru.

### Passo 1 — Instalar e Ativar a Extensão Oficial `User Themes`

```bash
sudo apt install -y gnome-shell-extensions
gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com
```

*(Se você usa **Blur my Shell**, desative o módulo **Panel** dentro dele para não sobrescrever a cor sólida.)*

### Passo 2 — Criar o Tema Mínimo `custom-bar`

Crie `~/.local/share/themes/custom-bar/gnome-shell/gnome-shell.css`:

```bash
mkdir -p ~/.local/share/themes/custom-bar/gnome-shell
cat > ~/.local/share/themes/custom-bar/gnome-shell/gnome-shell.css <<'EOF'
@import url("file:///usr/share/gnome-shell/theme/Yaru-dark/gnome-shell.css");

/* Cor padrão: preto absoluto (#000000) */
#panel,
#panel:overview {
  background-color: #000000 !important;
  border-bottom: 1px solid #161616;
}

#panel .panel-button {
  color: #ffffff;
}

/* Opcional: sobrescreve dinamicamente via symlink do theme-switch */
@import url("file:///home/joao-victor-guimaraes/.config/themes/current/gnome-shell-panel.css");
EOF
```

> **Dica:** Se quiser manter a barra **sempre em preto absoluto (`#000000`)** independentemente do tema, basta deixar o arquivo `gnome-shell-panel.css` vazio ou omitir a última linha `@import`. Se quiser que cada paleta mude a cor da barra (ex: `#1a1b26` no Tokyo Night ou `#000000` no modo OLED), coloque a regra `#panel, #panel:overview { background-color: <HEX> !important; }` dentro de cada `~/.config/themes/<tema>/gnome-shell-panel.css`.

### Passo 3 — Aplicar e Recarregar no Wayland (Sem Reiniciar o GNOME)

```bash
gsettings set org.gnome.shell.extensions.user-theme name 'custom-bar'
```

Sempre que editar o CSS no Wayland, recarregue a barra instantaneamente alternando o valor do `user-theme`:

```bash
gsettings set org.gnome.shell.extensions.user-theme name ''
gsettings set org.gnome.shell.extensions.user-theme name 'custom-bar'
```

---

## 4. Wallpapers Minimalistas de Alta Resolução

O visual limpo do Omarchy depende muito de wallpapers minimalistas que combinem com a paleta ativa:

* Crie uma pasta organizada por tema:
  ```bash
  mkdir -p ~/Pictures/Wallpapers/{catppuccin-mocha,tokyo-night,kanagawa,gruvbox}
  ```
* Repositórios curados com wallpapers por paleta:
  * Catppuccin: [github.com/zhichaoh/catppuccin-wallpapers](https://github.com/zhichaoh/catppuccin-wallpapers)
  * Tokyo Night / Kanagawa / Gruvbox: coleções de dotfiles comunitários ou [wallhaven.cc](https://wallhaven.cc) (filtrando por minimalismo e resolução da sua tela).

---

## 5. Sincronização de Temas (Script `theme-switch` Estilo Omarchy)

Em vez de alterar 6 aplicativos manualmente quando quiser mudar o visual, crie um script simples em `~/.local/bin/theme-switch` que atualiza tudo de uma vez — exatamente a mesma arquitetura usada pelo Omarchy.

### Estrutura de Diretórios Sugerida

```text
~/.config/themes/
├── current -> ~/.config/themes/oled-dark     # symlink do tema ativo
├── oled-dark/                                # padrão OLED (preto absoluto + alto contraste)
│   ├── ghostty.conf            # theme = 12-bit Rainbow
│   ├── zellij.kdl              # theme "default" (herda paleta do Ghostty)
│   ├── btop.theme              # TTY
│   ├── astroui-theme.txt       # astrodark
│   ├── gnome-shell-panel.css   # #panel, #panel:overview { background-color: #000000 !important; }
│   ├── vscode-theme.txt        # Hohen-End
│   ├── gnome-accent.txt        # slate
│   └── wallpaper.svg           # preto puro #000000
├── tokyo-night/
│   ├── ghostty.conf
│   ├── zellij.kdl
│   ├── btop.theme
│   ├── astroui-theme.txt       # ex: tokyonight-night (lido pelo AstroNvim em astroui.lua)
│   ├── gnome-shell-panel.css   # ex: #panel, #panel:overview { background-color: #000000 !important; }
│   ├── vscode-theme.txt        # ex: Tokyo Night
│   ├── gnome-accent.txt        # ex: blue
│   └── wallpaper.svg
└── catppuccin-mocha/
    ├── ghostty.conf
    ├── zellij.kdl
    ├── btop.theme
    ├── astroui-theme.txt       # ex: catppuccin-mocha (lido pelo AstroNvim em astroui.lua)
    ├── gnome-shell-panel.css   # ex: #panel, #panel:overview { background-color: #11111b !important; }
    ├── vscode-theme.txt        # ex: Catppuccin Mocha
    ├── gnome-accent.txt        # ex: purple
    └── wallpaper.svg
```

### Exemplo do Script `~/.local/bin/theme-switch`

```bash
#!/usr/bin/env bash
set -euo pipefail

THEME_NAME="${1:-}"
THEMES_DIR="$HOME/.config/themes"
TARGET_DIR="$THEMES_DIR/$THEME_NAME"

if [[ -z "$THEME_NAME" || ! -d "$TARGET_DIR" ]]; then
  echo "Uso: theme-switch <tema>"
  echo "Temas disponíveis:"
  ls -1 "$THEMES_DIR" | grep -v '^current$'
  exit 1
fi

# 1. Atualiza symlink principal
ln -sfn "$TARGET_DIR" "$THEMES_DIR/current"

# 2. Atualiza wallpaper no GNOME (light e dark)
if [[ -f "$TARGET_DIR/wallpaper.jpg" ]]; then
  WP_URI="file://$TARGET_DIR/wallpaper.jpg"
  gsettings set org.gnome.desktop.background picture-uri "$WP_URI"
  gsettings set org.gnome.desktop.background picture-uri-dark "$WP_URI"
fi

# 3. Atualiza accent color do GNOME 50 e recarrega cor custom da Top Bar (User Themes)
if [[ -f "$TARGET_DIR/gnome-accent.txt" ]]; then
  ACCENT="$(cat "$TARGET_DIR/gnome-accent.txt")"
  gsettings set org.gnome.desktop.interface accent-color "$ACCENT"
fi

if gsettings writable org.gnome.shell.extensions.user-theme name >/dev/null 2>&1; then
  gsettings set org.gnome.shell.extensions.user-theme name ''
  gsettings set org.gnome.shell.extensions.user-theme name 'custom-bar'
fi

# 4. Atualiza tema no VS Code e Cursor (usando jq, se instalado)
if [[ -f "$TARGET_DIR/vscode-theme.txt" ]] && command -v jq >/dev/null 2>&1; then
  VSCODE_THEME="$(cat "$TARGET_DIR/vscode-theme.txt")"
  for cfg in \
    "$HOME/.config/Code/User/settings.json" \
    "$HOME/.config/Cursor/User/settings.json"; do
    if [[ -f "$cfg" ]]; then
      tmp="$(mktemp)"
      jq --arg t "$VSCODE_THEME" '."workbench.colorTheme" = $t' "$cfg" > "$tmp" && mv "$tmp" "$cfg"
    fi
  done
fi

# 5. Ghostty lê diretamente ~/.config/themes/current/ghostty.conf (recarregar com Ctrl+Shift+R)
# 6. No AstroNvim, leia ~/.config/themes/current/astroui-theme.txt no seu lua/plugins/astroui.lua (opção `colorscheme`)
echo "Tema alterado para: $THEME_NAME"
```

Torne-o executável e garanta `~/.local/bin` no seu `PATH`:

```bash
mkdir -p ~/.local/bin
chmod +x ~/.local/bin/theme-switch
```

> **Dica:** Se quiser ainda mais praticidade, adicione um menu interativo usando `fzf`:
> ```bash
> theme-pick() {
>   local chosen
>   chosen=$(ls -1 ~/.config/themes | grep -v '^current$' | fzf --prompt="Tema > ")
>   [[ -n "$chosen" ]] && theme-switch "$chosen"
> }
> ```
