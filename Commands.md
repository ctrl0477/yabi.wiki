This wiki page explains the available commands in detail.

A short and concise overview of all commands available with your current installation is available using `man yabi` or for the current development version as a [&rightarrow;&nbsp;rendered document][docs-display].

### Message passing interface

Messages can be passed to a running yabi instance using `yabi --message` (or `yabi -m` in short).

The format for commands is `yabi -m <category> <command>`.

This uses the same message passing interface as [&rightarrow;&nbsp;configuration options][wiki-config].

The [&rightarrow;&nbsp;example&nbsp;skhdrc][example-skhdrc] shows how you can integrate these commands with [&rightarrow;&nbsp;skhd][gh-skhd], a hotkey utility for macOS. Note that it is an opinionated reference rather than a one-size-fits-all layout; it is recommended to build your own `skhdrc` to suit your workflow.

Most commands return a non-zero exit code upon failure, which is useful for scripting purposes.

### Display commands

The arrangement indices for displays can be seen in `System Settings -> Displays -> Arrange`.

#### Focus display

```sh
# focus display focused before the current one (so you can alternate)
yabi -m display --focus recent

# focus previous display by arrangement index
yabi -m display --focus prev

# focus next display by arrangement index
yabi -m display --focus next

# focus display with arrangement index 2
yabi -m display --focus 2
```

#### Label displays

Displays can be given labels so you can refer to them by name in subsequent commands:

```sh
yabi -m display 1 --label main
yabi -m display 2 --label external

yabi -m display --focus external
```

### Space commands

The Mission Control indices for spaces can be seen when Mission Control is active.

#### Focus space

Space switching works animation-free with System Integrity Protection enabled.

```sh
# focus space focused before the current one (so you can alternate)
yabi -m space --focus recent

# focus previous space by Mission Control index
yabi -m space --focus prev

# focus next space by Mission Control index
yabi -m space --focus next

# focus space with Mission Control index 2
yabi -m space --focus 2

# focus next space if one exists, otherwise wrap to the first space
yabi -m space --focus next || yabi -m space --focus first

# focus previous space if one exists, otherwise wrap to the last space
yabi -m space --focus prev || yabi -m space --focus last
```

#### Swap spaces

Swap all windows between two spaces belonging to different displays:

```sh
# swap all windows between the focused space and space 2 (on another display)
yabi -m space --swap 2
```

#### Label spaces

Spaces can be given labels, allowing you to refer to a space by label in subsequent commands:

```sh
yabi -m space 1 --label main
yabi -m space 2 --label code

yabi -m space --focus main
```

#### Modify window tree

In `bsp` spaces, commands can be used to modify the window tree, affecting all windows on the space.

```sh
# balance out all windows both horizontally and vertically to occupy the same area
yabi -m space --balance

# reset split ratios to the default value
yabi -m space --equalize

# flip the tree horizontally
yabi -m space --mirror x-axis

# flip the tree vertically
yabi -m space --mirror y-axis

# rotate the window tree clockwise (options: 90, 180, 270 degrees)
yabi -m space --rotate 90
```

#### Modify space layout

```sh
# set layout of the space (options: bsp, stack, float)
yabi -m space --layout bsp
```

#### Modify padding and gaps

```sh
# toggle padding on the current space
yabi -m space --toggle padding

# add 10 to the top padding, subtract 5 from the left and right padding
# format: top:bottom:left:right (rel = relative)
yabi -m space --padding rel:10:0:-5:-5

# set all padding to 20 (abs = absolute)
yabi -m space --padding abs:20:20:20:20

# toggle gap between windows on the current space
yabi -m space --toggle gap

# add 10 to gap between windows (rel = relative)
yabi -m space --gap rel:10

# set gap between windows to 0 (abs = absolute)
yabi -m space --gap abs:0
```

### Window commands

Window commands can operate either on the focused window or on any visible window when a window ID is supplied.

To operate on an unfocused, visible window, replace `yabi -m window` with `yabi -m window <window-id>` below. Window identifiers can be obtained through signals and the query system.

#### Focus window

```sh
# focus window in direction of focused window (options: north, east, south, west)
yabi -m window --focus east

# focus window that was previously focused
yabi -m window --focus recent

# focus previous or next window in window tree (options: prev, next)
yabi -m window --focus prev

# focus first or last window in window tree (options: first, last)
yabi -m window --focus first

# focus window under cursor
yabi -m window --focus mouse
```

#### Move window

Tiled windows can be swapped with other windows.

```sh
# swap window position and size with window in direction of focused window
#   (options: north, east, south, west)
yabi -m window --swap north

# swap with previously focused window
yabi -m window --swap recent

# swap with previous or next window in window tree (options: prev, next)
yabi -m window --swap prev

# swap with first or last window in window tree (options: first, last)
yabi -m window --swap first

# swap with window under cursor
yabi -m window --swap mouse
```

The following scripts illustrate how to use `--swap` to implement window cycling:

