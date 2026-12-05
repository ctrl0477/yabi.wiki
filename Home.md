<h1 align="center">yabi</h1>
<p align="center">Streamlined, SIP-compliant tiling window management for Apple Silicon Macs.</p>
<p align="center">
    <a href="https://github.com/ctrl0477/yabi/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ctrl0477/yabi.svg?color=green" alt="license"></a>
    <a href="https://github.com/ctrl0477/yabi/blob/main/doc/yabi.asciidoc"><img src="https://img.shields.io/badge/view-documentation-green.svg" alt="documentation"></a>
    <a href="https://github.com/ctrl0477/yabi/blob/main/CHANGELOG.md"><img src="https://img.shields.io/badge/view-changelog-green.svg" alt="changelog"></a>
    <a href="https://github.com/ctrl0477/yabi/releases"><img src="https://img.shields.io/github/commits-since/ctrl0477/yabi/latest.svg?color=green" alt="version"></a>
</p>

### What is yabi?

**yabi** is a streamlined, Apple Silicon–only, fully SIP-compliant fork of [&nearr;&nbsp;yabai][gh-yabai] for macOS Sequoia 15.0+, Tahoe 26.0+, and Golden Gate 27.0+.

It automatically modifies your window layout using a binary space partitioning (BSP) algorithm to allow you to focus on the content of your windows without distractions. Core features include BSP, stack, and float layouts, focus-follows-mouse, rules and signals, and animation-free space switching — all with macOS System Integrity Protection (SIP) enabled.

A flexible command-line interface (`yabi -m`) allows you to control and query windows, spaces, and displays to enable integration with tools like [&nearr;&nbsp;skhd][gh-skhd] for custom keyboard shortcuts and [&nearr;&nbsp;Sketchybar][gh-sketchybar] or [&nearr;&nbsp;Übersicht][gh-uebersicht] for custom status bars.

To keep the codebase lean and maintainable, yabi intentionally omits legacy Intel (x86-64) and pre-Sequoia macOS support, the SIP-disabling scripting addition, and non-core cosmetic extras from upstream yabai (such as window frame animations, window opacity, window shadows, Picture-in-Picture, scratchpads, and insert feedback overlays).

### Installation requirements

Please read the below requirements and recommendations carefully. Make sure you fulfil all requirements before filing an issue.

|Requirement|Note|
|-:|:-|
|Operating&nbsp;System&nbsp;Apple Silicon|Sequoia 15.0+, Tahoe 26.0+, and Golden Gate 27.0+ are supported.|
|Accessibility&nbsp;API|yabi must be given permission to utilise the Accessibility API and will request access upon launch. The application must be restarted after access has been granted.|
|System&nbsp;Settings&nbsp;(macOS 15.x, 26.x, 27.x)|In the Desktop & Dock tab, inside the Mission Control pane, the setting "Displays have separate Spaces" must be enabled.|

Please also take note of the following caveats.

|Caveat|Note|
|-:|:-|
|Code&nbsp;Signing|When building from source (or installing from HEAD), it is necessary to codesign the binary so it retains its accessibility and automation privileges when updated or rebuilt.|
|Finder&nbsp;Desktop|Some people disable the Finder Desktop window using an undocumented defaults write command. This breaks focusing of empty spaces and should be avoided when using yabi. To re-activate the Finder Desktop, run: `defaults write com.apple.finder CreateDesktop -bool true`|
|NSDocument-based&nbsp;Applications|Windows that utilise native macOS tabs such as Terminal and Finder, [do not behave correctly when creating tabs](https://github.com/asmvik/yabai/issues/68). Avoid creating tabs in these applications, consider alternatives that do not use NSDocument's tab system, or make these windows float using rules.|
|System&nbsp;Settings&nbsp;(macOS 15.x, 26.x, 27.x)|In the Desktop & Dock tab, inside the Mission Control pane, the setting "Automatically rearrange Spaces based on most recent use" should be disabled for commands that rely on the ordering of spaces to work reliably.|
|System&nbsp;Settings&nbsp;(macOS 15.x, 26.x, 27.x)|In the Desktop & Dock tab, inside the Desktop & Stage Manager pane, the setting "Show Items On Desktop" should be enabled for display and space focus commands to work reliably in multi-display configurations.|
|System&nbsp;Settings&nbsp;(macOS 15.x, 26.x, 27.x)|In the Desktop & Dock tab, inside the Desktop & Stage Manager pane, the setting "Click wallpaper to reveal Desktop" should be set to "Only in Stage Manager" for display and space focus commands to work reliably.|

### Quickstart guide

yabi works completely with System Integrity Protection enabled — there is no scripting addition to configure and no need to disable SIP. You can install yabi using the release installer script, Homebrew (`ctrl0477/tap/yabi`), or by building from source.

1. Install yabi and grant Accessibility permissions in System Settings
2. Configure yabi to your liking (`~/.config/yabi/yabirc` or `~/.yabirc`)
3. Optional: Integrate yabi with other software like [&nearr;&nbsp;skhd][gh-skhd] for keyboard shortcuts or [&nearr;&nbsp;Sketchybar][gh-sketchybar] / [&nearr;&nbsp;Übersicht][gh-uebersicht] for status bars

You can find detailed instructions on every step of the quickstart guide in this wiki. The sidebar to the right (bottom for mobile devices) has a sorted list of pages with links to individual chapters.

### Comparison with other window managers

<!--
Useful HTML entities for this table:
- Check mark symbol: &#10003;
- Ballot X symbol:   &#10007;
-->

||yabi|[&nearr;&nbsp;yabai][gh-yabai]|[&nearr;&nbsp;Amethyst][gh-amethyst]|
|-:|:-:|:-:|:-:|
|**General**|
|Supported macOS versions|15.0–27.0 (Apple Silicon)|11.0–27.0|10.15–26.0|
|Works with SIP enabled|&#10003;|&#10003;*|&#10003;|
|Integrate with 3rd party tools|Signals, Rules and Commands|Signals, Rules and Commands|&#10007;|
|**Windows & Spaces**|
|BSP, stack, and float layouts|&#10003;|&#10003;|&#10007;|
|Animation-free space switching|&#10003;|&#10003;|&#10007;|
|Create, destroy, and move spaces|&#10007;|&#10003;**|&#10007;|
|**Displays**|
|Support multiple displays|&#10003;|&#10003;|&#10003;*|

\* partially  
\*\* requires disabling SIP and loading the scripting addition

[gh-yabai]: https://github.com/asmvik/yabai
[gh-skhd]: https://github.com/asmvik/skhd
[gh-sketchybar]: https://github.com/felixkratz/sketchybar
[gh-uebersicht]: https://github.com/felixhageloh/uebersicht
[gh-amethyst]: https://github.com/ianyh/Amethyst
