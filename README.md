# Claude iOS/macOS Agent

A pre-configured [Claude Code](https://claude.ai/claude-code) agent for iOS and macOS Swift development.

Gives Claude Code a set of rules, patterns, and best practices for building Swift apps with clean architecture.

## What's Inside

- **MVVM with Input/Output pattern** - ViewModels use `send(_ input:)` events and `@Published` state
- **Swift Concurrency first** - async/await, actors, Sendable, no GCD
- **Protocol-driven services** - clean abstractions for testability
- **File organization** - strict folder structure (App, Models, Views, ViewModels, Services)
- **Git workflow** - conventional commits, feature branches
- **Code quality rules** - no force unwraps, no singletons, no over-engineering

## Quick Start

### Option 1: Copy CLAUDE.md to your project

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/ril10/claude-ios-agent/main/CLAUDE.md
```

Drop it in the root of your Xcode project. Claude Code will pick it up automatically.

### Option 2: Clone and symlink

```bash
git clone https://github.com/ril10/claude-ios-agent.git ~/.claude-ios-agent
ln -s ~/.claude-ios-agent/CLAUDE.md /path/to/your/project/CLAUDE.md
```

This way you get updates with `git pull`.

## Usage

1. Install [Claude Code](https://claude.ai/claude-code) if you haven't:
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

2. Open your project folder:
   ```bash
   cd /path/to/your/ios-project
   claude
   ```

3. Claude Code will read `CLAUDE.md` and follow the rules automatically. No extra configuration needed.

## What Claude Will Do

- Structure your project into App/, Models/, Views/, ViewModels/, Services/
- Write ViewModels with Input/Output pattern
- Use Swift Concurrency properly (async/await, @MainActor, nonisolated)
- Create feature branches and conventional commits
- Give honest code review feedback
- Build and verify before committing

## Example

```
You: create a settings screen with a toggle for dark mode

Claude: creates feature branch, adds SettingsViewModel with Input enum,
        SettingsView with toggle, builds, commits with "feat: add settings
        screen with dark mode toggle"
```

## Customization

Fork the repo and edit `CLAUDE.md` to match your team's conventions. Some things you might want to change:

- Architecture pattern (MVVM, MVC, TCA)
- File organization structure
- Git commit format
- Code style preferences

## Built With This Agent

- [FastTranslate](https://github.com/ril10/FastTranslate) - macOS menu bar translator powered by local LLM

## License

MIT License - see [LICENSE](LICENSE) for details.

## Support

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/ril10)
