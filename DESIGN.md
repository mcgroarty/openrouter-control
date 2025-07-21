# OpenRouter Control

A cross-platform command-line tool for managing OpenRouter API keys with comprehensive usage monitoring.

## Overview

OpenRouter Control is a Python-based CLI tool that helps users manage their OpenRouter API keys and view account information. The tool provides multiple views for monitoring API key usage, limits, and remaining balances with both tabular and detailed display options, along with full lifecycle management for creating and deleting API keys.

## Features

- **Multiple Display Modes**: Choose between compact usage tables, detailed information, or filtered audit balance views
- **Smart Table Formatting**: Automatically adjusts column widths based on content and terminal size with intelligent truncation (name column first, then hash column to 8 characters minimum)
- **Clean Number Formatting**: Dollar amounts displayed with 2 decimal places ($X.XX), percentages displayed as whole numbers (X%) for improved readability and reduced confusion
- **Usage Monitoring**: View current usage, limits, remaining dollars, and remaining percentages for all API keys
- **Hash Display**: Shows API key hash identifiers (first 8 characters) as the leftmost column for easy identification and management
- **Filtering by Remaining Balance**: Filter keys by dollar amount and/or percentage remaining
- **Sorting Options**: Sort by name (alphabetical) or remaining amounts (descending)
- **API Key Management**: Set minimum remaining amounts or set maximum limits on individual keys by hash or all keys with --all flag
- **Key Lifecycle Management**: Create new API keys with specified names and budgets, delete existing keys by hash prefix
- **Account Information**: Display account details including usage, limits, and tier status
- **Configuration Management**: Store configuration in a platform-appropriate location using platformdirs
- **Key Validation**: Verify API keys are valid before storing them
- **Reset Functionality**: Reset stored configuration when needed

## Display Formatting

### Number Display Standards

- **Dollar Amounts**: All monetary values are displayed with exactly 2 decimal places (e.g., `$3.50`, `$100.00`)
  - Ensures consistent penny-level precision across all display modes
  - Eliminates confusion from fractional penny displays that were previously shown with 4 decimal places
- **Percentages**: All percentage values are displayed as whole numbers without decimal places (e.g., `100%`, `75%`)
  - Provides clean, easy-to-read percentage displays
  - Reduces visual clutter in table formats
- **Terminal Width Awareness**: Tables automatically adapt to available terminal width with intelligent truncation

## Display Modes

### Default Usage Table (usage command or no arguments)

- Shows all API keys in a compact table format
- Columns: Hash | Name | Usage | Limit | Remaining $ | Remaining %
- Hash column shows first 8 characters of API key hash identifier
- Sorted alphabetically by name (case-insensitive)
- Includes both limited and unlimited keys
- Terminal width-aware formatting

### Audit Balance View (audit command)

- Shows only keys with usage limits
- Filters and sorts by remaining amounts
- Optional threshold filtering supporting both dollar amounts and percentages
- Can accept multiple threshold types (one dollar amount and one percentage)
- Uses OR logic: shows keys matching either threshold (creates a superset)
- Sorted by remaining amount (descending)
- Same table format as usage view

### Detailed Information View (info command)

- Shows comprehensive account information including:
  - Account name/label
  - Key type (Provisioning Key vs API Key)
  - Current usage and spending limits
  - Remaining balance calculations
  - Account tier status (Free Tier vs Paid)
  - Rate limiting information
  - Any additional account metadata from the API
- Lists individual API keys with detailed information:
  - API key name
  - Masked key value (first 8 and last 4 characters for security)
  - Current usage in dollars
  - Usage limit (or "No limit" for unlimited keys)
  - Free tier status
  - Rate limits (if applicable)
- Multi-line format with complete key metadata for comprehensive monitoring

## Configuration

- Stores configuration in `openrouter-control.json` in a directory specified by the platformdirs Python library
- Configuration file location can be displayed using the `--config-path` option
- Configuration can be reset using the `--reset` option

## Workflow

## API Key Management

OpenRouter Control provides granular control over individual API keys through hash-based targeting:

### Hash-Based Targeting

- **Individual Key Operations**: Target specific API keys using their 8-character hash identifier (displayed in the leftmost column of all tables)
- **Bulk Operations**: Apply operations to all API keys using the `--all` flag
- **Validation**: The tool verifies that specified hashes exist before making any changes
- **Dry Run Support**: Preview changes with `--dry-run` before committing to modifications

### Supported Operations