`cycle_clockwise.sh`:
```sh
#!/bin/bash

win=$(yabi -m query --windows --window last | jq '.id')

while : ; do
    yabi -m window "$win" --swap prev &> /dev/null
    if [[ $? -eq 1 ]]; then
        break
    fi
done
```

`cycle_counterclockwise.sh`:
```sh
#!/bin/bash

win=$(yabi -m query --windows --window first | jq '.id')

while : ; do
    yabi -m window "$win" --swap next &> /dev/null
    if [[ $? -eq 1 ]]; then
        break
    fi
done
```

Tiled windows can also be re-inserted ("warped") at other windows.

```sh
# warp at window in direction of focused window
#   (options: north, east, south, west)
yabi -m window --warp north

# warp at previously focused window
yabi -m window --warp recent

# warp at previous or next window in window tree (options: prev, next)
yabi -m window --warp prev

# warp at first or last window in window tree (options: first, last)
yabi -m window --warp first

# warp at window under cursor
yabi -m window --warp mouse
```

Floating windows can be moved and resized using absolute or relative coordinates and sizes.

```sh
# move focused window to (100, 200)
yabi -m window --move abs:100:200

# change window size to (500, 800)
yabi -m window --resize abs:500:800

# move focused window 100 to the right, 200 up
yabi -m window --move rel:100:-200

# grow window by 100 to the right, shrink by 200 at the bottom
#   (options: top, left, bottom, right, top_left, top_right, bottom_right, bottom_left)
yabi -m window --resize bottom_right:100:-200
```

Floating windows can also be positioned and resized at the same time by placing them on a grid. The format is `<rows>:<cols>:<start-x>:<start-y>:<width>:<height>`, where `rows` and `cols` are the total number of rows and columns, `start-x` and `start-y` are the starting column and row indices, and `width` and `height` are how many columns and rows the window spans.

The grid respects the padding enabled for the space.

```sh
# move focused window to occupy the left two thirds of the screen
yabi -m window --grid 1:3:0:0:2:1
```

Move a window to another space or display using `prev`, `next`, `last`, a Mission Control / arrangement index, or a label:

```sh
# move window to previous space
yabi -m window --space prev

# move window to display focused before the current one
yabi -m window --display recent

# move window to space 2
yabi -m window --space 2

# move window to space 2 and follow focus
yabi -m window --space 2 --focus
```

#### Toggle window properties

```sh
# toggle whether the focused window should be tiled (only on bsp spaces)
yabi -m window --toggle float

# toggle whether a window is split vertically or horizontally with its parent node
yabi -m window --toggle split

# toggle zoom or fullscreen modes
#   (options: zoom-parent, zoom-fullscreen, windowed-fullscreen, native-fullscreen)
yabi -m window --toggle zoom-parent
```

### Automation with rules and signals

Rules and signals can be used to automate window management. Rules define how windows matching an application name, title, role, or subrole should be managed, and signals are asynchronous external actions triggered on window management events (for example when a window is destroyed or the active space changes).

The [&rightarrow;&nbsp;rules docs][docs-rule] and [&rightarrow;&nbsp;signals docs][docs-signal] have detailed information on all supported filters, properties, and events.

Here are some example rules and signals:

```sh
# float System Settings
yabi -m rule --add app="^System Settings$" manage=off

# float Calculator and centre it on screen
yabi -m rule --add app="^Calculator$" manage=off grid=4:4:1:1:2:2

# refresh an Übersicht widget when the space changes
yabi -m signal --add event=space_changed \
    action="osascript -e 'tell application \"Übersicht\" to refresh widget id \"spaces-widget\"'"
```

### Querying information

yabi can query information about displays, spaces, and windows. There are 12 query combinations available, which can be filtered using [&rightarrow;&nbsp;jq][gh-jq] on the JSON output.

||`yabi -m query --displays`|`yabi -m query --spaces`|`yabi -m query --windows`|
|-:|-|-|-|
||Query all displays|Query all spaces|Query all windows|
|`--display [arrangement index]`|Query focused/selected display|Query all spaces on focused/selected display|Query all windows on focused/selected display|
|`--space [Mission Control index]`|Query display with focused/selected space|Query focused/selected space|Query all windows on focused/selected space|
|`--window [window id]`|Query display with focused/selected window|Query space with focused/selected window|Query focused/selected window|

For example, to get the window identifiers of all windows on space 2:

```sh
yabi -m query --windows --space 2 | jq '.[].id'
```

[docs-display]: https://github.com/ctrl0477/yabi/blob/main/doc/yabi.asciidoc#display
[wiki-config]: https://github.com/ctrl0477/yabi/wiki/Configuration
[example-skhdrc]: https://github.com/ctrl0477/yabi/blob/main/examples/skhdrc
[docs-rule]: https://github.com/ctrl0477/yabi/blob/main/doc/yabi.asciidoc#rule
[docs-signal]: https://github.com/ctrl0477/yabi/blob/main/doc/yabi.asciidoc#signal
[gh-skhd]: https://github.com/asmvik/skhd
[gh-jq]: https://github.com/jqlang/jq
