A short and concise overview of options available with your current installation is available using `man yabi` or for the current development version as a [&rightarrow;&nbsp;rendered document][docs-config].

### Configuration file

The per-user yabi configuration file is a shell script that runs when yabi launches. It is executed using `/usr/bin/env sh -c <config_file>` if the exec-bit is set, or interpreted using `/usr/bin/env sh <config_file>` if not. It must be placed at one of the following paths (checked in order):

- `$XDG_CONFIG_HOME/yabi/yabirc`
- `$HOME/.config/yabi/yabirc`
- `$HOME/.yabirc`

```sh
# create an empty configuration file and make it executable
mkdir -p ~/.config/yabi
touch ~/.config/yabi/yabirc
chmod +x ~/.config/yabi/yabirc
```

All configuration options can be changed at runtime as well.

> **Migrating from upstream yabai:** Rename your `yabairc` to `yabirc`, replace `yabai` with `yabi`, and remove any lines setting options omitted from yabi (such as `window_animation_*`, `window_opacity*`, `active_window_opacity`, `normal_window_opacity`, `window_shadow`, `insert_feedback_color`, and `sudo yabai --load-sa`).

### Debug output and error reporting

If something is not working as you expect, check the output and error logs. To enable debug output, ensure your configuration file contains `yabi -m config debug_output on` or launch yabi with the `--verbose` flag. When running yabi as a service, view the logs as follows:

```sh
# view the last lines of the error log
tail -f /tmp/yabi_$USER.err.log

# view the last lines of the debug log
tail -f /tmp/yabi_$USER.out.log
```

### Tiling options

#### Layout

Layout defines whether windows are tiled (`bsp`), stacked (`stack`), or left unmanaged (`float`) by yabi. This setting can be defined on a per-space basis.

```sh
# bsp, stack, or float (default: float)
yabi -m config layout bsp

# override default layout for space 2 only
yabi -m config --space 2 layout float
```

By default, new windows become the right or bottom split when tiled, which can be changed to left or top.

```sh
# new window spawns to the left if vertical split, or top if horizontal split
yabi -m config window_placement first_child

# new window spawns to the right if vertical split, or bottom if horizontal split
yabi -m config window_placement second_child
```

#### Padding and gaps

When tiling windows, yabi can maintain gaps between windows and padding towards the menu bar, Dock, and screen edges. This setting can be defined on a per-space basis.

```sh
# set all padding and gaps to 20pt (default: 0)
yabi -m config top_padding    20
yabi -m config bottom_padding 20
yabi -m config left_padding   20
yabi -m config right_padding  20
yabi -m config window_gap     20

# override gaps for space 2 only
yabi -m config --space 2 window_gap 0
```

#### Split ratios

Auto balance makes it so all windows always occupy the same area, independent of how deeply nested they are in the window tree. When a new window is inserted or removed, split ratios are adjusted automatically.

```sh
# on, off, x-axis, or y-axis (default: off)
yabi -m config auto_balance off
```

If auto balance is disabled, the split ratio defines how much space each window occupies after a new split is created. A value of `0.5` means that both old and new windows occupy the same space; a value of `0.2` means that the old window occupies 20% of the available space and the new window occupies 80%. The ratio must be between `0` and `1`.

```sh
# floating point value between 0 and 1 (default: 0.5)
yabi -m config split_ratio 0.5
```

### Space switching

`yabi -m space --focus` performs animation-free space switching with System Integrity Protection enabled. To also bypass the macOS space animation when focusing an application or window on an inactive space (for example via `Cmd+Tab` or clicking the Dock), enable `skip_window_focus_animation`:

```sh
# bypass macOS space animation when focusing windows on inactive spaces (default: off)
yabi -m config skip_window_focus_animation on
```

### Mouse support

If you resize a tiled window, yabi will attempt to adjust splits to fit automatically.

When you drag a tiled window onto another, yabi will either swap their positions in the window tree, or modify the window tree by splitting the region occupied by the window. The action is determined by drop zones: 25% of the region towards a particular edge results in a warp operation towards that direction, and the centre (50%) of the window triggers either a swap or stack operation (based on the value of `yabi -m config mouse_drop_action`). See [this picture](https://user-images.githubusercontent.com/4488655/61372700-23c32e00-a898-11e9-8052-aeb5db9f4e13.png) for a visual illustration.

Additionally, yabi can move and resize windows by clicking anywhere on them while holding a modifier key.

```sh
# set mouse interaction modifier key (default: fn)
yabi -m config mouse_modifier fn

# set modifier + left-click drag to move window (default: move)
yabi -m config mouse_action1 move

# set modifier + right-click drag to resize window (default: resize)
yabi -m config mouse_action2 resize
```

With focus follows mouse, you can focus windows without clicking on them. This can be set to either `autofocus` (window gets focused, but not raised) or `autoraise` (window gets raised as if clicked on). Focus follows mouse is disabled while holding the mouse modifier key so that you can access the menu bar easily.

```sh
# set focus follows mouse mode (default: off, options: off, autoraise, autofocus)
yabi -m config focus_follows_mouse autoraise
```

Mouse follows focus moves the mouse cursor to the centre of the newly focused window whenever yabi focuses another window (e.g. through a focus command).

```sh
# set mouse follows focus mode (default: off)
yabi -m config mouse_follows_focus on
```

### Status bar

Third-party tools like [&rightarrow;&nbsp;Sketchybar][gh-sketchybar] and [&rightarrow;&nbsp;Übersicht][gh-uebersicht] can be used to create custom status bars.

You can integrate your custom bar with the padding functionality (specifically `space --toggle padding`) that yabi provides. Note that you do not need to include this padding in the regular space settings.

```sh
# add 20 padding to the top and 0 padding to the bottom of every space on the main display
yabi -m config external_bar main:20:0

# add 20 padding to the top and bottom of all spaces regardless of display
yabi -m config external_bar all:20:20
```

You can enable autohiding of the macOS menu bar in `System Settings -> Control Centre -> Automatically hide and show the menu bar`, or hide the menu bar completely regardless of that setting using:

```sh
yabi -m config menubar_opacity 0.0
```

[docs-config]: https://github.com/ctrl0477/yabi/blob/main/doc/yabi.asciidoc#config
[gh-uebersicht]: https://github.com/felixhageloh/uebersicht
[gh-sketchybar]: https://github.com/felixkratz/sketchybar
