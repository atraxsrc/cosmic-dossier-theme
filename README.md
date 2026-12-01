<div align="center">

# COSMIC · Dossier

![Dossier palette](assets/palette.png)

Pop!_OS 24.04 on COSMIC in stone grey, olive and rust: desktop, terminal,
shell, Firefox, Brave, cursor, wallpapers. The light half of a pair; the dark half is
[cosmic-noir-theme](https://github.com/atraxsrc/cosmic-noir-theme).

![Pop!_OS](https://img.shields.io/badge/Pop!_OS-24.04_LTS-953b19?style=for-the-badge&logo=popos&logoColor=white)
![COSMIC](https://img.shields.io/badge/COSMIC-1.0.0-51573b?style=for-the-badge)
![Dossier](https://img.shields.io/badge/Theme-Dossier-d0d0c8?style=for-the-badge&labelColor=953b19)
![Firefox](https://img.shields.io/badge/Firefox-Dossier-953b19?style=for-the-badge&logo=firefox-browser&logoColor=white)
[![Gallery](https://img.shields.io/badge/Gallery-All_rices-953b19?style=for-the-badge)](https://atraxsrc.github.io/cosmic-rices/)
![License](https://img.shields.io/badge/License-MIT-59574d?style=for-the-badge)

</div>

---
![Pop!_OS COSMIC desktop with the Dossier theme](assets/screenshot.png)

## Palette

From The Greek palette: manila-grey paper, dark olive, a rust accent.
Text roles use the source's darker rust and a deeper red so everything reads at 4.5:1 or
better on the window background; the brighter source orange stays for the
terminal cursor and btop highlights. As in the original, the terminal is an
opaque pane a step darker than the desktop, and the window border is a thin
grey edge rather than an accent.

| Role | Color | Hex |
|------|-------|-----|
| Background | ![#d0d0c8](https://placehold.co/12x12/d0d0c8/d0d0c8.png) Stone | ![#D0D0C8](https://placehold.co/12x12/d0d0c8/d0d0c8.png) `#D0D0C8` |
| Containers | ![#dcdcd4](https://placehold.co/12x12/dcdcd4/dcdcd4.png) Paper / Card | ![#DCDCD4](https://placehold.co/12x12/dcdcd4/dcdcd4.png) `#DCDCD4` / ![#E4E4DC](https://placehold.co/12x12/e4e4dc/e4e4dc.png) `#E4E4DC` |
| Terminal | ![#c7c7c0](https://placehold.co/12x12/c7c7c0/c7c7c0.png) Pane | ![#C7C7C0](https://placehold.co/12x12/c7c7c0/c7c7c0.png) `#C7C7C0` |
| Text | ![#242424](https://placehold.co/12x12/242424/242424.png) Ink | ![#242424](https://placehold.co/12x12/242424/242424.png) `#242424` |
| Accent | ![#953b19](https://placehold.co/12x12/953b19/953b19.png) Rust | ![#953B19](https://placehold.co/12x12/953b19/953b19.png) `#953B19` |
| Highlight | ![#de6a41](https://placehold.co/12x12/de6a41/de6a41.png) Orange (cursor, btop highlights) | ![#DE6A41](https://placehold.co/12x12/de6a41/de6a41.png) `#DE6A41` |
| Success | ![#51573b](https://placehold.co/12x12/51573b/51573b.png) Olive | ![#51573B](https://placehold.co/12x12/51573b/51573b.png) `#51573B` |
| Warning | ![#754e3e](https://placehold.co/12x12/754e3e/754e3e.png) Brown | ![#754E3E](https://placehold.co/12x12/754e3e/754e3e.png) `#754E3E` |
| Error | ![#a80026](https://placehold.co/12x12/a80026/a80026.png) Red | ![#A80026](https://placehold.co/12x12/a80026/a80026.png) `#A80026` |
| Khaki | ![#43432b](https://placehold.co/12x12/43432b/43432b.png) Directories | ![#43432B](https://placehold.co/12x12/43432b/43432b.png) `#43432B` |
| Wine | ![#6b1f2f](https://placehold.co/12x12/6b1f2f/6b1f2f.png) Symlinks | ![#6B1F2F](https://placehold.co/12x12/6b1f2f/6b1f2f.png) `#6B1F2F` |
| Muted | ![#59574d](https://placehold.co/12x12/59574d/59574d.png) Secondary text | ![#59574D](https://placehold.co/12x12/59574d/59574d.png) `#59574D` |
| Border | ![#6c6c64](https://placehold.co/12x12/6c6c64/6c6c64.png) Window hint | ![#6C6C64](https://placehold.co/12x12/6c6c64/6c6c64.png) `#6C6C64` |
| Dim | ![#6b7360](https://placehold.co/12x12/6b7360/6b7360.png) Comments | ![#6B7360](https://placehold.co/12x12/6b7360/6b7360.png) `#6B7360` |

| Role | Dossier | Noir |
|------|---------|------|
| Background | ![#D0D0C8](https://placehold.co/12x12/d0d0c8/d0d0c8.png) `#D0D0C8` | ![#171717](https://placehold.co/12x12/171717/171717.png) `#171717` |
| Text | ![#242424](https://placehold.co/12x12/242424/242424.png) `#242424` | ![#CCD0CF](https://placehold.co/12x12/ccd0cf/ccd0cf.png) `#CCD0CF` |
| Accent | ![#953B19](https://placehold.co/12x12/953b19/953b19.png) `#953B19` | ![#F25623](https://placehold.co/12x12/f25623/f25623.png) `#F25623` |
| Success | ![#51573B](https://placehold.co/12x12/51573b/51573b.png) `#51573B` | ![#88A57D](https://placehold.co/12x12/88a57d/88a57d.png) `#88A57D` |

---

## Repo Structure

```
.
├── alacritty
│   ├── dossier.toml             # Alacritty colour scheme
│   └── install.sh
├── bat
│   ├── Dossier.tmTheme          # bat syntax theme (delta uses it too)
│   ├── config                   # --theme="Dossier"
│   └── install.sh
├── brave
│   ├── theme                    # Chromium theme (manifest + icons), Load unpacked
│   └── README.md
├── btop
│   └── Dossier.theme            # btop colour theme
├── claude-desktop
│   ├── cosmic-noir.jsonc        # Claude Desktop theme (claude-desktop-extra), dark + light
│   └── install.sh
├── cosmic
│   ├── Dossier.ron              # COSMIC Appearance import (Light)
│   ├── config/                  # baseline settings: fonts, icons, terminal look
│   └── install.sh
├── cosmic-term
│   └── Dossier-term.ron         # COSMIC Terminal colour scheme (Light)
├── cursors
│   ├── Oxygen-Dossier-*/         # cursor themes, one per icon colour, patched for COSMIC apps
│   ├── install.sh
│   ├── uninstall.sh
│   └── README.md
├── delta
│   ├── dossier.gitconfig        # delta (git pager) colours, [include] it from ~/.gitconfig
│   └── install.sh
├── discord
│   ├── cosmic-noir.theme.css    # Vencord / Vesktop theme, Noir (dark) + Dossier (light)
│   └── install.sh
├── ghostty
│   ├── Dossier                  # Ghostty theme
│   └── install.sh
├── gtk
│   ├── dossier.css              # GTK 3 / 4 named colours for non-COSMIC apps
│   └── install.sh
├── helix
│   ├── dossier.toml             # Helix theme
│   └── install.sh
├── icons
│   └── install.sh               # Cosmic-Dossier icon pack from cosmic-icon-themes
├── fastfetch
│   ├── config.jsonc             # rust / khaki fastfetch config
│   ├── cosmic.txt               # COSMIC logo
│   └── install.sh
├── firefox
│   ├── theme                    # Cosmic Dossier theme add-on (manifest + icons)
│   ├── chrome
│   │   ├── userChrome.css       # rounded chrome, paper menus, rust hover
│   │   └── userContent.css      # new tab accents, blank tiles
│   ├── install.sh
│   └── README.md
├── kitty
│   ├── Dossier.conf             # kitty colour scheme
│   └── install.sh
├── lazygit
│   ├── dossier.yml              # lazygit colours only, stacked on your config.yml
│   └── install.sh
├── lsd
│   ├── config.yaml              # theme: custom
│   ├── colors.yaml              # permission / size / date / git columns
│   └── install.sh
├── notesnook
│   └── cosmic-dossier.json      # Notesnook theme, Dossier (light)
├── nvim                         # Neovim colorscheme, LazyVim spec, RON syntax, install.sh
├── obsidian
│   ├── cosmic-noir.css          # CSS snippet, Noir (dark) + Dossier (light)
│   └── install.sh
├── qt
│   ├── Dossier.conf             # qt5ct / qt6ct colour scheme
│   └── install.sh
├── starship
│   ├── starship.toml            # prompt, palette colours
│   └── install.sh
├── telegram
│   ├── colors.tdesktop-theme    # Telegram Desktop colour scheme (source)
│   ├── cosmic-dossier.tdesktop-theme  # built theme, open this in Telegram
│   └── build.sh                 # rebuilds it, optionally with a wallpaper
├── vscode
│   ├── themes/                  # Cursor / VS Code colour themes, Noir (dark) + Dossier (light)
│   ├── package.json             # extension manifest
│   ├── install.sh               # packs a .vsix, installs it with cursor --install-extension
│   └── README.md
├── scripts
│   └── update_system.sh         # nala + flatpak, dark ANSI for a light terminal
├── wezterm
│   ├── dossier.lua              # WezTerm colours, config.colors = require("dossier")
│   └── install.sh
├── zsh
│   ├── dossier.zsh              # LS_COLORS, highlighting colours, aliases, starship, lazygit
│   └── install.sh
├── assets
│   ├── cursors/                 # cursor preview
│   ├── cosmic-term/             # scheme previews for cosmic-term/README.md
│   ├── palette.png              # the 16 terminal colours, under the title
│   ├── screenshot.png           # README screenshot
│   └── wallpaper.png            # the ink portrait on the bare desktop
├── backgrounds/                 # wallpapers, dossier-<subject>.png (see Icons and wallpaper)
├── docs
│   └── showcase.md              # the rice describing itself, for the Postilla pane of the screenshot
├── LICENSE
└── README.md
```

---

## COSMIC Desktop

**Theme pack (COSMIC 1.12 or later):** download
[Dossier.zip](https://github.com/atraxsrc/cosmic-dossier-theme/releases/latest/download/Dossier.zip),
then Settings → Desktop → Appearance → **Import** and pick it. One file
sets the theme, wallpaper and fonts, and adds Dossier to the Light themes there.
Icons still come from `./icons/install.sh` (see Icons below), and the
terminals, apps and cursor from their own sections.

Without the pack:

This is a **Light** theme, so it goes in COSMIC's Light slot:

Settings → Desktop → Appearance → **Light** → **Import** → `cosmic/Dossier.ron`

Or from a terminal in this folder, which takes the whole file:

```bash
cosmic-settings appearance import cosmic/Dossier.ron
```

Since the COSMIC builds after 1.11.0 the **Import** button keeps your current
frosted glass (level, on/off per surface, opacity), gaps and active hint, and
takes only the colours, corners, fonts and icons from the file. The terminal
command applies this rice's frosted glass too, and so does `themebox flip`.

Accent is rust ![#953B19](https://placehold.co/12x12/953b19/953b19.png) `#953B19`; the window hint border is the mid neutral ![#6C6C64](https://placehold.co/12x12/6c6c64/6c6c64.png) `#6C6C64`,
a thin grey edge like the original instead of an accent ring.
Use the `+` control if you want a custom swatch.

Frosted glass is on in the `.ron` at `frosted: Low` with an opacity table of
0.66 to 0.96, tinted with the palette's middle neutral, for windows, panel,
applets and system UI (maximized apps stay solid), and corners are squared
(`radius_*: 2.0`), the same as the DarkGold baseline. Adjust frosted glass on
Appearance → Style → Frosted glass after import; the Import button keeps those sliders.

Export from Appearance if you tweak backgrounds / tints so you do not lose them.

Pairing tip: import `Noir.ron` from
[cosmic-noir-theme](https://github.com/atraxsrc/cosmic-noir-theme) into the
Dark slot and COSMIC's Dark / Light toggle flips between the two. Wallpaper,
Firefox and the shell layer do not follow the toggle; those are per-rice files.

### Baseline settings

`cosmic/config/` holds the settings that make up the look and rarely change
(panel, dock, applets and shortcuts are left out on purpose):

| Where | Setting |
|-------|---------|
| Fonts | Interface `Maple Normal UI`, monospace `Maple Mono Normal`, both in `fonts/` |
| Icons | Cosmic-Dossier-Ink |
| Windows | Minimize / maximize buttons hidden, theme applied to GNOME apps |
| Terminal | Maple Mono 15 (weights 500 / bold 800 / dim 300), opaque, no header bar, Dossier (light scheme) |

Run `./fonts/install.sh` (the two COSMIC fonts, shipped in this repo), install the
Cosmic-Dossier icons (see Icons below) and import the terminal scheme first, then:

```bash
./cosmic/install.sh
```

It backs up each file it replaces to `*.bak` and COSMIC applies it live.

---

## COSMIC Terminal

The desktop `.ron` does not colour ANSI text.

1. COSMIC Terminal → **View → Color schemes…** (not Settings → Appearance)
2. **Light** tab → **Import** → `cosmic-term/Dossier-term.ron`
3. View → Settings → Appearance → Color scheme (light) → **Dossier**

If a profile is set as default, set the scheme on that profile too or the
dropdown will look like it did nothing.

Ink text on an opaque pane ![#C7C7C0](https://placehold.co/12x12/c7c7c0/c7c7c0.png) `#C7C7C0`, a step darker than the desktop like the
original; red for errors, olive for strings and success, rust in the
yellow slot, khaki for directories, wine for cyan. Bright colours are deeper,
dim colours lighter, so bold and dim still read on a light background. On the
pane rust, brown and muted land at 4.2 to 4.3:1, a little under the 4.5:1 the
window background keeps; drop the `background` line from the scheme to get the
window colour back.

If ink is not the plain text you want, there are five other variants
with the same ANSI colours, from Muted ![#59574D](https://placehold.co/12x12/59574d/59574d.png) `#59574D` to
Charcoal ![#383835](https://placehold.co/12x12/383835/383835.png) `#383835`. Previews and which to
pick: [`cosmic-term/README.md`](cosmic-term/README.md).

---

## Firefox

Two layers:

1. **Theme (colours):** install
   **[cosmic-dossier-theme on addons.mozilla.org](https://addons.mozilla.org/en-US/firefox/addon/cosmic-dossier-theme/)**.
   This is the main look.
2. **Stylesheets (optional):** `firefox/chrome/` adds rounded corners, rust
   menu hover, rust accents and blank new-tab tiles on top of the add-on
   (they also work with Firefox's built-in Light theme):

```bash
./firefox/install.sh
```

Fully quit Firefox afterward. Details and CSS rules: [`firefox/README.md`](firefox/README.md).

---

## Brave

`brave/theme` is a Chromium theme with the Firefox theme's colours: stone
frame, paper toolbar, olive icons and inactive tabs, rust on the active tab.
Brave, Chrome, Chromium and Edge take it, and it loads straight from the
clone, so no Chrome Web Store or Google account is needed:

`brave://extensions` → **Developer mode** → **Load unpacked** → `brave/theme`

Leave the clone in place, Brave keeps reading the folder. Colours, limits and
packing a `.crx`: [`brave/README.md`](brave/README.md).

---

## Claude Desktop

For the unofficial [claude-desktop-extra](https://github.com/patrickjaja/claude-desktop-extra)
Linux build. `claude-desktop/cosmic-noir.jsonc` is one theme with both halves:
Noir in dark mode and Dossier in light mode, so Claude's own
Settings → Appearance toggle switches between the two rices.
Colours come from `cosmic/*.ron`, contrast-checked (text and button text
4.5:1, accents 3:1).

```bash
./claude-desktop/install.sh
```

It copies the file into `~/.config/Claude/themes.d/`. Then press
<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd> in Claude Desktop and pick **cosmic-noir**.

The same file ships in [`cosmic-noir-theme`](https://github.com/atraxsrc/cosmic-noir-theme),
so installing from either repo gives the same theme.

---

## Cursor editor

`vscode/` is a colour theme extension for [Cursor](https://cursor.com) with
both halves of the pair: **Cosmic Noir** and **Cosmic Dossier**. It is a plain
VS Code theme extension, so VS Code and VSCodium take it too, and the same
folder ships in cosmic-noir-theme. Code is coloured the way Neovim is in
each rice; the workbench takes the desktop's window and container colours,
with the accent on the active tab, buttons and menu highlight, and the
integrated terminal uses the COSMIC Terminal scheme. Cursor builds its Agent
and chat panels from the same theme colours, so they follow along.

```bash
./vscode/install.sh
```

It packs `vscode/` into a `.vsix` and installs it with
`cursor --install-extension`; run it again after editing the theme. Then press
<kbd>Ctrl</kbd>+<kbd>K</kbd> <kbd>Ctrl</kbd>+<kbd>T</kbd> in Cursor and pick
**Cosmic Dossier**. Three lines in Cursor's `settings.json` make it follow
COSMIC's Dark / Light toggle between Noir and Dossier; they, the colours and
the contrast notes are in [`vscode/README.md`](vscode/README.md).

---

## Telegram

`telegram/cosmic-dossier.tdesktop-theme` is a Telegram Desktop theme: stone
chat list and background, paper incoming and pale-olive outgoing bubbles, rust
for the accent, links, unread badges and buttons (with stone text on them),
olive for online status and read ticks. Group member names use the rice's
terminal colours. Text and badge colours are contrast-checked at 4.5:1 or
better, except disabled menu items.

Settings → Chat Settings → Chat wallpaper → **Choose from file** →
`telegram/cosmic-dossier.tdesktop-theme` → **Apply this theme**.

The colours live in `telegram/colors.tdesktop-theme`, which is plain text;
`build.sh` zips it with the chat background into the `.tdesktop-theme`. The
background is the plain window colour; to put a wallpaper behind the chat instead
(ImageMagick re-encodes it to a 2560px JPEG, Telegram caps theme files at 5 MB):

```bash
./telegram/build.sh --wallpaper backgrounds/dossier-anime.png
```

Built against Telegram Desktop 7.3.1. Calls, group calls, statistics charts and
premium badges keep Telegram's own colours.

Telegram has no dark / light pairing, so Noir, the dark half, ships its own
theme.

---

## GTK and Qt apps

COSMIC colours GTK apps itself when Appearance → **Apply theme to GNOME apps**
is on (the baseline config turns it on). `gtk/dossier.css` is the same palette
pinned by hand for GTK 3 and GTK 4 / libadwaita apps: windows and lists on
![#D0D0C8](https://placehold.co/12x12/d0d0c8/d0d0c8.png) `#D0D0C8`, cards, popovers and dialogs on ![#DCDCD4](https://placehold.co/12x12/dcdcd4/dcdcd4.png) `#DCDCD4`, text in ![#242424](https://placehold.co/12x12/242424/242424.png) `#242424`, selection
and accent in ![#953B19](https://placehold.co/12x12/953b19/953b19.png) `#953B19` with ![#D0D0C8](https://placehold.co/12x12/d0d0c8/d0d0c8.png) `#D0D0C8` text on it, ![#51573B](https://placehold.co/12x12/51573b/51573b.png) `#51573B` for
success and ![#754E3E](https://placehold.co/12x12/754e3e/754e3e.png) `#754E3E` for warnings. It only sets the named colours, so
widgets keep their stock shapes, and it also works where COSMIC's toggle does
not reach (another desktop, Flatpak apps given access to `~/.config/gtk-4.0`).

```bash
./gtk/install.sh
```

It copies the file to `~/.config/gtk-3.0/` and `~/.config/gtk-4.0/` and adds
`@import url("dossier.css");` to `gtk.css` there, after COSMIC's own import so
these colours win (backup in `gtk.css.bak`); another rice's import is
commented out. Restart GTK apps.

`qt/Dossier.conf` is a colour scheme for [qt5ct](https://github.com/desktop-app/qt5ct)
/ [qt6ct](https://github.com/trialuser02/qt6ct): windows on ![#D0D0C8](https://placehold.co/12x12/d0d0c8/d0d0c8.png) `#D0D0C8`, text
fields and lists on ![#E4E4DC](https://placehold.co/12x12/e4e4dc/e4e4dc.png) `#E4E4DC`, buttons and tooltips on ![#DCDCD4](https://placehold.co/12x12/dcdcd4/dcdcd4.png) `#DCDCD4`, text in
![#242424](https://placehold.co/12x12/242424/242424.png) `#242424`, ![#953B19](https://placehold.co/12x12/953b19/953b19.png) `#953B19` for the highlight and links, placeholders in ![#59574D](https://placehold.co/12x12/59574d/59574d.png) `#59574D`,
disabled text in ![#6B7360](https://placehold.co/12x12/6b7360/6b7360.png) `#6B7360`.

```bash
./qt/install.sh
# qt6ct → Appearance → Color scheme → Dossier, Palette: Custom → Apply
```

Qt apps read it with `QT_QPA_PLATFORMTHEME=qt6ct` (or `qt5ct`) in the
environment; `~/.config/environment.d/` or your `~/.zshrc` is the place.

Text and secondary text read at 5.0:1 or better on the window, container and
field colours; disabled, placeholder and dim text, like comments elsewhere in
the rice, at 3.2:1.

---

## Obsidian

`obsidian/cosmic-noir.css` is a CSS snippet with both halves of the pair:
Noir in dark mode, Dossier in light mode, so with Settings →
Appearance → Base color scheme → **Adapt to system** Obsidian follows COSMIC's
Dark / Light toggle. Editor on ![#D0D0C8](https://placehold.co/12x12/d0d0c8/d0d0c8.png) `#D0D0C8`, sidebars on ![#DCDCD4](https://placehold.co/12x12/dcdcd4/dcdcd4.png) `#DCDCD4`, text in ![#242424](https://placehold.co/12x12/242424/242424.png) `#242424`,
links and accent in ![#8E3818](https://placehold.co/12x12/8e3818/8e3818.png) `#8E3818`, headings coloured like Neovim's
(![#8E3818](https://placehold.co/12x12/8e3818/8e3818.png) `#8E3818` / ![#43432B](https://placehold.co/12x12/43432b/43432b.png) `#43432B` / ![#6B1F2F](https://placehold.co/12x12/6b1f2f/6b1f2f.png) `#6B1F2F`), code and checkboxes in ![#51573B](https://placehold.co/12x12/51573b/51573b.png) `#51573B`, tags
in ![#43432B](https://placehold.co/12x12/43432b/43432b.png) `#43432B`. The same file ships in cosmic-noir-theme.

```bash
./obsidian/install.sh ~/path/to/vault
# Settings → Appearance → CSS snippets → cosmic-noir
```

It copies the file into the vault's `.obsidian/snippets/`. Snippets are per
vault, so run it once per vault.

---

## Notesnook

`notesnook/cosmic-dossier.json` is a [Notesnook](https://notesnook.com/) theme for Dossier,
built from the same palette as the Obsidian snippet: window, list and sidebar
backgrounds, text, accent, selection and the error / success colours. A
Notesnook theme holds one colour scheme, so the Noir half ships as
`notesnook/cosmic-noir.json` in cosmic-noir-theme; load both if you switch between
dark and light.

```text
Notesnook → Settings → Appearance → Themes → Load from file
→ pick notesnook/cosmic-dossier.json → Set as default
```

---

## Discord

`discord/cosmic-noir.theme.css` is a theme for [Vencord](https://vencord.dev/)
and [Vesktop](https://github.com/Vencord/Vesktop), colours only: chat on
![#D0D0C8](https://placehold.co/12x12/d0d0c8/d0d0c8.png) `#D0D0C8`, sidebars and inputs on ![#DCDCD4](https://placehold.co/12x12/dcdcd4/dcdcd4.png) `#DCDCD4`, server list on ![#BBBBB4](https://placehold.co/12x12/bbbbb4/bbbbb4.png) `#BBBBB4`, text in
![#242424](https://placehold.co/12x12/242424/242424.png) `#242424`, channel names in ![#555349](https://placehold.co/12x12/555349/555349.png) `#555349`, accent, mentions and links in
![#953B19](https://placehold.co/12x12/953b19/953b19.png) `#953B19`, ![#51573B](https://placehold.co/12x12/51573b/51573b.png) `#51573B` for online and positive, ![#754E3E](https://placehold.co/12x12/754e3e/754e3e.png) `#754E3E` for
warnings. The light half is Dossier and the dark half Noir, so
with Appearance → Theme → **Sync with computer** it follows COSMIC's toggle.
The same file ships in cosmic-noir-theme.

```bash
./discord/install.sh
# Settings → Vencord → Themes → Load missing themes → Cosmic Noir
```

It copies the file into every Vencord and Vesktop config folder it finds:
`~/.config/Vencord/themes/`, `~/.config/vesktop/themes/`, and for the Flatpak
builds `~/.var/app/com.discordapp.Discord/config/Vencord/themes/` and
`~/.var/app/dev.vencord.Vesktop/config/vesktop/themes/`. Discord renames its CSS
variables now and then; the file sets both the long-standing names and the
2025 visual-refresh names. Text on the surfaces is 5.0:1 or better; the text on
Discord's own accent-coloured buttons stays its white, at 7.2:1.

---

## Cursor

**Oxygen** cursors recoloured to the icon colours, one per folder colour of the
Cosmic-Dossier icon pack: **Rust** (default), **Olive**, **Ink**. Patched with the cursor
names COSMIC apps ask for. COSMIC has no cursor picker yet, so the script sets it:

```bash
./cursors/install.sh                      # Rust
./cursors/install.sh --variant Olive     # or another, see --list
reboot
```

Previews, what the script touches, how to undo it and how the colours are made:
[`cursors/README.md`](cursors/README.md).

---

## Scripts

### `update_system.sh`

nala + flatpak updater. Headers in olive-black, info in khaki, success in
olive, errors in red; the banner ramps from olive-black to khaki. All dark
enough for a light terminal.

```bash
chmod +x scripts/update_system.sh
./scripts/update_system.sh
```

---

## Terminal extras

Need a [Nerd Font](https://www.nerdfonts.com/) in the terminal for the icons
(Maple Mono NFM in the baseline above).

### kitty, Alacritty, WezTerm, Ghostty

The COSMIC Terminal scheme for other terminals, one file each with the same
sixteen ANSI colours, text in ![#242424](https://placehold.co/12x12/242424/242424.png) `#242424`, the cursor in ![#DE6A41](https://placehold.co/12x12/de6a41/de6a41.png) `#DE6A41` and the
selection on ![#ACACA6](https://placehold.co/12x12/acaca6/acaca6.png) `#ACACA6`. Each installer copies the file next to that terminal's
config and backs up what it replaces; the one include line you add is
printed, and is in the comment at the top of each file:

```bash
./kitty/install.sh        # ~/.config/kitty/themes/Dossier.conf       kitty.conf:     include themes/Dossier.conf
./alacritty/install.sh    # ~/.config/alacritty/themes/dossier.toml   alacritty.toml: [general] import = ["~/.config/alacritty/themes/dossier.toml"]
./wezterm/install.sh      # ~/.config/wezterm/dossier.lua             wezterm.lua:    config.colors = require("dossier")
./ghostty/install.sh      # ~/.config/ghostty/themes/Dossier          config:         theme = Dossier
```

Ghostty and WezTerm can follow COSMIC's Dark / Light toggle once the Noir
half is installed from its repo as well: `theme = dark:Noir,light:Dossier` in
Ghostty, and in WezTerm

```lua
local dark = (wezterm.gui and wezterm.gui.get_appearance() or "Dark"):find("Dark")
config.colors = require(dark and "noir" or "dossier")
```

kitty and Alacritty have no such switch; include the other file instead.

### starship

`starship/starship.toml` is close to the defaults with the palette declared
once as `[palettes.dossier]` and used by name: the directory in ![#555349](https://placehold.co/12x12/555349/555349.png) `#555349`,
the branch in ![#43432B](https://placehold.co/12x12/43432b/43432b.png) `#43432B`, ![#754E3E](https://placehold.co/12x12/754e3e/754e3e.png) `#754E3E` for a dirty tree, a ![#51573B](https://placehold.co/12x12/51573b/51573b.png) `#51573B` prompt
character that turns ![#A80026](https://placehold.co/12x12/a80026/a80026.png) `#A80026` after a failed command. Modules it does not style keep their defaults, which use the ANSI
slots the COSMIC Terminal scheme colours. `zsh/dossier.zsh` already runs
`starship init`. `install.sh` backs up any existing `~/.config/starship.toml`
to `starship.toml.bak`.

```bash
./starship/install.sh
```

### bat

`bat/Dossier.tmTheme` is a syntax theme coloured the way Neovim is in this
rice: keywords in ![#953B19](https://placehold.co/12x12/953b19/953b19.png) `#953B19`, strings in ![#51573B](https://placehold.co/12x12/51573b/51573b.png) `#51573B`, functions in ![#43432B](https://placehold.co/12x12/43432b/43432b.png) `#43432B`, numbers
in ![#754E3E](https://placehold.co/12x12/754e3e/754e3e.png) `#754E3E`, types in ![#6B1F2F](https://placehold.co/12x12/6b1f2f/6b1f2f.png) `#6B1F2F`, imports and escapes in ![#DE6A41](https://placehold.co/12x12/de6a41/de6a41.png) `#DE6A41`, italic
comments in ![#6B7360](https://placehold.co/12x12/6b7360/6b7360.png) `#6B7360`, on the editor background ![#C7C7C0](https://placehold.co/12x12/c7c7c0/c7c7c0.png) `#C7C7C0`. `zsh/dossier.zsh`
aliases `cat` to bat. `install.sh` copies the theme to `~/.config/bat/themes/`,
rebuilds bat's cache so bat and delta can find it, and sets `--theme="Dossier"`
in `~/.config/bat/config` (backup in `config.bak`).

```bash
./bat/install.sh
batcat README.md
```

### delta

`delta/dossier.gitconfig` colours [delta](https://github.com/dandavison/delta),
the git diff pager: removed lines in ![#A80026](https://placehold.co/12x12/a80026/a80026.png) `#A80026` and added lines in
![#51573B](https://placehold.co/12x12/51573b/51573b.png) `#51573B` on the container ![#D0D0C8](https://placehold.co/12x12/d0d0c8/d0d0c8.png) `#D0D0C8`, changed words on a solid block of
those two colours with ![#C7C7C0](https://placehold.co/12x12/c7c7c0/c7c7c0.png) `#C7C7C0` text, the same as Neovim's diff highlights;
file names in ![#8E3818](https://placehold.co/12x12/8e3818/8e3818.png) `#8E3818`, commit hashes in ![#43432B](https://placehold.co/12x12/43432b/43432b.png) `#43432B`, hunk headers in
![#555349](https://placehold.co/12x12/555349/555349.png) `#555349` inside ![#ACACA6](https://placehold.co/12x12/acaca6/acaca6.png) `#ACACA6` boxes, line numbers. Code inside the diff
uses the bat theme above, so install that first. `install.sh` copies the file
to `~/.config/delta/` and prints the `[include]` to add to `~/.gitconfig`; it
never edits that file.

```bash
./delta/install.sh
```

```ini
# ~/.gitconfig
[include]
    path = ~/.config/delta/dossier.gitconfig
[core]
    pager = delta
[interactive]
    diffFilter = delta --color-only
```

### lazygit

`lazygit/dossier.yml` holds only the `gui.theme` block: active border in
![#953B19](https://placehold.co/12x12/953b19/953b19.png) `#953B19`, inactive borders in ![#ACACA6](https://placehold.co/12x12/acaca6/acaca6.png) `#ACACA6`, the selected line on ![#BBBBB4](https://placehold.co/12x12/bbbbb4/bbbbb4.png) `#BBBBB4`,
![#43432B](https://placehold.co/12x12/43432b/43432b.png) `#43432B` and ![#51573B](https://placehold.co/12x12/51573b/51573b.png) `#51573B` marks for cherry-picked and base commits,
unstaged changes in ![#A80026](https://placehold.co/12x12/a80026/a80026.png) `#A80026`, author names in ![#43432B](https://placehold.co/12x12/43432b/43432b.png) `#43432B`. lazygit reads one
config file, so instead of replacing your `~/.config/lazygit/config.yml` the
installer drops the theme beside it and `zsh/dossier.zsh` sets `LG_CONFIG_FILE`
to both, your file first, so the colours win and your keybindings stay.

```bash
./lazygit/install.sh
exec zsh
```

Without the zsh layer, export it yourself:
`LG_CONFIG_FILE="$HOME/.config/lazygit/config.yml,$HOME/.config/lazygit/dossier.yml"`.

### Helix

`helix/dossier.toml` is the Neovim colorscheme for [Helix](https://helix-editor.com/):
same syntax roles, editor on ![#C7C7C0](https://placehold.co/12x12/c7c7c0/c7c7c0.png) `#C7C7C0`, status line and popups on ![#D0D0C8](https://placehold.co/12x12/d0d0c8/d0d0c8.png) `#D0D0C8`,
cursor and current line number in ![#8E3818](https://placehold.co/12x12/8e3818/8e3818.png) `#8E3818`, the mode shown as a solid
![#953B19](https://placehold.co/12x12/953b19/953b19.png) `#953B19` / ![#51573B](https://placehold.co/12x12/51573b/51573b.png) `#51573B` / ![#43432B](https://placehold.co/12x12/43432b/43432b.png) `#43432B` block. `install.sh` copies it to
`~/.config/helix/themes/`.

```bash
./helix/install.sh
# ~/.config/helix/config.toml:  theme = "dossier"
```

### zsh

`zsh/dossier.zsh` is the rice part of the shell only: `LS_COLORS` (also used
by lsd for file names and by the completion menu), rust / olive / red colours
for zsh-autosuggestions and zsh-syntax-highlighting, lsd / bat / nvim aliases,
the lazygit theme file and the starship prompt. Your own `~/.zshrc` stays private and sources it.

Needs zsh + [oh-my-zsh](https://ohmyz.sh/). `install.sh` clones the two
plugins if missing and appends one `source` line to `~/.zshrc` (backup in
`~/.zshrc.bak`):

```bash
./zsh/install.sh
exec zsh
```

In `~/.zshrc` keep `ZSH_THEME=""` and
`plugins=(git sudo zsh-autosuggestions zsh-syntax-highlighting)`.

### lsd

File names are coloured by `LS_COLORS` from `zsh/dossier.zsh`;
`lsd/colors.yaml` colours the other columns with the 256-colour codes nearest
the palette (130 rust, 58 olive, 88 red, 95 brown, 240 khaki, 241 muted,
245 dim). lsd 1.0.0 does not accept `#hex` there.

```bash
./lsd/install.sh
lsd -l
```

### fastfetch

COSMIC logo in olive-black, Hardware / Software / Age boxes in pale grey with
khaki keys. `install.sh` backs up any existing `~/.config/fastfetch/config.jsonc`
to `config.jsonc.bak`.

```bash
./fastfetch/install.sh
fastfetch
```

### Neovim

`nvim/` carries the rice into Neovim: a dependency-free colorscheme built from
the palette (`nvim/colors/dossier.lua`), a LazyVim spec that selects it and makes
sure the treesitter parsers for the files in this repo are installed
(`nvim/lua/plugins/dossier.lua`), and a small RON syntax file so `cosmic/*.ron`
is coloured even before the parser exists. `:terminal` inside Neovim uses the
Dossier scheme.

```bash
./nvim/install.sh
# restart nvim; LazyVim switches to the dossier colorscheme
```

Without LazyVim, copy `nvim/colors/dossier.lua` to `~/.config/nvim/colors/` and
run `:colorscheme dossier`.

### btop

`btop/Dossier.theme`: terminal background, dark olive boxes, orange highlights,
meters ramp from olive through rust to red.

```bash
mkdir -p ~/.config/btop/themes
cp btop/Dossier.theme ~/.config/btop/themes/
# btop → Esc → Options → Color theme → Dossier
```

---

## Icons and wallpaper

Icons: **Cosmic-Dossier**, the [Kanagawa icons](https://github.com/Fausto-Korpsvart/Kanagawa-GKT-Theme/tree/main/icons/Kanagawa)
by Fausto Korpsvart recolored to this palette in
[cosmic-icon-themes](https://github.com/atraxsrc/cosmic-icon-themes). Folders come in
three colors: **Rust** ![#953B19](https://placehold.co/12x12/953b19/953b19.png) `#953B19`, **Olive** ![#51573B](https://placehold.co/12x12/51573b/51573b.png) `#51573B` and **Ink** ![#242424](https://placehold.co/12x12/242424/242424.png) `#242424` (default) with orange symbols.

![Cosmic-Dossier folder colors](https://raw.githubusercontent.com/atraxsrc/cosmic-icon-themes/main/previews/Cosmic-Dossier.png)

```bash
./icons/install.sh                 # Ink folders
./icons/install.sh --variant Rust  # or Olive
```

It downloads the pack from the latest cosmic-icon-themes release, checks its SHA256,
installs it to `~/.local/share/icons/` and sets it as the COSMIC icon theme.
Restart open apps afterwards (Files caches icons per window).
Add `--system` to install to `/usr/share/icons` instead, for every user and the
login screen (asks for sudo); `--user` is the default.

Wallpapers ship in [`backgrounds/`](backgrounds/), named `dossier-<subject>.png`:
The Greek eagle, samurai and ink portrait (the one in the screenshot), and the Harbor
Dark reaper, rendered in khaki and rust on stone grey; those subjects are MIT-licensed
originals. Alongside them a city, a vivid
geisha, a Hyundai blueprint, plain stripes and a sushi switch, in the same palette.

Settings → Wallpaper → Add image → a file from `backgrounds/`, or one you downloaded.

![The ink portrait wallpaper on the Dossier desktop, panel only](assets/wallpaper.png)

---

## Setup

```bash
git clone https://github.com/atraxsrc/cosmic-dossier-theme.git
cd cosmic-dossier-theme

# desktop
# Settings → Appearance → Light → Import cosmic/Dossier.ron

# terminal
# View → Color schemes → Light tab → Import cosmic-term/Dossier-term.ron

# firefox add-on
# https://addons.mozilla.org/en-US/firefox/addon/cosmic-dossier-theme/

# optional extra chrome
./firefox/install.sh

# brave: brave://extensions → Developer mode → Load unpacked → brave/theme

# claude desktop (claude-desktop-extra), then Ctrl+Shift+T
./claude-desktop/install.sh

# cursor editor, then Ctrl+K Ctrl+T → Cosmic Dossier
./vscode/install.sh

# telegram desktop
# Settings → Chat Settings → Chat wallpaper → Choose from file → telegram/cosmic-dossier.tdesktop-theme

# cursor (then reboot), see cursors/README.md
./cursors/install.sh                      # Rust
./cursors/install.sh --variant Olive     # or another, see --list
reboot

# shell + terminal tools (see Terminal extras above)
./zsh/install.sh
./lsd/install.sh
./fastfetch/install.sh
./nvim/install.sh
mkdir -p ~/.config/btop/themes && cp btop/Dossier.theme ~/.config/btop/themes/

./starship/install.sh
./bat/install.sh
./delta/install.sh          # then the [include] it prints, in ~/.gitconfig
./lazygit/install.sh
./helix/install.sh          # then theme = "dossier" in helix/config.toml

# other terminals, one include line each (see Terminal extras above)
./kitty/install.sh
./alacritty/install.sh
./wezterm/install.sh
./ghostty/install.sh

# gtk + qt apps (see GTK and Qt apps above)
./gtk/install.sh
./qt/install.sh             # then qt6ct → Color scheme → Dossier

# obsidian + discord, both halves in one file (see above)
./obsidian/install.sh ~/path/to/vault
./discord/install.sh

# wallpaper
# Settings → Wallpaper → Add image → a file from backgrounds/ (see Icons and wallpaper above)

./icons/install.sh                  # icons (see Icons above)
./fonts/install.sh                  # Maple Normal UI + Maple Mono Normal for COSMIC
# Maple Mono Normal NFM for the terminals (https://github.com/subframe7536/maple-font), then
# fonts, icons, terminal look from cosmic/config/
./cosmic/install.sh
```

---

## Switching rice

The installers replace what they own (with a `*.bak` copy), but some things
pile up instead: shell layers in `~/.zshrc`, LazyVim specs, the updater link and
btop's theme setting. [themebox](https://github.com/atraxsrc/themebox) makes
Dossier the active rice, coming from any other `cosmic-*-theme` rice, and
tidies those up. It installs with one command, see its README.

```bash
themebox switch dossier               # switch, icons included
themebox switch dossier --keep-icons  # leave the current icon theme alone
```

It backs up every file it replaces, then:

- copies `cosmic/config/` (fonts, terminal look, icons) and turns light mode on.
  The terminal scheme and icon theme are only replaced when the current one is
  not already a Dossier variant, so a dimmer text variant or another icon colour
  survives. Icons stay as they are until `./icons/install.sh` has run.
- runs the fastfetch, lsd, bat, starship, delta, lazygit, kitty, Alacritty,
  WezTerm, Ghostty, Helix, GTK, Qt, Discord, Neovim and Claude Desktop
  installers and sets btop's `color_theme`. The terminal, editor and Qt
  installers only copy theme files; the include line you added once stays,
  switch it by hand when the file name differs between rices
- moves every other rice's LazyVim spec from `~/.config/nvim/lua/plugins/` to
  `~/.config/nvim/rice-off/` (LazyVim loads every spec there and the last
  colorscheme wins); your own specs stay
- comments out every other rice's `source` line in `~/.zshrc`, and
  cosmic-ricing's `ricing/zsh/colors.zsh`, then uncomments Dossier's or adds it
- points `~/update_system.sh` at this repo's updater
- installs the Firefox userChrome / userContent

The GUI steps it cannot do are printed at the end:

1. Settings → Desktop → Appearance → Light → Import `cosmic/Dossier.ron`
2. COSMIC Terminal → View → Color schemes → Light tab → Import `cosmic-term/Dossier-term.ron`
3. Firefox: disable the old rice's add-on, enable [this one](https://addons.mozilla.org/en-US/firefox/addon/cosmic-dossier-theme/), restart Firefox
4. Settings → Wallpaper → a file from `backgrounds/`
5. Claude Desktop: Ctrl+Shift+T → `cosmic-noir`, Appearance → Light
6. `exec zsh`, restart Neovim (`:Lazy clean` drops plugins only the old specs used)
7. Obsidian: `./obsidian/install.sh <vault>`; delta: the `[include]` path in `~/.gitconfig`

Skip 1 and 2 when that slot already holds Dossier. The first time on this rice,
run [Setup](#setup) once for the fonts, icons and cursor.

**Within the pair** (Dossier ↔ [Noir](https://github.com/atraxsrc/cosmic-noir-theme)): the two halves
sit side by side in COSMIC's Dark and Light slots and share one Claude Desktop
theme, so after the first time only the Firefox add-on and the wallpaper are
left by hand. Add `--keep-icons` to keep one icon colour across the pair.

Leaving Dossier is `themebox switch <the next rice>`. `./cursors/uninstall.sh`
puts the Pop cursor back.

---

## Stack

| Tool | What it does |
|------|-------------|
| [Pop!_OS 24.04](https://pop.system76.com/) | Base OS by System76 |
| [COSMIC DE](https://system76.com/cosmic) | Desktop environment |
| [oh-my-zsh](https://ohmyz.sh/) | zsh framework + plugins |
| [lsd](https://github.com/lsd-rs/lsd) | `ls` with icons and colours |
| [fastfetch](https://github.com/fastfetch-cli/fastfetch) | System info |
| [btop](https://github.com/aristocratos/btop) | Resource monitor |
| [starship](https://starship.rs/) | Prompt |
| [bat](https://github.com/sharkdp/bat) | `cat` with syntax highlighting |
| [delta](https://github.com/dandavison/delta) | git diff pager |
| [lazygit](https://github.com/jesseduffield/lazygit) | git TUI |
| [Helix](https://helix-editor.com/) | Editor |
| [kitty](https://sw.kovidgoyal.net/kitty/), [Alacritty](https://alacritty.org/), [WezTerm](https://wezterm.org/), [Ghostty](https://ghostty.org/) | Other terminals |
| [qt6ct](https://github.com/trialuser02/qt6ct) | Qt colour scheme |
| [Vencord](https://vencord.dev/) / [Vesktop](https://github.com/Vencord/Vesktop) | Discord theme host |
| [cosmic-icon-themes](https://github.com/atraxsrc/cosmic-icon-themes) | Icon pack (Cosmic-Dossier), recolored from [Kanagawa icons](https://github.com/Fausto-Korpsvart/Kanagawa-GKT-Theme/tree/main/icons/Kanagawa) |
| [Oxygen-Cursors](https://github.com/wo2ni/Oxygen-Cursors) | Cursor, recoloured to the icon colours |

## Credits

- Palette and wallpapers: The Greek (MIT). This repo is a COSMIC port with
  contrast-adjusted text colours; the renders for this palette are in
  `backgrounds/`.
- Dark half: [cosmic-noir-theme](https://github.com/atraxsrc/cosmic-noir-theme).
  Shared baseline (frosted glass, squared corners, fonts) from
  [cosmic-darkgold-theme](https://github.com/atraxsrc/cosmic-darkgold-theme).

## License

MIT for the configs and scripts. The cursor artwork keeps the terms of KDE's
Oxygen project, see [`cursors/README.md`](cursors/README.md). The wallpapers in
`backgrounds/` are recoloured from other people's artwork and keep their
original terms unless Credits says otherwise; open an issue to have one credited
or removed.
