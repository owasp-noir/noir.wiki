1. Synk fork (https://github.com/hahwul/homebrew-core)
2. Generate PR for homebrew-core

```bash
brew bump-formula-pr --strict --version <VERSION> noir
# e.g brew bump-formula-pr --strict --version 0.11.0 noir
```

Style check for homebrew-core
```bash
cd $(brew --repository)/Library/Taps/homebrew/homebrew-core/Formula
brew style noir.rb
```