- **Create New Keys**: Create new API keys with specified names and dollar budgets
- **Delete Existing Keys**: Remove API keys by their 8-character hash prefix with collision protection
- **Set Minimum Remaining**: Ensure a key has at least a specified dollar amount remaining by increasing its limit if necessary
- **Set Maximum Remaining**: Cap a key's remaining amount by reducing its limit if the remaining amount exceeds the specified threshold
- **Set Absolute Remaining**: Set a key's remaining amount to exactly a specified dollar amount by adjusting its limit

### Usage Examples

```bash
# Create and delete keys
openrouter-control create "Development Key" 25
openrouter-control delete abc12345

# Target a specific key by hash
openrouter-control set-min 10 --hash abc12345
openrouter-control set-max 50 --hash def67890
openrouter-control set 25 --hash ghi12345

# Apply to all keys
openrouter-control set-min 5 --all
openrouter-control set-max 100 --all
openrouter-control set 50 --all

# Preview changes without applying them
openrouter-control set-min 15 --hash abc12345 --dry-run
openrouter-control set 30 --hash def67890 --dry-run
```

## Usage

### First Run (No Stored Key)

1. Prompts user for OpenRouter provisioning key (hidden input for security)
2. Validates the key by making a test request to the OpenRouter API
3. Retrieves and displays account information to confirm access
4. Stores the validated key in the configuration file
5. Exits with instructions to run again

### Subsequent Runs (Key Already Stored)

1. Loads the stored provisioning key from configuration
2. Validates that the stored key is still valid
3. Displays information according to selected mode:
   - **Default/Usage**: Compact table with usage and remaining amounts
   - **Audit**: Filtered table showing keys approaching limits
   - **Info**: Detailed account and key information

## Commands

- `usage`: Show API key usage in a compact table format (default behavior)
- `info`: Show detailed account information and API key details instead of compact usage table
  - Displays comprehensive account information (usage, limits, tier status, rate limits)
  - Shows individual API key details with masked key values for security
  - Multi-line format with complete metadata for each key
- `audit [THRESHOLDS...]`: Show keys sorted by remaining amount with optional threshold filtering
  - Without arguments: Show all keys with limits, sorted by dollars remaining (descending)
  - With dollar amount: Show keys with less than specified amount remaining (e.g., `audit 10`)
  - With percentage: Show keys with less than specified percentage remaining (e.g., `audit 25%`)
  - With both: Show keys matching either threshold using OR logic (e.g., `audit 10 25%`)
  - Supports one dollar threshold and one percentage threshold maximum
  - `--quiet` option: Show no output if no keys satisfy criteria (useful for scripting)
- `create NAME AMOUNT`: Create a new API key with the specified name and dollar amount budget
  - Example: `create "My Project Key" 100` creates a new API key named "My Project Key" with a $100 usage limit
  - Returns the full API key value in the terminal for immediate use
  - Displays security warnings about handling the key cautiously and storing it securely
  - Shows the new key's hash identifier for future management operations
- `delete HASH_PREFIX`: Delete the API key with the specified 8-character hash prefix
  - Example: `delete abc12345` deletes the API key with hash starting with abc12345
  - Aborts if the hash prefix matches multiple keys, displaying all matching keys in table format
  - Requires exact 8-character hash prefix to prevent accidental deletions
  - Shows confirmation of successful deletion including key name and final usage statistics
- `set-min AMOUNT --hash HASH [--dry-run]`: Set minimum API key remaining amount to ensure the specified key has at least the specified dollar amount remaining
  - Example: `set-min 5 --hash abc12345` ensures the API key with hash abc12345 has at least $5 remaining
  - Use `--dry-run` to preview changes without making them
- `set-min AMOUNT --all [--dry-run]`: Set minimum API key remaining amounts to ensure all keys have at least the specified dollar amount remaining
  - Example: `set-min 5 --all` ensures all keys have at least $5 remaining
  - Use `--dry-run` to preview changes without making them
- `set-max AMOUNT --hash HASH [--dry-run]`: Set maximum API key remaining amount by reducing the specified key's remaining amount above the specified dollar amount
  - Example: `set-max 50 --hash abc12345` reduces the API key with hash abc12345 remaining amount to $50 if it's over
  - Use `--dry-run` to preview changes without making them
- `set-max AMOUNT --all [--dry-run]`: Set maximum API key remaining amounts by reducing any remaining amounts above the specified dollar amount
  - Example: `set-max 50 --all` reduces any key remaining amounts above $50 to $50
  - Use `--dry-run` to preview changes without making them
