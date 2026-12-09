# Particle mass regression for CMS E2E (ML4SCI GSoC test, Tasks 2f and 2g)
 
**Status:** data pipeline, baseline, ResNet training and ONNX export are done and verified. 

**CMSSW inference is not completed:** the build fails because `PhysicsTools/ONNXRuntime` is missing in CMSSW_10_6_8_patch1 (details in `cmssw_logs/NOTES.md`).
 
## Tasks
- **Task 2f:** regress particle mass from 125x125 jet images (80/20 train/test split).
- **Task 2g:** run inference in CMSSW (Docker) with an ONNX model and check the inference timing.
 
## Data
- Source: `top_gun_opendata_0.parquet` from the test's CERNBox link (150,327 samples in this file).
- Used: 20,000 samples taken from 20 evenly spaced positions in the file.
- Input: channels 0-3 of the 8-channel image (assumed Track pT, two impact-parameter channels and ECAL, inferred from value ranges and plots, not documented).
- Target: mass `m`, uniform between 85 and 500 GeV, scaled by 500 for training.
- Split (seed 42): 14,000 train / 2,000 validation / 4,000 test. **The test set has not been used.**
- Data files live on Google Drive and are not in this repo.
- **CMSSW inference:** Requires a separate ROOT event input; its exact file and compatibility with the regression model are yet to be confirmed.
 
## Preprocessing
Per channel: clip to the 99th percentile of non-zero training pixels, then divide by it (scales 135.375, 79.36, 116.845, 12.961). Two `inf` pixels in channel 0 (float16 overflow) are clipped before casting.
 
## Results (validation, 2,000 samples)
 
| Run | Method | Val MAE (GeV) | R² |
|---|---|---|---|
| Baseline | always predict the mean | 103.71 | -0.0001 |
| Exp 1 | ResNet (about 43k parameters), L1 loss | 79.78 (best epoch 15; last epochs 82-85) | 0.309 |
| Exp 2 | ResNet with balanced sampling | 82.33 (epoch 7) | 0.267 |
 
Notes:
- Validation MAE is unstable between epochs, so the best-epoch figure is optimistic. I suspect BatchNorm on very sparse images, but have not tested it.
- Predictions are compressed toward the mean (std 76 against 120 GeV actual).
- The target is uniform, so the unequal mass bins are not a real class imbalance. Balanced sampling did not help.
 
Training setup: L1 loss, Adam (lr 1e-3), ReduceLROnPlateau, batch size 128, 30 epochs, Google Colab GPU.
 
## Previous attempt (v1)
A CNN and a fully connected network trained on 3,000 samples reached MAE 103.89 (CNN) and 99.02 (FC), essentially the baseline (the CNN's R² was -0.0007). See `LESSONS.md`.
 
## ONNX export
`jet_mass_resnet.onnx`: input is raw channels 0-3, float32, shape (N, 4, 125, 125). Clipping, scaling and the x500 target scaling are inside the model, and the output is mass in GeV, shape (N, 1). Exported with opset 11. Matches PyTorch to about 0.001 GeV on 64 validation samples.
 
## CMSSW (Task 2g): not completed

Environment: Windows 11, Docker, CMSSW_10_6_8_patch1.

Current blockers:
- Build fails because `PhysicsTools/ONNXRuntime/interface/ONNXRuntime.h` is missing.
- `cmsRun` fails during initialization because a Frontier conditions database connection cannot be established.
- The latest run loaded zero input files; no events were processed.
- CMSSW inference and inference timing have not yet been verified.

The existing EGTagger expects 1x32x32 ECAL input, whereas the jet mass regression model expects 4x125x125 input. The intended integration approach and compatible CMSSW environment need clarification from the mentors.

See `cmssw_logs/NOTES.md` for the attempts and detailed errors.
## Repo contents
- `notebooks/01_data_and_baseline.ipynb`: data inspection, subset, split, baseline
- `notebooks/02_resnet.ipynb`: preprocessing, ResNet, experiments 1 and 2
- `notebooks/03_onnx_export.ipynb`: ONNX export and parity check
- `figures/`: target histogram and channel plots
- `cmssw_logs/`: run logs, config backups and `NOTES.md`
- `lessons.md`: what went wrong in v1 and what changed
- `paper_notes.md`: notes on arXiv:2309.14254
 
## Next
Resolve the CMSSW release question with the mentors, then run the ONNX model in CMSSW. After that: test pooling, normalization and more data to improve the model.
 
