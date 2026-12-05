A codesigned binary release can be installed using the yabi [installer script](https://github.com/ctrl0477/yabi/blob/main/scripts/install.sh); it will always point at the latest release version.

```sh
# install yabi binary into /usr/local/bin and man page yabi.1 into /usr/local/share/man/man1
curl -L https://raw.githubusercontent.com/ctrl0477/yabi/main/scripts/install.sh | sh /dev/stdin

# install yabi binary into ~/.local/bin and man page yabi.1 into ~/.local/share/man/man1
curl -L https://raw.githubusercontent.com/ctrl0477/yabi/main/scripts/install.sh | sh /dev/stdin ~/.local/bin ~/.local/share/man/man1
```

Alternatively, Homebrew can be used from the tap `ctrl0477/tap`.

```sh
brew install ctrl0477/tap/yabi
```

### Granting Accessibility permissions

Open `System Settings.app` and navigate to `Privacy & Security`, then `Accessibility`.

Starting yabi with `yabi --start-service` will prompt you to allow `yabi` Accessibility permissions. Enable the toggle next to `yabi` to grant access, then restart the service if needed.

```sh
# start yabi
yabi --start-service
```

### Updating to the latest release

To update yabi to the latest version, upgrade it with the yabi installer script or Homebrew (depending on the original installation method):

```sh
# stop yabi
yabi --stop-service

# upgrade yabi with installer script -- (with or without directory override)
curl -L https://raw.githubusercontent.com/ctrl0477/yabi/main/scripts/install.sh | sh /dev/stdin

# or

# upgrade yabi with homebrew (remove old service file because homebrew changes binary path)
yabi --uninstall-service
brew upgrade yabi

# start yabi
yabi --start-service
```
