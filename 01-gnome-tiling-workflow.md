# 01 — GNOME Tiling, Extensões e Workflow Keyboard-First

Este guia transforma o **GNOME Shell 50.1 (Ubuntu 26.04 LTS / Wayland)** em um ambiente ágil, minimalista e orientado a teclado — trazendo a ergonomia do Hyprland sem abrir mão da estabilidade do GNOME.

---

## 1. Pré-requisito: Extension Manager e GNOME Tweaks

Em vez de depender de plugins no navegador para gerenciar extensões, use o aplicativo nativo **Extension Manager** (permite pesquisar, instalar, atualizar e configurar extensões direto do desktop).

### Instalação

```bash
sudo apt update
sudo apt install -y gnome-shell-extension-manager gnome-tweaks dconf-editor
```

> **Antes de mexer no GNOME, salve um backup das configurações atuais:**
> ```bash
> mkdir -p ~/backups/gnome
> dconf dump / > ~/backups/gnome/dconf-backup-$(date +%F).ini
> ```

### Nota sobre compatibilidade no GNOME 50

O GNOME 50 é uma versão recente (Wayland puro). Se uma extensão confiável ainda não atualizou o campo `shell-version` no `metadata.json`, você pode verificar sua versão no GitHub antes de forçar a ativação. Só use o bypass abaixo se souber que a extensão já funciona no GNOME 50:

```bash
# Use apenas em último caso — pode causar instabilidade se a extensão usar APIs antigas
gsettings set org.gnome.shell disable-extension-version-validation true
```

---

## 2. Extensões de Tiling (Escolha Apenas UMA)

> **Regra importante:** Nunca habilite duas extensões de tiling ao mesmo tempo; elas competem pelos mesmos eventos de janela do Mutter.

### Opção A — Tiling Shell *(Recomendada para Estabilidade + Flexibilidade)*
* **O que é:** Permite dividir a tela em layouts customizáveis (ex: 50/50, 60/40, 3 colunas em monitores ultrawide, grade 2x2) com *gaps* configuráveis e suporte excelente a teclado e mouse.
* **Por que usar:** É uma das extensões mais bem mantidas para GNOME moderno, quebra menos em updates do Shell e oferece bordas/espaçamentos muito parecidos com o visual limpo do Omarchy.
* **Como configurar:**
  * Ative *Inner/Outer Gaps* (ex: `8px` ou `10px`) para o visual respirável estilo Hyprland.
  * Ative *Window Border* colorida na janela focada (ex: cor accent do seu tema Catppuccin/Tokyo Night).
  * Configure atalhos para mover janelas entre tiles (`Super + Setas` ou `Super + H/J/K/L`).

### Opção B — Forge *(Mais próxima do Tiling Automático do Hyprland)*
* **O que é:** Tiling Window Manager automático verdadeiro dentro do GNOME — ao abrir uma nova janela, ela se encaixa e redimensiona automaticamente as outras.
* **Por que usar:** Para quem quer replicar exatamente o comportamento automático do Hyprland/i3.
* **Ponto de atenção:** Por interceptar profundamente o gerenciamento de janelas do GNOME Shell, verifique sempre se a release mais recente no Extension Manager/GitHub suporta oficialmente o **GNOME 50**.
* **Atalhos principais:**
  * `Super + H / J / K / L`: mover foco entre janelas.
  * `Super + Shift + H / J / K / L`: mover a janela de posição.
  * `Super + C`: alternar janela entre *floating* e *tiled*.

### Opção C — PaperWM *(Scrollable Tiling — Estilo Niri)*
* **O que é:** Organiza janelas em uma fita horizontal infinita que desliza suavemente com o teclado ou touchpad.
* **Por que usar:** Excelente em telas de notebook (13"–15") onde dividir a tela em 3 janelas espremidas fica ruim.

### Opção D — Tactile *(Usada originalmente no Omakub)*
* **O que é:** Um overlay de grid sob demanda (`Super + T`). Você aperta a tecla da célula inicial e final e a janela se posiciona instantaneamente.
* **Por que usar:** Ultra leve, quase zero conflito com atualizações do GNOME.

---

