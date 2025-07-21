# OpenRouter Control

A cross-platform command-line tool to manage OpenRouter API keys with comprehensive usage monitoring and multiple display modes.

## Installation

1. Clone this repository or download the script
2. Ensure you have Python 3.6+ installed
3. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

Simply run the script:

```bash
./openrouter-control
```

Or with Python explicitly (if not made executable):

```bash
chmod +x openrouter-control
./openrouter-control
```

### Commands

- `--help` - Show help message and available commands
- `usage` - Show API key usage in a compact table format (default behavior)
- `info` - Show detailed account information and API key details
  - Displays comprehensive account information (name, usage, limits, tier status, rate limits)
  - Shows individual API key details with masked key values for security
  - Multi-line format providing complete metadata for each key
- `audit [THRESHOLDS...]` - Show keys sorted by remaining amount with optional threshold filtering
  - Support for multiple threshold types: dollar amounts and percentages
  - Use OR logic: show keys matching either threshold (creates a superset)
  - Maximum one dollar threshold and one percentage threshold allowed
  - `--quiet` option: Show no output if no keys satisfy criteria (useful for scripting)
- `create NAME AMOUNT` - Create a new API key with the specified name and dollar amount budget
  - Returns the full API key value in the terminal for immediate use
  - Displays security warnings about handling the key cautiously and storing it securely
  - Shows the new key's hash identifier for future management operations
- `delete HASH_PREFIX` - Delete the API key with the specified 8-character hash prefix
  - Aborts if the hash prefix matches multiple keys, displaying all matching keys in table format
  - Requires exact 8-character hash prefix to prevent accidental deletions
  - Shows confirmation of successful deletion including key name and final usage statistics
- `set-min AMOUNT --hash HASH [--dry-run]` - Set minimum API key remaining amount to ensure the specified key has at least the specified dollar amount remaining
- `set-min AMOUNT --all [--dry-run]` - Set minimum API key remaining amounts to ensure all keys have at least the specified dollar amount remaining
- `set-max AMOUNT --hash HASH [--dry-run]` - Set maximum API key remaining amount by reducing the specified key's remaining amount above the specified dollar amount
- `set-max AMOUNT --all [--dry-run]` - Set maximum API key remaining amounts by reducing any remaining amounts above the specified dollar amount
- `set AMOUNT --hash HASH [--dry-run]` - Set absolute API key remaining amount to exactly the specified dollar amount for the specified key
- `set AMOUNT --all [--dry-run]` - Set absolute API key remaining amounts to exactly the specified dollar amount for all keys
- `--version` - Show version information
- `config-path` - Display the path to the configuration file
- `reset` - Reset configuration by deleting the stored API key

### Examples

```bash
./openrouter-control                   # Show compact usage table (default)
./openrouter-control usage             # Show compact usage table (explicit)
./openrouter-control info              # Show detailed account info and API key details
./openrouter-control audit         # Show all keys with limits, sorted by dollars remaining
./openrouter-control audit 10      # Show keys with less than $10 remaining
./openrouter-control audit 25%     # Show keys with less than 25% remaining
./openrouter-control audit 10 25%  # Show keys with less than $10 OR less than 25% remaining
./openrouter-control audit 5 50%   # Show keys with less than $5 OR less than 50% remaining
./openrouter-control audit 10 --quiet      # Silent if no keys with less than $10 remaining
./openrouter-control audit 25% --quiet     # Silent if no keys with less than 25% remaining
./openrouter-control create "My Project Key" 100        # Create new API key with $100 budget
./openrouter-control delete abc12345                    # Delete API key with hash starting abc12345
./openrouter-control set-min 5 --hash abc12345          # Ensure API key abc12345 has at least $5 remaining
./openrouter-control set-max 50 --hash abc12345         # Reduce API key abc12345 remaining amount to $50 if over
./openrouter-control set 25 --hash abc12345            # Set API key abc12345 remaining amount to exactly $25
./openrouter-control set-min 5 --all                    # Ensure all API keys have at least $5 remaining
./openrouter-control set-max 50 --all                   # Reduce any API key remaining amounts above $50 to $50
./openrouter-control set 25 --all                       # Set all API keys remaining amounts to exactly $25
./openrouter-control set-min 5 --hash abc12345 --dry-run       # Show what set-min would do without making changes
./openrouter-control set-max 50 --hash abc12345 --dry-run      # Show what set-max would do without making changes
./openrouter-control set 25 --hash abc12345 --dry-run          # Show what set would do without making changes
./openrouter-control reset             # Reset stored API key
./openrouter-control config-path       # Show config file location
```

### Key Lifecycle Management

#### Creating API Keys

The `create` command allows you to create new API keys with specified names and budgets:

```bash
./openrouter-control create "Development Key" 25
./openrouter-control create "Production API" 500
```

**Security Considerations:**

- The full API key value is displayed only once during creation
- Store the key securely in your application or password manager
- Do not share the key or include it in version control
- Use the 8-character hash identifier for future management operations

#### Deleting API Keys

The `delete` command removes API keys using their 8-character hash prefix:

```bash
./openrouter-control delete abc12345
```

**Safety Features:**

- Requires exact 8-character hash prefix to prevent accidental deletions
- Aborts if multiple keys match the prefix, showing all matching keys in table format
- Displays confirmation with key name and final usage statistics
- Cannot be undone, so use with caution

