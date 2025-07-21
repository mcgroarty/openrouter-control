# OpenRouter Control

A cross-platform command-line tool to manage OpenRouter API keys and view account information.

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
python openrouter-control
```

Or make it executable and run directly (on Unix-like systems):

```bash
chmod +x openrouter-control
./openrouter-control
```

### Command-line Options

- `--help` - Show help message and available options
- `--version` - Show version information
- `--config-path` - Display the path to the configuration file
- `--reset` - Reset configuration by deleting the stored API key

### Examples

```bash
python openrouter-control --help          # Show help
python openrouter-control --config-path   # Show config file location
python openrouter-control --reset         # Reset stored API key
```

### First Run

On the first run, the tool will:

1. Prompt you for your OpenRouter provisioning key
2. Validate the key by connecting to OpenRouter
3. Display your account information to confirm access
4. Store the key securely in your user configuration directory
5. Exit (run again to see API key details)

### Subsequent Runs

After the initial setup, the tool will:

1. Load your stored provisioning key
2. Display your OpenRouter account information
3. List details for all your API keys

## Configuration

The tool stores your provisioning key in a configuration file in a platform-appropriate location:

- **Windows**: `%APPDATA%\openrouter-control\openrouter-control.json`
- **macOS**: `~/Library/Application Support/openrouter-control/openrouter-control.json`
- **Linux**: `~/.config/openrouter-control/openrouter-control.json`

The exact location is determined by the `platformdirs` library for your operating system. Use `--config-path` to see the exact path on your system.

To reset your configuration (e.g., to use a different API key), use the `--reset` option or manually delete the configuration file.

## Security

- API keys are stored locally on your machine only
- When displaying API keys, only the first 8 and last 4 characters are shown for security
- The configuration file should be kept secure and not shared

## Requirements

- Python 3.6 or higher
- `requests` library for HTTP requests
- `platformdirs` library for cross-platform configuration directory handling

## Features

- Cross-platform configuration storage
- Secure API key validation
- Account information display
- Comprehensive API key listing
- Error handling and user-friendly messages
