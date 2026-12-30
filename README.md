# Requirement

- Ruby 4.0.10 via rbenv/rvm
- Mac M-series
- macOS 27

# Installing

On a new computer:

    cd
    git clone git@github.com:mufid-experiments/dotfiles.git .dotfiles
    cd .dotfiles
    install/zsh

`install/zsh` is idempotent, so it is safe to re-run (e.g. after pulling changes).
It is a Ruby script and runs on the Ruby 4.0.10 from the requirement above.

## Claude Code

The agent directive and the skills come from the [fidstack](https://github.com/mufid-experiments/fidstack) plugins:

    claude plugin marketplace add mufid-experiments/fidstack
    claude plugin install fidstack-personal@fidstack
    claude plugin install fidstack-grad@fidstack
    claude plugin install fidstack-exp@fidstack

`fidstack-personal` gives Claude the directive in every session, so there is no `~/.claude/CLAUDE.md` to install.
To get changes automatically, turn on auto-update for `fidstack` in the **Marketplaces** tab of `/plugin`.

## Commands

Each shell command (alias or function) lives in its own file under `commands/`, and `zshrc` sources each one explicitly:

    source "${0:A:h}/commands/gcmgp"

To add a command, create `commands/<name>` and add a `source` line for it to `zshrc`.
To disable one, remove or comment out its line.

`commands/` holds code that runs inside your shell (aliases, and functions that need to `cd`).
`bin/` holds standalone scripts on your `PATH`.

## Worktree Helpers

`install/zsh` adds `bin/` to your `PATH`, which provides:

- `wt-create <branchname>` creates a worktree of the current repository at `../<repo-name>-<branchname>` (`/` in the branch name becomes `-`). It creates the branch if it doesn't exist yet. In zsh it is wrapped by a function (`commands/wt-create`) that then `cd`s into the new worktree.
- `wt-delete` removes the current worktree. It fails if the current directory is not a linked git worktree. It leaves the branch in place. In zsh it is wrapped by a function (`commands/wt-delete`) that then `cd`s to the main checkout.
