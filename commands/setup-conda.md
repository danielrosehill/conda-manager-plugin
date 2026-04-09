---
description: Verify that Conda is installed and properly configured; guide through installation if missing
argument-hint: "[miniconda|anaconda]"
allowed-tools: Bash
---

Verify that Conda is installed and properly configured on this system. If not installed, guide the user through installation.

Tasks:
1. Check if the `conda` command is available on PATH
2. Report the Conda version and installation path
3. Check whether Conda is initialised in the shell config (bashrc/zshrc/fish)
4. Detect any Miniconda3 or Anaconda3 installations present
5. Review the Conda configuration (channels, `auto_activate_base`, etc.)
6. If Conda is not installed, provide Miniconda3 installation instructions for the current OS
7. Verify that Conda can create and manage environments
8. Report any configuration issues or warnings with recommended fixes

Output a comprehensive report on the Conda installation status and any recommendations for setup improvements.
