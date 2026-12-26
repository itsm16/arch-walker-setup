# `_` Walker / Omarchy-style Hyprland desktop

This folder is a snapshot of the custom desktop configs and helper scripts from a CachyOS/Arch Linux machine. It recreates the `_` branded Waybar + Walker TUI menus, Hyprland keybindings, scratchpad, TUI calendar, audio/Wi-Fi/wallpaper/capture menus, and matching GTK/terminal themes.

Walker is the launcher/menu engine; Omarchy is the visual theme/style applied on top.

## Where these files can be used

| Environment | Usable? | Notes |
| --- | --- | --- |
| **Arch Linux / CachyOS + Hyprland 0.57.2+ on Wayland** | **Yes, directly (after paths/monitor/apps)** | Original tested environment. Uses Hyprland Lua config (`hl.*`), `hyprctl eval`, UWSM, systemd user services, Waybar, Walker/Elephant. |
| **Other Linux distros (Fedora, NixOS, Debian, etc.) with Hyprland 0.57.2+** | **Mostly yes, with porting** | Install equivalent packages and adjust hard-coded paths, monitor names, app choices, UWSM/systemd setup. |
| **Hyprland older than 0.57** | **No, not without rewriting** | Binds/scripts depend on the Lua dispatcher API (`hl.dsp.*`, `hyprctl eval`) and were tested on 0.57.2. |
| **KDE / GNOME / Sway / other Wayland compositors, or X11** | **No, not as-is** | Bar, launcher, window rules, IPC, autostart, and scripts are Hyprland/GTK/Waybar-specific. Only the visual style/CSS ideas are reusable. |
| **macOS / Windows** | **No** | Not a cross-platform theme or app. Visual design can be recreated separately, but these files depend on Linux/Hyprland/Wayland utilities. |

**Summary:** use this as a **Linux Wayland + Hyprland 0.57.2+ dotfiles snapshot**, not as an OS-independent installer. It is not a full OS image and does not include packages, fonts, wallpapers, or compiled binaries.

## What is included

- `config/hypr/` — Hyprland Lua config, keybindings, window rules, monitors, autostart, legacy `bringactivetotop.sh` (disabled), lock config.
- `config/waybar/` — Waybar layout (`_` menu, workspaces, `S` scratchpad, centered clock/calendar click, live media bar, tray, CPU/BT/net/volume) and styling.
- `config/walker/` — Walker config and four themes:
  - `omarchy-menu` — main TUI menu
  - `omarchy-default` — launcher theme
  - `omarchy-apps` — app-grid theme
  - `omarchy-calendar` — compact TUI calendar popup
- `config/mako/`, `config/swayosd/`, `config/gtk-3.0/`, `config/gtk-4.0/`, `config/kitty/`, `config/alacritty/`, `config/ghostty/`, `config/btop/` — notification, OSD, GTK, terminal, and monitor theming.
- `config/systemd/user/` — `walker.service`, `elephant.service`, plus optional Voxtype/voxmic units.
- `local/bin/` — custom scripts and helpers:
  - `omarchy-menu`, `app-launcher`, `walker-close`
  - `audio-menu`, `wifi-menu`, `wallpaper-menu`, `capture-menu`, `screenshot`, `screenrecord`, `ocr-select`
  - `media-bar`, `media-ctl` (Waybar MPRIS marquee and playback controls)
  - `scratchpad` (toggles the empty blurred special workspace; does not launch a terminal)
  - `calendar-menu` (Walker `omarchy-calendar` popup)
  - plus other existing helpers (`hyprlock`, `webapp-*`, `voxmic-gate`, etc.)

Not included: wallpapers, fonts, compiled binaries (`swaybg`, `hyprpaper`, `uv`, `px0`), browser profiles, app data, secrets, or full backup archives.

## Requirements

### Core (tested on Arch/CachyOS)

Required:

