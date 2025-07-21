# OpenRouter Control

A cross-platform command-line tool for managing OpenRouter API keys with comprehensive usage monitoring.

## Overview

OpenRouter Control is a Python-based CLI tool that helps users manage their OpenRouter API keys and view account information. The tool provides multiple views for monitoring API key usage, limits, and remaining balances with both tabular and detailed display options.

## Features

- **Multiple Display Modes**: Choose between compact usage tables, detailed information, or filtered remaining balance views
- **Smart Table Formatting**: Automatically adjusts column widths based on content and terminal size with intelligent truncation (name column first, then hash column to 8 characters minimum)
- **Usage Monitoring**: View current usage, limits, remaining dollars, and remaining percentages for all API keys
- **Hash Display**: Shows API key hash identifiers (first 8 characters) as the leftmost column for easy identification and management
- **Filtering by Remaining Balance**: Filter keys by dollar amount and/or percentage remaining
- **Sorting Options**: Sort by name (alphabetical) or remaining amounts (descending)
- **API Key Management**: Securely store and validate OpenRouter provisioning keys
- **Account Information**: Display account details including usage, limits, and tier status
- **Configuration Management**: Store configuration in a platform-appropriate location using platformdirs
- **Key Validation**: Verify API keys are valid before storing them
- **Reset Functionality**: Reset stored configuration when needed

## Display Modes

### Default Usage Table (usage command or no arguments)

- Shows all API keys in a compact table format
- Columns: Hash | Name | Usage | Limit | Remaining $ | Remaining %
- Hash column shows first 8 characters of API key hash identifier
- Sorted alphabetically by name (case-insensitive)
- Includes both limited and unlimited keys
- Terminal width-aware formatting

### Remaining Balance View (remaining command)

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
   - **Remaining**: Filtered table showing keys approaching limits
   - **Info**: Detailed account and key information

## Commands

- `usage`: Show API key usage in a compact table format (default behavior)
- `info`: Show detailed account information and API key details instead of compact usage table
  - Displays comprehensive account information (usage, limits, tier status, rate limits)
  - Shows individual API key details with masked key values for security
  - Multi-line format with complete metadata for each key
- `remaining [THRESHOLDS...]`: Show keys sorted by remaining amount with optional threshold filtering
  - Without arguments: Show all keys with limits, sorted by dollars remaining (descending)
  - With dollar amount: Show keys with less than specified amount remaining (e.g., `remaining 10`)
  - With percentage: Show keys with less than specified percentage remaining (e.g., `remaining 25%`)
  - With both: Show keys matching either threshold using OR logic (e.g., `remaining 10 25%`)
  - Supports one dollar threshold and one percentage threshold maximum
- `set-min AMOUNT [--dry-run]`: Set minimum API key remaining amounts to ensure they have at least the specified dollar amount remaining
  - Example: `set-min 5` ensures all keys have at least $5 remaining
  - Use `--dry-run` to preview changes without making them
- `set-max AMOUNT [--dry-run]`: Set maximum API key remaining amounts by reducing any remaining amounts above the specified dollar amount
  - Example: `set-max 50` reduces any key remaining amounts above $50 to $50
  - Use `--dry-run` to preview changes without making them
- `reset`: Reset configuration by deleting the stored API key
- `config-path`: Show the path to the configuration file and exit
- `--version`: Display version information

### Examples

```bash
openrouter-control                   # Show compact usage table (default)
openrouter-control usage             # Show compact usage table (explicit)
openrouter-control info              # Show detailed account info and API key details
openrouter-control remaining         # Show all keys with limits, sorted by dollars remaining
openrouter-control remaining 10      # Show keys with less than $10 remaining
openrouter-control remaining 25%     # Show keys with less than 25% remaining
openrouter-control remaining 10 25%  # Show keys with less than $10 OR less than 25% remaining
openrouter-control remaining 5 50%   # Show keys with less than $5 OR less than 50% remaining
openrouter-control set-min 5          # Ensure all API keys have at least $5 remaining
openrouter-control set-max 50         # Reduce any API key remaining amounts above $50 to $50
openrouter-control set-min 5 --dry-run      # Show what set-min 5 would do without making changes
openrouter-control set-max 50 --dry-run     # Show what set-max 50 would do without making changes
openrouter-control reset             # Reset stored configuration
openrouter-control config-path       # Show configuration file path
```

## Threshold Filtering

The `remaining` command supports flexible threshold filtering with the following behavior:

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

### Threshold Examples

- `remaining 10` - Keys with less than $10 remaining
- `remaining 25%` - Keys with less than 25% remaining  
- `remaining 10 25%` - Keys with less than $10 OR less than 25% remaining
- `remaining 5 50%` - Keys with less than $5 OR less than 50% remaining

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
