---
description: Identify duplicate or near-duplicate Conda environments that could be consolidated to save disk space
allowed-tools: Bash
---

Identify duplicate or very similar Conda environments that could be consolidated to recover disk space.

Tasks:
1. List all conda environments with their complete package inventories
2. Compare environments pairwise to detect duplicates or near-duplicates
3. Calculate similarity scores between environments
4. Flag environments with largely overlapping package sets
5. Identify environments that differ only in minor package versions
6. Detect multiple environments that appear to serve the same purpose
7. Estimate the disk space that could be recovered by consolidation
8. Recommend which environment to keep when duplicates are found (prefer the most up-to-date or most complete)
9. Flag environments that have not been modified recently and may be abandoned
10. Generate a consolidation plan with specific, actionable recommendations

Provide a detailed report of duplicate environments with concrete recommendations for cleanup and consolidation.