- Linux Wayland session with **Hyprland 0.57.2 or newer** (`hyprland`, `hyprctl` with Lua config support)
- `waybar`
- `mako` (`makoctl`)
- `swayosd` (`swayosd-client`, `swayosd-server`)
- `kitty` (terminal)
- `walker-bin` + `elephant-bin` and Elephant providers (AUR packages on Arch/CachyOS; used for launcher/menu providers)
- `uwsm` (used by `launchPrefix` and `app-launcher`; can be removed, see below)
- `hyprlock`, `swaybg`
- `wl-clipboard` (`wl-copy`, `wl-paste`)
- `hyprpicker` (color picker / screenshot freeze fallback)
- `libnotify` (`notify-send`)
- `jq`
- `python` + `python-gobject` (required by `media-bar`/`media-ctl`, `audio-menu`, and some helper scripts)
- `curl`/`less`/standard shell utilities (`bash`, `awk`, `sed`, `grep`, `pgrep`, `setsid`, `cal`, `date` from base packages)
- `systemd` user session (`systemctl --user`, `systemd-run`)
- `gtk3`, `gtk4` (Walker/GTK theming)
- Font: **JetBrainsMono Nerd Font** (`ttf-jetbrains-mono-nerd`)
- `xdg-utils` (`xdg-open`)

Audio / network:

- `pipewire`, `wireplumber` (`wpctl`)
- `networkmanager` (`nmcli`)

Capture / hardware (used by bindings/menus):

- `grim`, `slurp`
- `swash` (CachyOS/Noctalia screenshot annotator; invoked via `swash --stdin`; copy/save happen from its toolbar)
- `gpu-screen-recorder` (preferred recorder) or `wf-recorder` (fallback)
- `tesseract` + `tesseract-data-eng` (OCR text extraction)
- `brightnessctl`, `playerctl`
- Optional: `socat` only if manually running the disabled legacy `bringactivetotop.sh`

Apps referenced by binds/menus (install or change in `config/hypr/config/variables.lua` / scripts):

- `firefox`
- `dolphin`
- `gnome-text-editor`
- `gnome-calculator`
- `btop`
- `fastfetch`
- `less`
- Optional binds: `tmux`, `yt-dlp`, `lazydocker`, `obsidian`

### Example Arch/CachyOS package install

Official repos:

```bash
sudo pacman -S hyprland waybar mako swayosd kitty uwsm hyprlock swaybg \
  wl-clipboard hyprpicker libnotify jq python systemd procps-ng util-linux \
  gtk3 gtk4 ttf-jetbrains-mono-nerd pipewire wireplumber networkmanager \
  grim slurp gpu-screen-recorder tesseract tesseract-data-eng \
  brightnessctl playerctl xdg-utils firefox dolphin gnome-text-editor \
  gnome-calculator btop fastfetch less
```

AUR (using `yay`, `paru`, or another AUR helper; provider packages may change names over time):

```bash
yay -S walker-bin elephant-bin \
  elephant-bluetooth-bin elephant-calc-bin elephant-clipboard-bin \
  elephant-desktopapplications-bin elephant-files-bin elephant-playerctl-bin \
  elephant-providerlist-bin elephant-runner-bin elephant-symbols-bin \
  elephant-websearch-bin elephant-windows-bin elephant-wireplumber-bin
```

Optional packages:

```bash
sudo pacman -S socat wf-recorder tmux yt-dlp
```

On non-Arch distros, install the packaged equivalents; `walker`/`elephant` may need building from source or a distro-specific package.

## Install / reuse on another Hyprland machine

1. **Back up existing configs first:**

   ```bash
   mv ~/.config ~/.config.backup-$(date +%Y%m%d-%H%M%S)
   ```

2. **Copy files into your home:**

   ```bash
   mkdir -p ~/.config ~/.local/bin
   cp -a config/. ~/.config/
   cp -a local/bin/. ~/.local/bin/
   chmod +x ~/.local/bin/*
   ```

3. **Replace the old username path** (`/home/mg`) with your home path:

   ```bash
   grep -RIl '/home/mg' ~/.config ~/.local/bin 2>/dev/null \
     | xargs -r sed -i "s|/home/mg|$HOME|g"
   ```

4. **Edit hardware/monitor settings:**

   - `~/.config/hypr/config/variables.lua` — set `MONITOR1` to your output from `hyprctl monitors` (original was `DP-2`), set `TERMINAL`, `FILE_MANAGER`, `BROWSER`, `EDITOR`, `CALCULATOR`, and workspace count.
   - `~/.config/hypr/config/monitors.lua` — resolution, scale, refresh, position.
   - `~/.config/hypr/config/inputs.lua` — keyboard/layout/input device options.
   - `~/.config/hypr/config/autostart.lua` — wallpaper path (`swaybg`) and autostart apps.
   - `~/.config/hypr/hyprland.conf` — check `/home/mg/Downloads/walls/...` wallpaper path.

5. **Adjust app paths/settings if needed:**

   - `~/.config/hypr/config/variables.lua`
   - `~/.config/waybar/config.jsonc` (absolute `/home/mg/...` paths are another place to check)
   - `~/.config/systemd/user/voxmic-gate.service` (hard-coded `/home/mg`) — only if using Voxtype.

