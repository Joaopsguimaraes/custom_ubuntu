# 07 — Hyprland no Ubuntu 26.04 (`LinuxBeginnings/Ubuntu-Hyprland`)

Este guia documenta a instalação, configuração e integração do **Hyprland** (compositor Wayland com *tiling* dinâmico nativo) no **Ubuntu 26.04 LTS (*Resolute Raccoon*)** usando o instalador automatizado oficial **[LinuxBeginnings/Ubuntu-Hyprland (branch `26.04`)](https://github.com/LinuxBeginnings/Ubuntu-Hyprland/tree/26.04)** e seus dotfiles centralizados (`LinuxBeginnings/Hyprland-Dots`).

> **Por que migrar a gestão de janelas para Hyprland?**
> Enquanto o GNOME 50 + extensões (*Tiling Shell*, *Space Bar*, *Just Perfection*) oferece uma ótima aproximação, o **Hyprland** entrega gerenciamento nativo de janelas e workspaces com latência mínima, regras declarativas por aplicação (`WindowRules`), barra/widgets modernos (**Quickshell** / **Waybar**), sem risco de quebra de extensões a cada atualização do GNOME Shell — e ainda permite manter a sessão do **GNOME** intacta como fallback na tela de login.

---

## 1. Arquitetura do Ecossistema `LinuxBeginnings/Ubuntu-Hyprland` (`26.04`)

O projeto `LinuxBeginnings/Ubuntu-Hyprland` (ecossistema *KooL's Ubuntu-Hyprland*) separa a instalação de pacotes/dependências da camada de configuração visual:

| Componente | Função no Ambiente |
| :--- | :--- |
| **`LinuxBeginnings/Ubuntu-Hyprland` (`-b 26.04`)** | Instalador modular (`install.sh` + `install-scripts/`) ajustado especificamente para repositórios, dependências e compilações do **Ubuntu 26.04** |
| **`LinuxBeginnings/Hyprland-Dots`** | Repositório centralizado de dotfiles puxado durante a instalação (layouts, scripts utilitários, temas e perfis pré-configurados) |
| **Quickshell** *(obrigatório no 26.04+)* | Framework QtQuick/QML usado nos dotfiles modernos para widgets dinâmicos, painéis interativos, overlays e controles do sistema |
| **Waybar + Rofi + SwayNC** | Barra de status altamente customizável, launcher Wayland-nativo e central de notificações |
| **Wallust + SWWW** | Gerenciamento suave de wallpapers e geração opcional de paletas dinâmicas |
| **`~/.config/hypr/UserConfigs/`** | Camada isolada para personalizações do usuário (`01-UserDefaults.conf`, `UserKeybinds.conf`, `Monitors.conf`, `WindowRules.conf`) preservada em updates |
| **SDDM *(opcional)*** | Display Manager temático para Wayland (ou mantenha o **GDM** padrão do Ubuntu para alternar facilmente entre Hyprland e GNOME) |

---

## 2. Pré-requisitos e Cuidados Antes da Instalação

Antes de executar o instalador, siga rigorosamente estas regras do repositório e de proteção da sua stack atual (Fases 01–04):

1. **NUNCA execute o instalador como `root` ou com `sudo ./install.sh`:**
   * Rode com seu usuário normal (que possua permissão `sudo`). O próprio script gerencia a elevação de privilégios internamente.
2. **Use exatamente a branch `26.04`:**
   * Sempre faça o clone com `-b 26.04` para corresponder ao Ubuntu 26.04 LTS.
3. **Shell ao executar o instalador:**
   * Prefira o método de **clone manual** (`git clone` + `./install.sh`) em Bash/Zsh. Caso utilize Fish, nunca use o one-liner `sh <(curl ...)`.
4. **Usuários NVIDIA (se aplicável):**
   * Se você usa GPU NVIDIA e pretende usar drivers proprietários, **remova/desative o driver open-source `nouveau` antes** de rodar o script. O instalador pode instalar drivers proprietários via `ubuntu-drivers`, mas não remove o `nouveau` conflitante automaticamente.
5. **Preserve sua stack atual (Zsh + Starship + Ghostty + GNU Stow):**
   * Faça um backup preventivo antes de rodar o script.
   * No menu interativo (`whiptail`) ou `preset.sh`, **desmarque a opção de instalar/sobrescrever `zsh` (Oh-My-Zsh)** para não sobrescrever seu `~/.zshrc` (Homebrew, Starship, Mise, fzf, zoxide, aliases) já versionado via GNU Stow.
   * **Display Manager (GDM vs. SDDM):**
     * **Recomendado para máxima segurança (dual-session GNOME + Hyprland):** mantenha o **GDM** nativo do Ubuntu (desmarque `sddm` no menu). Na tela de login, basta clicar no ícone de engrenagem no canto inferior direito e escolher **Hyprland** ou **Ubuntu (GNOME)**.
     * Se quiser usar **SDDM + tema**, planeje a troca antes de iniciar o instalador e confira as notas do `README.md` do repositório.

### Backup Preventivo Recomendado

```bash
BACKUP_DIR="$HOME/backups/pre-hyprland-$(date +%F)"
mkdir -p "$BACKUP_DIR"

# Salvar arquivos críticos atuais (mesmo que já estejam em ~/dotfiles)
cp -a ~/.zshrc "$BACKUP_DIR/" 2>/dev/null || true
for dir in ghostty zellij flameshot themes mise; do
  [ -e "$HOME/.config/$dir" ] && cp -a "$HOME/.config/$dir" "$BACKUP_DIR/"
done
cp -a ~/.config/starship.toml "$BACKUP_DIR/" 2>/dev/null || true
dconf dump / > "$BACKUP_DIR/dconf-gnome-backup.ini"
```

---

## 3. Instalação Passo a Passo (`branch 26.04`)

### Passo 1 — Atualizar o Sistema e Clonar o Repositório

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl whiptail

# Clone oficial da branch 26.04 (método recomendado)
git clone --depth=1 -b 26.04 https://github.com/LinuxBeginnings/Ubuntu-Hyprland.git ~/Ubuntu-Hyprland
cd ~/Ubuntu-Hyprland
chmod +x install.sh
```

### Passo 2 — Revisão Opcional de Pacotes e `preset.sh`

* **Customizar pacotes (opcional):** se quiser adicionar ou remover aplicativos da lista padrão antes de rodar, edite **`install-scripts/00-hypr-pkgs.sh`**.
  * **Atenção:** **não edite `install-scripts/00-dependencies.sh`** a menos que saiba exatamente o impacto, pois pode quebrar dependências de compilação do Hyprland e do Quickshell.
* **Execução guiada vs. automatizada (`--preset`):**
  * O `install.sh` abre um checklist interativo via **`whiptail`** por padrão.
  * Para instalações repetíveis/reprodutíveis, você pode preencher um arquivo de preset (aceitando `ON`/`OFF` ou `Y`/`N`) e executar:
    ```bash
    ./install.sh --preset ./preset.sh
    # Dica: use --dry-run para simular antes de aplicar
    ./install.sh --preset ./preset.sh --dry-run
    ```

### Passo 3 — Executar o Instalador Interativo

```bash
cd ~/Ubuntu-Hyprland
./install.sh
```

### Opções Recomendadas no Checklist (`whiptail` / `preset.sh`) para Nossa Stack

| Opção do Instalador | Recomendação | Motivo no Nosso Ambiente |
| :--- | :---: | :--- |
| **Hyprland + Quickshell + Core Packages** | **ON** | Base obrigatória do compositor e dos widgets no Ubuntu 26.04+ |
| **Dotfiles (`LinuxBeginnings/Hyprland-Dots`)** | **ON** | Entrega Waybar, Quickshell, Rofi, SwayNC, scripts e estrutura modular `UserConfigs/` prontos |
| **GTK Themes (`nwg-look`, temas/ícones)** | **ON** | Garante consistência visual em apps GTK3/GTK4 dentro do Hyprland |
| **Bluetooth (`bluez` / `blueman`)** | **ON** | Gestão rápida de fones/periféricos Bluetooth pela barra/applet |
| **Thunar (File Manager)** | **Opcional** | Leve e já integrado aos dotfiles (ou mantenha `nautilus` ajustando `01-UserDefaults.conf`) |
| **SDDM + SDDM Theme** | **OFF *(ou opcional)*** | Deixar **OFF** mantém o **GDM** estável com alternância simples entre Hyprland e GNOME |
| **Zsh / Oh-My-Zsh** | **OFF** | **Importante:** preserva seu `~/.zshrc` (Starship + Homebrew + Mise + plugins via Stow) |
| **NVIDIA** | **Só se GPU NVIDIA** | Ative apenas com placa NVIDIA e após remover o driver `nouveau` |

> **Logs de Instalação:** Toda a saída de compilação e instalação fica gravada em **`~/Ubuntu-Hyprland/Install-Logs/`**. Caso algum componente falhe, verifique o log correspondente antes de reiniciar.

### Passo 4 — Primeiro Login no Hyprland

1. Finalizada a instalação sem erros críticos nos logs, reinicie a máquina (`sudo reboot`).
2. Na tela de login (GDM ou SDDM), selecione a sessão **Hyprland** e faça login.
3. Assim que entrar no desktop, pressione **`Super + H`** para abrir o **cheat sheet interativo de atalhos** do `Hyprland-Dots`.

---

## 4. Integração com Nossa Stack (`~/.config/hypr/UserConfigs/`)

Uma das grandes vantagens da gestão do `LinuxBeginnings/Hyprland-Dots` é a separação limpa entre arquivos base e arquivos do usuário. **Nunca edite diretamente os arquivos core de `~/.config/hypr/configs/`** (eles podem ser atualizados pelo upstream) — faça todas as personalizações em **`~/.config/hypr/UserConfigs/`**.

### 4.1 Apps Padrão — `01-UserDefaults.conf`

Edite `~/.config/hypr/UserConfigs/01-UserDefaults.conf` para apontar para as ferramentas da sua stack (em especial **Ghostty** no lugar do Kitty):

```ini
# ~/.config/hypr/UserConfigs/01-UserDefaults.conf
$term = ghostty
$files = nautilus               # ou thunar, se optou pelo Thunar no instalador
$browser = brave-browser-stable # ou google-chrome / firefox
$editor = cursor                # ou code / ghostty -e nvim
```

> **Nota sobre Ghostty no Hyprland:** Como o Ghostty já foi configurado na Fase 01 com `window-decoration = false`, `theme = 12-bit Rainbow` e `JetBrainsMono Nerd Font`, ele se integra nativamente ao tiling e às bordas do Hyprland sem ajustes extras.

### 4.2 Atalhos Alinhados à Memória Muscular — `UserKeybinds.conf`

Edite `~/.config/hypr/UserConfigs/UserKeybinds.conf` para alinhar os atalhos ao padrão usado no restante do guia (`Super + Return`, `Super + Space`, `Super + 1..6`, `Super + Q`, `Alt + R`):

```ini
# ~/.config/hypr/UserConfigs/UserKeybinds.conf
$mainMod = SUPER

# Terminal, Navegador e Arquivos
bind = $mainMod, Return, exec, $term
bind = $mainMod, B, exec, $browser
bind = $mainMod, E, exec, $files

# Launcher (Rofi / Quickshell — mantendo Super + Space)
bind = $mainMod, Space, exec, pkill rofi || rofi -show drun -modi drun,filebrowser,run,window

# Gestão de janelas
bind = $mainMod, Q, killactive,
bind = $mainMod, F, fullscreen, 0
bind = $mainMod, M, fullscreen, 1
bind = $mainMod SHIFT, F, togglefloating,

# Navegação estilo Vim (H/J/K/L)
bind = $mainMod, H, movefocus, l
bind = $mainMod, L, movefocus, r
bind = $mainMod, K, movefocus, u
bind = $mainMod, J, movefocus, d

# Mover janelas com Shift + H/J/K/L
bind = $mainMod SHIFT, H, movewindow, l
bind = $mainMod SHIFT, L, movewindow, r
bind = $mainMod SHIFT, K, movewindow, u
bind = $mainMod SHIFT, J, movewindow, d

# Workspaces fixos 1..6 (mesma disciplina do plano mestre)
# 1: Term | 2: Code | 3: Web | 4: Chat/PWAs | 5: Ops/Docker | 6: Notas/Extras
bind = $mainMod, 1, workspace, 1
bind = $mainMod, 2, workspace, 2
bind = $mainMod, 3, workspace, 3
bind = $mainMod, 4, workspace, 4
bind = $mainMod, 5, workspace, 5
bind = $mainMod, 6, workspace, 6

bind = $mainMod SHIFT, 1, movetoworkspace, 1
bind = $mainMod SHIFT, 2, movetoworkspace, 2
bind = $mainMod SHIFT, 3, movetoworkspace, 3
bind = $mainMod SHIFT, 4, movetoworkspace, 4
bind = $mainMod SHIFT, 5, movetoworkspace, 5
bind = $mainMod SHIFT, 6, movetoworkspace, 6

# Clipboard (cliphist + rofi — padrão Wayland do Hyprland-Dots)
bind = $mainMod, V, exec, cliphist list | rofi -dmenu | cliphist decode | wl-copy

# Screenshot com anotação — Flameshot em Alt + R
bind = ALT, R, exec, env XDG_CURRENT_DESKTOP=sway QT_QPA_PLATFORM=wayland flameshot gui

# Cheat Sheet de atalhos do Hyprland-Dots (evita conflito com Super + H de foco)
bind = $mainMod, slash, exec, $HOME/.config/hypr/scripts/KeyHints.sh
```

> **Atenção ao `Super + H`:** No `Hyprland-Dots`, `Super + H` abre por padrão o `KeyHints.sh` (cheat sheet). Se você adotar `Super + H/J/K/L` para mover foco estilo Vim, remapeie o `KeyHints.sh` para `Super + /` (`slash`) ou `Super + F1` como acima (e dê `unbind = $mainMod, H` antes do `bind` se necessário).

### 4.3 Monitores e Regras de Janelas — `Monitors.conf` e `WindowRules.conf`

1. Liste seus monitores ativos dentro da sessão Hyprland:
   ```bash
   hyprctl monitors all
   ```
2. Configure resolução, taxa de atualização e escala em `~/.config/hypr/UserConfigs/Monitors.conf`:
   ```ini
   # Exemplo: monitor = NOME, RESOLUCAO@HZ, POSICAO, ESCALA
   monitor = , preferred, auto, 1
   ```
3. Configure regras úteis em `~/.config/hypr/UserConfigs/WindowRules.conf` para **Flameshot**, **PWAs (`webapp-create`)** e utilitários:
   ```ini
   # Flameshot no Wayland / Hyprland (flutuante, sem animação e sem borda)
   windowrulev2 = float, class:^(flameshot)$
   windowrulev2 = noanim, class:^(flameshot)$
   windowrulev2 = noborder, class:^(flameshot)$
   windowrulev2 = stayfocused, class:^(flameshot)$

   # PWAs criados via ~/.local/bin/webapp-create direto no Workspace 4
   windowrulev2 = workspace 4 silent, class:^(WebApp-.*)$

   # Editores GUI no Workspace 2 (opcional)
   # windowrulev2 = workspace 2, class:^(Cursor|code)$
   ```

> **Alternativa nativa Wayland para screenshots no Hyprland:** O `Hyprland-Dots` já traz suporte integrado a `grim` + `slurp` + `swappy` (anotação leve 100% nativa em Wayland). Se em setups multi-monitor com escala fracionada o Flameshot apresentar deslocamento, use `grim` + `slurp` + `swappy` ou `satty` como complemento imediato.

### 4.4 Estética OLED / Alto Contraste no Hyprland

Para manter a mesma filosofia **OLED / prevenção de burn-in** documentada em [02-appearance-theming.md](./02-appearance-theming.md):

1. **Wallpaper preto absoluto (`#000000`) como padrão no desktop e no bloqueio (`hyprlock`):** versionado em `~/dotfiles/hypr/Pictures/Wallpapers/oled-black.png` (stowed para `~/Pictures/Wallpapers/oled-black.png`), aplicado automaticamente no boot via `user_startup.lua` (`awww img` + cópia para `.wallpaper_current`) e configurado em `~/.config/hypr/hyprlock.conf` com **`JetBrainsMono Nerd Font`** em toda a tela de bloqueio.
   * **Importante (Wallust + wallpaper `#000000`):** como `oled-black.png` não tem variedade de cores, o `WallustSwww.sh` falharia com `Error: Not enough colors!` e alerta crítico no SwayNC. Para evitar isso sem alterar scripts upstream, fixe o tema monocromático em `~/.local/state/hypr/global_theme` (`base16-grayscale-dark`, versionado via Stow).
2. **Waybar / Quickshell e Bordas:** utilize o estilo monocromático (`~/.config/hypr/waybar/style/OLED-Monochrome.css`) e o layout customizado **`TOP-OLED-Laptop`** (`~/.config/hypr/waybar/configs/TOP-OLED-Laptop`, ativado pelo symlink `~/.config/hypr/waybar/config`), com fundo `#000000`, memória RAM (`memory`) visível mesmo *collapsed* ao lado do consumo de rede (`network#speed`) via `group/sys_drawer` (expandindo `cpu`, `power-profiles-daemon` e `disk` no *hover*, sem `temperature`), módulo de clima (`custom/weather2`) via `WaybarWeatherToggle.sh` configurado exclusivamente para **Anápolis - Goiás, Brasil** (padrão) e **Curitiba - Paraná, Brasil** (ao clicar; botão direito alterna previsão `+3h`, sem geolocalização automática por IP), e borda discreta na janela ativa em `~/.config/hypr/UserConfigs/user_decorations.lua`:
   ```ini
   general {
     gaps_in = 4
     gaps_out = 8
     border_size = 2
   }
   decoration {
     rounding = 6
     blur {
       enabled = true
       size = 5
       passes = 2
     }
   }
   ```
3. **GTK + Ícones + Fonte:** execute `nwg-look` dentro do Hyprland e confirme `adw-gtk3-dark`, `Papirus-Dark` e `JetBrainsMono Nerd Font 11`.
4. **Ghostty & VS Code / Cursor:** o Ghostty usa a paleta OLED com cores ANSI de alto contraste (`~/.config/themes/oled-dark/ghostty.conf`, desvinculado do `wallust.conf` tanto em `~/.config/ghostty/config` quanto em `~/.config/hypr/UserConfigs/ghostty.conf`) e o VS Code / Cursor permanecem com `Hohen-End`. Para evitar que o Wallust sobrescreva as cores ANSI de terminais abertos ao aplicar `base16-grayscale-dark`, mantenha `-s` (`--skip-sequences`) nas chamadas `wallust theme` de `WallustSwww.sh` e `ThemeChanger.sh` (ver §4.5).

### 4.5 Hardening e Prevenção de Erros no Ubuntu 26.04 (Pós-Instalação)

Após instalar via `Ubuntu-Hyprland` (`26.04`) + PPA `cppiber/hyprland` em hardware com GPU híbrida (**Intel Iris Xe + NVIDIA MX350**) e dual-session (**GDM + GNOME + Hyprland**), aplique estes ajustes para eliminar alertas falsos, *core dumps* no shutdown e erros em logs:

| Problema Observado nos Logs | Causa Raiz | Correção Aplicada (Reprodutível) |
| :--- | :--- | :--- |
| **Crash `SIGABRT` do `hyprpaper` em todo shutdown** (`Backend.cpp:357` / `Disconnected from pollfd`) | O pacote `.deb` ativa `hyprpaper.service` globalmente sem `hyprpaper.conf`, competindo com o `awww-daemon` usado pelo `Hyprland-Dots` | Mascarar no usuário (`systemctl --user mask --now hyprpaper.service`) e desabilitar globalmente (`sudo systemctl --global disable hyprpaper.service`) |
| **Alerta crítico `Wallust failed` no SwayNC** (`Error: Not enough colors!` em `~/.cache/wallust/wallust-swww.log`) | `WallustSwww.sh` tenta extrair paleta de `oled-black.png` (`#000000` puro) | Versionar `~/.local/state/hypr/global_theme` com `base16-grayscale-dark` (suportado nativamente por `WallustSwww.sh`) e copiar (`cp -f`) em vez de criar symlink para `.wallpaper_current` |
| **Perda das cores ANSI no Ghostty** (`zsh-syntax-highlighting`, statusline de CLIs como `agy`, `git`, `eza` ficando em tons de cinza) | `WallustSwww.sh` e `ThemeChanger.sh` chamavam `wallust theme -- "$global_theme"` **sem `-s` (`--skip-sequences`)**, injetando sequências OSC `4/10/11/12` em tons de cinza (`base16-grayscale-dark`) em todos os `/dev/pts/*` abertos (mesmo com `config-file` desvinculado do `wallust.conf`), e `~/.config/hypr/UserConfigs/ghostty.conf` ainda apontava para `wallust.conf` | Automatizado de forma idempotente em `user_startup.lua` (a cada login) e `hyprland-system-fixes.sh` (`[6/6]`): injeta `-s` (`theme -s --`) em `WallustSwww.sh` e `ThemeChanger.sh` e remove `~/.cache/wallust/sequences`; versiona `UserConfigs/ghostty.conf` via Stow apontando para `?~/.config/themes/oled-dark/ghostty.conf` (fundo `#000000` + 16 cores ANSI de alto contraste). Para terminais já afetados, resete com `printf '\033]104\033\\\033]110\033\\\033]111\033\\\033]112\033\\'` |
| **Warnings de DRM no `hyprland.log` (GPU híbrida + EVDI)** (`Skipping card1, not a KMS device` + `evdi.0..3: refusing to guess`) | A NVIDIA MX350 (`card1`) não tem KMS (a Intel Iris Xe é selecionada automaticamente) e o módulo virtual `evdi` não possui render node próprio; o Aquamarine enumera todos os devices mesmo com filtro | **Inofensivo** (a Intel Iris Xe já assume aceleração de hardware automaticamente). **NUNCA** passe `/dev/dri/by-path/pci-0000:00:02.0-card` em `AQ_DRM_DEVICES` (o Aquamarine usa `:` como separador de lista e quebra com `CBackend::create() failed!` / loop de login no GDM). Se um dia precisar fixar a GPU, crie antes um symlink **sem `:`** via udev (ex.: `/dev/dri/intel-igpu`) |
| **`swaync.service` e `hypridle.service` falhando no GDM / rodando no GNOME** + erro Vulkan (`VK_ERROR_INCOMPATIBLE_DRIVER`) no `swaync` | Unidades habilitadas em `/etc/systemd/user/graphical-session.target.wants/` sem restrição de desktop e sem `GSK_RENDERER=ngl` | Drop-ins versionados em `~/.config/systemd/user/{swaync,hypridle}.service.d/override.conf` (`ConditionEnvironment=XDG_CURRENT_DESKTOP=Hyprland` + `Environment=GSK_RENDERER=ngl` no `swaync`) e globais em `/etc/systemd/user/` para o greeter GDM; adicionar `"notifications": {}` em `widget-config` de `~/.config/swaync/config.json` |
| **`apparmor="DENIED"` em `notify-send` → `swaync`** (`member="GetCapabilities"`) | Perfil `/etc/apparmor.d/notify-send` do Ubuntu 26.04 só libera `{GetServerInformation,Notify}` | Criar regra local `/etc/apparmor.d/local/notify-send` liberando `member=GetCapabilities` e recarregar com `sudo apparmor_parser -r /etc/apparmor.d/notify-send` |
| **`sh: 1: nm-applet: not found`** no log `/tmp/hypr-lua-startup-nm-applet.log` | `startup.lua` chama `nm-applet`, mas `network-manager-applet` não foi instalado | Instalar `sudo apt install -y --no-install-recommends network-manager-applet` |
| **Pop-ups repetidos do Apport (`update-notifier-crash`)** | Arquivos `.crash` acumulados em `/var/crash/` (conflito `dpkg` na primeira migração para o PPA + `SIGABRT`/`SIGSEGV` de encerramento de `start-hyprland`/`hyprlock`/`xdg-desktop-portal-hyprland`) | Limpar periodicamente com `sudo rm -f /var/crash/*.crash` após validar que o erro ocorreu apenas no shutdown/instalação |

> **Automação das correções de sistema (`root`):** todas as etapas de pós-instalação (AppArmor, desabilitar `hyprpaper.service` globalmente, drop-ins globais para o GDM, `network-manager-applet`, limpeza de `/var/crash/` e patch `-s` nos scripts `WallustSwww.sh`/`ThemeChanger.sh`) estão automatizadas e idempotentes em **`~/dotfiles/hypr/hyprland-system-fixes.sh`** (e o guard do Wallust também roda a cada boot em `user_startup.lua`).

```bash
# Aplicar correções de sistema (root) de forma idempotente:
sudo bash ~/dotfiles/hypr/hyprland-system-fixes.sh

# Aplicar correções de sessão do usuário (sem sudo):
systemctl --user daemon-reload
systemctl --user mask --now hyprpaper.service
```

> **Cuidado com `AQ_DRM_DEVICES` e caminhos `by-path`:** o backend Aquamarine interpreta `:` como delimitador de múltiplos devices em `AQ_DRM_DEVICES`. Passar um caminho contendo `:` (como `/dev/dri/by-path/pci-0000:00:02.0-card`) faz o parser quebrar o caminho em 3 partes inválidas, gerando `Found no gpus to use` / `CBackend::create() failed!` e loop de login no GDM. Deixe o Aquamarine autodetectar a Intel Iris Xe (ou, se realmente precisar forçar `AQ_DRM_DEVICES`, crie uma regra `udev` apontando para um symlink sem `:`, como `/dev/dri/intel-igpu`).

---

## 5. Versionamento com GNU Stow e Reprodutibilidade

Para manter suas customizações do Hyprland sincronizadas no seu repositório `~/dotfiles` (sem precisar versionar todos os arquivos gerados pelo `Hyprland-Dots`):

```bash
# Estrutura versionada em ~/dotfiles/hypr/
~/dotfiles/
└── hypr/
    ├── .stow-local-ignore                     # ignora os scripts de instalação/sistema
    ├── .XCompose                              # correção de acentos / dead keys no Wayland
    ├── .config/
    │   ├── hypr/
    │   │   ├── hyprlock.conf                  # tela de bloqueio OLED + JetBrainsMono
    │   │   ├── UserScripts/
    │   │   │   └── WaybarWeatherToggle.sh     # alterna clima na Waybar: Anápolis-GO (default) ↔ Curitiba-PR
    │   │   ├── waybar/
    │   │   │   ├── configs/
    │   │   │   │   └── TOP-OLED-Laptop        # layout top bar (RAM collapsed ao lado de rede, sem temperatura, clima toggle)
    │   │   │   └── style/
    │   │   │       └── OLED-Monochrome.css
    │   │   └── UserConfigs/
    │   │       ├── ghostty.conf               # config gerenciada do Ghostty (OLED + ANSI via oled-dark/ghostty.conf)
    │   │       ├── monitors.lua
    │   │       ├── user_decorations.lua
    │   │       ├── user_defaults.lua
    │   │       ├── user_env.lua
    │   │       ├── user_keybinds.lua
    │   │       ├── user_settings.lua
    │   │       ├── user_startup.lua           # wallpaper oled-black.png + guard Wallust -s (--skip-sequences)
    │   │       └── user_window_rules.lua
    │   ├── waybar-weather/
    │   │   ├── config.toml                    # open-meteo + geolocalização apenas estática
    │   │   ├── geolocation                    # fallback padrão: Anápolis - GO
    │   │   ├── anapolis.geo                   # Anápolis - Goiás, Brasil
    │   │   └── curitiba.geo                   # Curitiba - Paraná, Brasil
    │   └── systemd/user/
    │       ├── hypridle.service.d/override.conf
    │       └── swaync.service.d/override.conf
    ├── .local/state/hypr/
    │   └── global_theme                       # base16-grayscale-dark (evita falha do Wallust no OLED)
    ├── Pictures/Wallpapers/
    │   └── oled-black.png
    ├── ubuntu-hyprland-preset.sh              # preset.sh para reinstalação limpa
    └── hyprland-system-fixes.sh               # correções pós-install (AppArmor, GDM, hyprpaper, /var/crash, Wallust -s)
```

Ao reconstruir em um novo Ubuntu 26.04 ou recuperar backup:
1. Rode o instalador do `LinuxBeginnings/Ubuntu-Hyprland` (`-b 26.04`) usando seu `ubuntu-hyprland-preset.sh`.
2. Crie os diretórios de estado/drop-in e aplique seus overrides com `--no-folding` (evita symlinks de diretório que o `systemd` ignora ou que poluem `~/dotfiles` com arquivos de runtime):
   ```bash
   mkdir -p ~/.config/systemd/user/swaync.service.d \
            ~/.config/systemd/user/hypridle.service.d \
            ~/.local/state/hypr
   cd ~/dotfiles && stow --no-folding hypr
   ln -sf ~/.config/hypr/waybar/configs/TOP-OLED-Laptop ~/.config/hypr/waybar/config
   ln -sf ~/.config/hypr/waybar/style/OLED-Monochrome.css ~/.config/hypr/waybar/style.css
   ```
   *(Faça backup dos arquivos padrão em `~/.config/hypr/UserConfigs/` antes, se houver conflito de symlink.)*
3. Aplique as correções de sistema e de sessão:
   ```bash
   sudo bash ~/dotfiles/hypr/hyprland-system-fixes.sh
   systemctl --user daemon-reload
   systemctl --user mask --now hyprpaper.service
   ```
4. No `~/.config/swaync/config.json`, confirme que `"widget-config"` contém `"notifications": {}` (evita warning `notifications: Config not found!`).

---

## 6. Manutenção, Troubleshooting e Rollback Seguro

### Verificar Logs e Recarregar Configurações
```bash
# Ver logs da instalação / compilação
ls -lt ~/Ubuntu-Hyprland/Install-Logs/

# Recarregar configuração do Hyprland em tempo real (sem deslogar)
hyprctl reload

# Diagnóstico de clientes/janelas abertas (útil para descobrir class= nas WindowRules)
hyprctl clients
```

### Voltar para o GNOME a Qualquer Momento (Zero Downtime)
* Faça logout do Hyprland (`Super + Shift + E` ou menu de energia) e selecione **Ubuntu (GNOME)** na tela de login.
* Em caso de tela preta/travamento gráfico, acesse um TTY com `Ctrl + Alt + F3`, inspecione `~/Ubuntu-Hyprland/Install-Logs/` ou `journalctl -b -p err` e reinicie o display manager (`sudo systemctl restart gdm` ou `sddm`).

### Desinstalação Oficial (`uninstall.sh`)
O repositório `LinuxBeginnings/Ubuntu-Hyprland` inclui o script `uninstall.sh` com suporte a modo interativo e flags não-interativas:

```bash
cd ~/Ubuntu-Hyprland

# Simular o que seria removido antes de executar
./uninstall.sh --dry-run

# Desinstalação interativa (menu whiptail)
./uninstall.sh

# Flags disponíveis para uso automatizado: --packages, --dirs, --all, --yes
```

*(Revise os backups criados automaticamente pelo `copy.sh` em `~/.config/` e seu snapshot em `~/backups/pre-hyprland-*/` antes de remover diretórios.)*
