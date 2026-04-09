---
description: Export Conda environment specifications to YAML backup files for safe recreation later
argument-hint: "<environment_name|all>"
allowed-tools: Bash
---

Create backup files for Conda environment configurations so they can be recreated from scratch if needed.

Usage: provide an environment name or `all` to back up every environment.

Tasks:
1. Export environment specifications using `conda env export` for each target environment
2. Create YAML files with explicit package versions (cross-platform) and channel-locked versions (platform-specific)
3. Generate `requirements.txt` files covering pip-installed packages
4. Document the conda channel configuration used by each environment
5. Save environment metadata (inferred purpose, notes on GPU requirements, etc.)
6. Create a backup index file listing all backed-up environments with timestamps
7. Store backups using the naming convention: `{env_name}_{YYYYMMDD_HHMMSS}.yml`
8. Compress older backup files to save disk space
9. Verify that each backup YAML is valid and parseable
10. Generate a short README in the backup directory explaining how to restore from a backup
11. Track backup history so previous snapshots are preserved alongside the latest

Provide a summary of all backed-up environments and the paths to the resulting backup files.
