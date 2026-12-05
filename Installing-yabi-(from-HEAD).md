If you want to run the latest development version of yabi, you can install from `HEAD` via Homebrew or build directly from source.

To preserve macOS Accessibility permissions across rebuilds without re-granting access every time, create a self-signed code signing certificate once:

1. Open `Keychain Access.app`.
2. In its menu, navigate to `Keychain Access`, then `Certificate Assistant`, then click `Create a Certificate...`.
3. Choose these options:
   - Name: `yabi-cert`
   - Identity Type: `Self-Signed Root`
   - Certificate Type: `Code Signing`
4. Click `Create`, then `Continue` to create the certificate.

### Install via Homebrew (`--HEAD`)

If you already have a release version installed, uninstall it first due to how Homebrew handles HEAD builds:

```sh
brew uninstall ctrl0477/tap/yabi
```

Install yabi from `HEAD` and sign the binary:

```sh
brew install ctrl0477/tap/yabi --HEAD
codesign -fs 'yabi-cert' "$(brew --prefix yabi)/bin/yabi"
```

### Build from source

```sh
git clone https://github.com/ctrl0477/yabi.git
cd yabi
make install
make sign
```

The compiled binary is written to `./bin/yabi` and is automatically ad-hoc code-signed on build. Running `make sign` signs it with `yabi-cert` if available in your keychain, falling back to ad-hoc signing otherwise.

### Granting Accessibility permissions

Open `System Settings.app` and navigate to `Privacy & Security`, then `Accessibility`.

Starting yabi with `yabi --start-service` will prompt you to allow `yabi` Accessibility permissions. Enable the toggle next to `yabi` to grant access, then restart the service if needed.

```sh
# start yabi
yabi --start-service
```

### Updating to latest HEAD

To upgrade yabi to the latest version from `HEAD` via Homebrew, reinstall and codesign it:

```sh
# set codesigning certificate name here (default: yabi-cert)
export YABI_CERT=

# stop yabi
yabi --stop-service

# reinstall yabi (remove old service file because homebrew changes binary path)
yabi --uninstall-service
brew reinstall ctrl0477/tap/yabi
codesign -fs "${YABI_CERT:-yabi-cert}" "$(brew --prefix yabi)/bin/yabi"

# finally, start yabi
yabi --start-service
```