6. **If you do not use UWSM:**

   - In `~/.config/hypr/config/binds.lua`, change `local launchPrefix = "uwsm app -- "` to `local launchPrefix = ""`.
   - In `~/.local/bin/app-launcher`, replace `exec uwsm app -- walker --width 1143 --height 600` with `exec walker --width 1143 --height 600`.
   - In `~/.local/bin/omarchy-menu`, replace `uwsm stop` shutdown command with your session exit command.

7. **Enable user services:**

   ```bash
   systemctl --user daemon-reload
   systemctl --user enable --now walker.service elephant.service
   ```

8. **Reload/restart the desktop:**

   ```bash
   hyprctl reload
   pkill -x waybar; waybar >/dev/null 2>&1 &
   pkill -x mako; mako >/dev/null 2>&1 &
   pkill -x swayosd-server; swayosd-server --config ~/.config/swayosd/config.toml --style ~/.config/swayosd/style.css >/dev/null 2>&1 &
   systemctl --user restart walker.service
   ```

Do not blindly copy over an existing desktop; merge keybinds and autostart with your current setup.

## Which visual pieces require which software

- **`_` top-left Waybar label, workspaces, `S`, centered clock, tray/CPU/BT/network/volume** → `waybar` + `config/waybar/`
- **Omarchy grouped menus** (`Super+Alt+Space`) → `config/walker/themes/omarchy-menu` + `local/bin/omarchy-menu` + `walker-bin` + `elephant-bin`
- **App launcher** (`Super+Space`) → Walker default theme + `local/bin/app-launcher`
- **TUI calendar** (click centered clock) → `local/bin/calendar-menu` + `config/walker/themes/omarchy-calendar`
- **Live media bar** (beside the clock) → `local/bin/media-bar`, `local/bin/media-ctl`, `config/waybar/`; follows active MPRIS via `playerctld`
- **Scratchpad `S`** → empty special workspace toggled by `Super+S` / `local/bin/scratchpad`; `Super+Alt+S` moves the focused window into it
- **Hyprland binds/rules/window behavior** → `config/hypr/`
- **Notifications/OSD/terminal/GTK theming** → `mako`, `swayosd`, `kitty`/`alacritty`/`ghostty`, GTK CSS
- **Audio/Wi-Fi/capture menus** → `audio-menu` is a persistent Aether-styled GTK4 TUI popup using `wpctl`; `wifi-menu` uses `nmcli`; capture uses `grim`, `slurp`, `swash`, `hyprpicker`, `gpu-screen-recorder`/`wf-recorder`, `tesseract`

## Important notes

