---
description: Compare two or more Conda environments to understand differences, overlaps, and consolidation opportunities
argument-hint: "<env1> <env2> [env3...]"
allowed-tools: Bash
---

Compare two or more Conda environments to understand their differences and similarities.

Usage: provide environment names as arguments (e.g., `/compare-envs base ml-gpu data-science`).

Tasks:
1. Export the package list for each specified environment
2. Identify packages present in one environment but not the others
3. Find packages with different versions across environments
4. Compare Python versions
5. Identify shared packages and exact shared versions
6. Calculate the package-overlap percentage between each pair of environments
7. Compare total environment sizes on disk
8. Identify unique dependencies in each environment
9. Check for conflicting package versions
10. Compare channel sources for packages
11. Determine which environment is more up-to-date overall
12. Highlight differences in GPU compute library versions (CUDA, ROCm, etc.) if present
13. Suggest which environment is best suited for different task categories

Generate a detailed comparison report including:
- Side-by-side package version table
- Overlap summary (packages in all, some, or only one environment)
- Recommendations for consolidation or specialisation
- Use-case recommendations for each environment
