# My Helix Config

Personal configuration for [Helix editor](https://helix-editor.com/).

## Install

```bash
git clone https://github.com/sthitapati/my_helix_config.git ~/.config/helix
```

> **Note:** This will overwrite your existing `~/.config/helix` directory. Back it up first if needed:
> ```bash
> mv ~/.config/helix ~/.config/helix.bak
> ```

## What's Included

### `config.toml`
- Relative line numbers
- Cursorline highlight
- Gutters: diagnostics, line numbers, diff
- Auto-format on save
- Fast hover/completion popup (50ms idle timeout)
- Autocomplete triggers at 2 characters
- Cursor shapes per mode (bar in insert, block in normal, underline in select)
- Hidden files shown in file picker
- Indent guides with `┊` character

### `languages.toml`
- **Python**: `pyright` (LSP) + `ruff` (linter/formatter), auto-format enabled
- **Markdown**: `marksman` LSP with soft-wrap at text width

## Dependencies

Install the required language servers:

```bash
# Python
pip install pyright
pip install ruff

# Markdown
brew install marksman   # macOS
# or: cargo install marksman
```