- All scripts use the Hyprland 0.57 Lua dispatcher (`hyprctl eval 'hl.dispatch(...)'`). Older Hyprland versions will error with messages like `hl.dispatch: expected a dispatcher`.
- Window focus follows mouse hover (`input:follow_mouse = 2`): hovering over any window tile focuses it immediately (side-by-side, scrolled, stacked). No cursor warp to window center; windows never move or resize on hover. Stacked windows will come forward when focused — this is standard Hyprland behavior. To revert to click-to-focus, set `follow_mouse = 0` in `config/hypr/config/inputs.lua`.
- All screenshot modes capture to a temporary image, stop the freeze picker, and open the swash annotator via `swash --stdin --name "swash-<timestamp>.png"` as a floating window. The temporary capture is removed after swash exits; use swash's toolbar to copy or save (no automatic clipboard overwrite or auto-save), and `Esc` closes/discards. `Super+Ctrl+C` starts region selection directly without opening the capture menu.
- Clicking the Waybar volume segment opens the persistent Aether-styled TUI audio menu (`audio-menu`, GTK4 window class `com.aether.AudioMenu`) in two pages; the TUI separator lines are non-selectable. Page 1 (Audio) shows the Output and Microphone bars above the separator, with `Audio devices >` below it; pressing Enter on Output or Microphone opens a control view that shows only that selected bar in the top prompt with `↑ Increase 5%`, `↑ Increase 1%`, `↓ Decrease 1%`, `↓ Decrease 5%`, Mute/Unmute, and `← Back` below. Page 2 (Audio devices) lists all inputs/outputs with volumes like the original menu plus `Back`. The window updates in place, so the highlighted action stays selected after volume/mute changes with no close/reopen flicker. Selecting a level action refreshes the selected control; selecting a device or pressing Back from devices sets the default when appropriate and returns to page 1 with Output selected; `Esc` closes. Volume is applied with `wpctl set-volume @DEFAULT_AUDIO_SINK@` / `@DEFAULT_AUDIO_SOURCE@`; right-click mute and scroll steps remain on the Waybar module.
- The Waybar media segment (`group/media`) stays beside the clock, shows a fixed 32-character title window with scrolling for long titles, click-to-reveal `<`, `||`/`▶`, `>` controls, and right-click stop/resume. It remembers the last track in `$XDG_RUNTIME_DIR/aether-media-state.json` so a stopped track remains visible until resumed. Detection is MPRIS-based: it follows active browser/video/OS players exposed through `playerctld` (one player per browser instance, not individual tabs); if a browser removes its MPRIS player after stop, resume cannot control it.
- Waybar pulseaudio scroll-up/scroll-down uses raw `swayosd-client` (no notifications). The center-bottom swayosd OSD shows volume % via `show_percentage = true` in `config/swayosd/config.toml`. Media keys (XF86Audio*) still use swayosd-client directly.
- The scratchpad is an empty blurred special workspace toggled by `Super+S` and the Waybar `S` button; it does not launch a terminal. Use `Super+Alt+S` to move the focused window into it.
- The calendar popup uses `LC_ALL=C cal --color=never -3` with the gaps between the three month columns doubled from two to four spaces (68 columns wide), so the months stay clearly separated in the 884x403 popup.
- Scrolling on the Waybar workspace indicators switches desktops back and forth via Waybar's `enable-bar-scroll` workspace cycling (previous/next existing workspace); clicking a workspace still activates it.
- Standard Walker surfaces (app launcher, clipboard/window/Bluetooth pickers, Aether menus) use `--width 1143 --height 600` with `propagate-natural-height/width` disabled in the `omarchy-default`, `omarchy-menu`, and `omarchy-apps` layouts so content changes never resize the window. The calendar stays fixed at 884x403; input-only prompts stay compact. TUI text is 15.6px (14.3px for error text), 30% above the original 12px/11px.
- Wallpapers, fonts, and compiled binaries are **not** in this folder; add your own images/fonts and update paths.
- This snapshot was taken from a single-monitor setup (`DP-2`, 1920x1080, Quadro T1000). Multi-monitor, different DPI, NVIDIA, Bluetooth, and audio device quirks will need local adjustment.
- No installer is included; the commands above are a manual deployment guide.

## Tested Walker menus

The following Walker menus have been tested on this system:

| Menu | Keybind / Trigger | Status | Notes |
| --- | --- | --- | --- |
| App launcher | `Super+Space` | **Tested** | Opens Walker default theme on main workspace |
| Omarchy menu | `Super+Alt+Space` | **Tested** | Main Omarchy TUI menu |
| Sound / Audio | Waybar volume + `audio-menu` | **Tested** | GTK4 TUI popup (not Walker dmenu) |
| Calendar | Waybar centered clock click | **Tested** | `omarchy-calendar` popup |
| Todo list | `Super+Ctrl+T`, `Super+Ctrl+N` | **Tested** | Walker `omarchy-menu` overlay |

The following Walker menus are **NOT fully tested** — use with caution:

| Menu | Keybind / Trigger | Status | Notes |
| --- | --- | --- | --- |
| Wallpaper | Wallpaper menu | **Not tested** | Needs verification |
| Wi-Fi | Waybar Wi-Fi segment | **Not supported** | `wifi-menu` exists but Bluetooth/Wi-Fi quirks not verified |
| Bluetooth | Walker Bluetooth picker | **Not supported** | Bluetooth provider may not be installed |
| Capture | Capture menu | **Not tested** | Screenshot/screenrecord/OCR/color picker |
| Keybinds | `Super+K` | **Not tested** | Lists Hyprland keybinds |
| Omarchy AUR | Install → AUR menu | **Not tested** | Requires `yay` |

### Known issue: Walker menus reopen scratchpad after Enter

If you click `S` on Waybar to leave scratchpad, then immediately open a Walker menu (app, todo, calendar, etc.) and hit **Enter**, you may end up back on scratchpad — as if you clicked `S` again.

**Root cause:** Race condition with Hyprland's special workspace. When you click `S` to leave scratchpad, Hyprland needs a moment to complete the workspace switch. If you open Walker immediately, it may open on the special workspace (or Hyprland reverts to it when Walker closes). Audio-menu works fine because it's a slower GTK app, giving Hyprland time to finish switching.