- `set AMOUNT --hash HASH [--dry-run]`: Set absolute API key remaining amount to exactly the specified dollar amount for the specified key
  - Example: `set 25 --hash abc12345` sets the API key with hash abc12345 remaining amount to exactly $25
  - Use `--dry-run` to preview changes without making them
- `set AMOUNT --all [--dry-run]`: Set absolute API key remaining amounts to exactly the specified dollar amount for all keys
  - Example: `set 25 --all` sets all key remaining amounts to exactly $25
  - Use `--dry-run` to preview changes without making them
- `reset`: Reset configuration by deleting the stored API key
- `config-path`: Show the path to the configuration file and exit
- `--version`: Display version information

### Examples

```bash
openrouter-control                   # Show compact usage table (default)
openrouter-control usage             # Show compact usage table (explicit)
openrouter-control info              # Show detailed account info and API key details
openrouter-control audit         # Show all keys with limits, sorted by dollars remaining
openrouter-control audit 10      # Show keys with less than $10 remaining
openrouter-control audit 25%     # Show keys with less than 25% remaining
openrouter-control audit 10 25%  # Show keys with less than $10 OR less than 25% remaining
openrouter-control audit 5 50%   # Show keys with less than $5 OR less than 50% remaining
openrouter-control audit 10 --quiet      # Silent if no keys with less than $10 remaining
openrouter-control audit 25% --quiet     # Silent if no keys with less than 25% remaining
openrouter-control create "My Project Key" 100   # Create new API key with $100 budget
openrouter-control delete abc12345               # Delete API key with hash starting abc12345
openrouter-control set-min 5 --hash abc12345     # Ensure API key abc12345 has at least $5 remaining
openrouter-control set-max 50 --hash abc12345    # Reduce API key abc12345 remaining amount to $50 if over
openrouter-control set 25 --hash abc12345        # Set API key abc12345 remaining amount to exactly $25
openrouter-control set-min 5 --all               # Ensure all API keys have at least $5 remaining
openrouter-control set-max 50 --all              # Reduce any API key remaining amounts above $50 to $50
openrouter-control set 25 --all                  # Set all API keys remaining amounts to exactly $25
openrouter-control set-min 5 --hash abc12345 --dry-run     # Show what set-min would do without making changes
openrouter-control set-max 50 --hash abc12345 --dry-run    # Show what set-max would do without making changes
openrouter-control set 25 --hash abc12345 --dry-run       # Show what set would do without making changes
openrouter-control reset             # Reset stored configuration
openrouter-control config-path       # Show configuration file path
```

## Threshold Filtering

The `audit` command supports flexible threshold filtering with the following behavior:

### Supported Threshold Types

- **Dollar amounts**: Numeric values (e.g., `10`, `5.50`) represent dollar thresholds
- **Percentages**: Numeric values followed by `%` (e.g., `25%`, `50%`) represent percentage thresholds

### Multiple Threshold Logic

- Maximum one dollar threshold and one percentage threshold can be specified
- Multiple thresholds use OR logic: keys matching either threshold are included (creates a superset)
- Order of thresholds doesn't matter (`10 25%` is equivalent to `25% 10`)

### Validation

- Only one threshold of each type is allowed (prevents conflicts)
- Invalid formats (non-numeric values) result in clear error messages
- Multiple dollar thresholds or multiple percentage thresholds result in validation errors

### Quiet Mode

- The `--quiet` option suppresses all output when no keys satisfy the specified criteria
- Particularly useful for scripting scenarios where you only want output when there are actionable results
- When keys do match the criteria, normal table output is displayed regardless of the quiet flag

### Threshold Examples

- `audit 10` - Keys with less than $10 remaining
- `audit 25%` - Keys with less than 25% remaining  
- `audit 10 25%` - Keys with less than $10 OR less than 25% remaining
- `audit 5 50%` - Keys with less than $5 OR less than 50% remaining

## Error Handling

- Validates API keys before storing them
- Handles network connectivity issues gracefully
- Provides clear error messages for invalid keys or API failures
- Allows users to reset configuration if stored keys become invalid

## Security Features

- Uses `getpass` for secure password input (doesn't echo to terminal)
- Masks API keys in detailed output (shows only partial key for identification)
- Stores configuration in user-specific directories with appropriate permissions
- No API key values displayed in compact table modes for enhanced security
- **Create Command Security**: Displays full API key value only once during creation with prominent security warnings about secure storage and cautious handling
- **Delete Command Safety**: Requires exact 8-character hash prefix and aborts with detailed information if multiple keys match to prevent accidental deletions