## 3. Extensões de Interface e Workspaces (Visual Omarchy)

### Space Bar *(Workspaces Estilo Waybar)*
* **O que faz:** Substitui a pílula genérica de atividades no canto superior esquerdo por indicadores numéricos claros (`1  2  3  4  5  6`), mostrando quais workspaces têm janelas abertas e qual está ativo.
* **Configuração recomendada:**
  * *Behavior → Smart Workspace Names:* desativado (manter números limpos `1..6`) ou ativado com nomes curtos (`1: Term`, `2: Code`, `3: Web`).
  * *Appearance:* estilo minimalista com borda/destaque apenas no workspace ativo.

### Just Perfection *(Limpeza Visual e Velocidade)*
* **O que faz:** Permite esconder elementos desnecessários do GNOME e acelerar animações.
* **Configuração recomendada:**
  * *Visibility:* esconder botão "Activities" (já substituído pelo Space Bar), esconder indicador de acessibilidade e menus supérfluos.
  * *Customize → Animation:* **Fast** ou **Fastest** (dá a sensação instantânea do Hyprland).
  * *Ubuntu Dock:* nas configurações do Ubuntu (*Aparência*), ative **Auto-hide the Dock** (ou desative a extensão `ubuntu-dock` se você usar 100% launcher + atalhos).

### Blur my Shell *(Acabamento Estético)*
* **O que faz:** Aplica desfoque (*blur*) translúcido ao painel superior, Overview e tela de login/bloqueio.
* **Configuração recomendada:**
  * Ative blur sutil no *Overview* e na tela de bloqueio.
  * **Atenção para barra em cor sólida (ex: preto absoluto `#000000` na Fase 04):** desative o módulo **Panel** dentro do *Blur my Shell*, caso contrário o efeito translúcido sobrescreve a cor sólida definida via `User Themes`.
  * Desative blur em aplicações internas (deixe a transparência/blur nativos do **Ghostty** cuidarem do terminal para melhor performance).

### AppIndicator and KStatusNotifierItem Support
* Já vem pré-instalada no Ubuntu — mantenha ativa para ícones de bandeja (Docker, Slack, Discord, VPNs).

---

## 4. Launchers Rápidos (`Super + Space`)

No Omarchy, `Super + Space` abre um menu central instantâneo para apps, arquivos, calculadora e scripts. No Ubuntu 26.04 (Wayland), você tem estas opções:

