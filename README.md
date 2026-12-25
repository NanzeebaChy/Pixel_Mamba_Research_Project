# Pixel-Mamba-Inspired Prototype

## Contents
- `notebook/Pixel_Mamba_Inspired_Prototype.ipynb`: compact Colab-ready notebook
- `docs/Pixel_Mamba_Thesis_Draft.docx`: thesis/report draft

## Run
1. Upload the notebook to Google Colab.
2. Select Runtime -> Run all.
3. The default quick-run mode uses generated toy images and is only a software smoke test.
4. For a real study, replace the toy data section with a properly licensed histopathology dataset and patient-level splits.

## Important
This is NOT an exact reproduction of the ICCV 2025 Pixel-Mamba paper. The gated bidirectional sequence block is SSM-inspired, not official Mamba selective scan. No valid histopathology performance results are included. Never report toy metrics as medical results.

## Leakage precautions
Split by patient/slide before patch extraction; apply augmentation only to training data; verify duplicate patient/slide identifiers before merging cohorts. PCam is derived from Camelyon16, so do not assume those are independent datasets.
