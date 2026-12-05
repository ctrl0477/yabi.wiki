### Quickly restart the yabi launch agent

When running as a service, the following command restarts yabi:

```sh
yabi --restart-service

# e.g. bind to a key in skhd:
# ctrl + alt + cmd - r : yabi --restart-service
```

### Split yabi configuration across multiple files

The snippet below finds all executable files (`chmod +x`) in `~/.config/yabi/` and executes them, allowing parts of your configuration to be reloaded individually from signals or external triggers:

```sh
# find all executable files in ~/.config/yabi and execute them
find "${HOME}/.config/yabi" -type f -perm +111 -exec {} \;
```

### Fix folders opened from desktop not tiling

When opening a folder on the desktop, a Finder animation can conflict with yabi trying to tile the window. This animation can be disabled:

```sh
defaults write com.apple.finder DisableAllAnimations -bool true
killall Finder # or log out and log back in

# to reset system defaults, delete the key instead
# defaults delete com.apple.finder DisableAllAnimations
```

### Fix spaces reordering automatically

In `System Settings -> Desktop & Dock -> Mission Control`, disable **Automatically rearrange Spaces based on most recent use**.

### Tiling Emacs

Emacs does not always behave like a standard macOS application. Try using [&rightarrow;&nbsp;emacs-mac](https://bitbucket.org/mituharu/emacs-mac) from the Homebrew tap [&rightarrow;&nbsp;emacsmacport](https://github.com/railwaycat/homebrew-emacsmacport).

If Emacs is still not recognised by yabi, try enabling `menu-bar-mode`:

```emacs-lisp
(menu-bar-mode t)
```

### Constrain space focus to current display with optional cycling

Focus the next space on the current display (no-op if the current space is the last space of its display).

`space_focus_next.sh`:
```sh
if [[ $(yabi -m query --spaces --display | jq '.[-1]."has-focus"') == "false" ]]; then
    yabi -m space --focus next
fi
```

Focus the previous space on the current display (no-op if the current space is the first space of its display).

`space_focus_prev.sh`:
```sh
if [[ $(yabi -m query --spaces --display | jq '.[0]."has-focus"') == "false" ]]; then
    yabi -m space --focus prev
fi
```

Focus the next space on the current display, wrapping to the first space of the current display if already on the last space.

`space_cycle_next.sh`:
```sh
info=$(yabi -m query --spaces --display)
last=$(echo "$info" | jq '.[-1]."has-focus"')

if [[ $last == "false" ]]; then
    yabi -m space --focus next
else
    yabi -m space --focus "$(echo "$info" | jq '.[0].index')"
fi
```

Focus the previous space on the current display, wrapping to the last space of the current display if already on the first space.

`space_cycle_prev.sh`:
```sh
info=$(yabi -m query --spaces --display)
first=$(echo "$info" | jq '.[0]."has-focus"')

if [[ $first == "false" ]]; then
    yabi -m space --focus prev
else
    yabi -m space --focus "$(echo "$info" | jq '.[-1].index')"
fi
```
