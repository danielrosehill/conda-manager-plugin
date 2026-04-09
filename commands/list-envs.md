---
description: List all Conda environments with sizes, Python versions, and key packages
allowed-tools: Bash
---

List all available Conda environments with detailed information about each.

Tasks:
1. Discover all conda environments (check `conda env list` and any additional env directories configured)
2. Show the location and size on disk for each environment
3. Display the Python version used by each environment
4. Report key packages installed in each environment (e.g., PyTorch, TensorFlow, numpy, pandas)
5. Identify the currently active environment
6. Show the last-modified date for each environment directory
7. Calculate the total disk space used by all environments combined
8. Infer the probable purpose of each environment (ML, web scraping, data analysis, etc.) based on its packages
9. Flag environments that appear unused (not modified recently)
10. Produce a formatted summary table

Present the information in a clear, organised format that gives the user a complete picture of their environment landscape.
