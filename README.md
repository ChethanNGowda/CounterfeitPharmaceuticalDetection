# PharmaAssist

**An image-based preliminary pharmaceutical packaging screening application.**

PharmaAssist combines a Flutter Android client with a Python/FastAPI backend and a computer-vision pipeline. A user submits a medicine-package photograph; the system validates the image, runs an available visual classifier, and returns a confidence-qualified screening result for human follow-up.

> **Important:** PharmaAssist does not authenticate medicines. An image-based model cannot establish chemical composition, active ingredient, dosage, safety, regulatory approval, or definitive authenticity. Do not use its output as the sole basis for taking, discarding, prescribing, releasing, or quarantining medicine. Refer uncertain cases to a pharmacist, regulator, or qualified laboratory.

## Project overview
| Item | Details |
| --- | --- |
| Client | Flutter / Dart (Android) |
| API | Python / FastAPI |
| Computer vision | OpenCV, PyTorch |
| Primary verified model | EfficientNet-B0 checkpoint |
| Optional advisory integration | Local Ollama / Qwen |
| Developer | Chethan N. |
| License | Apache-2.0 (see LICENSE) |

## Main capabilities
- Capture or select medicine-package photographs.
- Validate upload size, image dimensions, brightness, and image quality.
- Run the available EfficientNet-B0 screening model.
- Return confidence-qualified outcomes, including a manual-review range.
- Use optional local Qwen vision-language assistance as advisory context; it does not override the deterministic screening decision.
- Extract package text with OCR and allow users to review and edit suggested medicine details.
- Track batch, manufacturing, and expiry information when readable.
- Compare package views and use a packaging-inspection checklist.
- Review local screening history and export reports.
- Inspect backend and model-service health.

## Architecture
    Flutter Android application
             |
             | HTTP image upload
             v
    FastAPI backend
             |
             +--> Upload and image validation
             +--> OpenCV image-quality checks
             +--> Available EfficientNet-B0 inference
             +--> Confidence / manual-review decision logic
             +--> Optional local Ollama advisory review
             |
             v
    Structured screening response
             |
             v
    Flutter result, records and report views

The optional language-model integration is supplementary. If the local model service is unavailable, that advisory capability may be unavailable; it must not be represented as a successful AI review.

## Repository layout
    frontend/flutter_app/   Flutter Android application
    backend/app/            FastAPI routes, schemas and services
    ml/                     Image preprocessing and inference
    data/                   Dataset manifests and local data
    test_images/            Test and demonstration images
    tests/                  Automated regression tests
    scripts/                Dataset, audit, model and developer tools
    reports/                Experiment and evaluation outputs
    .github/workflows/      CI and Android release automation
    requirements.txt

## Requirements
- Flutter SDK and Dart compatible with the checked-out project.
- Android SDK for building and installing the Android application.
- Python 3.12 recommended for the backend environment.
- Git.
- Ollama only for the optional local advisory model.

## Backend setup
From the repository root:
    python -m venv .venv
    .\.venv\Scripts\Activate.ps1
    pip install -r requirements.txt
    Copy-Item .env.example .env

Review .env.example and configure the backend settings for your environment. The API exposes health and screening routes; /health and /predict (also available through the /verify alias) are the principal integration endpoints.

## Android client
    cd frontend/flutter_app
    flutter pub get
    flutter run

Build a release APK:
    flutter build apk --release

Use the release workflow and signing configuration for distributable builds. Never commit signing keystores, passwords, API credentials, or private model weights.

## Screening interpretation
The classifier output is a preliminary visual estimate, not a verified product identity. Confidence bands distinguish lower-confidence and higher-confidence outputs and route ambiguous cases for manual review. A result must be interpreted alongside image quality and the limitations described above.

OCR suggestions are not guaranteed to be correct. Users must compare extracted text with the physical package and confirm or correct the profile. OCR completeness is not an authenticity score.

## Testing
Backend:
    python -m pytest

Flutter:
    cd frontend/flutter_app
    flutter analyze
    flutter test

The exact test inventory and available model checkpoints can vary by branch and release. Do not infer model accuracy or generalization from a passing software test suite.

## Dataset and model limitations
- Review dataset manifests and evaluation results for duplicate and split leakage before reporting model performance.
- Historical accuracy figures are not independently validated unless supported by a reproducible, leakage-controlled evaluation.
- Only checkpoints actually present and loadable in the current checkout should be described as available models.
- Missing weights and unsupported architectures must be reported as unavailable rather than silently substituted.

## Privacy and security
- Do not include patient, prescription, or personally identifying information in sample identifiers or notes.
- Keep .env, private datasets, model weights, local databases, and signing material out of version control.
- Use HTTPS, authentication, restricted CORS, and appropriate retention controls for production deployments.
- Review network configuration before submitting sensitive package images to a remote backend.

## Developer and license
Developed by [Chethan N.](https://github.com/ChethanNGowda). Original project code and documentation are licensed under Apache License 2.0. Third-party libraries, datasets, model weights, and external assets remain subject to their own licenses and usage terms. See LICENSE.
