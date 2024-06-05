# Installation

First, let's clone the repository.

```bash
git clone --bare https://github.com/tdjordan/dotfiles.git .files.git
```

Now let's checkout from the bare repository.

```bash
git --git-dir=$HOME/.files.git --work-tree=$HOME checkout
```

Hide `untracked` files from `git status`

```bash
git --git-dir=$HOME/.files.git --work-tree=$HOME config --local status.showUntrackedFiles no
```

Create initial local customization files.

```bash
touch .bash_local
touch .paths.local
```

Shell into `zsh`

```bash
zsh
```

Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Initial Bundle Installation of base tools

```bash
brew bundle --verbose
```