# Fase 03 — Overview: GNOME 50 Tiling, Atalhos e Produtividade

> **Plano Mestre:** [src/PLAN.md — Fase 3](../src/PLAN.md#fase-3--gnome-50-tiling-atalhos-e-produtividade)  
> **Guias de Referência:** [01-gnome-tiling-workflow.md](../01-gnome-tiling-workflow.md) | [05-productivity-system-glue.md](../05-productivity-system-glue.md)  
> **Risco ao Desktop:** Baixo *(faça backup `dconf` antes de instalar extensões no GNOME 50)*

---

## Overview da Fase

Esta fase transforma a navegação gráfica do **GNOME Shell 50.1 (Wayland)** em um fluxo *keyboard-first* muito próximo ao Hyprland: workspaces fixos (`Super + 1..6`), tiling de janelas com gaps e borda de foco, barra superior limpa com indicadores numéricos, launcher instantâneo, histórico de clipboard, anotações em screenshots, Web Apps limpos (PWAs) e micro-scripts com `fzf`.

---

## O Que Será Configurado (Resumo)

| Item | Onde Configura | Papel no Fluxo |
| :--- | :--- | :--- |
| **Backup preventivo `dconf`** | `~/backups/gnome/` | Ponto de restauração imediato antes de alterar o GNOME |
| **Extension Manager + Tweaks** | `apt` | Gestão visual de extensões, fontes e aparência do GNOME |
| **Tiling (escolher apenas 1)** | Extension Manager | *Tiling Shell* (recomendada), *Forge*, *PaperWM* ou *Tactile* |
| **Space Bar + Just Perfection + Blur my Shell** | Extension Manager | Workspaces `1..6` estilo Waybar, animações rápidas e visual limpo |
| **Atalhos `gsettings` + Custom Shortcuts** | GNOME `dconf` | `Super + 1..6`, `Super + Shift + 1..6`, `Super + Q`, `Super + F`, `Super + Return` |
| **Launcher (`Super + Space`)** | *Vicinae* / *Ulauncher* / Overview | Abertura rápida de apps, scripts e busca sem tocar no mouse |
| **Clipboard + Screenshots** | *GPaste* + **Flameshot** (`Alt + R`) | Histórico (`Super + V`) e capturas anotadas rápidas (`/usr/bin/flameshot gui`) |
| **Web Apps (PWAs) + Micro-scripts** | `~/.local/bin/webapp-create`, `~/.zshrc` | WhatsApp/Gmail/Notion em janelas limpas + funções `proj`, `fkill`, `gh-open` |

---

## Checklist de Execução (Tasks)

- [x] **3.1** Salvar backup completo do `dconf` em `~/backups/gnome/dconf-backup-$(date +%F).ini`
- [x] **3.2** Instalar `gnome-shell-extension-manager`, `gnome-tweaks` e `dconf-editor` via `apt`
- [x] **3.3** Instalar e configurar **apenas 1** extensão de tiling (*Tiling Shell* recomendada: gaps `8–10px` e borda na janela ativa)
- [x] **3.4** Instalar **Space Bar** (workspaces `1..6`), **Just Perfection** (animações em *Fast/Fastest* e limpeza da barra) e **Blur my Shell** *(desativando o módulo **Panel** se for usar a barra em cor sólida `#000000` na Fase 4)*; ativar *Auto-hide* na Ubuntu Dock
- [x] **3.5** Rodar os comandos `gsettings` de workspaces fixos (6) e atalhos `Super + 1..6`, `Super + Q`, `Super + F`, `Super + M` e `Alt + Tab` por workspace
- [x] **3.6** Cadastrar atalhos personalizados no GNOME (`Alt + R` → `/usr/bin/flameshot gui`, `Super + Return` → `ghostty`, `Super + B` → `brave-browser-stable`, `Super + E` → `nautilus`)
- [x] **3.7** Escolher e configurar launcher (`Vicinae`, `Ulauncher` com `ulauncher-toggle` ou GNOME Overview acelerado) *(Ulauncher v6 em `Super + Space`)*
- [x] **3.8** Instalar extensão de Clipboard (**Pano** — com `gir1.2-gda-5.0 gir1.2-gsound-1.0` — ou **Clipboard Indicator**) e mapear `Super + V` *(configurado com GPaste)*
- [x] **3.9** Configurar **Flameshot** (`sudo apt install -y flameshot`, atalho `Alt + R` → `/usr/bin/flameshot gui`, permissão Wayland e config `flameshot.ini` versionada via Stow)
- [x] **3.10** Criar script `~/.local/bin/webapp-create` e gerar PWAs dos seus apps web diários (ex: WhatsApp, Gmail, Calendar, Notion)
- [x] **3.11** Adicionar micro-scripts `proj`, `fkill` e `gh-open` no `~/.zshrc`

---

## Guia Rápido de Uso Diário

| Atalho / Comando | O que faz |
| :--- | :--- |
| `Super + 1..6` | Alterna instantaneamente entre workspaces fixos (1: Term, 2: Code, 3: Web, 4: Chat, 5: Ops, 6: Extras) |
| `Super + Shift + 1..6` | Move a janela focada para o workspace alvo |
| `Super + Return` / `Super + Q` | Abre Ghostty / Fecha janela focada |
| `Super + F` / `Super + M` | Tela cheia real / Maximizar |
| `Super + Space` / `Super + V` | Abre launcher / Abre histórico do clipboard |
| `Alt + R` | Abre o **Flameshot** (`/usr/bin/flameshot gui`) para captura e anotações rápidas (`Print` para screencast nativo) |
| `proj` / `fkill` / `gh-open` | Abre projeto em `~/studies-projects`, mata processo ou abre repo GitHub via `fzf` |

---

## Critério de Conclusão (DoD)

- [x] Backup `dconf` salvo em `~/backups/gnome/`
- [x] Workspaces `1..6` fixos visíveis na barra superior com *Space Bar* e respondendo a `Super + 1..6`
- [x] Tiling funcionando sem conflitos de extensões no GNOME 50.1
- [x] `Super + Return` abre o Ghostty, `Super + V` exibe histórico de clipboard e pelo menos 1 Web App PWA abre limpo pelo launcher

---

**Navegação:** [← Fase 02](./fase-02-developer-tools.md) | [Plano Mestre](../src/PLAN.md) | [Fase 04 →](./fase-04-aparencia-dotfiles.md)
