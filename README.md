# Pomcat

**Offline tomato disease diagnosis for farmers, on a low-cost Android phone.**

Take one to four photos of a tomato plant. Pomcat tells you what is wrong, why it happens, what to do with products you can find locally, and how to prevent it, in your language, with no internet connection.

| | |
|---|---|
| **Course** | Artificial Intelligence (CSC 4121), Fall 2026 |
| **Institution** | The ICT University, Faculty of Information and Communication Technologies |
| **Instructor** | Dr. Fotsing Kuetche |
| **Group** | `[POMCAT]` |
| **Members** | `[NINDJIO ABRAHAM]`, `[NKENG FRANK]`, `[TABOUGUIA YOAN]`|
| **Project title** | Pomcat: an offline, on-device AI diagnosis assistant for tomato diseases in resource-constrained farms |
| **Platform** | Android 8.0 (API 26) or higher, Flutter |

> **Status:** `[Architecture Review]`

---

## Table of contents

1. [The problem](#1-the-problem)
2. [What Pomcat does](#2-what-pomcat-does)
3. [How the AI works](#3-how-the-ai-works)
4. [Target device and offline guarantee](#4-target-device-and-offline-guarantee)
5. [Measured results](#5-measured-results)
6. [Installation and run](#6-installation-and-run)
7. [Using the app](#7-using-the-app)
8. [Data](#8-data)
9. [Evaluation](#9-evaluation)
10. [Project structure](#10-project-structure)
11. [Documentation](#11-documentation)
12. [Limitations](#12-limitations)
13. [Contributions](#13-contributions)
14. [Credits and licenses](#14-credits-and-licenses)

---

## 1. The problem

Tomato is widely grown by smallholder farmers in Cameroon, and it is easily damaged by diseases such as late blight, early blight, bacterial spot and leaf curl viruses. A disease that is not recognized early can destroy much of a harvest. Many farmers cannot easily reach an agricultural extension officer. They rely on their own experience, on neighbours, or on advice at the market, and a wrong diagnosis means the wrong treatment, wasted money and a lost harvest.

The same places have weak or no internet, low-cost phones, limited storage and limited electricity. A cloud-based service does not help there, so **every AI function of Pomcat runs on the phone**.

## 2. What Pomcat does

- **Diagnoses from one to four photos** of the same plant. The photos are read together and give one decision.
- **Writes a clear report**: cause, what you can see, what to do now with locally available resources, and how to prevent it. The report appears **live** as it is written.
- **Reports in the farmer's language.** If the language model cannot write the chosen language, the report is written in English and a translation model converts it.
- **Admits uncertainty.** The answer can be *healthy*, *not a tomato plant* or *cannot tell*.
- **Keeps a history** of past diagnoses with their photos and reports.
- **Contains a disease guide** that is readable offline.
- **Bring Your Own Model (BYOM).** Users choose which models run the app. A model can come from a built-in catalog, from the phone's own storage (including an SD card), or directly from another phone **with no internet**.

## 3. How the AI works

Pomcat does **not** fine-tune the language and translation models. It customizes the **surroundings of the models** (a knowledge base, prepared prompts and a chain of roles) and keeps their weights unchanged. The reasons are in [`docs/AI_Orientation.md`](docs/AI_Orientation.md).

```
 photos (1-4)
     |
     v
 Prepared prompt  <------ Knowledge base (tomato diseases + special states)
     |
     v
 Decision model ("System One")  -->  probability for each option, top option = label
     |
     v
 KB entry for the label --> Language model --> detailed report (streamed)
                                   |
              language supported?  |
              yes: report is final |  no: report in English --> Translation model --> report
```

| Stage | What it does | Why |
|---|---|---|
| **Knowledge base** | English text file listing each disease: cause, manifestations, local treatment, prevention, plus *healthy*, *non-tomato* and *unknown* | Auditable, editable without retraining, grounded in local resources |
| **Prepared prompt** | Builds the decision request from the photos and the list of options | Context engineering: the model can only choose what the KB can explain |
| **Decision model** | Chooses one option from the list in a single pass | Fast, constrained output, measurable accuracy |
| **Language model** | Writes the report using **only** the selected KB entry | Reduces invented treatments |
| **Translation model** | Runs only if the language model does not support the chosen language | Reach across languages with small models |

**Decision engines.** The decision role has two possible engines:

- `systemOne`: an open-weight System One decision model (the category introduced by Jev, with open alternatives such as Laya, Kev, Decider and Clef). *Support in the Android inference wrapper is pending, see the limitations.*
- `imageClassifier`: a fine-tuned image classifier (MobileNet or EfficientNet type) whose classes match the KB. This is a **transitional** engine for the initial release. It is not our orientation, and it is replaced by System One as soon as native support is available.

Both engines satisfy the same contract (photos and options in, probabilities out), so the rest of the app does not change.

> `[Fill in once chosen: the decision model, the language model, the translation model, with sizes and licenses.]`

## 4. Target device and offline guarantee

**Target device (minimum specification)**

| Item | Minimum |
|---|---|
| OS | Android 8.0 (API 26) |
| CPU | 64-bit ARM (`arm64-v8a`), no GPU required |
| RAM | 4 GB `[confirm after measurement]` |
| Storage | Several GB free, depending on the models installed (see section 5) |

**Offline guarantee.** After installation and after the models are on the phone, every function works with the network disabled: diagnosing, writing and translating reports, history, the disease guide, importing models and sharing models between phones. The **only** feature that uses the internet is *downloading a model from the catalog*, and only when the user starts that download.

This is checked by tests: only `lib/data/network/` may import an HTTP-capable package (`test/offline_guard_test.dart`).

**To verify yourself:** install the app, get the three models, turn on airplane mode, then run a diagnosis. The screen recording `demo/offline_demo.mp4` shows this.

## 5. Measured results

`[Fill in from the measurement protocol. Do not estimate: the exam requires measured values.]`

| Item | Low-end phone | Mid-range phone |
|---|---|---|
| Device (model, Android, RAM) | `[ ]` | `[ ]` |
| Installer (APK) size | `[ ] MB` | |
| Decision model size | `[ ] MB` | |
| Language model size | `[ ] MB` | |
| Translation model size | `[ ] MB` | |
| Decision time (median / p90) | `[ ]` | `[ ]` |
| Time to first words of the report | `[ ]` | `[ ]` |
| Full report time, direct language | `[ ]` | `[ ]` |
| Full report time, with translation | `[ ]` | `[ ]` |
| Peak memory | `[ ] MB` | `[ ] MB` |
| Battery per diagnosis | `[ ] %` | `[ ] %` |

Protocol: airplane mode, same photos for every run, at least 30 diagnoses, cold and warm runs. See `docs/Design_Document.md`, section 14.2.

## 6. Installation and run

### 6.1 Prerequisites

- Flutter SDK `[version used]` with the Android toolchain
- Android SDK with API 26 or higher, and a phone (or emulator) with `arm64-v8a`
- Java and the Android licenses accepted: `flutter doctor --android-licenses`
- For the ML scripts only: Python 3.10 or higher

```bash
flutter doctor
```

### 6.2 Get the code and the dependencies

```bash
git clone [REPOSITORY URL]
cd pomcat
flutter pub get
dart run build_runner build --delete-conflicting-outputs   # Riverpod and Drift code generation
```

If you start from scratch, the full list of dependency commands is in `docs/Design_Document.md`, section 13.2.

### 6.3 Run on a phone

Connect a phone with USB debugging enabled and run in **release mode**. Debug mode is much slower and does not represent real performance.

```bash
flutter devices
flutter run --release
```

### 6.4 Build the installable package (APK)

```bash
flutter build apk --release --target-platform android-arm64
# output: build/app/outputs/flutter-apk/app-release.apk
adb install -r build/app/outputs/flutter-apk/app-release.apk
```

The ready-to-install file is included in the submission as `release/pomcat.apk` `[confirm path]`.

### 6.5 Run the tests

```bash
flutter analyze
flutter test                         # unit, data, pipeline, widget, architecture and offline-guard tests
flutter test integration_test        # on a connected device
```

### 6.6 Optional: regenerate the app icon and splash screen

```bash
dart run flutter_launcher_icons
dart run flutter_native_splash:create
```

### 6.7 Optional: reproduce the model training and evaluation

```bash
cd ml
# see ml/README.md for the dataset download, the environment, and the notebooks
```

## 7. Using the app

### 7.1 First launch: getting the models

Pomcat **does not include any model in the installer**, which keeps it under about 30 MB `[confirm]`. On first launch you obtain one model for each role (decision, language and, when needed, translation). There are three ways, and two of them work with no internet:

| Way | Needs internet | How |
|---|---|---|
| **Catalog** | Yes, for the download only | *Add model* → *Catalog* → choose a model → download. The app verifies the file's checksum |
| **Import** | No | Copy a model file to the phone (or an SD card) → *Add model* → *Import* → pick the file → fill in its name, role and role-specific details. Choose *Copy into Pomcat* or *Use in place* |
| **Receive from another phone** | No | On the receiving phone: *Add model* → *Receive*. On the sending phone: *Settings* → *Models* → model menu → *Share*. Confirm the same 4-digit code on both phones |

When a model is shared from another phone, its metadata travels with it and nothing needs to be typed. Android's Nearby Connections requires Google Play services and the location switch to be on. Without them, use *Import*.

Then open *Settings* → *Models* and assign one model to each role.

### 7.2 Making a diagnosis

1. Press **New diagnosis**.
2. Add one to four photos (camera or gallery). Use clear photos in daylight, one leaf, stem or fruit per photo.
3. Press **Diagnose**. The *Thinking* screen shows the stage in progress.
4. The report appears and is written live. It is saved in the history.

### 7.3 Other features

- **Report language:** *Settings* → *Language*. A language that needs a translation model is marked as such.
- **Disease guide:** a readable list of the diseases in the knowledge base.
- **Storage:** disk usage per model, photos and cache, and cleanup.

## 8. Data

| Data | Source | Use | License |
|---|---|---|---|
| **Knowledge base** (`assets/kb/kb.json`) | Written by the team from `[SOURCES]` | The only domain knowledge the models read | `[ ]` |
| **Training and test images** | `[e.g. PlantVillage tomato subset, PlantDoc, own field photos]` | Classifier engine and evaluation | `[ ]` |
| **Evaluation photos for special states** | `[source]` | Healthy, non-tomato and non-plant tests | `[ ]` |

Where it comes from, how it was prepared, its size and its limits are described in the report and in `ml/README.md`. Known limits to state there: public datasets often use plain backgrounds that differ from field photos, and several images can come from the same leaf, which makes random splits optimistic.

> `[Add the number of images per class, the split, and who collected the own photos.]`

The data and the preparation and training scripts are in `data/` and `ml/`. If the data are too large for the archive, `data/README.md` explains how to download them.

## 9. Evaluation

Evaluation covers the decision model (accuracy, per-class precision, recall and F1, macro F1, confusion matrix, calibration, real-field photos, one against several photos, special states) and the reports (faithfulness to the KB entry, structure, language quality as rated by native speakers). The protocol and the results are in the report and in `ml/eval/`.

| Metric | Value |
|---|---|
| Accuracy on the held-out test set | `[ ]` |
| Macro F1 | `[ ]` |
| Accuracy on real field photos | `[ ]` |
| Reports containing content not in the KB entry | `[ ] of [ ]` |

## 10. Project structure

```
pomcat/
├── lib/
│   ├── app/              entry, router, bootstrap
│   ├── core/             failures, constants, theme and shared widgets
│   ├── domain/           entities, contracts, prompts, services (no Flutter, Drift or plugins)
│   ├── data/             database, storage, preferences, SAF, network, Nearby, inference adapters
│   ├── providers/        Riverpod composition root
│   ├── features/         screens: home, diagnose, models, settings, setup, guide
│   └── l10n/             interface strings
├── assets/               knowledge base, model catalog, languages, credits, fonts, branding
├── android/              Android configuration and native helpers
├── ml/                   dataset notes, training, export, evaluation
├── data/                 data used `[or download instructions]`
├── docs/                 AI Orientation, Design Document, report
├── spikes/               feasibility experiments with result notes
├── test/                 unit, data, pipeline, widget, architecture tests
├── integration_test/     on-device tests
├── DEVIATIONS.md         differences between the design and the code, with reasons
└── README.md
```

Layer rules (`features` never import `data`, `domain` has no plugins) are checked by `test/architecture_test.dart`.

## 11. Documentation

| Document | Content |
|---|---|
| [`docs/AI_Orientation.md`](docs/AI_Orientation.md) | The AI architecture decisions and their justification: context-side customization instead of fine-tuning, the AI chain, BYOM |
| [`docs/Design_Document.md`](docs/Design_Document.md) | Navigation, UI system, database, storage, state, inference layer, networking, code structure, tests |
| `docs/Report.pdf` | The project report (10 to 15 pages) |
| [`DEVIATIONS.md`](DEVIATIONS.md) | Where the implementation differs from the design, and why |
| [`ml/README.md`](ml/README.md) | Data preparation, training, export and evaluation |

## 12. Limitations

- **Quality depends on the models.** A prompt cannot make a model recognize a disease it cannot see in the photo. Accuracy is measured, not assumed (section 9).
- **System One on Android is not yet native.** The inference wrapper used for Android does not run System One decision models. The initial release uses the image-classifier engine for the decision role. An image classifier can answer only with the classes it was trained on, so it cannot say *not a tomato* or *cannot tell* unless trained with those classes.
- **Clear photos are assumed.** The app does not detect blurry or dark images.
- **The knowledge base is not validated by an agronomist.** It must be reviewed before any real-world use. Treatment text, especially anything about chemicals and doses, must not be trusted without expert checking.
- **One diagnosis per submission.** The app does not detect several diseases on one plant.
- **Translation quality varies** for lower-resource languages and has been reviewed only for `[languages]`.
- **Sharing needs Google Play services** and the location switch. Phones without them use *Import*.
- **A diagnosis stops if Android kills the app.** There is no background service in this version.
- **Low-end phones may only run the smallest models.** Models are large, and storage is limited.

**Safety notice.** Pomcat is a decision aid. It does not replace an agricultural extension officer. Follow product labels and local regulations when using any treatment.

## 13. Contributions

| Member | Designed | Coded | Tested | Wrote |
|---|---|---|---|---|
| `NINDJIO ABRAHAM` | ✅ | `[ ]` | `[ ]` | ✅ |
| `NKENG FRANK` | ✅ | ✅ | `[ ]` | `[ ]` |
| `TABOUGUIA YOAN` | ✅ | `[ ]` | `[ ]` | ✅ |

All members can explain every part of the system. Parts that were not written by the group are credited below.

## 14. Credits and licenses

Everything that was not written by the group is listed here and in the app (*Settings* → *About & credits*, from `assets/credits.json`).

**Libraries** (Flutter, Dart and native). `[Complete from pubspec.yaml: name, license]`

| Library | Use |
|---|---|
| `flutter_riverpod`, `riverpod_annotation` | State management |
| `go_router` | Navigation |
| `drift`, `drift_flutter` | Local database |
| `saf_util`, `saf_stream` | Access to files on shared storage and SD cards |
| `background_downloader` | Resumable model downloads |
| `nearby_connections` | Phone-to-phone model sharing |
| `tflite_flutter` | Image classifier inference |
| `[llama.cpp binding]` | Language and translation model inference |
| `flutter_markdown_plus` | Report rendering |
| `image_picker`, `image`, `crypto`, `uuid`, `permission_handler`, `connectivity_plus`, `device_info_plus`, `path_provider`, `shared_preferences` | Supporting functions |

**Models** `[name, source, license, version for each model used or offered in the catalog]`

**Datasets** `[name, source, license]`

**Fonts:** Inter and Source Serif 4, both under the SIL Open Font License 1.1. The interface typography is inspired by the Claude app's pairing of a sans and a serif typeface, with open-licensed stand-ins.

**Inference engines:** llama.cpp (MIT license), TensorFlow Lite (Apache 2.0).

**Concepts:** System One decision models were introduced by TypeSafe AI (Jev). Open alternatives referenced in the design: Laya (Convai Innovations), Clef (Cloudflare), Kev, Decider.

**Logo:** `ABRAHAM`

**Our own work** is released under `[LICENSE]`.

---

*Submitted by `GROUP POMCAT` for CSC 4121 Artificial Intelligence, Fall 2026, to Dr. Fotsing Kuetche.*