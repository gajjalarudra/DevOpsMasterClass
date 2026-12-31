# 08. VI / Vim Editor & Essential Shortcuts

Every Linux server (even minimal containers) includes `vi`. Knowing it saves you when Nano or VS Code aren't available.

## First Editing Exercise

```bash
vi demo.txt
```

1. Press `i` to enter Insert mode.
2. Type `Hello from Linux`.
3. Press `Esc` to return to Normal mode.
4. Type `:wq` and press Enter to save and quit.

To exit an edit without saving, press `Esc`, type `:q!`, and press Enter.

## The 3 Modes
1. **Normal (Command) Mode** — Default mode (press `Esc` to return here). Navigate, copy, delete, search.
2. **Insert Mode** — Edit text (press `i`, `a`, or `o`).
3. **Command-Line (Last-Line) Mode** — Press `:` in Normal mode to save, quit, or find/replace.

## Essential Shortcuts Cheat Sheet

| Key / Command | Mode | Action |
| :--- | :--- | :--- |
| `i` / `a` | Normal | Insert before cursor / append after cursor |
| `o` / `O` | Normal | Open new line below / above |
| `Esc` | Any | Return to Normal mode |
| `:w` | Command | Save file |
| `:q` / `:q!` | Command | Quit / force quit without saving |
| `:wq` or `ZZ` | Command | Save and quit |
| `gg` / `G` | Normal | Jump to top / bottom of file |
| `0` / `$` | Normal | Jump to start / end of current line |
| `dd` | Normal | Delete (cut) current line |
| `yy` / `p` | Normal | Yank (copy) current line / paste below |
| `u` / `Ctrl + r` | Normal | Undo / redo |
| `/pattern` + `n` / `N` | Normal | Search forward / jump next or previous match |
| `:%s/old/new/g` | Command | Replace all occurrences in the entire file |
| `:set nu` | Command | Show line numbers |
| `:set paste` | Command | Prevent broken indentation when pasting YAML/code |