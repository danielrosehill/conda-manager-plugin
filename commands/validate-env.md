---
description: Test a specified Conda environment to confirm it is working and all key packages import correctly
argument-hint: "<environment_name>"
allowed-tools: Bash
---

Test a specified Conda environment to ensure it is working correctly and all key packages function properly.

Usage: provide the environment name as the argument (e.g., `/validate-env myenv`).

Tasks:
1. Activate the specified environment
2. Verify the Python interpreter is accessible and reports the expected version
3. Test importing key packages (e.g., numpy, pandas, torch, tensorflow, scikit-learn)
4. If the environment contains PyTorch or TensorFlow, check whether a GPU is accessible (CUDA or ROCm/HIP)
5. Run basic functionality tests for critical packages (e.g., a simple tensor operation)
6. Verify package versions match any expected configurations
7. Check for import errors or deprecation warnings
8. Confirm that all declared package dependencies are satisfied
9. Execute a simple test script to confirm the environment is end-to-end functional
10. Check for runtime configuration issues (e.g., missing environment variables, broken shared libraries)
11. Report ROCm/HIP functionality results if an AMD GPU is detected

Provide a comprehensive validation report with pass/fail status for each test and recommendations for fixing any issues found.
