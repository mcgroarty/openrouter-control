# OpenRouter Control

OpenRouter Control is a Python CLI for creating and managing OpenRouter API keys. The tool stores a provisioning key locally and offers commands to view usage, audit remaining budgets and adjust limits.

**Author:** McGroarty  
**Repository:** <https://github.com/mcgroarty/openrouter-control>  
**License:** Apache 2.0

## Features

- Compact and detailed usage views
- Create and delete API keys
- Adjust per-key spending limits (`set`, `set-min`, `set-max`)
- Audit keys approaching their limits with optional thresholds
- Configuration stored securely in a user specific directory

## Installation

1. Ensure Python 3.6+ is available
2. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```

3. Run the script

   ```bash
   ./openrouter-control
   ```

   The first run prompts for your provisioning key and saves it to `openrouter-control.json` in a platform specific directory.

## Command Overview

| Command | Description |
|---------|-------------|
| `usage` | Show a table of API keys with usage and remaining budget (default) |
| `info` | Display detailed account and key information |
| `audit [AMOUNT] [PERCENT]` | List keys with limits sorted by remaining amount. Optional dollar and/or percent thresholds act as OR filters. |
| `create NAME AMOUNT` | Create a new API key with the given name and budget |
| `delete HASH` | Delete an API key by 8 character hash prefix |
| `set-min AMOUNT` | Increase limits so remaining budget is at least AMOUNT |
| `set-max AMOUNT` | Reduce limits to keep remaining budget under AMOUNT |
| `set AMOUNT` | Set remaining budget exactly to AMOUNT |
| `config-path` | Print the path of the configuration file |
| `reset` | Remove the stored provisioning key |
| `--version` | Show tool version |

All `set-*` and `set` commands accept `--hash HASH` to target a single key, `--all` to operate on all keys and `--dry-run` to preview changes.

## Examples

```bash
./openrouter-control info
./openrouter-control audit 10 25%
./openrouter-control create "My Project" 50
./openrouter-control set-min 5 --hash abc12345
./openrouter-control delete abc12345
```

## Configuration File

The configuration file is stored in the directory reported by `platformdirs.user_config_dir("openrouter-control")`. Use `config-path` to print the exact path on your system. File permissions are set to owner read/write only.

## Security Notes

- The provisioning key is stored locally in plain text. Keep your system secure.
- Key input uses `getpass` so it is not echoed to the terminal.
- Full API key values are only shown once when creating a key.

## Requirements

- Python 3.6+
- `requests`
- `platformdirs`

See [DESIGN.md](DESIGN.md) for a deeper look at how the tool works.

## Contributing

Bug reports and other contributions are welcome. Please visit the official repository at <https://github.com/mcgroarty/openrouter-control> to report issues, suggest features, or submit pull requests.

## License

This project is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for the full license text.

Copyright 2025 McGroarty
