To start, clone the repository to your go sources, this would usually be something like: `~/go/src/github.com/quexten/goldwarden`.

Make sure you have fido2-dev installed for your system.
To compile, run ` go build  -o goldwarden .`.

If you want to debug, using the environment variable `GOLDWARDEN_NO_MEMGUARD=true` is important, since memguard currently has issues with debugging. Furthermore, you need to comment out the line `return unix.Prctl(unix.PR_SET_DUMPABLE, 0, 0, 0, 0)` in `processsecurity/unix.go` to make the debugger work.

#### Flatpak

To build the flatpak, make sure you have flatpak-builder installed.
Next, make sure you have compiled the daemon with the steps from the previous section.
Finally, run: ` flatpak-builder --force-clean --user --install --repo=repo builddir com.quexten.Goldwarden.yml --verbose`
And you will end up with the dev build flatpak installed on your system.