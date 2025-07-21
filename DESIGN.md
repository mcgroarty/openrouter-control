# OpenRouter Control

A cross-platform command-line tool for managing OpenRouter API keys.

## Overview

OpenRouter Control is a Python-based CLI tool that helps users manage their OpenRouter API keys and view account information. The tool provides a simple interface for setting up, validating, and viewing OpenRouter account details and API key information.

## Features

- **API Key Management**: Securely store and validate OpenRouter provisioning keys
- **Account Information**: Display account details including usage, limits, and tier status
- **API Key Listing**: Show all API keys associated with the account with masked key values for security
- **Configuration Management**: Store configuration in a platform-appropriate location using platformdirs
- **Key Validation**: Verify API keys are valid before storing them
- **Reset Functionality**: Reset stored configuration when needed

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
3. Displays account information including:
   - Account label/name
   - Current usage amount
   - Account limits (if any)
   - Free tier status
4. Lists all API keys with details:
   - Key name
   - Masked key value (showing only first 8 and last 4 characters)
   - Usage statistics
   - Rate limits
   - Individual key limits

## Command Line Options

- `--reset`: Reset configuration by deleting the stored API key
- `--config-path`: Show the path to the configuration file and exit
- `--version`: Display version information

## Error Handling

- Validates API keys before storing them
- Handles network connectivity issues gracefully
- Provides clear error messages for invalid keys or API failures
- Allows users to reset configuration if stored keys become invalid

## Security Features

- Uses `getpass` for secure password input (doesn't echo to terminal)
- Masks API keys in output (shows only partial key for identification)
- Stores configuration in user-specific directories with appropriate permissions
