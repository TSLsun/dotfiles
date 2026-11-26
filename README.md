# dotfiles

My shell, editor and terminal setup for macOS, managed with [chezmoi](https://chezmoi.io).

> **Read-only mirror.** This repo is published automatically from a private source repo
> (which also holds AI agent configs). Don't open PRs here; changes are overwritten.

## What's here

| chezmoi source | Installs to |
|---|---|
| `dot_zshrc`, `dot_zimrc`, `dot_p10k.zsh`, `dot_aliases` | zsh with zimfw + powerlevel10k |
| `dot_gitconfig`, `dot_git/` | git (delta pager, worktree helper) |
| `private_Library/private_Application Support/lazygit/` | lazygit |
| `dot_vimrc`, `dot_ideavimrc`, `dot_config/nvim/` | vim, IdeaVim, Neovim |
| `dot_tmux.conf` | tmux (tpm cloned automatically) |
| `dot_config/alacritty/` | Alacritty |
| `dot_config/yabai/`, `dot_config/skhd/` | yabai + skhd window management |
| `dot_config/Brewfile` | Homebrew packages (`brew bundle` reruns when it changes) |

## Try it

```sh
brew install chezmoi
chezmoi init --apply TSLsun/dotfiles
```

`chezmoi init` asks for your git name and email (written to `~/.gitconfig_local`) and
whether this is a work machine. Machine-local overrides go in `~/.zshrc_local`,
`~/.gitconfig_local` and `~/.config/Brewfile.local`; they are created once and never
overwritten.
