# Installing new machine

## Xcode

Install Xcode from the Mac App Store.

    sudo xcodebuild -license

## Homebrew

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    brew doctor
    brew install git tig

### Keep uptodate by adding to profile and do it only once per 16h

    export HOMEBREW_AUTO_UPDATE_SECS=57600
    brew outdated

## Terminal Settings

    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/jkytomak/dotfiles/master/terminal-setup.sh)"

### Claude Code profiles (Terminal.app)

One Terminal profile per Claude config dir, each its own background colour, plus a darker shade of the same hue for a high-effort variant:

- Shell → Startup → Run command: `. ~/workspaces/<project>/profile-claude<N>.sh [effort]`, "Run inside shell" ticked
- The script sets `CLAUDE_CONFIG_DIR` and runs `claude`, adding `--effort <effort>` only when given (`low|medium|high|xhigh|max`); use an explicit `if`, since zsh does not word-split `${effort:+--effort "$effort"}` when the script is sourced
- Shade: Text → Background swatch → colour picker sliders → HSB, same Hue and Saturation, Brightness 10–15 lower
- Keyboard → "Use Option as Meta key" unticked: with it on, Option+2 sends Esc+2 and `@` cannot be typed on a Finnish layout. Claude Code's `/terminal-setup` ticks it for Option+Enter newlines, so don't run it; Shift+Enter or Ctrl+J gives a newline instead

## Nvm + npms

    brew install nvm node
    nvm ls-remote --lts | tail -5
    nvm install --lts
    nvm use --lts
    nvm alias default "lts/*"

### pnpm code completion:

https://github.com/g-plane/pnpm-shell-completion?tab=readme-ov-file#oh-my-zsh

## Firefox

    about:config
    browser.urlbar.openintab: true
    browser.search.openintab: true
    browser.tabs.loadBookmarksInTabs: true
    browser.link.open_newwindow.restriction: 0
    browser.gesture.swipe.left: ''
    browser.gesture.swipe.right: ''

## CotEditor

Install CotEditor from the Mac App Store.

Install command line tool:

    sudo ln -s /Applications/CotEditor.app/Contents/SharedSupport/bin/cot /usr/local/bin/cot
