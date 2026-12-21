---
name: tusk-php
description: Use the Tusk PHP MCP tools to answer questions about a PHP project (Laravel, Symfony, WordPress, Drupal, Magento or plain PHP) from its index instead of grepping: where a class or method is declared and used, what a class's members and parents are, what the live database tables and columns are, which routes map to which controllers, what an Eloquent model's attributes and relations are, what the container binds, and which diagnostics or untested lines a file has. Use it before reading or editing PHP code in such a project.
---

# Tusk PHP

The `tusk-php` MCP server indexes the open project (and its Composer dependencies) and answers from that index. Prefer its tools to grep and to reading migrations or vendor code by hand: they resolve namespaces, inheritance and framework magic, and the database tools read the real schema.

| Question | Tool |
|---|---|
| What is this project (framework, size, is the database reachable)? | `php_project_summary` |
| Where is a class, function or constant declared? | `php_find_symbol` (exact name, name prefix or FQN prefix) |
| What does a class have: members, parents, interfaces? | `php_explain_symbol` (by FQN) |
| Who uses this class, method or property? | `php_find_references` (by FQN) |
| What is wrong in this file or the project? | `php_diagnostics` |
| Which lines or methods are untested? | `php_coverage` (reads the last Clover report; it doesn't run tests) |
| What does the container inject for this interface or class? | `php_container_bindings` |
| What tables and columns does the database really have? | `db_list_tables`, `db_describe_table`, `db_find_column` |
| Laravel routes, controllers, model shape | `laravel_routes`, `laravel_route_to_controller`, `laravel_model_schema` |
| Symfony routes and controllers | `symfony_routes`, `symfony_route_to_controller` |

Framework and database tools appear only when that framework is detected or the database is reachable; check `php_project_summary` first when unsure.

## Notes

- Ranges in results are zero-based, and `character` counts UTF-8 bytes, not characters.
- The index follows the files on disk on every call, so there's no need to call `tusk_reindex` after editing a file. Use it only if answers look stale.
- Some paths are off limits to the tools (by default `.env`, `vendor` and `storage`, set by `ai.denyPaths` and `ai.allowedRoots` in `.tusk-php.json`). An error naming a denied path is the project's choice: don't work around it.
- If the tools are missing, the `tusk-php` binary is probably not installed or not on `PATH`: suggest `brew install tusk-php/tap/tusk-php` on macOS and Linux or `winget install OpenSoutheners.TuskPHP` on Windows (other ways: https://github.com/Tusk-PHP/lsp/blob/main/docs/installation.md), then restarting Claude Code.
