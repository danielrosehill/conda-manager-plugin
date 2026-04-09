---
description: Analyse all Conda environments for health issues, broken dependencies, and optimisation opportunities
allowed-tools: Bash
---

Analyse all Conda environments for health issues, broken dependencies, and optimisation opportunities.

Tasks:
1. Check each environment for broken packages or missing dependencies
2. Identify outdated packages that have newer versions available
3. Detect conflicting package versions within each environment
4. Check for environments with corrupted metadata
5. Identify pip-installed packages that may cause conflicts with conda-managed ones
6. Flag unused or redundant packages
7. Verify that critical packages (e.g., PyTorch, TensorFlow, GPU compute libraries) are properly installed
8. Check for known security vulnerabilities in installed packages where possible
9. Identify very large environments that could be slimmed down
10. Test whether each environment can be activated successfully
11. Check for packages duplicated across multiple environments

Provide a health score (or rating) for each environment and actionable recommendations for improvements.
