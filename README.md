# Xanawer Homebrew apps

## FreehandR

For Apple Silicon Macs running macOS 13 Ventura or newer:

```sh
brew install --cask Xanawer/apps/freehand-rust
freehandr --version
```

The cask installs **FreehandR.app** and the `freehandr` command. Quit FreehandR before upgrading with `brew upgrade --cask freehand-rust`.

To remove the app and command, run `brew uninstall --cask freehand-rust`. Your sessions and settings in `~/.freehand` are kept.

FreehandR can run commands with your permissions. Use it only in trusted projects. For manual installation, Linux downloads and previous versions, see [FreehandR releases](https://github.com/Xanawer/FreehandR-releases/releases).
