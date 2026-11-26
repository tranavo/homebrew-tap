# Tranavo Homebrew tap

Homebrew formulae for the [Tranavo](https://tranavo.com) secure-access client for macOS.

```sh
brew install tranavo/tap/trana
sudo trana daemon install --controlplane <your organisation's address>
```

The first command installs the `trana` command-line tool and the Trana desktop app. The second
installs the background service (it runs as root and creates the secure tunnel); re-run it after
every `brew upgrade trana`.

This repository contains only the formula. Releases are signed; the formula pins each download
by its SHA-256 checksum.

Formula: `Formula/trana.rb` (published with the first release).
