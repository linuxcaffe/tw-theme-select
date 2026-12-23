- Project: https://github.com/linuxcaffe/tw-theme-select
- Issues:  https://github.com/linuxcaffe/tw-theme-select/issues

# theme-select

> **Retired (December 2026).** [tw-tweak](https://github.com/linuxcaffe/tw-tweak) replaces it: this app is its
> Themes tab. Install with `tw -I tw-tweak`, which keeps your settings. No more updates here.

Three things in one: a live-preview theme browser, an interactive color editor,
and an automatic per-report theme switcher that requires no manual intervention
once configured.

## TL;DR

- Full-screen TUI: a header panel over three panels: themes | live report preview | colors
- Navigate the list and the preview updates instantly; the whole UI turns light or dark with the theme
- The Colors panel is the legend **sorted by `rule.precedence.color`**: Shift-↑/↓ moves a rule up or
  down and the preview recolors on the spot
- `Enter` on a color opens the color picker; `w` writes a new precedence to the theme file
- `Space` or `Enter` applies the selected theme (writes to `themes.rc`, never touches `.taskrc`)
- `:` or `[` `]` change the report being previewed; `c` shows it with or without clog's rules
- `p` edits `rule.precedence.color` as a line (readline keys, Tab completion); `E` opens the theme
  file in `$EDITOR` at that line
- Per-report themes: `b` gives the report you're previewing the selected theme
  (`report.list.theme=dark-green-256` in `themes.rc`), and `tw list` then runs in green and
  restores your default theme afterward; `B` takes it back. The cursor always starts on the theme
  tw really shows the report in
- `tw theme list` opens the TUI on the `list` report
- Requires Taskwarrior 2.6.x, Python 3.6+

## Why this exists

Taskwarrior ships with 14+ color themes. Switching between them means editing `.taskrc`,
commenting one `include` line out and uncommenting another. Comparing themes means editing,
running a report, editing again. `theme-select` collapses that to a single keypress.

The color editor goes further: select any color attribute from the live legend, edit
the fg/bg values with a scrollable 256-color swatch as reference, and see the change
reflected immediately — no manual file editing required.

The per-report switching goes further still: different reports serve different purposes.
A `ready` report for focused work, a `list` report for overview, a `minimal` report for
sharing. Each can have its own palette, applied automatically and restored cleanly.

## Installation

### Option 1 — Via [awesome-taskwarrior](https://github.com/linuxcaffe/awesome-taskwarrior)

```bash
tw -I theme-select
```

Installs both scripts to `~/.task/scripts/` and registers the per-report switcher
with `tw`. On first run, `theme-select` creates `~/.task/config/themes.rc` and
wires it into `.taskrc` automatically.

### Option 2 — Install script

```bash
curl -fsSL https://raw.githubusercontent.com/linuxcaffe/tw-theme-select/main/theme-select.install | bash
```

### Option 3 — Manual

```bash
curl -fsSL https://raw.githubusercontent.com/linuxcaffe/tw-theme-select/main/theme-select.py \
  -o ~/.task/scripts/theme-select.py
curl -fsSL https://raw.githubusercontent.com/linuxcaffe/tw-theme-select/main/theme-wrap.py \
  -o ~/.task/scripts/theme-wrap.py
chmod +x ~/.task/scripts/theme-select.py ~/.task/scripts/theme-wrap.py
```

Then register the per-report switcher manually (see [Per-report themes](#per-report-themes)).

## Usage

```bash
theme-select             # browse themes, preview against 'next' report
theme-select list        # start on the 'list' report, at the theme tw shows it in
theme-select ready       # preview against your 'ready' report (or any report name)
theme-select calendar    # views that aren't report.* work too
theme-select --dir PATH  # include an extra themes directory
theme-select -l          # list the themes, numbered
theme-select 3 next      # run 'task next' once with theme 3
```

**Display**

```
 header: version │ tw list → its theme (◆ report / ● default) │ theme you're on │ ui · merge · clog
         rule.precedence.color=… (the selected rule highlighted, ✱ when unsaved)
         report themes  list=… ready=…  (✗ theme not found, ? a name task doesn't know)
─ Themes ──────┬─ Preview · next ───────────────────┬─ Colors by precedence ─
●◆ dark-256   list │ (the report, in the theme's colors) │ ── precedence ──
   light-256       │                                     │▶ 1 deleted   …
```

`●` marks the default theme (the one `themes.rc` includes), `◆` the theme of the report you're
previewing, when it has its own, and `✱` a theme with an unsaved precedence. On the right of a
theme are the reports bound to it. The preview is the report as task draws it on a real terminal
(a pseudo-tty), with the unsaved precedence applied, and through clog when clog is installed
(`c` toggles it).

**Light and dark.** The UI follows the selected theme: a theme with `light` in its name gets a light
UI, one with `dark` a dark one, anything else your terminal's own colors. Moving through the list
flips it, which is jarring on purpose: a light theme can only be judged on a light background.

**Keys**

| Key | Action |
|-----|--------|
| `↑` `↓` `PgUp` `PgDn` | Move in the focused panel |
| `j` `k` | Move in the theme list (always) |
| `g` / `G` | Top / bottom of the focused panel |
| `Tab` | Focus themes ⇄ colors |
| `Space`, `Enter` (themes) | Make the selected theme the default |
| `b` / `B` | Bind the selected theme to the report you're previewing / unbind it |
| `Shift-↑` `Shift-↓` (or `K` `J`) | Move the selected rule up / down in precedence |
| `x` | Drop the selected rule from precedence |
| `Enter` (colors) | Open the color picker for the selected color |
| `p` | Edit `rule.precedence.color` as a line (see below) |
| `E` | Open the theme file in `$EDITOR` at its `rule.precedence.color` line |
| `w` | Write the theme's new precedence to its file |
| `u` | Undo: back to the precedence in the theme file |
| `:` | Preview another report (Tab completes); the cursor moves to its theme |
| `[` `]` | Previous / next report |
| `l` | Show / hide the colors panel |
| `c` | clog on / off in the preview |
| `e` | Open the theme file in `$EDITOR` (a system theme is copied to `~/.task/themes` first) |
| `r` | Refresh (clears caches, rereads themes.rc) |
| `q`, `Esc` | Quit (asks first if a precedence is unsaved) |

The colors panel needs about 96 columns in all; a smaller font is the usual way to get room.

## Color precedence

A task can match many color rules at once: it is due today, tagged `+next`, in a project, active.
`rule.precedence.color` decides which one shows. Taskwarrior 2.6 turns each name in the list into
`color.<name>` and takes the exact key if there is one, else every key starting with it (`tag.` is all
`color.tag.*`). The **first name wins**: with `rule.color.merge` on (the default), the rules below it
are blended in underneath (a higher rule's fg and bg replace a lower one's, bold and underline add
up); with it off, only the top match shows.

The colors panel shows this directly:

- **precedence: the first match wins**: the rules in order, numbered; a name like `tag.` lists every
  color it covers. A name that matches nothing says so, and a color under it that Taskwarrior never
  applies to tasks (such as `color.pri.*`; priority colors are `color.uda.priority.*`) is marked
  `✗ not a rule`.
- **not in precedence: no effect**: task colors that are defined but colour nothing, because no name in
  the list reaches them. `Shift-↑` on one adds it at the bottom of the list.
- **reports and interface**: header, label, calendar, history… colors. They aren't rules and have no rank.

Shift-↑/↓ moves the whole rule the cursor is on; the header's `rule.precedence.color=` and the preview
follow at once.

`p` edits the list as a line instead, on the status bar: ←→, Home/End (Ctrl-A/E), Ctrl-K, Ctrl-U,
Ctrl-W and Ctrl-Y work as in readline, and Tab completes a name from the rules and families task
knows and the colors the theme defines (Tab again cycles). The preview follows when you pause
typing; `Enter` keeps the result as an unsaved change (`w` writes it), `Esc` puts back what was
there. A name that matches no color, or only colors that aren't rules, is pointed out: `foo`
matches `color.footnote`, as task's own prefix matching would. `E` opens the theme file at the
`rule.precedence.color` line instead (vi, vim, nvim, nano, emacs, micro and others take `+N`). Changes are kept per theme while you browse; `w` writes, `u` undoes, and quitting
asks about any that are unsaved.

## Color editor

In the colors panel, move to a color and press `Enter`:

- The picker shows a scrollable 256-color swatch (from `task colors`)
- Two input fields: `fg` and `bg`; `Tab` switches between them
- Type a color value (e.g. `bold white`, `color203`, `bright blue`)
- `↑`/`↓` scroll the swatch for reference
- `Enter` writes the value to the theme file; `Esc` cancels

**System themes are read-only.** The first write to one (a color or a precedence) copies it to
`~/.task/themes/` first, which then takes its place in the list (and in `themes.rc`, if it was the
applied theme).

## themes.rc

On first run, `theme-select` creates `~/.task/config/themes.rc` and adds a single
`include ~/.task/config/themes.rc` line to `.taskrc` (replacing any bare theme
includes already there). After that, `.taskrc` is never touched again.

`themes.rc` is the only file `theme-select` writes to. It holds two kinds of lines:

```
# Per-report theme overrides — read by tw, ignored by task:
report.list.theme=dark-green-256
report.ready.theme=solarized-dark-256

# Theme includes — theme-select manages these:
#include /home/user/.task/themes/dark-16.theme
include /home/user/.task/themes/dark-256.theme
#include /usr/share/taskwarrior/light-256.theme
...
```

The `include` block is rewritten each time you apply a theme. The config lines above
it are preserved.

## Per-report themes

Add `report.<name>.theme=<theme-stem>` lines to `themes.rc`:

```
report.list.theme=dark-green-256
report.ready.theme=solarized-dark-256
report.minimal.theme=no-color
```

The theme stem is the filename without `.theme` (e.g. `dark-green-256` for
`dark-green-256.theme`). Themes are found in `~/.task/themes/` and
`/usr/share/taskwarrior/`.

Once configured, this happens automatically when you use `tw`:

```
tw list    →  themes.rc patched to dark-green-256  →  task list  →  themes.rc restored
tw next    →  no override configured               →  task next  (default theme unchanged)
```

The restore always happens — even if task exits with an error.

### Setting per-report themes interactively

```bash
tw theme list    # opens the TUI on 'list'
```

Preview a report (`:`, `[`, `]`, or name it on the command line) and the cursor goes to the theme
`tw` shows it in. Move to another theme and press `b`: `report.<name>.theme=<theme>` is written to
`themes.rc`. `B` removes it, and the report goes back to the default theme. `Enter` always sets
the default theme; a report with its own keeps it (the status bar says so).

The header lists every binding. A theme that can't be found is marked `✗`; a name that is neither
a report, a command nor an alias of task is marked `?`. A binding matches what you type after
`tw`, or the report tw works out (an alias, an abbreviation): `report.ghistory.theme` works for
`tw ghistory`, not for `tw ghistory.monthly`.

### How the "theme-switch" wrapper works

After `tw -I theme-select`, `~/.task/config/.tw_wrappers` contains two entries:

```
theme|theme-select.py|...|command
theme-switch|theme-wrap.py|...|pre-exec
```

`theme-switch` is a `pre-exec` wrapper — it runs automatically before every `tw`
invocation, no keyword needed. `tw` calls `theme-wrap.py` twice per run:

- **before** task executes: patches `themes.rc` if the current report has a configured theme
- **after** task exits: restores `themes.rc` from the saved original (always, even on error)

## Theme search paths

Themes are discovered in this order (first match wins for duplicate names):

1. `~/.task/themes/` — user themes
2. `/usr/share/taskwarrior/` — system themes
3. `/usr/local/share/taskwarrior/`
4. Any path passed via `--dir PATH`

## Project status

0.8.0: per-report themes in the main screen (`b`/`B`, the cursor follows the report, bindings
checked), the precedence line editor (`p`) and `E`. 0.7: header panel, light/dark UI, the colors
panel sorted by precedence with live reordering, report switching, clog in the preview, a color
picker with true colors.

## Further reading

- [awesome-taskwarrior](https://github.com/linuxcaffe/awesome-taskwarrior) — the
  ecosystem this tool belongs to, including the `tw` package manager
- [Taskwarrior theme documentation](https://taskwarrior.org/docs/themes/) — the
  official theme reference

## Metadata

- License: MIT
- Language: Python 3
- Requires: Taskwarrior 2.6.x, Python 3.6+
- Platforms: Linux
- Version: 0.8.0
