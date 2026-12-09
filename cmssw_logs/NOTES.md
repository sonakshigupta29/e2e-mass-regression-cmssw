# CMSSW inference attempt (Task 2g)
 
**Environment:** Windows 11, Docker Desktop, image `clelange/cmssw:10_6_8_patch1`, `RecoE2E` cloned from https://github.com/rchudasa/RecoE2E, input `SIM_DoubleGammaPt50_Pythia8_1000Ev.root`.
 
**Command:**
`cmsRun RecoE2E/EGTagger/python/EGInference_cfg.py inputFiles=file:<root file> maxEvents=-1 EGModelName=sample.onnx`
 
## Steps from the test, and where each one stands
 
| Test step | Status |
|---|---|
| Use `clelange/cmssw`, tag `10_6_8_patch1` | Done |
| `cmsrel CMSSW_11_0_1`, `cmsenv` | Skipped: the standalone image already contains `CMSSW_10_6_8_patch1` (the `cmsrel` example is for the CVMFS-based image, which I have not tried yet) |
| `git cms-addpkg DataFormats/TestObjects` | Done |
| `git clone https://github.com/rchudasa/RecoE2E.git` | Done |
| `scram b -j8` | Run with `-j4` (16 GB RAM). Re-running it stops with the `ONNXRuntime.h` error (error 6 below) |
| Download the E/gamma ROOT file | Done |
| Convert the Task 2f model to ONNX | Done: `jet_mass_resnet.onnx`, matches PyTorch to about 0.001 GeV |
| `cmsRun RecoE2E/EGTagger/python/EGInference_cfg.py ...` | Fails during config and conditions setup, before any event is processed (errors 1-5 below) |
| Check the inference timing | Not reached |
 
## Errors, in the order they appeared
 
| # | Error | Cause | Status |
|---|---|---|---|
| 1 | `TypeError: writeJSONSummary does not already exist` (config line 106; shown in the terminal only, no log file) | `FastTimerService` options not available in CMSSW_10_6_8_patch1 | Fixed: removed `writeJSONSummary` and `jsonFileName` (original saved as `EGInference_cfg.py.orig`) |
| 2 | `FatalRootError ... ntuple.root not opened in write mode` (`run1.log`) | Output paths hardcoded to `/afs/cern.ch/work/r/rchudasa/.../CMSSW_12_0_2/src/` | Fixed: changed to `/shared/` (`EGInference_cfg.py.v2`) |
| 3 | Frontier connection error at `PoolDBESSource label='GlobalTag'` (`run2.log`) | Default connection string uses CERN-internal proxies (`grid-wpad`, `cmst0frontier...:3128`) | Fixed for GlobalTag by setting `process.GlobalTag.connect` with direct server URLs (`EGInference_cfg.py.v3`) |
| 4 | `PluginNotFound: EcalMustacheSCParametersRcd@NewProxy` (`run3.log`) | Global tag `120X_upgrade2018_realistic_v1` is from CMSSW 12_0; this release is 10_6_8 | Tried `106X_upgrade2018_realistic_v16_L1v1`; got past it |
| 5 | Frontier connection error at `PoolDBESSource label='loadRecoTauTagMVAsFromPrepDB'` (`run4.log`) | Same CERN-proxy connection string, used by a second conditions source. That run also had no `inputFiles` argument | Open |
| 6 | **Build fails**: `RecoE2E/FrameProducers/src/predict_tf.cc:2:10: fatal error: PhysicsTools/ONNXRuntime/interface/ONNXRuntime.h: No such file or directory` | `PhysicsTools/` in this release contains `TensorFlow` and `MXNet` but no `ONNXRuntime` | **Blocking.** The E2E plugins cannot be compiled in this release, so inference cannot run |
 
## Other observations
- `RecoE2E/FrameProducers/src/predict_tf.cc` (line 37) also hardcodes the model path `/afs/cern.ch/work/r/rchudasa/.../RecoE2E/tfModels/sample.onnx`.
- `EGInference_cfg.py` sets `process.EGTagger.EGModelName = cms.string('tfModels/sample.onnx')` (line 79), so the `EGModelName` command-line option is not used.
- `EGTagger` takes a 1x32x32 ECAL input; the regression model takes 4x125x125.
- The test mentions `10_6_8_patch1` and `CMSSW_11_0_1`; the config appears written for `CMSSW_12_0_2`.
 
## Questions for the mentors
1. Which CMSSW release and container should be used to build `RecoE2E` and run `EGInference_cfg.py` outside CERN?
2. Which tagger should host the regression model, and should its output be a new data format in `DataFormats`?
 
 
