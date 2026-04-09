---
description: Identify and safely remove broken, corrupted, or non-functional Conda environments
allowed-tools: Bash
---

Identify and safely remove broken, corrupted, or non-functional Conda environments.

Tasks:
1. Scan all conda environments for signs of corruption or errors
2. Attempt to activate each environment to test basic functionality
3. Check for environments with missing or broken dependencies
4. Identify environments with corrupted metadata
5. Find environments that cannot be activated at all
6. Detect environments with unresolvable package conflicts
7. Check for orphaned environment directories not registered in the conda environment list
8. Verify the conda environment registry is consistent with the actual directories on disk
9. Before any removal, export a backup of the environment specification (YAML)
10. For each broken environment: document what is broken, attempt automatic repair if feasible, then offer removal as a fallback
11. Clean up the conda package cache and temporary files
12. Update the conda environment registry after any cleanup

For each broken environment discovered:
- Document the specific failure
- Attempt automatic repair where possible
- Back up the configuration before removal
- Confirm with the user before permanently deleting

Generate a cleanup report listing all actions taken and the total disk space recovered.
