# Design Overview

This document contains implementation details and debugging information for moderately-skilled to advanced engineers. For general usage instructions and accessibility, see [README.md](README.md), which is kept accessible for moderately-skilled engineers.

`openrouter-control` is a single Python script that manages OpenRouter API keys. The script uses `argparse` to provide several subcommands and stores a provisioning key in a JSON configuration file. All network operations are performed using the `requests` library.

## Configuration

- The configuration directory is determined by `platformdirs.user_config_dir("openrouter-control")`.
- The file `openrouter-control.json` stores the provisioning key unless one is
  supplied via the `OPENROUTER_PROVISIONING_KEY` environment variable.
- Permissions are set to `600` to limit access to the current user (Unix/Linux/macOS only).

### Multiple Configuration Files

The `--suffix` global option enables management of multiple independent configuration files. When specified, the configuration filename becomes `openrouter-control-{suffix}.json` instead of the default `openrouter-control.json`.

**Implementation Details:**

- The suffix is passed to the `OpenRouterControl.__init__(config_suffix: Optional[str] = None)` constructor
- Config file path determination occurs in `__init__()` using conditional string formatting
- All file operations (read, write, existence checks, permissions, reset) automatically use the suffixed filename
- Empty suffix (`--suffix ""`) falls back to default behavior
- No validation is performed on suffix content - filesystem limitations apply naturally
- Each suffixed config maintains independent provisioning keys and operates in complete isolation

**Use Cases:**

- Environment separation (dev/staging/prod provisioning keys)
- Multi-tenant usage (personal/work accounts)
- Testing and experimentation without affecting production configs
- Shared system usage where multiple users need separate configs

### Cross-Platform Compatibility

The tool automatically detects the operating system and adapts:

- **Unix/Linux/macOS**: Uses `os.statvfs()` for disk space, `os.getuid()` for user info, sets file permissions with `chmod`.
- **Windows**: Uses `shutil.disk_usage()` for disk space, `USERNAME` environment variable for user info, relies on NTFS permissions instead of `chmod`. Error messages show Windows-appropriate commands (`del`, `mkdir`, `set`, `chkdsk`).

## Command Dispatch

`main()` defines subcommands for usage, info, audit, create, delete, limit management (`set-min`, `set-max`, `set`, `add`), as well as utility commands like `config-path`, `reset`, and `debuginfo`.

Global options include `--ignore-insecure-permissions` and `--suffix`. The suffix option is processed before object instantiation and passed to the `OpenRouterControl` constructor to determine the configuration file path.

Arguments are parsed and passed to `OpenRouterControl.run()` which implements the application logic. Commands that support CSV export (`usage`, `audit`, `set-min`, `set-max`, `set`, `add`) accept an optional `--csv FILENAME` argument to write results to a CSV file instead of or in addition to terminal output.

## API Operations

`OpenRouterControl` communicates with the OpenRouter API:

- `validate_api_key` makes a test request to `/auth/key` to confirm API key validity.
- `validate_provisioning_key` makes a test request to `/auth/key` and specifically checks that the key is a provisioning key (has `is_provisioning_key: true` in the response). This prevents users from accidentally providing regular API keys instead of provisioning keys.
- `get_account_info` retrieves account details.
- `list_api_keys` fetches all keys with `/keys`.
- `create_api_key`, `update_api_key_limit` and `delete_api_key` manage individual keys.

## Display Helpers

The tool formats output in tables that adapt to terminal width:

- `display_usage_table` shows a compact summary of all keys.
- `display_remaining_table` sorts keys by remaining budget and supports threshold filters.
- `display_adjustment_table` summarises changes made by the set commands.
- `display_api_keys` prints detailed per‑key information for the `info` command.

### CSV and JSON Export

Several commands support CSV and JSON export via `--csv FILENAME` and `--json FILENAME`:

- `write_usage_table_csv` exports usage data with Hash, Name, Usage, Limit, Remaining $, Remaining % columns.
- `write_remaining_table_csv` exports audit results with the same format as usage but filtered and sorted by remaining amounts.
- `write_adjustment_table_csv` exports set command results (including `add`) with Hash, Name, Usage, Old Limit, New Limit, Remaining $, Remaining %, Adjustment columns.
- `write_usage_table_json`, `write_remaining_table_json`, and `write_adjustment_table_json` produce the same information in JSON format.

All CSV functions use Python's `csv.writer` with proper escaping for special characters in key names and consistent formatting for dollar amounts and percentages.

## Limit Adjustment

`set-min`, `set-max`, `set`, and `add` operate on either a single key (using an 8 character hash) or all keys. Each operation computes the new limit based on current usage and uses `update_api_key_limit` to apply changes. The `--absolute` flag for `set-min`, `set-max`, and `set` treats the provided amount as the desired remaining assuming usage is 0 (i.e., new_limit = amount). The `--dry-run` flag prints the adjustments without making API calls.

## Workflow

1. On startup `run()` first checks for an `OPENROUTER_PROVISIONING_KEY` environment
   variable. If present, that key is used for the session and the configuration
   file is left unchanged. Otherwise the configuration file is loaded and, if no
   key is found, the user is prompted.
2. The chosen command is executed using the active key.
3. Results are printed in the appropriate table format. Errors are reported with clear messages.

See `README.md` for installation instructions and command examples.
