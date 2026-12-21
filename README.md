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

## Example prompts

- "Which controller handles `POST /orders`, and which model does it save?"
- "What columns does the `users` table have, and which ones does the `User` model cast?"
- "Find every place that calls `InvoiceService::send()` and check whether any of them pass a draft invoice."
- "Run Tusk's diagnostics on `app/Http/Controllers` and fix what it finds."
- "What does the container resolve `Psr\Log\LoggerInterface` to in this project?"

## What it runs and what it touches

Everything runs on your machine; the plugin sends nothing to Tusk PHP or any other service.

- **Processes:** Claude Code starts the `tusk-php` binary from your `PATH` twice: `tusk-php mcp --root <project>` for the MCP tools, and `tusk-php --transport stdio` as the PHP language server. The plugin installs nothing and has no hooks or scripts.
- **Files read:** the project's PHP sources, `composer.json`, `composer.lock`, `vendor/`, `.env`, framework configuration, `.tusk-php.json` and coverage reports. `ai.denyPaths` and `ai.allowedRoots` limit what the MCP tools may read (see [Configuration](#configuration)).
- **Files written:** an index cache of `vendor/` in your user cache folder. The language server also lets Laravel Pint format a temporary copy of a file when you ask it to format.
- **Database:** if the project's `.env` (`DB_CONNECTION`, `DB_HOST`, …, or `DATABASE_URL`) names a MySQL, MariaDB or PostgreSQL database, Tusk connects to it with those credentials and reads table and column definitions from `information_schema`. It reads no rows and writes nothing. The connection goes wherever `.env` points, usually a local or development database. Set `"databaseEnabled": false` in `.tusk-php.json` to stop it connecting.
- **Other programs:** `php` to detect the PHP version, and, in the language server only, the project's own PHPStan and Laravel Pint on save when they're installed. Turn them off in `.tusk-php.json` ([Diagnostics](https://github.com/Tusk-PHP/lsp/blob/main/docs/diagnostics.md)).
- **Links:** hovers may show links to php.net and Packagist; Tusk doesn't fetch them.

## Troubleshooting

- **`/mcp` shows `tusk-php` as failed:** the binary isn't on Claude Code's `PATH`. Check `tusk-php -version` in the same shell you start Claude Code from.
- **No diagnostics or definitions in PHP files:** another PHP language server plugin (such as `php-lsp`) registered first; disable it.
- **The database tools return nothing:** the project has no database configuration, or the database isn't reachable from your machine.
- Anything else: [open an issue](https://github.com/Tusk-PHP/lsp/issues).

## Configuration

The plugin uses your project's `.tusk-php.json`, like the editor extensions do. To limit which files the MCP tools may read, set `ai.denyPaths` and `ai.allowedRoots` there; see [AI agents](https://github.com/Tusk-PHP/lsp/blob/main/docs/ai-agents.md#limiting-what-the-agent-reads).

## Other agents

Cursor, Codex, Windsurf and other MCP clients can run `tusk-php mcp` directly: see [AI agents](https://github.com/Tusk-PHP/lsp/blob/main/docs/ai-agents.md).

## License

MIT
