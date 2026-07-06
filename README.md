# starship

## Overview

Configuration for the [Starship](https://starship.rs) shell prompt, implementing a segmented powerline-style prompt themed with the Imperator palette (defined as a named `[palettes.imperator]` table) and a distinct time-arrow/transient-prompt behavior for command timing context.

## Design Philosophy

- **Named palette indirection, not inline hex.** Every module references palette keys (`no1`, `re0`, `bl0`, `pu2`, etc.) rather than hex codes directly — `palette = "imperator"` at the top of the file makes `[palettes.imperator]` the single place all prompt colors are defined, so re-theming the whole prompt is a one-block edit.
- **Non-default config path, deliberately.** `STARSHIP_CONFIG="$HOME/.config/starship/imperator.toml"` (set in `zsh/exports.zsh`) points at a *named* config file instead of the conventional `~/.config/starship.toml` — this allows multiple named prompt configs to coexist without one silently overwriting the "default" location.
- **Segmented, connected blocks over a flat prompt.** Each module's `format` includes leading/trailing powerline-arrow glyphs (`[](fg:X bg:Y)`) that connect to the adjacent module's background color, producing one continuous visual bar rather than isolated floating segments.
- **A custom "time arrow" as a deliberate transient-prompt signal.** Two `[custom.*]` modules (`time_arrow`, `transient_time`) exist purely to support Starship's transient-prompt feature (collapsing prior prompts down to a minimal timestamp marker after a command completes) — not general-purpose Starship features, but a specific choice for this prompt's scrollback readability.

## Key Features

- Full segmented prompt: username → shell indicator → directory → git branch/status → language-version indicators (C, C++, Elixir, Elm, Go, Gradle, Haskell, Java, Julia, Nim, Rust, Scala) → Docker context → time, each in its own colored block with connecting powerline glyphs.
- Directory truncation to 3 path components with a `…/` ellipsis symbol, avoiding runaway prompt width in deep directory trees.
- Git status/branch rendered as a distinct violet ("Violet Static") block, the palette's one deliberately cold/odd accent — consistent with its role elsewhere (decorators, not primary content) in the wider Imperator design language.
- `character` module: success symbol in gold, error symbol in the palette's error red, a distinct vi-command-mode symbol — full visual feedback for shell mode and last-command status.
- `scan_timeout = 100` (ms) — caps how long Starship will wait probing for project-type indicators (e.g. `Cargo.toml`, `go.mod`) before giving up on a module.

## Configuration Breakdown

| Section | Responsibility | Why it exists |
|---|---|---|
| `format` (top-level) | Declares module order and which modules appear at all | Starship only renders modules explicitly listed here; anything omitted (even if configured below) never appears |
| `palette` / `[palettes.imperator]` | Names the active palette and defines every color key used throughout the file | Central color source — see Design Philosophy |
| `[username]`, `[shell]`, `[directory]` | The three leading prompt segments — always-visible identity/context blocks | `show_always = true` on `[username]` ensures it renders even in contexts where Starship would normally hide it (e.g. default user on default host) |
| `[git_branch]`, `[git_status]` | Version-control context, rendered in the violet accent | Isolated from the directory block so git state can be visually scanned independently of the path |
| `[c]`, `[cpp]`, `[elm]`, `[golang]`, `[gradle]`, `[julia]`, `[java]`, `[rust]`, `[python]`, `[nim]`, `[haskell]`, `[elixir]`, `[scala]` | Per-language version/context indicators, each only rendering inside a matching project directory | Each module is independently colored and connects visually to its neighbor via matching powerline-arrow foreground/background pairs |
| `[docker_context]` | Active Docker context indicator | Final segment before the time block |
| `[time]`, `[custom.time_arrow]`, `[custom.transient_time]` | Wall-clock time and the transient-prompt collapse behavior | `time` shows in the full prompt; the two `custom.*` modules exist specifically to support Starship's transient-prompt rendering of prior commands |
| `[character]` | The prompt symbol itself — success/error/vicmd states | Final visual signal of the previous command's exit status and current Vi mode |

## Dependencies

- `starship`
- A Nerd Font for the powerline connector glyphs (``, ``, etc.) and per-language icons (``, ``, ``, ...)
- `zsh` (or another shell) sourcing `starship init <shell>` and setting `STARSHIP_CONFIG`

## Usage

Not deployed to Starship's default config path — `zsh/exports.zsh` sets `STARSHIP_CONFIG="$HOME/.config/starship/imperator.toml"` before `starship init zsh` runs, so this file must be placed at that exact path (`~/.config/starship/imperator.toml`) rather than the conventional `~/.config/starship.toml` for it to be picked up.

## Customization

- **Colors**: edit `[palettes.imperator]` only — every module references these keys, so a palette-wide recolor never requires touching individual module blocks.
- **Module order/visibility**: the top-level `format` string — add, remove, or reorder `$module` tokens.
- **Per-language modules**: each language block (`[rust]`, `[python]`, etc.) can be individually `disabled = true` if a language indicator isn't wanted, without needing to remove it from `format`.
- **Directory truncation depth**: `truncation_length` in `[directory]`.

## Performance Considerations

- `scan_timeout = 100` bounds the worst-case delay any single project-detection module can add to prompt rendering — without this cap, a slow filesystem probe could visibly stall the shell prompt.
- Per-language modules only execute their detection logic (checking for `Cargo.toml`, `go.mod`, etc.) when Starship renders a prompt in a matching directory tree — they add negligible cost outside relevant project directories.
- The custom `time_arrow`/`transient_time` modules shell out (`command = 'date "+%H:%M"'`) on every relevant prompt render — a fast, low-cost subprocess call, but a subprocess spawn nonetheless, on top of Starship's own module evaluation.

## Notes

- **This file must be deployed to a non-default path** (`~/.config/starship/imperator.toml`) and paired with the `STARSHIP_CONFIG` environment variable from `zsh/exports.zsh` — deploying it to the conventional `~/.config/starship.toml` alone works too, but then the `STARSHIP_CONFIG` override in `zsh/exports.zsh` becomes redundant/should be removed to avoid confusion about which file is authoritative.
- The custom time-arrow modules assume a `transient_prompt` configuration is also enabled in the shell's Starship integration (this is a shell-side `starship module` call, not something this TOML file itself configures) — without that shell-side wiring, `[custom.transient_time]` is defined but never actually invoked.
