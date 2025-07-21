# openrouter-control

* Command-line tool for macOS and Linux

* Stores configuration in openrouter-control.json in a directory specified by the platformdirs python library
* If no provisioning key is stored in the config file, it prompts user for OpenRouter provisioning key, validates that the key has sufficient access by printing account information, then stores it in the config file and exits. If a provisioning key was already set, it proceeds to next steps.
* Lists basic information about the openrouter account
* Lists details for each existing api key
