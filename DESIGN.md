# Design Overview

`openrouter-control` is a single Python script that manages OpenRouter API keys. The script uses `argparse` to provide several subcommands and stores a provisioning key in a JSON configuration file. All network operations are performed using the `requests` library.

## Configuration

- The configuration directory is determined by `platformdirs.user_config_dir("openrouter-control")`.
- The file `openrouter-control.json` stores the provisioning key.
- Permissions are set to `600` to limit access to the current user.

## Command Dispatch

`main()` defines subcommands for usage, info, audit, create, delete and limit management. Arguments are parsed and passed to `OpenRouterControl.run()` which implements the application logic.

## API Operations

`OpenRouterControl` communicates with the OpenRouter API:

- `validate_api_key` makes a test request to `/auth/key` to confirm the provisioning key.
- `get_account_info` retrieves account details.
- `list_api_keys` fetches all keys with `/keys`.
- `create_api_key`, `update_api_key_limit` and `delete_api_key` manage individual keys.

## Display Helpers

The tool formats output in tables that adapt to terminal width:

- `display_usage_table` shows a compact summary of all keys.
- `display_remaining_table` sorts keys by remaining budget and supports threshold filters.
- `display_adjustment_table` summarises changes made by the set commands.
- `display_api_keys` prints detailed per‑key information for the `info` command.

## Limit Adjustment

`set-min`, `set-max` and `set` operate on either a single key (using an 8 character hash) or all keys. Each operation computes the new limit based on current usage and uses `update_api_key_limit` to apply changes. The `--dry-run` flag prints the adjustments without making API calls.

## Workflow

1. On startup `run()` checks the configuration file. If no provisioning key is stored, the user is prompted for it and the key is validated.
2. The chosen command is executed using the stored key.
3. Results are printed in the appropriate table format. Errors are reported with clear messages.

See `README.md` for installation instructions and command examples.
