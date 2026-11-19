# Repository instructions

- Keep this project notebook-first. Shared code belongs in `Starter.ipynb`; each member copies it to a model-specific notebook and adds only their assigned architecture there. Do not add standalone scripts or test suites.
- Keep notebook execution linear and readable. Opening or running the starter must not start training implicitly.
- Preserve the tracked dataset audit and split manifest exactly. They are tied to the audited archive SHA-256 `7b95cbbf3b725d3fc7f7315438efb374c5ce58e226473975a28e5079f7a08c4d`; do not regenerate splits, change labels, or replace audit files without a project-owner decision.
- Use the existing group-aware manifest for seeds 42, 43, and 44. Apply augmentation and calculate class weights from train rows only.
- Use validation Macro-F1 for checkpoint selection. Keep test data untouched until model and checkpoint choices are frozen for the team's final evaluation.
- Keep raw data, extracted images, model weights, generated caches, and `.venv` out of Git. The curated files in `data/processed/` are the only dataset artifacts tracked here.
- Run folders are ignored. When approved, stage only the exact `experiment_config.json`, `training_history.json`, and `training_curves.png` paths with `git add -f --`; never stage `best_checkpoint.pth` or the whole run directory.
- Do not copy old model implementations, checkpoints, or experiment outputs from the reference repository into member notebooks as new contributions.
- Use each member's assigned `model/*` branch and submit changes to `main` through a Pull Request.