**Workarounds:**
1. **Wait 1-2 seconds** after clicking `S` on Waybar before opening any Walker menu
2. **Use keybinds instead of Waybar buttons** (`Super+Space` for app, `Super+Ctrl+T` for todo, `Super+Alt+Space` for Omarchy menu)
3. **Open Walker first, then toggle scratchpad** — don't leave scratchpad and immediately open Walker

## Recent changes (this session)

### `config/hypr/config/inputs.lua`
- `input.follow_mouse` changed from `0` to `2` — hover-to-focus enabled. Hover over any window tile to focus it (side-by-side, scrolled tape, stacked). No cursor warp; windows stay put.

### `config/hypr/config/binds.lua`
- `Super+K` now opens `~/.local/bin/keybinds-menu` (Walker overlay listing all keybinds) instead of `kitty -e 'hyprctl binds | less'`. Same full-screen overlay style as Super+Space.

### `local/bin/keybinds-menu` (new)
- Script that lists all Hyprland keybinds via `hyprctl binds` into Walker (`--dmenu`), themed `omarchy-menu`, `1143x600`. Closes walker/clipboard menu if already open (single overlay rule).

### `local/bin/app-launcher` (Super+Space)
- Added: starts `walker --gapplication-service` first if not running, then launches walker window. Fixes "stuck on loading" when Super+Space was pressed before the walker service existed.
- Added: closes `clipboard-menu` before opening walker (single overlay rule).

### `local/bin/clipboard-menu` (Super+V)
- Removed `P pin / unpin` from bottom hint — now reads `↵ copy   ctrl+p toggle   del remove   esc close`. Ctrl+P toggle and row P button still work.
- Added `walker --close` before opening, so Super+V closes walker if it's open (single overlay rule).
- Added 500ms rate-limit cooldown on `remove_selected` so rapid delete spam can't crash the elephant daemon.

### `config/systemd/user/elephant.service`
- `Restart=on-failure` → `Restart=always`; added `RestartSec=5`, `StartLimitBurst=10`, `StartLimitIntervalSec=60`. Auto-recovers from crashes instead of hitting `start-limit-hit` and giving up.

### Single-overlay rule (enforced across all menus)

Only **one overlay** (Walker dmenu or audio-menu) is open at a time. Every menu script closes any existing Walker instance **and** audio-menu before opening:

| When opening | Closes first |
| --- | --- |
| Any Walker dmenu (todo, app, calendar, wallpaper, capture, wifi, keybinds, omarchy-menu, omarchy-aur) | Any existing Walker dmenu + audio-menu |
| audio-menu (sound) | Any existing Walker dmenu + clipboard-menu |

This means you cannot have audio-menu open and then open calendar-menu — audio-menu will close first. Similarly, opening any Walker menu closes audio-menu if it was open.

**Workaround for scratchpad issue:** If you're on the scratchpad workspace (`special:special`) when you open a Walker menu, the menu opens on scratchpad. When it closes, you're back on scratchpad. Switch to a normal workspace (`Super+1`) before opening any Walker menu.

### Todo list (new)
- `local/bin/todo` — bash helper: `todo add <text>`, `list`, `toggle <n>`, `rm <n>`. Stores in `~/.todos` (plain text, `[ ]` / `[✓]`).
- `local/bin/todo-add` — kitty prompt: type and press Enter to add. Super+W closes the window.
- `local/bin/todo-menu` — Walker dmenu overlay showing todos with `[ ]` / `[-]` check marks. Click a todo → choose **Toggle** / **Delete** (no Cancel option — Esc goes back). List refreshes instantly after any action. Press Esc on the main list to exit.
- `local/bin/todo-delete-menu` — Walker dmenu overlay showing todos. Click a todo to delete it immediately.
- Waybar `custom/todo` module: shows `T` on the bar (right of S). Left-click opens toggle menu; right-click opens delete menu.
- Keybind: `Super+Ctrl+T` opens toggle menu; `Super+Ctrl+N` opens add prompt.
- Single-overlay rule applies: opening any todo menu closes clipboard-menu/walker if open.

### AUR installer (new)
- `local/bin/omarchy-aur` — Walker dmenu AUR installer. Open via **Install → AUR** in the Omarchy menu (`Super+Alt+Space`). Loops so you can search again without closing: type → see results → select to install (in kitty) or search again. Requires `yay`.
- Single-overlay rule applies: closing clipboard-menu/walker if open.
