# Tusk PHP for Claude

A [Claude Code](https://code.claude.com) plugin that gives Claude the same understanding of your PHP project that [Tusk PHP](https://github.com/Tusk-PHP/lsp) gives your editor. It works with Laravel, Symfony, WordPress, Drupal, Magento and plain PHP.

It adds three things:

- **MCP tools** that answer from the project's index: find symbols and their references, explain a class, run Tusk's diagnostics, read test coverage, list container bindings, query the **live database schema**, and map Laravel and Symfony routes to controllers and models.
- **Code intelligence**: Tusk runs as Claude Code's language server for PHP, so Claude sees diagnostics after each edit and can jump to definitions and references.
- **A skill** that tells Claude when to use those tools instead of grepping.

## Requirements

The `tusk-php` binary on your `PATH`.

macOS and Linux, with [Homebrew](https://brew.sh):

```bash
brew install tusk-php/tap/tusk-php
```

Windows, with winget:

```powershell
winget install OpenSoutheners.TuskPHP
```

Nix and installing without a package manager are in [Installation](https://github.com/Tusk-PHP/lsp/blob/main/docs/installation.md). Check it's found with `tusk-php -version`.

## Install

In Claude Code:

```
/plugin marketplace add Tusk-PHP/claude-plugin
/plugin install tusk-php@tusk
```

Then run `/mcp` to see the `tusk-php` server connected, and open a PHP file to start the language server.

If you also have Anthropic's `php-lsp` plugin enabled, disable it (`/plugin disable php-lsp`): both handle `.php` files, and only the first one registered is used.

## Configuration

The plugin uses your project's `.tusk-php.json`, like the editor extensions do. To limit which files the MCP tools may read, set `ai.denyPaths` and `ai.allowedRoots` there; see [AI agents](https://github.com/Tusk-PHP/lsp/blob/main/docs/ai-agents.md#limiting-what-the-agent-reads).

## Other agents

Cursor, Codex, Windsurf and other MCP clients can run `tusk-php mcp` directly: see [AI agents](https://github.com/Tusk-PHP/lsp/blob/main/docs/ai-agents.md).

## License

MIT
