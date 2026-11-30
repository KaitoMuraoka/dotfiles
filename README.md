# Kaito's dotfiles

## Setup

### 1. Homebrew のインストール

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. リポジトリのクローン

```sh
git clone https://github.com/KaitoMuraoka/dotfiles.git ~/dotfiles
```

### 3. ツールのインストール

```sh
brew install git gh stow bat eza zoxide git-delta neovim tree fastfetch
```

```sh
brew install go
```

```sh
brew tap daipeihust/tap && brew install im-select
```

バージョンマネージャー:

```sh
brew install nodebrew pyenv rbenv
```

iOS 開発ツール:

```sh
brew install swiftformat swiftlint
```

### 4. gh extension のインストール

```sh
gh extension install seachicken/gh-poi
```

### 5. 設定ファイルの生成

`.zshrc` と `.gitconfig` は、`src/*.md` から [Entangled](https://entangled.github.io/) で `build/` に生成します。

```sh
brew install uv
uv tool install entangled-cli
cd ~/dotfiles && entangled tangle
```

`src/*.md` を編集したら `entangled tangle` を再実行します。
`entangled watch` を起動しておくと、保存のたびに自動で生成されます。
`build/` 側を直接編集した場合は、`entangled stitch` で `src/*.md` に書き戻します。

### 6. シンボリックリンクの設定

以下のコードブロックをコピーしてターミナルで実行すると、すべての設定ファイルがシンボリックリンクで同期されます。

```sh
# Shell
ln -sfn ~/dotfiles/build/zshrc ~/.zshrc
ln -sf ~/dotfiles/.zshrc.local ~/.zshrc.local
ln -sf ~/dotfiles/.vimrc ~/.vimrc
ln -sf ~/dotfiles/.tmux.conf ~/.tmux.conf
ln -sf ~/dotfiles/.ideavimrc ~/.ideavimrc

# Git
ln -sfn ~/dotfiles/build/gitconfig ~/.gitconfig

# Config
mkdir -p ~/.config
ln -sf ~/dotfiles/.config/bat ~/.config/bat
ln -sf ~/dotfiles/.config/gh ~/.config/gh

# Xcode
mkdir -p ~/Library/Developer/Xcode/UserData/KeyBindings
ln -sf ~/dotfiles/xcode/Library/Developer/Xcode/UserData/KeyBindings/MyCustomKeyboard.idekeybindings ~/Library/Developer/Xcode/UserData/KeyBindings/MyCustomKeyboard.idekeybindings

# Claude Code
ln -sf ~/dotfiles/.claude/CLAUDE.md ~/.claude/CLAUDE.md
ln -sf ~/dotfiles/.claude/statusline-usage.sh ~/.claude/statusline-usage.sh

# AeroSpace
ln -sf ~/dotfiles/.aerospace.toml ~/.aerospace.toml
```

### 7. Claude Code スキルのインストール

`.claude/CLAUDE.md` は、日本語の文章を出力するときに [yomiyasu](https://github.com/nanaism/yomiyasu) スキルで推敲するよう指示しています。
スキルが入っていなければこの指示は無視されます。

```sh
npx skills add nanaism/yomiyasu
```
