---
description: Perform a comprehensive verification of the Conda installation and configuration
allowed-tools: Bash
---

Perform a comprehensive verification of the Conda installation and configuration.

Tasks:
1. Check the conda binary location and version
2. Verify conda is on PATH
3. Test core conda commands (`conda info`, `conda list`, `conda config --show`)
4. Check conda initialisation in shell config files
5. Verify conda can reach configured channels
6. Check for conflicting Python installations
7. Verify conda's ability to solve dependencies
8. Test basic environment operations (create and remove a temporary test environment)
9. Check for common configuration issues (e.g., conflicting `PATH` entries, missing `conda init`)
10. If an NVIDIA or AMD GPU is detected, verify relevant GPU compute library availability (CUDA or ROCm/HIP)

Provide a detailed report with any issues found and clear recommendations for fixing them.
