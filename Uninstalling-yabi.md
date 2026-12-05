The following steps will help you remove all traces of yabi from your system.

```sh
# stop yabi
yabi --stop-service

# remove service file
yabi --uninstall-service

# uninstall yabi (if installed via Homebrew)
brew uninstall yabi

# or, if installed via the installer script:
# rm /usr/local/bin/yabi /usr/local/share/man/man1/yabi.1

# remove log files created when running yabi as a service
rm -f /tmp/yabi_$USER.out.log
rm -f /tmp/yabi_$USER.err.log

# remove config and temporary files
rm -rf ~/.config/yabi ~/.yabirc
rm -f /tmp/yabi_$USER.lock
rm -f /tmp/yabi_$USER.socket
```