### Display Modes

#### Default Usage Table (default, usage command)

Shows all API keys in a compact table with columns:

- **Hash**: API key hash identifier (first 8 characters)
- **Name**: API key name (sorted alphabetically)
- **Usage**: Current usage in dollars
- **Limit**: Usage limit in dollars (or "No limit")
- **Remaining $**: Remaining dollars available
- **Remaining %**: Remaining percentage of limit

#### Audit Balance View (audit command)

Shows only keys with usage limits, useful for monitoring keys approaching their limits:

- Same table format as usage view
- Filters out unlimited keys
- Sorted by remaining amount (descending)
- Optional threshold filtering with dollar amounts and/or percentages
- Supports multiple threshold types using OR logic (superset)
- Maximum one dollar threshold and one percentage threshold allowed
- `--quiet` option available for silent operation when no keys match criteria (useful for scripting)

#### Detailed Information View (info command)

Shows comprehensive information including:

**Account Information:**

- Account name/label
- Key type (Provisioning Key vs API Key)
- Current usage and spending limits
- Remaining balance calculations
- Account tier status (Free Tier vs Paid)
- Rate limiting information
- Additional account metadata from the OpenRouter API

**Individual API Key Details:**

- API key name
- Masked key value (first 8 and last 4 characters for security)
- Current usage in dollars
- Usage limit (or "No limit" for unlimited keys)
- Free tier status
- Rate limits (if applicable)

This mode provides the most comprehensive view for detailed account monitoring and API key management.

### Threshold Filtering (audit command)

The `audit` command supports flexible threshold filtering:

**Supported Threshold Types:**

- **Dollar amounts**: Numeric values (e.g., `10`, `5.50`) for dollar thresholds
- **Percentages**: Numeric values with `%` (e.g., `25%`, `50%`) for percentage thresholds

**Multiple Threshold Behavior:**

- Maximum one dollar threshold and one percentage threshold allowed
- Multiple thresholds use OR logic (creates a superset of results)
- Order doesn't matter: `10 25%` is equivalent to `25% 10`

**Examples:**

- `audit 10` - Keys with less than $10 remaining
- `audit 25%` - Keys with less than 25% remaining  
- `audit 10 25%` - Keys with less than $10 OR less than 25% remaining
- `audit 5 50%` - Keys with less than $5 OR less than 50% remaining

**Validation:**

- Multiple thresholds of the same type result in validation errors
- Invalid formats provide clear error messages

### First Run

On the first run, the tool will:

1. Prompt you for your OpenRouter provisioning key
2. Validate the key by connecting to OpenRouter
3. Display your account information to confirm access
4. Store the key securely in your user configuration directory
5. Exit (run again to see API key usage)

### Subsequent Runs

After the initial setup, the tool will display information based on the selected mode:

- **Default/Usage mode**: Shows a compact table with all API keys, their usage, limits, and remaining amounts
- **Audit mode**: Shows only keys with limits, optionally filtered by threshold amounts
- **Info mode**: Shows detailed account information and comprehensive API key details

## Configuration

The tool stores your provisioning key in a configuration file in a platform-appropriate location:

- **Windows**: `%APPDATA%\openrouter-control\openrouter-control.json`
- **macOS**: `~/Library/Application Support/openrouter-control/openrouter-control.json`
- **Linux**: `~/.config/openrouter-control/openrouter-control.json`

The exact location is determined by the `platformdirs` library for your operating system. Use `config-path` to see the exact path on your system.

To reset your configuration (e.g., to use a different API key), use the `reset` command or manually delete the configuration file.

## Security

- API keys are stored locally on your machine only
- Provisioning key input is hidden using secure password entry
- In detailed view (info command), only the first 8 and last 4 characters of API keys are shown for security
- Compact table views (default and audit commands) don't display any API key values for enhanced security
- The configuration file should be kept secure and not shared

## Requirements

- Python 3.6 or higher
- `requests` library for HTTP requests
- `platformdirs` library for cross-platform configuration directory handling

## Features

- **Multiple Display Modes**: Compact table, detailed information, or filtered audit balance views
- **Smart Table Formatting**: Automatically adjusts column widths based on content and terminal size with intelligent truncation (name column first, then hash column to 8 characters minimum)
- **Clean Number Formatting**: Dollar amounts displayed with 2 decimal places ($X.XX), percentages displayed as whole numbers (X%) for improved readability
- **Usage Monitoring**: Track current usage, limits, remaining dollars, and remaining percentages
- **Hash Display**: Shows API key hash identifiers (first 8 characters) as the leftmost column in all table views for easy identification
- **Threshold Filtering**: Filter keys by dollar amount and/or percentage remaining using `remaining` command with OR logic for multiple thresholds
- **API Key Management**: Set minimum remaining amounts, set maximum limits, or set absolute remaining amounts on individual keys by hash or all keys with --all flag
- **Flexible Sorting**: Alphabetical by name (usage mode) or by remaining amount (remaining mode)
- **Cross-platform Configuration Storage**: Works on Windows, macOS, and Linux
- **Secure API Key Validation**: Validates keys before storage
- **Comprehensive Account Information**: View account details, usage limits, and tier status
- **Terminal Width Awareness**: Tables automatically adapt to terminal width
- **Dry Run Mode**: Preview changes before making them with `--dry-run` flag
- **Error Handling**: User-friendly error messages and graceful failure handling