### Opção 1 — Vicinae *(Estilo Raycast nativo para Linux/Wayland)*
* **O que é:** Launcher moderno de altíssima velocidade inspirado no Raycast, com extensões, busca de apps, clipboard, emojis, snippets e ações rápidas.
* **Por que considerar:** Experiência muito moderna e bem integrada a Wayland.
* **Instalação:** Verifique o pacote `.deb` / AppImage ou script oficial em [github.com/vicinaehq/vicinae](https://github.com/vicinaehq/vicinae).

### Opção 2 — Ulauncher *(Clássico e Extensível)*
* **O que é:** Launcher leve em Python/GTK com ecossistema grande de extensões (GitHub repos, Docker, tradução, cálculos, kill process).
* **Instalação no Ubuntu:**
  ```bash
  sudo add-apt-repository universe -y
  sudo apt update
  sudo apt install -y ulauncher
  ```
  *(Caso não esteja no repositório padrão do 26.04, baixe o `.deb` da release v6 — que tem melhor suporte a Wayland — em [github.com/Ulauncher/Ulauncher/releases](https://github.com/Ulauncher/Ulauncher/releases).)*
* **Atalho no Wayland:** Como apps no Wayland não podem capturar atalhos globais livremente, configure o atalho nas **Configurações do GNOME → Teclado → Atalhos personalizados**:
  * **Nome:** `Ulauncher`
  * **Comando:** `ulauncher-toggle`
  * **Atalho:** `Super + Space` (libere `Super + Space` de troca de idioma antes).

### Opção 3 — GNOME Overview Turbinado *(Zero Overhead)*
* O próprio `Super` do GNOME 50 já pesquisa apps, arquivos, configurações, calculadora e janelas abertas. Com **Just Perfection** em animações rápidas, ele é instantâneo e 100% nativo no Wayland.

---

## 5. Atalhos Keyboard-First via `gsettings` (Estilo Omarchy)

Uma das maiores mudanças de produtividade é parar de usar `Alt + Tab` em uma única área de trabalho lotada e passar a usar **workspaces fixos**:

* **Workspace 1:** Terminal / Ghostty + Zellij / Neovim
* **Workspace 2:** Editor GUI (Cursor / VS Code)
* **Workspace 3:** Navegador principal (Docs / Localhost)
* **Workspace 4:** Comunicação (Slack / Discord / WhatsApp PWA)
* **Workspace 5:** DevOps / DB / Postman / Docker / Monitoramento
* **Workspace 6:** Notas / Spotify / Extras

### Script de Atalhos Recomendados para GNOME 50

Execute no terminal para configurar workspaces fixos e atalhos inspirados no Omarchy/Omakub:

```bash
# 1. Usar 6 workspaces fixos (em vez de dinâmicos)
gsettings set org.gnome.mutter dynamic-workspaces false
gsettings set org.gnome.desktop.wm.preferences num-workspaces 6

# 2. Liberar Super + 1..6 da Ubuntu Dock (que por padrão abre apps fixados)
for i in {1..9}; do
  gsettings set org.gnome.shell.keybindings switch-to-application-$i "[]"
done

# 3. Mapear Super + 1..6 para trocar de workspace
for i in {1..6}; do
  gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-$i "['<Super>$i']"
  gsettings set org.gnome.desktop.wm.keybindings move-to-workspace-$i "['<Super><Shift>$i']"
done

# 4. Fechar janela com Super + Q (como no Hyprland/Omarchy)
gsettings set org.gnome.desktop.wm.keybindings close "['<Super>q', '<Alt>F4']"

# 5. Alternar tela cheia com Super + F e maximizar com Super + M
gsettings set org.gnome.desktop.wm.keybindings toggle-fullscreen "['<Super>f']"
gsettings set org.gnome.desktop.wm.keybindings toggle-maximized "['<Super>m']"

# 6. Alternar janelas apenas dentro do workspace atual com Alt + Tab
gsettings set org.gnome.shell.app-switcher current-workspace-only true
gsettings set org.gnome.desktop.wm.keybindings switch-applications "['<Super>Tab']"
gsettings set org.gnome.desktop.wm.keybindings switch-windows "['<Alt>Tab']"

# 7. Foco segue o mouse (opcional — muito popular em tiling WMs)
# Descomente se quiser que passar o mouse já foque a janela sem clicar:
# gsettings set org.gnome.desktop.wm.preferences focus-mode 'sloppy'
```

### Atalhos Personalizados Essenciais

Em **Configurações → Teclado → Ver e personalizar atalhos → Atalhos personalizados**, adicione:

| Ação | Atalho Sugerido | Comando |
| :--- | :--- | :--- |
| Abrir Terminal (Ghostty) | `Super + Return` | `ghostty` |
| Abrir Navegador | `Super + B` | `brave-browser-stable` (ou `google-chrome` / `firefox`) |
| Abrir Gerenciador de Arquivos | `Super + E` | `nautilus` |
| Abrir Launcher | `Super + Space` | `ulauncher-toggle` (ou `vicinae toggle`) |
| Screenshot com Anotação (Flameshot) | `Alt + R` | `/usr/bin/flameshot gui` |
| Bloquear Tela | `Super + Escape` | *(já nativo via `Super + L`, ou remapear)* |

---

## Resumo dos Atalhos do Dia a Dia

| Atalho | Ação |
| :--- | :--- |
| `Super + Return` | Abre Ghostty instantaneamente |
| `Super + 1..6` | Pula direto para o workspace desejado |
| `Super + Shift + 1..6` | Move a janela ativa para outro workspace |
| `Super + Q` | Fecha a janela ativa |
| `Super + F` | Fullscreen real (sem barra superior) |
| `Super + Space` | Abre o launcher |
| `Alt + R` | Abre o **Flameshot** (`/usr/bin/flameshot gui`) para captura e anotação |
| `Alt + Tab` | Alterna janelas dentro do mesmo workspace |
