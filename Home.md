Thom Jordan's personal dotfiles


# Installation

First, let's clone the repository.

```bash
git clone --bare https://github.com/tdjordan/dotfiles.git .files.git
```

Now let's checkout from the bare repository.

```bash
git --git-dir=$HOME/.files.git --work-tree=$HOME checkout
```