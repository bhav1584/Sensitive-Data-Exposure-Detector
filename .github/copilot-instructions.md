## Repository: Sensitive-Data-Exposure-Detector — Quick context for AI coding agents

This repo contains a small ML system (image + text) and a static webapp that runs the models in the browser.

- Big picture: image and OCR/text both get classified and results are fused in the client. Training and model artifacts are in the root `models/` and `*.ipynb` notebooks; the web UI uses TF.js models under `webapp/public/models/`.

- Where the work happens:
  - `Image_Classification.ipynb`, `Text_Classification.ipynb` — training notebooks used to produce `models/*.h5` files.
  - `models/` — serialized Keras `.h5` (training artifacts). These are not used directly by the web UI.
  - `webapp/public/models/` — TF.js converted models used by the site (see `image_model/model.json` and `text_model/model.json` + shards).
  - `webapp/public/assets/script.js` — client logic: loads TF.js models, runs OCR via Tesseract, tokenizes text using `word_index.json`, and determines sensitive/non-sensitive output.
  - `webapp/firebase.json` and `.github/workflows/firebase-hosting-merge.yml` — Firebase hosting configuration and CI deploy on `main`.

- Notable patterns & conventions (do not change without checking impact):
  - Client-side inference: the UI performs both image and text inference in-browser. Modifying `webapp/public/assets/script.js` requires maintaining the TF.js model input shapes and the `word_index.json` token mapping.
  - Models: training artifacts (`.h5`) must be converted to TF.js format (`tfjs_converter`) before they are used in the webapp. The webapp expects model files at `./models/image_model/model.json` and `./models/text_model/model.json` relative to the served `public/` root.
  - Tokenization: `text` classification uses a simple whitespace split and maps tokens using `word_index.json` with a fixed `max_length=60` — keep consistent when retraining or changing preprocessing.
  - Image preprocessing: client resizes to `[150,150]` and normalizes by dividing by 255 before feeding `image_model` (see `script.js`), so server-side or notebook preprocessing should match.

- Developer workflows (discovered from repo files):
  - Local testing of the webapp: open `webapp/public/index.html` in a browser (or run `firebase serve` if Firebase CLI is installed) to exercise client-side inference with the included TF.js models.
  - Replacing models for the webapp: convert trained Keras `.h5` to TF.js JSON + shards and place under `webapp/public/models/{image_model,text_model}/`.
  - CI/CD: pushing to `main` triggers the workflow ` .github/workflows/firebase-hosting-merge.yml` which uses a Firebase service account stored in secrets to deploy `webapp/` to the `sensitivity-detecto` Firebase project.

- Files to inspect when making changes:
  - `webapp/public/assets/script.js` — runtime behavior, load order, model shape, tokenization, and UI integration.
  - `webapp/public/models/*` — validated TF.js artifacts; altering filenames or structure will break `setupPage()` model loads.
  - `Image_Classification.ipynb`, `Text_Classification.ipynb` — training/preproc code and hyperparameters that must match client-side preprocessing.
  - `webapp/firebase.json` and `.github/workflows/firebase-hosting-merge.yml` — deployment behavior and CI.

- Safety & quick checks before edits/PRs:
  - If you change the input shape, update both the notebook preprocessing and `script.js` `resizeBilinear([150,150])` call.
  - If you retrain text model and change tokenization or `max_length`, update `word_index.json` and the `max_length` constant in `script.js`.
  - When modifying the web UI, test locally by opening `webapp/public/index.html` in Chrome/Edge and running a few example images (the TF.js models are static and will run without a backend).

- Example actionable tasks for an AI agent:
  - Convert and validate a new image model: run tfjs converter in a separate note, place results under `webapp/public/models/image_model/`, then update any inference reshaping in `script.js`.
  - Improve tokenization: if switching to a different tokenizer, modify both `word_index.json` generation (notebooks) and `script.js` text preprocessing (maintain `max_length` semantics).
  - Fix a UI bug in `webapp/public/assets/script.js`: grep for `progressBar` and follow the progress update flow used by OCR and classification.

If anything here is unclear or you'd like more detail (for example, exact commands to convert `.h5` to TF.js or a small test script to run client inference headlessly), say which part and I will expand with exact commands and examples.
