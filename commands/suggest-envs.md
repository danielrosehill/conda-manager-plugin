---
description: Analyse existing environments and suggest new baseline or specialised environments based on the user's workflows
allowed-tools: Bash
---

Analyse the user's existing environments and workflow to suggest new baseline or specialised environments that would be beneficial.

Tasks:
1. Audit existing environments to understand current use cases
2. Identify gaps in the current environment portfolio
3. Detect the available GPU hardware (NVIDIA/CUDA or AMD/ROCm) and factor this into recommendations
4. Suggest at least one solid baseline general-purpose environment containing common AI/ML packages
5. Recommend specialised environments for use cases such as:
   - Deep Learning (PyTorch with CUDA or ROCm)
   - Computer Vision
   - NLP / LLM fine-tuning
   - Speech-to-Text (Whisper, etc.)
   - Data Science and Analysis
   - Web scraping and automation
   - Video processing
   - Scientific computing
6. Identify consolidation opportunities (where two existing environments could be merged)
7. Recommend package versions compatible with the detected GPU compute stack
8. Provide YAML environment specification files (`environment.yml`) for each suggested environment
9. Estimate disk space requirements for each proposed environment

Present suggestions with clear rationale and implementation details so the user can act on them immediately.
