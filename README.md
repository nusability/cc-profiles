# cc-profiles

Switch between **Claude Code** config profiles via `CLAUDE_CONFIG_DIR`.

A "profile" is just a directory used as `CLAUDE_CONFIG_DIR`. Claude Code keeps its
MCP servers, settings, hooks, and per-project state under that dir — so a fresh
dir is a **clean-slate Claude**: no MCP servers, no project history, no login.
Perfect for testing an MCP server's first-connect / greenfield experience without
touching your real setup, or for pinning a profile to a different backend identity.

Profiles live under `${CC_PROFILES_HOME:-~/.cc-profiles}/<name>`. The reserved name
`default` means your normal config (`CLAUDE_CONFIG_DIR` unset).

## Install

`cc-profiles` is a single self-contained bash script — no dependencies beyond
`bash` and the `claude` CLI on your `PATH`.

```bash
# clone, then symlink it onto your PATH
git clone https://github.com/nusability/cc-profiles.git
ln -s "$PWD/cc-profiles/bin/cc-profiles" ~/.local/bin/cc-profiles

# or just drop the one file wherever your PATH points
curl -fsSL https://raw.githubusercontent.com/nusability/cc-profiles/main/bin/cc-profiles \
  -o ~/.local/bin/cc-profiles && chmod +x ~/.local/bin/cc-profiles
```

Make sure `~/.local/bin` (or wherever you put it) is on your `PATH`.

## Usage

```
cc-profiles ls                      list profiles (★ = active in this shell)
cc-profiles new <name>              create an empty (greenfield) profile
cc-profiles use <name> [-- args…]   launch `claude` with that profile
cc-profiles shell <name>            open a subshell with the profile exported
cc-profiles clone <src> <name>      copy a profile's .claude.json (src may be 'default')
cc-profiles snapshot <name>         clone your current 'default' config into a profile
cc-profiles path <name>             print the profile's directory
cc-profiles rm <name>               delete a profile
cc-profiles status                  show CLAUDE_CONFIG_DIR for this shell
```

Anything after `use <name>` is forwarded to `claude`, e.g.

```bash
cc-profiles use greenfield -- --help
cc-profiles use greenfield mcp list
```

## How it works

A profile is just a directory. `cc-profiles use <name>` runs:

```bash
exec env CLAUDE_CONFIG_DIR="~/.cc-profiles/<name>" claude "$@"
```

That's the whole trick. Claude Code reads `CLAUDE_CONFIG_DIR` once at startup and
stores everything — MCP servers (`.claude.json`), settings, hooks, plugins, and
per-project history — under that directory. Point it somewhere empty and you get a
brand-new Claude that has never seen any of your other config.

### Login note

Your Anthropic login token lives in `$CLAUDE_CONFIG_DIR/.credentials.json` — a file
*inside* the config dir. (The macOS Keychain only holds MCP OAuth tokens, not your
Anthropic login.) So a fresh profile has **no credentials** and you'll be asked to
log in on first launch. That's the point: a greenfield profile is a true clean
slate. To carry your login over instead, copy your real credentials into the
profile:

```bash
cp ~/.claude/.credentials.json "$(cc-profiles path greenfield)/.credentials.json"
```

### What `clone` / `snapshot` copy

`clone` and `snapshot` copy **only** `.claude.json` (your MCP servers and
per-project settings) — not the `.claude/` directory (plugins, history) and not
Keychain auth. It's predictable and fast. For a fully blank profile, use `new`.

## Important: how "active" works

A profile is only active for a `claude` process that was **started** with that
`CLAUDE_CONFIG_DIR`. The variable is read once at startup:

- A running Claude **cannot** be migrated to another profile.
- `ls`'s ★ reflects only the `CLAUDE_CONFIG_DIR` of the shell it runs in.
- Run `use` / `shell` from **your own terminal**. Driving this by talking to an
  already-running Claude can't switch or report the live profile — each tool call
  is a fresh shell with the variable unset.

## Configuration

| Variable           | Default          | Meaning                                  |
| ------------------ | ---------------- | ---------------------------------------- |
| `CC_PROFILES_HOME` | `~/.cc-profiles` | Where profile directories are stored.    |
| `CLAUDE_BIN`       | `claude`         | The Claude Code binary to launch.        |

## License

[WTFPL](LICENSE) — do whatever the fuck you want.
