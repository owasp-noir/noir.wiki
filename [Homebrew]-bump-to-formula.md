## Step by Step
1. Synk fork (https://github.com/hahwul/homebrew-core)
2. Generate PR for homebrew-core

```bash
brew bump-formula-pr --strict --version <VERSION> noir
# e.g brew bump-formula-pr --strict --version 0.25.1 noir
```

## Troubleshoot
### The following should either be an alias or a rename, not both
```bash
HOMEBREW_NO_INSTALL_FROM_API=1 brew update
brew bump-formula-pr --strict --version 0.25.1 noir
```
https://github.com/orgs/Homebrew/discussions/5140#discussioncomment-8513515

### Style check
Style check for homebrew-core
```bash
cd $(brew --repository)/Library/Taps/homebrew/homebrew-core/Formula
brew style noir.rb
```