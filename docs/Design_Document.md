PROJECT REPORT SERIES

![](../assets/logo.png)**FACULTY OF INFORMATION AND COMMUNICATION TECHNOLOGIES**

**Final Exam**

| **Course** | **CSC 4121 Artificial Intelligence** |
| - | - |
| **Topic** | **Local AI for Tomatoes Health Diagnosis** |
| **Instructor** | **Dr. Fotsing Kuetche** |
| **Document** | Application Design |
| **GROUP MEMBERS** |
| **No.** | **Full name** | **Matricule** |
| **1** | **NINDJIO TANDAH BIENVENU ABRAHAM** | **ICTU20234028** |
| **2** | **NKENG KUNDU ASONG FRANCK** | **ICTU20233999** |
| **3** | **TABOUGUIA NGNOWA YOAN CABREL** | **ICTU20241135** |
| **Semester** | **FALL 2026** |
| **Date** | **28 / 12 / 2026** |

# Pomcat: Design Document

*Companion to "AI Orientation".*

## 1. Overview

### 1.1 Purpose and use of this document

This document gives the development team everything needed to start coding Pomcat: navigation, data, storage, state, inference, networking, UI and code structure. The reasons behind the AI choices are in the *AI Orientation* document and are not repeated here. Where this document makes a decision, it states it as a rule ("must", "never") so it can be checked in code review.

### 1.2 Product summary

Pomcat is an Android app that diagnoses tomato diseases from one to four photos, entirely on the phone. A chain of three model roles (decision, language, translation) turns the photos into a report in the farmer's language. Users obtain models from a built-in catalog, from their own storage, or from another phone, without internet.

### 1.3 Target device (proposed baseline)

| Item | Baseline | Note |
| :-: | :-: | :-: |
| OS | Android 8.0 (API 26) or higher |  |
| CPU | arm64-v8a, no GPU required |  |
| RAM | 4 GB | To be confirmed once the models are chosen and measured |
| Free storage | 4+ GB | To be confirmed once the models are chosen and measured |
| Network | Needed only to download from the catalog | Everything else works with the network disabled |

The exam requires stating the minimum specification and reporting measured model size, memory use and response time. Section 14 defines the measurements.

### 1.4 Design rules derived from the constraints

1. **Offline at run time.** No code path of a diagnosis, a model import or a model share may touch the network. Only the catalog downloader does, and only when the user starts a download. 

2. **One role, one contract.** The chain depends on roles (decision, language, translation), never on a specific model or runtime. 

3. **Light by default.** At most one model is resident in memory at a time unless a measured setting says otherwise (Section 2.5). 

4. **Heavy work never blocks the UI.** Inference, hashing, copying and image processing run off the UI isolate. 

5. **The DB is the source of truth** for what exists. Files are verified against it, never the opposite. 

6. **No hidden state.** Every screen reads state from providers (Section 7) and every action goes through a repository or service. 

### 1.5 Decision log

| Topic | Decision |
| :-: | :-: |
| Framework | Flutter, Android first |
| UI system | Material 3, light and dark themes following the system |
| State management | Riverpod |
| Local database | Drift (SQLite) |
| Navigation | go\_router |
| Knowledge base | English only, seeded from a bundled JSON file |
| Photos | At most 4 per diagnosis, stored at max 1024 px with a 256 px thumbnail |
| Report streaming | Yes (behavior in Section 3.4) |
| Translated reports | The English report is kept next to the translated one |
| History | Kept until the user deletes it, no automatic purge |
| Field feedback | None |
| Installer | Under 30 MB, no bundled model |
| Backup | Android auto-backup disabled |
| **Model location** | **Models may live in app storage (copied) or stay where the user keeps them, including an SD card (referenced)** |
| Free-space margin | Required size + 10%, minimum 300 MB |

### 1.6 Glossary

| Term | Meaning |
| :-: | :-: |
| **Role** | The job a model does in the chain: decision, language, translation |
| **Engine** | For the decision role: systemOne or imageClassifier (transitional, see AI Orientation 6.3.1) |
| **Runtime** | The inference library that runs a model: llamaCpp, onnx, tflite |
| **KB** | The knowledge base of tomato diseases and special states |
| **Internal / external model** | Copied into app storage / referenced where the user keeps it |
| **Stage** | One step of the chain: preparing, deciding, writing, translating |
| **BYOM** | Bring Your Own Model |

## 2. Architecture

### 2.1 Layers

┌───────────────────────── Presentation ─────────────────────────┐

│ Screens · Widgets · Dialogs ◄──watch/read──► Riverpod notifiers │

└────────────────────────────────┬────────────────────────────────┘

                                 ▼

┌───────────────────────────── Domain ────────────────────────────┐

│ Entities · Services (DiagnosisPipeline, ModelInstaller, ...)    │

│ Contracts: repositories, inference engines (abstract classes)   │

└────────────────────────────────┬────────────────────────────────┘

                                 ▼ implemented by

┌────────────────────────────── Data ─────────────────────────────┐

│ Drift DB · File storage · Preferences · Assets                  │

│ Inference adapters · Downloader · Nearby transfer · SAF bridge  │

└────────────────────────────────┬────────────────────────────────┘

                                 ▼

                      Android platform and native code

**Dependency rule:** arrows point down only. Presentation never imports from Data. Domain never imports Flutter widgets, Drift or plugins. This is what makes the engines swappable and the pipeline testable without a phone.

### 2.2 Core building blocks

| Block | Responsibility |
| :-: | :-: |
| KbRepository | Reads KB entries, builds the option list for the prompt |
| ModelRepository | Registry of models, files, languages, class labels, role assignments |
| DiagnosisRepository | History rows, photos, report text, timings |
| StorageLocator | The only class that knows where folders are. Resolves relative paths and external links |
| ModelRuntimeManager | Loads and unloads models, enforces the memory policy |
| InferenceEngine (per role) | Runs a model for its role (Section 8) |
| DiagnosisPipeline | Orchestrates the chain and emits a stream of events |
| ModelInstaller | Add-model pipelines for download, import and receive (Section 10) |
| PreferencesStore | Typed access to user settings |

### 2.3 The diagnosis flow at a glance

photos ─► store+resize ─► build prompt (KB options) ─► DECISION engine

                                                           │ probabilities

                                                    top option = label

                                                           ▼

                                       lookup KB entry (or special state)

                                                           ▼

                           language supported? ──yes──► LANGUAGE model (streams) ─► report

                                   │ no

                                   ▼

                      LANGUAGE model (English, silent) ─► TRANSLATION model (streams) ─► report

DiagnosisPipeline exposes this as a Stream\<DiagnosisEvent\>. The UI never calls a model directly. The event types are listed in Section 11.

### 2.4 Error model

Errors are values, not strings. A sealed class Failure is thrown by services and mapped by the UI to a dialog:

| Failure | Meaning | UI |
| :-: | :-: | :-: |
| ModelMissing(role) | No model assigned to a required role | D6 |
| ModelUnavailable(modelId) | External file unreachable (SD card removed, permission revoked) | D11 |
| ModelLoadFailed(reason) | Out of memory, corrupted, wrong format | D11 |
| OutOfStorage(needed, free) | Not enough space | D12 |
| ChecksumMismatch | File corrupted in download or transfer | D9 |
| TransferFailed | Connection lost or refused | D9 |
| InvalidImport(reason) | Unsupported format, bad metadata | D8 |
| Cancelled | The user stopped the operation | none |

### 2.5 Memory and concurrency policy

- **One model resident at a time (default).** The pipeline loads the decision model, runs it, unloads it, then loads the language model, and so on. This trades a few seconds of load time per stage for much lower peak memory on 4 GB phones. A constant kMaxResidentModels = 1 controls it, so the policy can be tested and changed after measurement. 

- **One diagnosis at a time.** A second one cannot start while one is running. 

- **Inference runs off the UI isolate.** Each adapter owns its background isolate, or its own native thread, and talks to the UI through streams. 

- **Cancellation is cooperative.** Every long operation takes a cancel token and checks it between steps, and generation checks it between tokens. 

- **A loaded model cannot be deleted**, and a model assigned to a running diagnosis cannot be reassigned. 

### 2.6 App bootstrap

main()

 ├─ init bindings, open the Drift database

 ├─ seed the KB if the bundled version changed        (Section 4.6)

 ├─ run startup cleanup in the background             (Section 5)

 ├─ read preferences, build ProviderScope

 └─ runApp → router decides the first screen          (Section 3.6)

## 3. Navigation map

### 3.1 Screens

| ID | Screen | Route | Notes |
| :-: | :-: | :-: | :-: |
| S1 | Home / History | / | Root. History list, empty state, "New diagnosis", app-bar shortcuts |
| S2 | Image Selection / Capture | /diagnose/select | 1 to 4 photos |
| S3 | Thinking / Reasoning | /diagnose/run | Stages: preparing, deciding, and, when translation is needed, writing and translating |
| S4 | Final Report | /report/:id | Live while streaming, static when completed. "View in English" toggle when translated |
| S5 | Settings | /settings | Links to S6, S7, S11, S12, S13 |
| S6 | Models | /settings/models | Role slots, model list with sizes, per-model menu |
| S6a | Model Details | /settings/models/:id | Metadata, files, location (internal or external), checksum, assignment |
| S7 | Language | /settings/language | Report language |
| S8 | Add Model | /models/add | Hub for the three paths |
| S8a | Catalog | /models/add/catalog | Recommended models, download |
| S8b | Import | /models/add/import | File picker, metadata form, **copy or use in place** |
| S8c | Receive | /models/add/receive | Nearby discovery, accept |
| S9 | Send Model | /models/:id/send | Nearby discovery, transfer |
| S10 | First-run Setup | /setup | Guided model acquisition, can be skipped |
| S11 | About & Credits | /settings/about | Libraries, datasets, models, group members |
| S12 | Disease Guide | /guide | Read-only list of KB diseases |
| S12a | Disease Detail | /guide/:entryId | One KB entry |
| S13 | Storage | /settings/storage | Usage breakdown, clear cache, delete history |

S6a and S12a are sub-screens I added to give the per-model "details" action and the guide a place to live.

### 3.2 Dialogs

| ID | Dialog | Triggered by |
| :-: | :-: | :-: |
| D1 | Image source (camera or gallery), bottom sheet | "Add photos" on S2 |
| D2 | Permission rationale (camera, nearby devices) | First use of the camera or of sharing |
| D3 | Cancel diagnosis? | Back or "Stop" on S3 or S4 while running |
| D4 | Delete this diagnosis? | History item menu, S4 |
| D5 | Delete or remove this model? | S6 menu. Wording depends on the location (below) |
| D6 | Models missing (lists empty roles) | "Diagnose" without the required models |
| D7 | Confirm download (size, free space, mobile-data warning) | S8a |
| D8 | Import problem | S8b |
| D9 | Transfer failed (connection lost, checksum mismatch) | S8c, S9 |
| D10 | Translation model needed | Starting a diagnosis, or choosing a language in S7 |
| D11 | Model could not be loaded (out of memory, corrupted, **file unavailable**) | Start of S3 |
| D12 | Low storage | Before download, import with copy, or receive |
| D13 | Delete all history? | S13 |

**D5 wording.** For an *internal* model: "Delete this model and its files?". For an *external* model: "Remove this model from Pomcat? Your file stays where it is." Pomcat never deletes a file it did not create.

**D11 for an unavailable file.** It offers "Locate the file again" (opens the picker and relinks the model) or "Use another model".

### 3.3 Flows

**F1. First launch.** Install → S10. The user fills the roles through the same three paths as S8. "Skip for now" sets firstRunCompleted and goes to S1. Until the required roles are filled, "New diagnosis" opens D6.

**F2. Diagnosis (streaming).**

1. S1 → "New diagnosis" → S2 (D1, then D2 if needed). Add one to four photos. "Diagnose". 

2. S3 shows *preparing* and *deciding*. 

3. If the report language is supported by the language model: S3 gives way to S4 as soon as the first words arrive, and the report appears live with a "writing…" indicator. 

4. If translation is needed: S3 also shows *writing* (the English text is generated silently) and *translating*. S4 opens when the translated text starts to stream. The English text is saved as report\_text\_en. 

5. When the stream ends, the diagnosis is saved as completed. Back from S4 returns to S1. 

**F3. Special results.** Healthy, non-tomato or unknown: S4 shows a short message and no model streams.

**F4. Diagnosis errors.** Missing role → D6. Translation model missing → D10 with the choices "Get a translation model" or "Report in English this once". Load failure → D11, back to S2 with the photos kept. Stop → D3, back to S2 if before the report starts, otherwise to S1.

**F5. Download.** S1 → S8 → S8a → D7 (→ D12 if needed) → progress → model appears in S6.

**F6. Import.** S8 → S8b → pick a file → choose **"Copy into Pomcat"** or **"Use in place"** → fill the metadata → verify → register → S6. "Use in place" avoids the double space of a copy and is the recommended choice for large files on small phones.

**F7. Send.** S6 → model menu → "Share" → S9 (D2) → choose a receiver → transfer → confirmation. Works for internal and external models.

**F8. Receive.** S8 → S8c (D2) → accept → checksum verified → registered with the metadata that arrived with the model, as an *internal* model → S6.

**F9. Assign roles.** S6 → tap a slot → choose among registered models of that role.

**F10. Change language.** S5 → S7 → pick a language. D10 appears if translation would be needed and no translation model exists.

**F11. History.** S1 → tap an item → S4 (static). Delete via D4.

**F12. Delete or remove a model.** S6 → menu → D5.

**F13. Disease guide.** S5 or S1 shortcut → S12 → S12a.

**F14. Storage.** S5 → S13 → clear cache, or D13 for history.

**F15. Relink an external model.** D11 or S6a → "Locate the file" → picker → checksum compared with the stored one → relinked.

### 3.4 Diagnosis lifecycle rules

- A diagnoses row is created when the user presses "Diagnose", with status running. 

- Only completed diagnoses appear in S1. 

- failed and cancelled diagnoses, with their photo folders, are deleted immediately. Startup cleanup removes any leftover. 

- S2 keeps its photos (from the cache) until the user leaves the diagnose flow, so a failed attempt can be retried without re-taking the photos. 

- Stopping while the report streams discards the partial report. A partial treatment advice must never be shown as a result. 

### 3.5 Back-stack behavior

All routes are nested under /, so context.go('/report/\<id\>') from S3 builds the stack \[S1, S4\]. Back from S4 therefore reaches S1, never S3 or S2. S3 intercepts Back with D3.

### 3.6 Router guards

| Rule | Behavior |
| :-: | :-: |
| firstRunCompleted == false | Redirect / to /setup |
| "New diagnosis" with a required role empty | Show D6, do not navigate |
| /report/:id for an unknown id | Redirect to / |

The router is a Riverpod provider and listens to the preferences provider, so a guard re-evaluates when firstRunCompleted changes.

## 4. Local database

### 4.1 Conventions

- Drift on SQLite, opened with drift\_flutter so queries run in a background isolate. 

- Primary keys are UUID strings generated on the phone. 

- **Enums are stored as text using the Dart enum name** (textEnum\<T\>()). Renaming an enum value is therefore a migration. 

- **The model sharing manifest (Section 10) does not reuse these names.** It uses its own stable snake\_case strings, so the transfer format does not depend on DB internals. 

- Internal paths are stored relative to the storage root, external files by content:// link. 

- Foreign keys are enabled explicitly (PRAGMA foreign\_keys = ON in beforeOpen), because SQLite ignores them otherwise. 

### 4.2 Enums

enum ModelRole \{ decision, language, translation \}

enum DecisionEngine \{ systemOne, imageClassifier \}

enum ModelRuntime \{ llamaCpp, onnx, tflite \}

enum ModelSource \{ catalog, import, received \}

enum ModelStatus \{ downloading, ready, failed \}

enum FileKind \{ main, projector, labels \}

enum FileStorage \{ internal, external \}

enum DiagnosisStatus \{ running, completed, failed, cancelled \}

enum KbKind \{ disease, healthy, nonTomato, unknown \}

Availability of an external file (reachable or not) is **not stored**. It is computed at runtime, because a stored flag would be stale the moment the SD card is removed.

### 4.3 Tables

#### models

| Column | Type | Constraints and notes |
| :-: | :-: | :-: |
| id | text | PK |
| name | text | Display name |
| role | text enum |  |
| engine | text enum, null | Only for decision. CHECK ((role = 'decision') = (engine IS NOT NULL)) |
| runtime | text enum |  |
| source | text enum |  |
| catalog\_id | text, null | Unique when not null (partial unique index) |
| origin\_peer | text, null | Sender's device name, for received |
| status | text enum |  |
| download\_task\_id | text, null | To resume a download |
| size\_bytes | integer | Sum of its files |
| created\_at | datetime |  |

#### model\_files

| Column | Type | Constraints and notes |
| :-: | :-: | :-: |
| id | text | PK |
| model\_id | text | FK → models, cascade |
| kind | text enum | main, projector, labels |
| storage | text enum | internal or external |
| path | text, null | Relative path, for internal |
| uri | text, null | content:// link, for external |
| file\_name | text | Shown in the UI |
| size\_bytes | integer |  |
| sha256 | text |  |

Constraint: CHECK ((storage = 'internal' AND path IS NOT NULL AND uri IS NULL) OR (storage = 'external' AND uri IS NOT NULL AND path IS NULL)).

#### model\_languages

| Column | Type | Notes |
| :-: | :-: | :-: |
| model\_id | text | FK → models, cascade |
| lang\_code | text | BCP-47 (en, sw, yo) |

PK: (model\_id, lang\_code). For a language model: the languages it writes directly. For a translation model: the target languages (English is always the pivot).

#### model\_class\_labels (classifier engine only)

| Column | Type | Notes |
| :-: | :-: | :-: |
| model\_id | text | FK → models, cascade |
| class\_index | integer | Output position |
| kb\_entry\_id | text | FK → kb\_entries |

PK: (model\_id, class\_index).

#### role\_assignments

| Column | Type | Notes |
| :-: | :-: | :-: |
| role | text enum | PK |
| model\_id | text | FK → models, cascade |

At most three rows. The repository checks that the model's role matches the slot before writing.

#### kb\_entries

| Column | Type | Notes |
| :-: | :-: | :-: |
| id | text | PK, stable slug (early\_blight) |
| kind | text enum |  |
| display\_name | text |  |
| cause, manifestations, treatment, prevention | text, null | Null for special states |
| sources | text, null | Where the information comes from |
| sort\_order | integer | Order in the prompt's option list |
| is\_active | boolean | false retires an entry |

**KB rows are never deleted.** diagnoses and model\_class\_labels reference them, so a removed disease would break history. The seeder retires entries with is\_active = false instead.

#### diagnoses

| Column | Type | Notes |
| :-: | :-: | :-: |
| id | text | PK |
| created\_at | datetime | Indexed |
| status | text enum |  |
| error\_message | text, null |  |
| result\_entry\_id | text, null | FK → kb\_entries |
| probabilities | text, null | JSON map \{kb id: probability\} via a type converter |
| report\_language | text |  |
| report\_text | text, null | The final report |
| report\_text\_en | text, null | English version, only when translated |
| was\_translated | boolean |  |
| decision\_model\_name, language\_model\_name | text | Snapshots, no FK |
| translation\_model\_name | text, null | Snapshot |
| decision\_ms, report\_ms, translation\_ms, total\_ms | integer, null | Measured durations |

For a classifier engine, probabilities holds the averaged probabilities across photos.

#### diagnosis\_images

| Column | Type | Notes |
| :-: | :-: | :-: |
| id | text | PK |
| diagnosis\_id | text | FK → diagnoses, cascade |
| position | integer | 0 to 3 |
| path | text | Relative path of the stored photo |
| thumbnail\_path | text | Relative path of the thumbnail |

The cascade removes rows only. The repository deletes the files.

### 4.4 Indexes

- diagnoses(created\_at): history list, read in descending order. 

- models(role): role pickers. 

- model\_languages(lang\_code): the D10 check. 

- model\_files(sha256): duplicate detection. 

- models(catalog\_id) unique where not null. 

### 4.5 Drift sketch (conventions to follow)

class Models extends Table \{

  TextColumn get id =\> text()();

  TextColumn get name =\> text()();

  TextColumn get role =\> textEnum\<ModelRole\>()();

  TextColumn get engine =\> textEnum\<DecisionEngine\>().nullable()();

  TextColumn get runtime =\> textEnum\<ModelRuntime\>()();

  TextColumn get source =\> textEnum\<ModelSource\>()();

  TextColumn get catalogId =\> text().nullable()();

  TextColumn get originPeer =\> text().nullable()();

  TextColumn get status =\> textEnum\<ModelStatus\>()();

  TextColumn get downloadTaskId =\> text().nullable()();

  IntColumn get sizeBytes =\> integer()();

  DateTimeColumn get createdAt =\> dateTime()();


  @override Set\<Column\> get primaryKey =\> \{id\};

  @override List\<String\> get customConstraints =\>

      \["CHECK ((role = 'decision') = (engine IS NOT NULL))"\];

\}


class ModelFiles extends Table \{

  TextColumn get id =\> text()();

  TextColumn get modelId =\>

      text().references(Models, \#id, onDelete: KeyAction.cascade)();

  TextColumn get kind =\> textEnum\<FileKind\>()();

  TextColumn get storage =\> textEnum\<FileStorage\>()();

  TextColumn get path =\> text().nullable()();

  TextColumn get uri =\> text().nullable()();

  TextColumn get fileName =\> text()();

  IntColumn get sizeBytes =\> integer()();

  TextColumn get sha256 =\> text()();


  @override Set\<Column\> get primaryKey =\> \{id\};

  @override List\<String\> get customConstraints =\> \[

    "CHECK ((storage = 'internal' AND path IS NOT NULL AND uri IS NULL) OR "

    "(storage = 'external' AND uri IS NOT NULL AND path IS NULL))"

  \];

\}


class Diagnoses extends Table \{

  TextColumn get id =\> text()();

  DateTimeColumn get createdAt =\> dateTime()();

  TextColumn get status =\> textEnum\<DiagnosisStatus\>()();

  TextColumn get probabilities =\>

      text().map(const ProbabilitiesConverter()).nullable()();

  // ... remaining columns exactly as in the table above

  @override Set\<Column\> get primaryKey =\> \{id\};

\}


class ProbabilitiesConverter extends TypeConverter\<Map\<String, double\>, String\> \{

  const ProbabilitiesConverter();

  @override Map\<String, double\> fromSql(String s) =\>

      (jsonDecode(s) as Map).map((k, v) =\> MapEntry(k as String, (v as num).toDouble()));

  @override String toSql(Map\<String, double\> m) =\> jsonEncode(m);

\}


@DriftDatabase(

  tables: \[Models, ModelFiles, ModelLanguages, ModelClassLabels,

           RoleAssignments, KbEntries, Diagnoses, DiagnosisImages\],

  daos: \[ModelsDao, KbDao, DiagnosesDao\],

)

class AppDatabase extends \_$AppDatabase \{

  AppDatabase(super.e);

  @override int get schemaVersion =\> 1;


  @override MigrationStrategy get migration =\> MigrationStrategy(

    beforeOpen: (details) async \{

      await customStatement('PRAGMA foreign\_keys = ON');

    \},

    onUpgrade: stepByStep(/\* one function per schema version \*/),

  );

\}

Check option names against the installed drift and drift\_flutter versions. They change between releases. Opening the database in the application support directory, in a background isolate, goes through drift\_flutter.

### 4.6 Seeding the KB

The source is assets/kb/kb.json:

\{

  "version": 1,

  "entries": \[

    \{

      "id": "early\_blight",

      "kind": "disease",

      "displayName": "Early blight",

      "cause": "\[to be written and sourced\]",

      "manifestations": "\[to be written and sourced\]",

      "treatment": "\[locally available resources, to be written and sourced\]",

      "prevention": "\[to be written and sourced\]",

      "sources": "\[references\]",

      "sortOrder": 20

    \},

    \{ "id": "healthy",    "kind": "healthy",   "displayName": "Healthy plant",   "sortOrder": 900 \},

    \{ "id": "non\_tomato", "kind": "nonTomato", "displayName": "Not a tomato plant", "sortOrder": 910 \},

    \{ "id": "unknown",    "kind": "unknown",   "displayName": "Cannot tell",     "sortOrder": 920 \}

  \]

\}

Initial disease ids, to confirm against the data you train and evaluate on: bacterial\_spot, early\_blight, late\_blight, leaf\_mold, septoria\_leaf\_spot, spider\_mites, target\_spot, yellow\_leaf\_curl\_virus, mosaic\_virus.

KbSeeder rules:

1. Read the bundled version and compare it with kbSeedVersion in preferences. If equal, stop. 

2. In **one transaction**, upsert every entry (insertOnConflictUpdate) with is\_active = true. 

3. Set is\_active = false for ids present in the DB but absent from the file. 

4. Save the new kbSeedVersion. 

The treatment text carries safety weight (chemicals, doses). The content must be written and sourced by the team, and the sources field is displayed in S12a and S11.

### 4.7 Data access

| DAO | Main operations |
| :-: | :-: |
| ModelsDao | watchAll(), watchByRole(role), getWithFiles(id), insertModel(...) in one transaction, setStatus, assign(role, id), watchAssignments(), findByChecksum(sha), languagesSupporting(code, role), delete(id) |
| KbDao | activeOptions() (ordered, for the prompt), getEntry(id), watchDiseases() (for S12), upsertAll(list) |
| DiagnosesDao | createRunning(...), appendTimings, complete(id, ...), fail(id, msg), watchHistory() (completed only, joined with the position-0 thumbnail), get(id), delete(id), deleteAll(), purgeIncomplete() |

Rules:

- Screens receive **streams** (watch…) so lists update when a model finishes downloading or a diagnosis completes. 

- Multi-table writes (a new model with files, languages and labels) always run in **one transaction**. 

- Repositories wrap the DAOs and also handle the files, so no widget or notifier calls a DAO directly.

The picker question is settled: Android's file picker and permission calls are available through saf\_util, so no custom native bridge is needed for them. The package offers a file picker, checks for persisted URI permission and opens a document as a file descriptor, and it reports whether that descriptor is seekable. Its companion saf\_stream copies a SAF file to a local file and reads large files as streams. Passing that descriptor to the inference library is still the untested part, so it stays in the spike list (8.10).

## 5. Local storage

### 5.1 Areas

| Area | Location | Content | Lifetime |
| :-: | :-: | :-: | :-: |
| Bundled assets | Inside the APK | kb/kb.json, catalog/catalog.json, languages.json, fonts, logo | Replaced at each app update |
| Persistent | getApplicationSupportDirectory() | Database, internal models, photos, staging | Until uninstall or "Clear data" |
| Cache | getTemporaryDirectory() | Camera and picker copies, temporary preprocessing | The OS may delete it at any time |
| External models | Wherever the user keeps them, referenced by content:// URI | Model files **not owned by Pomcat** | Controlled by the user |
| Preferences | shared\_preferences | Section 6 | Same as persistent |

### 5.2 Persistent layout

\<support\>/

├── db/pomcat.sqlite (+ -wal, -shm)

├── models/\<model\_id\>/

│   ├── \<main file\>

│   ├── \<projector file\>       only if needed

│   └── labels.json            classifier only (mapping + preprocessing, see 8.4)

├── photos/\<diagnosis\_id\>/

│   ├── img\_0.jpg  thumb\_0.jpg

│   └── ...

└── staging/

    ├── downloads/\<model\_id\>/

    ├── imports/\<model\_id\>/

    └── incoming/\<transfer\_id\>/

\<cache\>/

├── picked/                    camera and gallery copies

└── preprocessed/              optional

staging/ is on the same volume as models/, so the final move is a rename that either completes or does not. An external model has **no folder here**: its only trace is its model\_files row.

### 5.3 StorageLocator

The only class that knows folder locations. Everything else asks it.

class StorageLocator \{

  StorageLocator(\{required this.support, required this.cache\});

  final Directory support, cache;


  File get dbFile =\> File(p.join(support.path, 'db', 'pomcat.sqlite'));

  Directory modelDir(String modelId)   =\> Directory(p.join(support.path, 'models', modelId));

  Directory photoDir(String diagId)    =\> Directory(p.join(support.path, 'photos', diagId));

  Directory staging(StagingKind k, String id) =\>

      Directory(p.join(support.path, 'staging', k.folder, id));

  Directory get pickedCache =\> Directory(p.join(cache.path, 'picked'));


  /// DB relative path -\> File. Rejects '..' and absolute paths.

  File resolve(String relative) \{ /\* assert p.isWithin(support.path, full) \*/ \}

  String relative(File f) =\> p.relative(f.path, from: support.path);

\}

Rules: no File(...) with a hand-built path anywhere else, and no absolute path in the DB.

### 5.4 External models (use in place)

This is the "model can live anywhere" feature.

**Picking.** Import uses saf\_util's file picker with its persistable-permission option, never file\_picker. We store the returned content:// URI in model\_files.uri and the permission survives restarts. The OS limits how many such permissions an app can hold, which is not a concern for the handful of models we expect.

**Rules for choosing a location.**

| Condition | Choices offered on S8b |
| :-: | :-: |
| Role/runtime is a classifier (tflite), or file smaller than kInPlaceMinBytes (100 MB) | **Copy only.** Small files gain nothing from staying in place |
| File is large, descriptor is seekable | **Copy into Pomcat** or **Use in place** (recommended when free space is short) |
| File is large, descriptor not seekable | **Copy only**, with an explanation |

**Availability** is computed, never stored (schema decision). ExternalFileProbe.check(file) returns one of:

| Result | Test |
| :-: | :-: |
| ok | permission persisted, document exists, size equals size\_bytes |
| permissionLost | hasPersistedPermission is false |
| missing | document does not exist (SD card removed, file deleted) |
| sizeChanged | size differs, the file was replaced |

It runs when S6 opens, in S6a, and before every load. Any result other than ok raises ModelUnavailable, which opens D11 with "Locate the file again" (F15).

**Relink.** The user picks a file, we hash it and compare with the stored sha256. A match updates uri. A mismatch is refused, because it is a different file.

**Opening for inference.** ModelFileResolver calls getFileDescriptorInfo(uri) and, if the descriptor is seekable, hands the runtime the path /proc/self/fd/\<fd\>. The descriptor stays open as long as the model is loaded, and ResolvedFile.release() closes it. Every external load goes through this single class, so the spike result (8.10, spike A) changes one file only.

**Fallback.** If the spike fails for a runtime, "Use in place" is disabled for that runtime through InferenceRegistry (8.3), and the import form offers copy only. No other code changes.

**Sending.** Sending an external model through Nearby requires a readable file source. It is handled in Section 10.

### 5.5 Free space

A small native method pomcat/storage.freeBytes(path) using StatFs (about ten lines of Kotlin) provides the number. No extra plugin.

int requiredWithMargin(int bytes) =\> bytes + max((bytes \* 0.10).round(), 300 \* 1024 \* 1024);

| Operation | Space needed |
| :-: | :-: |
| Download | file size |
| Receive | file size |
| Import, copy | file size (temporarily in staging, then renamed: no second copy remains) |
| Import, in place | none |

The check runs before the operation and again in D7. A failure raises OutOfStorage (D12). A copy that starts from a file the user can then delete saves space afterwards: S8b offers to open the file's folder for deletion, since Pomcat cannot delete a file it did not create.

### 5.6 Photo pipeline

1. S2 puts camera and gallery results in cache/picked/ (through image\_picker). 

2. On "Diagnose", PhotoStore.store(diagnosisId, files) runs in an isolate (Isolate.run) using the image package: decode, apply EXIF orientation, resize so the longest side is at most kPhotoMaxSide = 1024, encode JPEG quality 85, and write img\_\<n\>.jpg. A 256 px thumb\_\<n\>.jpg is written next to it. 

3. Inference always reads the **stored** copy. The decision adapter resizes it again to the model's input size, so kPhotoMaxSide must be at least that size. 

4. Cache files are deleted when the diagnose flow ends (success or abandon), not when the diagnosis starts. 

Decoding a 12 MP photo can use about 50 MB of memory, so photos are processed **one at a time**, never all four together.

### 5.7 Operation orders

**Add a model (all paths)**

1. Insert models (status downloading). 

2. Write the files to staging/\<kind\>/\<model\_id\>/ (download, copy or receive). In-place import skips this step. 

3. Verify SHA-256 (against the expected value for catalog and received models, computed for imports). 

4. Rename the staging folder to models/\<model\_id\>/. 

5. One transaction: insert model\_files, languages, labels, and set status ready. 

**Hashing.** Internal files are hashed in an isolate. An in-place import must hash the SAF stream, which cannot be handed to an isolate as easily. It runs in chunks on the main isolate with a progress bar. For a 3 GB file this may take a minute or more on a cheap phone, so we **measure it** and move it to a background isolate if the UI stutters. It happens once, at import or relink.

**Delete a model.** In one transaction delete the row, then delete the folder for an internal model. An external model has no folder: only the persisted permission is released (releasePersistedPermission), and the user's file is untouched.

**Delete a diagnosis.** Delete the row first (cascade), then photos/\<id\>/.

Failures between steps are repaired by the startup cleanup below.

### 5.8 Startup cleanup

Runs once in the background after the first frame:

1. Empty staging/ except folders of rows with status downloading. 

2. Delete folders in models/ and photos/ with no DB row. 

3. Mark ready internal models whose files are missing or have the wrong size as failed. 

4. Mark running diagnoses as failed, then delete all failed and cancelled diagnoses with their photo folders (rule 3.4). 

5. Purge cache/picked/ entries older than 24 hours. 

External availability is **not** checked here. SD cards may be absent at startup, and S6 checks when needed.

### 5.9 S13 Storage

StorageUsage sums folder sizes when the screen opens (in an isolate): models (internal, per model, plus a separate line "External models (not counted)"), photos and history, database, cache, and free space. Actions: Clear cache, D13 Delete all history.

### 5.10 Android configuration

- android:allowBackup="false" and android:fullBackupContent="false" in the manifest. 

- No storage permission. Permissions: CAMERA and the nearby permissions (Section 10). 

- No model is bundled, so the noCompress entries from the first dependency list are dropped. 

## 6. Preferences

### 6.1 Keys

| Key | Type | Default | Notes |
| :-: | :-: | :-: | :-: |
| first\_run\_completed | bool | false | Router guard |
| report\_language | String (BCP-47) | Device language if it is in languages.json, otherwise en | S7 |
| kb\_seed\_version | int | 0 | Seeder (4.6) |
| device\_name | String | Device model name | Shown to nearby phones, editable in S8c and S9 |

There is no theme key, because the theme always follows the system. Everything else that persists belongs in the database.

### 6.2 Access

@immutable

class Prefs \{

  const Prefs(\{required this.firstRunCompleted, required this.reportLanguage,

               required this.kbSeedVersion, required this.deviceName\});

  final bool firstRunCompleted; final String reportLanguage;

  final int kbSeedVersion; final String deviceName;

  Prefs copyWith(\{...\});

\}


@Riverpod(keepAlive: true)

class PreferencesNotifier extends \_$PreferencesNotifier \{

  @override Prefs build() =\> ref.watch(prefsBackendProvider); // loaded in main() before runApp

  Future\<void\> setReportLanguage(String code) async \{ /\* write, then state = state.copyWith(...) \*/ \}

  // one method per key

\}

The backing store is shared\_preferences (use its cached variant so reads are synchronous after startup; check what the installed version offers). The store is loaded in main() before runApp, so no screen ever shows a loading state for settings. Only PreferencesNotifier touches the raw keys.

## 7. State management

### 7.1 Principles

- **Riverpod with code generation** (riverpod\_annotation, already in the dependency list). 

- ref.watch in build methods, ref.read in callbacks. Never the reverse. 

- Screens contain no business logic. They watch providers and call methods on notifiers. 

- Lists come from **streams** (Drift watch), so they update on their own. 

- Screen-scoped state is autoDispose. The diagnosis controller is keepAlive because S3 and S4 share it and the user can leave the app during a run. 

- Every dependency is a provider, so tests replace it with overrides. 

### 7.2 Provider catalog

| Layer | Provider | Type | Notes |
| :-: | :-: | :-: | :-: |
| Infrastructure | appDatabaseProvider | keepAlive | Opened in main() |
|  | preferencesProvider | Notifier\<Prefs\> | Section 6 |
|  | storageLocatorProvider | keepAlive | Section 5.3 |
|  | safServiceProvider | keepAlive | Wraps saf\_util and saf\_stream |
|  | inferenceRegistryProvider | keepAlive | Section 8.3 |
|  | runtimeManagerProvider | keepAlive | Section 8.6 |
| Repositories | kbRepositoryProvider, modelRepositoryProvider, diagnosisRepositoryProvider | keepAlive | Wrap DAOs and files |
| Data streams | modelsProvider | Stream\<List\<ModelWithFiles\>\> | S6, S8 |
|  | roleAssignmentsProvider | Stream\<Map\<ModelRole, ModelWithFiles\>\> |  |
|  | historyProvider | Stream\<List\<HistoryItem\>\> | S1 |
|  | diagnosisProvider(id) | Stream\<Diagnosis?\> | S4 (completed) |
|  | kbDiseasesProvider | Stream\<List\<KbEntry\>\> | S12 |
|  | catalogProvider | Future\<List\<CatalogModel\>\> | From the asset |
| Derived | missingRolesProvider | Provider\<Set\<ModelRole\>\> | Required roles with no assignment (decision, language) |
|  | languageCoverageProvider(code) | Provider\<Coverage\> | direct, translateReady, translateMissing |
|  | externalAvailabilityProvider(modelId) | autoDispose Future | Runs ExternalFileProbe |
|  | storageUsageProvider | autoDispose Future | S13 |
| Controllers | capturedPhotosProvider | autoDispose Notifier\<List\<Photo\>\> | S2, max 4 |
|  | diagnosisControllerProvider | keepAlive Notifier | 7.4 |
|  | installManagerProvider | keepAlive Notifier | 7.5 |
|  | transferControllerProvider | autoDispose Notifier | Send and receive, Section 10 |
| Navigation | routerProvider | keepAlive | Rebuilds guards from preferencesProvider |

languageCoverageProvider combines the assigned language model's model\_languages, the assigned translation model's targets and the chosen code. It gives S7 its labels (ready, needs a translation model) and D10 its trigger.

### 7.3 Diagnosis events

The pipeline (Section 11) emits a stream of these, and the controller turns them into state:

sealed class DiagnosisEvent \{ const DiagnosisEvent(); \}

class StageStarted      extends DiagnosisEvent \{ final Stage stage; ... \}   // prepare, decide, write, translate

class DecisionReady     extends DiagnosisEvent \{ final String entryId; final Map\<String,double\> probs; ... \}

class ReportDelta       extends DiagnosisEvent \{ final String text; ... \}   // visible text only

class ReportFinished    extends DiagnosisEvent \{ final String text; final String? textEn; ... \}

class PipelineFinished  extends DiagnosisEvent \{ final String diagnosisId; ... \}

Silent text (English generated before translation) is **not** emitted as ReportDelta. It is delivered once in ReportFinished.textEn.

### 7.4 DiagnosisController

sealed class DiagnosisState \{ const DiagnosisState(); \}

class DiagIdle      extends DiagnosisState \{ const DiagIdle(); \}

class DiagRunning   extends DiagnosisState \{

  const DiagRunning(\{required this.id, required this.stage, this.entryId, this.visibleText = ''\});

  final String id; final Stage stage; final String? entryId; final String visibleText;

  bool get isStreaming =\> visibleText.isNotEmpty;       // S3 -\> S4 trigger

\}

class DiagDone      extends DiagnosisState \{ const DiagDone(this.id); final String id; \}

class DiagFailed    extends DiagnosisState \{ const DiagFailed(this.failure); final Failure failure; \}

class DiagCancelled extends DiagnosisState \{ const DiagCancelled(); \}


@Riverpod(keepAlive: true)

class DiagnosisController extends \_$DiagnosisController \{

  CancelToken? \_cancel; StreamSubscription? \_sub;

  @override DiagnosisState build() =\> const DiagIdle();


  Future\<void\> start(List\<Photo\> photos) async \{

    if (state is DiagRunning) return;

    // 1. guard: missingRoles, language coverage -\> throw Failure (UI shows D6, D10)

    // 2. create the diagnoses row (running), store photos

    // 3. \_cancel = CancelToken(); subscribe to pipeline.run(...)

    // 4. map events -\> state

  \}

  Future\<void\> cancel() async \{ \_cancel?.cancel(); /\* delete partial rows + photos \*/ state = const DiagCancelled(); \}

  void reset() =\> state = const DiagIdle();

\}

**Screen coupling.** S3 watches the controller. When isStreaming becomes true it calls context.go('/report/\<id\>'), which builds the stack \[S1, S4\]. S4 for a running id shows visibleText from the controller with a "writing…" indicator, and for a completed id reads diagnosisProvider(id). The Stop button on S4 calls cancel() through D3. Special results (healthy, non-tomato, unknown) are also generated and streamed, so they follow the same path.

**Cancellation and app lifecycle.** If the user leaves the app, the controller keeps running (the OS may kill the process, and startup cleanup handles that). Android may stop a background process during a long generation. A foreground service is **out of scope for v1**, and the limitation is listed in the report.

### 7.5 InstallManager

One notifier holds a map modelId → InstallProgress(stage, bytesDone, bytesTotal, error), so progress survives leaving S8a and appears again in S6. It runs the add-model pipeline of 5.7, starts downloads through background\_downloader (resumable), and is the only place that changes a model's status to downloading or failed. At startup it reconnects to the downloader tasks recorded in download\_task\_id. S8a and S6 show progress through installProgressProvider(modelId).

### 7.6 Errors in the UI

Controllers and notifiers throw or emit Failure values (2.4). One helper maps each to its dialog:

Future\<void\> showFailureDialog(BuildContext c, WidgetRef ref, Failure f) =\> switch (f) \{

  ModelMissing()      =\> showModelsMissingDialog(c, f),      // D6

  ModelUnavailable()  =\> showRelinkDialog(c, ref, f),        // D11

  ModelLoadFailed()   =\> showLoadFailedDialog(c, f),         // D11

  OutOfStorage()      =\> showLowStorageDialog(c, f),         // D12

  ChecksumMismatch() || TransferFailed() =\> showTransferFailedDialog(c, f), // D9

  InvalidImport()     =\> showImportProblemDialog(c, f),      // D8

  Cancelled()         =\> Future.value(),

\};

### 7.7 Testing

Notifiers, repositories and the pipeline have no Flutter or plugin dependencies, so they run in plain flutter test with an in-memory Drift database and fake inference adapters. Section 14 lists the tests.

## 8. Inference layer

### 8.1 Contracts

Three roles, two contract shapes. Language and translation both generate text and differ only in the prompt.

class DecisionRequest \{

  final List\<File\> images;               // stored copies (5.6)

  final List\<DecisionOption\> options;    // id + display name, from the KB

  final String stateText;                // built by DecisionPromptBuilder

\}

class DecisionResult \{ final Map\<String,double\> probabilities; String get topId =\> ...; \}


abstract interface class DecisionInference \{

  Future\<void\> load(ResolvedModel model);

  Future\<DecisionResult\> decide(DecisionRequest r, CancelToken cancel);

  Future\<void\> unload();

\}


class GenerationParams \{ final int maxTokens; final double temperature; final int contextSize; final int threads; \}


abstract interface class TextGenerator \{          // language and translation roles

  Future\<void\> load(ResolvedModel model);

  Stream\<String\> generate(String prompt, GenerationParams p, CancelToken cancel);

  Future\<void\> unload();

\}

If a translation model later turns out to be a sequence-to-sequence network that cannot take a prompt, it gets its own TranslationInference contract. We do not add it before it is needed.

### 8.2 ResolvedModel

The adapters never see the database, URIs or StorageLocator. ModelFileResolver turns a ModelWithFiles into:

class ResolvedModel \{

  final String id; final ModelRole role; final DecisionEngine? engine; final ModelRuntime runtime;

  final Map\<FileKind, ResolvedFile\> files;      // main, projector, labels

  final Set\<String\> languages;

  final List\<ClassLabel\> labels;                // classifier only

\}

class ResolvedFile \{ final String path; final Future\<void\> Function() release; \}

// internal file: path = real path, release = no-op

// external file: path = /proc/self/fd/\<n\>, release = closeFileDescriptor

### 8.3 Registry and engine availability

class InferenceRegistry \{

  bool supports(ModelRole role, ModelRuntime rt, DecisionEngine? engine);

  DecisionInference createDecision(ModelRuntime rt, DecisionEngine engine);

  TextGenerator createText(ModelRuntime rt);

\}

| Role | Engine | Runtime | Adapter | v1 status |
| :-: | :-: | :-: | :-: | :-: |
| decision | imageClassifier | tflite | TfliteClassifierAdapter (tflite\_flutter) | **Planned** for the initial release |
| decision | systemOne | llamaCpp | SystemOneLlamaAdapter | **Blocked**: llama\_cpp\_dart does not support decision models. Needs a native binding (spike B) |
| decision | systemOne | onnx | SystemOneOnnxAdapter | **Candidate**: Laya checkpoints, spike B |
| language | n/a | llamaCpp | LlamaTextAdapter | **Planned** |
| translation | n/a | llamaCpp | LlamaTextAdapter + translation prompt | **Planned** (LLM-based translation model) |

supports() drives the UI. The *Add Model* form (S8b) offers only supported role, engine and runtime combinations, and the catalog marks entries with an unsupported combination as "not available on this version". When the native System One binding is ready, we add an adapter and a registry line, and the form enables the option. No screen changes.

### 8.4 Decision adapters

**System One adapter (when available).** Sends the state text, the images and a single choice question whose options are the KB option list. It reads one probability per option, in the order of the list, and returns them mapped to KB ids. The images of one diagnosis are given **together**.

**Classifier adapter.**

- labels.json (copied from the import, or sent with a received model) carries both the class mapping and the preprocessing, so the preprocessing travels with the model: 

\{

  "labels": \[ \{ "index": 0, "kb\_id": "bacterial\_spot" \}, \{ "index": 1, "kb\_id": "early\_blight" \} \],

  "preprocess": \{ "size": 224, "mean": \[0.485, 0.456, 0.406\], "std": \[0.229, 0.224, 0.225\], "scale": 255.0 \}

\}

- For each photo, in turn: load the stored JPEG, resize to preprocess.size, normalize, run the interpreter. 

- If the output values are not in \[0, 1\] or do not sum to about 1, apply softmax. 

- Average the probability vectors across photos, then map each class index to its KB id. 

- Check at load time that the number of output classes equals the number of labels. A mismatch raises ModelLoadFailed, never a silent mis-mapping. 

- KB ids that appear in no class stay at probability 0. The three special states are normally absent from a classifier's classes, so the classifier engine can **never** return *healthy*, *non-tomato* or *unknown* unless its classes include them. This is a known limit and is stated in the report (a plant outside the classes will still get a disease label). 

### 8.5 Prompt builders

Pure Dart classes with no dependencies, tested with plain unit tests.

DecisionPromptBuilder produces the state text for System One:  
"Photographs of one tomato plant, taken by a farmer, are attached. Decide which of the listed states best describes the plant."  
The options come from KbDao.activeOptions().

ReportPromptBuilder(entry, language)

You are an agricultural assistant for smallholder tomato farmers in Cameroon.

Write a clear report using ONLY the information below. Do not add products, doses

or advice that are not in it. If a piece of information is missing, say so.

Write in \{language\}. Use short sentences and simple words.


DIAGNOSIS: \{display\_name\}

CAUSE: \{cause\}

WHAT THE FARMER SEES: \{manifestations\}

TREATMENT (resources available locally): \{treatment\}

PREVENTION: \{prevention\}


Use exactly these section titles, in this order: What it is, Why it happens,

What you can see, What to do now, How to prevent it.

End with one sentence advising the farmer to ask a local agricultural extension

officer if the problem continues.

For the three special states the builder uses a shorter variant that passes the entry's guidance text (see the questions) and asks for a short message of a few sentences.

TranslationPromptBuilder(textEn, targetLanguage)

Translate the following text into \{targetLanguage\}. Keep the structure and the

section titles. Do not add, remove or change any information. Output only the translation.

**Format.** Reports are light Markdown (titles, short lists). S4 renders them with a Markdown widget. Partial Markdown during streaming is tolerated.

For a pivot run (language not supported), the report prompt uses language = English, and the output is not shown.

### 8.6 ModelRuntimeManager

const kMaxResidentModels = 1;


class ModelRuntimeManager \{

  Future\<Leased\<DecisionInference\>\> acquireDecision();

  Future\<Leased\<TextGenerator\>\> acquireText(ModelRole role);   // language or translation

\}


class Leased\<T\> \{ final T engine; final String modelName; Future\<void\> release(); \}

Behavior of acquire…:

1. Read the assigned model for the role (ModelMissing if none). 

2. If a **different** model is resident and the limit is reached, unload it first. 

3. If the model is external, run ExternalFileProbe (ModelUnavailable if not ok). 

4. Resolve the files, create the adapter through the registry, load(), and map any exception to ModelLoadFailed. 

5. Return a lease. release() unloads the model when the policy requires it, closes file descriptors, and always runs in a finally block. 

An already-loaded model for the same role is reused, so repeated diagnoses do not pay the load time twice if the limit allows it. With kMaxResidentModels = 1 and three roles, a diagnosis loads and unloads three times. The measurement plan (Section 14) decides whether the limit can be raised on 6 GB phones.

### 8.7 Isolates and cancellation

- Each adapter runs its native work off the UI isolate. If an adapter's plugin already runs on its own thread, it is used directly. Otherwise it is wrapped in an isolate that owns the native handle, and the adapter talks to it through SendPort. 

- CancelToken is a small class with isCancelled and cancel(). For generation, the adapter checks it between tokens and stops the native loop. For decision, it checks between photos. 

- Token streams from the isolate are forwarded as a Stream\<String\>, and the pipeline decides what is visible (7.3). 

### 8.8 Generation parameters (starting values, to tune by measurement)

| Parameter | Language (report) | Translation |
| :-: | :-: | :-: |
| temperature | 0.2 (factual, repeatable) | 0.1 |
| maxTokens | 700 | 900 |
| contextSize | 2048 | 2048 |
| threads | min(4, cores − 2) | same |

All values live in one InferenceConfig class, are never read from model metadata, and are recorded in the evaluation report.

### 8.9 Instrumentation

StageTimer wraps each stage with a Stopwatch and feeds decision\_ms, report\_ms, translation\_ms and total\_ms into the diagnosis row. Load time is **included** in each stage's time and also logged separately in debug builds. Peak memory is read through a small native method (Debug.getMemoryInfo, resident set size of the process) sampled during a stage. The exam requires reporting measured model size, memory use and response time, and these hooks produce those numbers without extra work later.

### 8.10 Spikes before building on assumptions

| ID | Question | Pass criterion | If it fails |
| :-: | :-: | :-: | :-: |
| **A** | Can an inference library load a model from /proc/self/fd/\<n\> obtained through SAF? Test with the llama adapter and ONNX Runtime | Model loads and generates, file on an SD card | Disable "Use in place" for that runtime (5.4) |
| **B** | Which System One runtime works on Android: llama.cpp with a native binding, or ONNX Runtime with Laya? | One decision on a phone, returns a probability for each option | Ship with the classifier engine |
| **C** | Does Laya or Laya-Vision give sensible probabilities on tomato leaf photos? | Better than chance on a handful of test images, per class | Choose another model |
| **D** | Does the classifier path (TFLite, preprocessing from labels.json) match the Python result on the same image? | Same top class and probabilities within a small tolerance | Fix preprocessing |
| **E** | Speed and memory of a 2B to 4B quantized language model on a 4 GB phone: load time, tokens per second, peak memory | Report in under about 30 s, no out-of-memory kill | Smaller model, lower maxTokens, or raise the RAM baseline |

I suggest doing D and E first, because they decide whether the minimum viable chain (classifier, language model) is feasible.

I'll extract the actual colors from your logo first, then write the UI system and networking sections.

I'm checking which fonts the Claude app uses and how the Nearby Connections plugin handles file transfers, then I'll write Sections 9 and 10.

Palette and typography are settled, and the networking check changed two earlier assumptions, which I note in the batch. Here is Batch 3.

## 9. UI system

### 9.1 Foundations

- **Material 3** (useMaterial3: true), with an explicit light and dark ColorScheme (9.2). We do not call ColorScheme.fromSeed at runtime and do not use dynamic (wallpaper) colors, so the brand colors never change. 

- themeMode: ThemeMode.system, no manual toggle. 

- surfaceTint is set to transparent, otherwise Material tints raised surfaces pink. 

- No bottom navigation bar. The structure is Home → Settings, as in the navigation map. 

### 9.2 Palette from the logo

I extracted the dominant colors of the logo:

| Logo color | Hex | Use in the logo |
| :-: | :-: | :-: |
| Light flesh | \#F26C53, \#F17A55 | Inside of the tomato |
| Skin red | \#DC3727 | Main body |
| **Rim red** | \#C73126 | Darkest edge |
| Seed cream | \#F6C5A7 | Seeds |

**Primary = **\#C73126**.** Reasons: it is the darkest red of the logo, white text on it has a contrast of **5.39:1** (it passes the WCAG AA threshold of 4.5), and it keeps 5.14:1 on the light surface. The skin red \#DC3727 reaches only 4.55:1, which is too close to the limit. The tonal palettes come from the HCT color space (the one Material 3 uses): primary hue 26.3, chroma 78.6; a sand secondary taken from the seed color; warm-tinted neutrals so the app does not look gray next to the red.

Two colors are **not in the logo**, on purpose:

- **Tertiary green** (\#2A6C1F). A tomato plant is green, and the app needs a positive color for "healthy plant" that cannot be confused with the red brand. 

- **Warning amber** (\#7F5600). Used for "cannot tell". 

**Brand red against error red.** A red brand and a red error color would be easy to mix up. The error color is therefore a **raspberry** (\#AB2A67), clearly different from the brand red. Two usage rules support this: the brand red fills **one main button per screen** (the app bar stays neutral), and an error is never shown by color alone but always with an icon and a sentence.

#### Light scheme

| Role | Hex | Role | Hex |
| :-: | :-: | :-: | :-: |
| primary | \#C73126 | surface | \#FFF8F6 |
| onPrimary | \#FFFFFF | onSurface | \#201A18 |
| primaryContainer | \#FFDAD5 | onSurfaceVariant | \#53433F |
| onPrimaryContainer | \#410001 | outline | \#85736E |
| secondary | \#7D553F | outlineVariant | \#D8C2BC |
| onSecondary | \#FFFFFF | surfaceContainerLowest | \#FFFFFF |
| secondaryContainer | \#FFDBC9 | surfaceContainerLow | \#FEF1ED |
| onSecondaryContainer | \#301404 | surfaceContainer | \#F8EBE8 |
| tertiary | \#2A6C1F | surfaceContainerHigh | \#F3E5E2 |
| onTertiary | \#FFFFFF | surfaceContainerHighest | \#EDE0DC |
| tertiaryContainer | \#ACF597 | inverseSurface | \#362F2D |
| onTertiaryContainer | \#012200 | onInverseSurface | \#FBEEEB |
| error | \#AB2A67 | inversePrimary | \#FFB4A9 |
| onError | \#FFFFFF | shadow / scrim | \#000000 |
| errorContainer | \#FFD9E3 |  |  |
| onErrorContainer | \#3E001F |  |  |

#### Dark scheme

| Role | Hex | Role | Hex |
| :-: | :-: | :-: | :-: |
| primary | \#FFB4A9 | surface | \#181210 |
| onPrimary | \#690002 | onSurface | \#EDE0DC |
| primaryContainer | \#930305 | onSurfaceVariant | \#D8C2BC |
| onPrimaryContainer | \#FFDAD5 | outline | \#A08C87 |
| secondary | \#F0BB9F | outlineVariant | \#53433F |
| onSecondary | \#492815 | surfaceContainerLowest | \#120D0B |
| secondaryContainer | \#623E29 | surfaceContainerLow | \#201A18 |
| onSecondaryContainer | \#FFDBC9 | surfaceContainer | \#251E1C |
| tertiary | \#91D87D | surfaceContainerHigh | \#2F2827 |
| onTertiary | \#013A00 | surfaceContainerHighest | \#3B3331 |
| tertiaryContainer | \#0C5306 | inverseSurface | \#EDE0DC |
| onTertiaryContainer | \#ACF597 | onInverseSurface | \#362F2D |
| error | \#FFB0CB | inversePrimary | \#B6241B |
| onError | \#640036 | shadow / scrim | \#000000 |
| errorContainer | \#8B094E |  |  |
| onErrorContainer | \#FFD9E3 |  |  |

Contrast checks I ran: body text \#201A18 on the light surface 16.4:1, secondary text \#53433F 8.9:1, dark primary on dark surface 10.9:1. The outline \#85736E is 4.3:1, which is fine for borders (non-text needs 3:1) but **must not be used for text**, hint text included.

#### Semantic colors beyond Material roles

PomcatColors is a ThemeExtension for the amber "warning":

| Token | Light | Dark |
| :-: | :-: | :-: |
| warning | \#7F5600 | \#FFBA3E |
| onWarning | \#FFFFFF | \#432C00 |
| warningContainer | \#FFDEAE | \#604100 |
| onWarningContainer | \#281900 | \#FFDEAE |

#### Result colors (S1 list, S4 header)

| Result | Container / content | Icon |
| :-: | :-: | :-: |
| Disease | primaryContainer / onPrimaryContainer | coronavirus\_outlined or bug\_report\_outlined |
| Healthy | tertiaryContainer / onTertiaryContainer | check\_circle\_outline |
| Cannot tell | warningContainer / onWarningContainer | help\_outline |
| Not a tomato plant | surfaceContainerHigh / onSurface | local\_florist\_outlined |
| System error | errorContainer / onErrorContainer | error\_outline |

Each result chip carries its icon and its name, so color is never the only carrier.

// core/ui/theme/app\_theme.dart (shape of the code)

ThemeData buildTheme(ColorScheme scheme, PomcatColors extra) =\> ThemeData(

  useMaterial3: true,

  colorScheme: scheme.copyWith(surfaceTint: Colors.transparent),

  textTheme: buildTextTheme(scheme),

  extensions: \[extra\],

  appBarTheme: AppBarTheme(backgroundColor: scheme.surface, scrolledUnderElevation: 0),

  // component themes: FilledButton, Card, Dialog, BottomSheet, InputDecoration, Chip, SnackBar

);

### 9.3 Typography

**What the Claude app uses.** It sets its interface in **Anthropic Sans** and its long text in **Anthropic Serif**. The app lets the user choose either family for Claude's responses. Both are proprietary, and the open stand-ins suggested for them are Inter and Source Serif 4. We cannot bundle the originals, so Pomcat uses the pair that gives the same feeling:

| Role | Family | License | Used for |
| :-: | :-: | :-: | :-: |
| UI | **Inter** | SIL OFL | App bars, buttons, lists, forms, dialogs |
| Reading and display | **Source Serif 4** | SIL OFL | Reports (S4, S12a), large titles |

This mirrors the Claude split: a plain grotesque for controls and a serif for text people read at length. Both licenses allow bundling. Both must be listed in S11 About & Credits.

**Bundling rules**

- Fonts are **bundled as assets**. We do not use the google\_fonts package at run time, because it downloads fonts over the network. If it is used at all, GoogleFonts.config.allowRuntimeFetching = false. 

- Weights: Inter 400, 500, 600. Source Serif 4: 400, 400 italic, 500, 600. Static files subset to Latin, Latin Extended and the Latin Extended Additional block (pyftsubset) to protect the **30 MB installer budget**. The estimated total is about 1 MB, to be verified at build time. 

- **Language coverage.** The reports will be in languages such as Yoruba (dot-below letters and tone marks), Hausa (ɓ ɗ ƙ) and Swahili. Anthropic's own brand stylesheet switches to plain system fonts for Vietnamese, Hausa and Azerbaijani, which suggests that glyph coverage is a real risk for these scripts. Before locking the subset, test a sample sentence in each target language in both families. Non-Latin scripts (Amharic, Arabic) fall back to the Android system font through fontFamilyFallback. 

**Type scale** (Material roles, sentence case everywhere, no all-caps labels):

| Role | Family | Size / line height | Weight | Used in |
| :-: | :-: | :-: | :-: | :-: |
| displaySmall | Source Serif 4 | 36 / 44 | 500 | Welcome title on S10, empty states |
| headlineMedium | Source Serif 4 | 28 / 36 | 500 | Report title on S4 |
| headlineSmall | Source Serif 4 | 24 / 32 | 500 | Section titles |
| titleLarge | Inter | 22 / 28 | 500 | App bars |
| titleMedium | Inter | 16 / 24 | 600 | List titles |
| titleSmall | Inter | 14 / 20 | 600 | Card headers |
| bodyLarge | Inter | 16 / 24 | 400 | Default text |
| bodyMedium | Inter | 14 / 20 | 400 | Secondary text |
| bodySmall | Inter | 12 / 16 | 400 | Captions, never essential information |
| labelLarge | Inter | 14 / 20 | 500 | Buttons |
| labelMedium, labelSmall | Inter | 12 / 16 and 11 / 16 | 500 | Chips, badges |
| **reportBody** (custom) | Source Serif 4 | 17 / 27 | 400 | Report text |
| **reportHeading** (custom) | Source Serif 4 | 20 / 28 | 600 | Report section titles |

Rules: text follows the system font scale, and every screen must stay usable at **200%**. No text below 12 sp. Report lines are limited to about 70 characters (ConstrainedBox), and the serif gets a slightly larger line height than the sans, as in the table.

### 9.4 Spacing, shape, motion

- **Spacing:** 4 dp grid (4, 8, 12, 16, 24, 32). Screen margin 16 dp. Touch targets at least 48 × 48 dp. 

- **Shape:** Material 3 defaults (8, 12, 16 dp for components, 28 dp for dialogs and sheets). We do not apply a custom radius to everything. 

- **Elevation:** we favor tonal surfaces (surfaceContainer\*) over shadows. 

- **Motion:** Material defaults for transitions. No decorative animation. The report text is appended as it streams, with no per-character animation. Motion respects MediaQuery.disableAnimations. 

- **Photos** are shown in a two-column grid, always with BoxFit.cover and a visible remove button (48 dp). 

### 9.5 Components by screen

| Screen | Main widgets |
| :-: | :-: |
| S1 Home | SliverAppBar.medium with a settings action, list of history cards (Card.filled: thumbnail, result chip, date), FloatingActionButton.extended "New diagnosis", empty state with illustration and one sentence |
| S2 Select | 2-column photo grid, "Add photos" tile, counter "2 of 4", FilledButton "Diagnose" fixed at the bottom |
| S3 Thinking | Vertical stage list (ListTile with state icon: done, active, waiting), LinearProgressIndicator for the active stage, TextButton "Stop" |
| S4 Report | Result chip, reportBody Markdown, "View in English" SegmentedButton, "writing…" indicator while streaming, delete in the app-bar menu |
| S5 Settings | ListTile rows with leading icons |
| S6 Models | Three role slot cards (decision, language, translation) at the top, then the model list with size and location badges ("In Pomcat", "On SD card"), per-model menu |
| S6a Details | Key-value list, checksum with copy, "Locate file again" when unavailable |
| S7 Language | Searchable list, each row with a status line ("Ready", "Needs a translation model") |
| S8, S8a, S8b, S8c | Hub with three large ListTile options; catalog cards with size, role and RAM hint; import form (dropdowns, FilterChip language selection, SegmentedButton "Copy" / "Use in place"); receive screen with a pulsing status |
| S9 Send | List of nearby receivers, then progress card |
| S10 Setup | Stepper-like list of the three roles with "Done" check marks, "Skip for now" |
| S11 About | Credits list (libraries, datasets, models, fonts), group members |
| S12, S12a | Searchable list of diseases, detail page using the report typography |
| S13 Storage | Stacked usage bar (Row of colored segments with legend), action buttons |

### 9.6 Copy and states

- Sentence case, active voice, plain words. A button names what it does and keeps that name along the flow: "Diagnose", "Stop", "Delete". 

- **Errors say what happened and what to do**, without apologizing. Example for D11: "The model file is not available. Insert the SD card or locate the file again." 

- **Empty states invite an action.** S1: "No diagnosis yet. Take a photo of a tomato leaf to start." 

- **Loading:** a linear indicator for operations of known length, an indeterminate one otherwise. Lists never show a blank screen: use a skeleton or a progress indicator. 

- A showFailureDialog helper (7.6) maps every Failure to its dialog, so wording lives in one place. 

### 9.7 Accessibility

- Color contrast as in 9.2. Color is never the only signal. 

- Semantics labels on photos ("Photo 1 of 3"), on result chips and on stage indicators (read by TalkBack when the stage changes). 

- Text scale up to 200%, screen layouts built with flexible widgets, no fixed-height text containers. 

- Streaming text uses a polite live region, so TalkBack does not interrupt itself on every token. 

### 9.8 UI language

Strings are **externalized** with flutter gen-l10n (ARB files), never written inside widgets. The report language is separate from the UI language. See the question at the end.

### 9.9 Icon and splash

The logo file I received is a 256 px JPEG with a white background, which is too small for a launcher icon. We need **a transparent PNG or SVG of at least 1024 px**, or I can redraw the tomato slice as a vector. With that file, flutter\_launcher\_icons generates the adaptive icon (foreground logo, background \#FFF8F6) and flutter\_native\_splash generates the splash screen on the same surface color.

## 10. Model acquisition and BYOM networking

### 10.1 Principles

1. **Network access is allowed in exactly one place:** the catalog downloader. Nearby sharing uses direct phone-to-phone links with no internet, and import is local. 

2. **One registration path.** All three entry paths end in the same ModelRegistrar.register(draft) (steps 3 to 5 of 5.7: verify, move, one DB transaction). Only the way files arrive differs. 

3. **Metadata travels in a stable format.** The sharing manifest and catalog.json use their own snake\_case strings, mapped to the DB enums in one place (ModelWireMapper). 

4. **The user always confirms** before a transfer starts, on both ends. 

### 10.2 Catalog

assets/catalog/catalog.json ships with each app version (AI Orientation, Path 1):

\{

  "version": 1,

  "models": \[

    \{

      "id": "qwen3.5-4b-q4",

      "name": "Qwen3.5 4B (Q4\_K\_M)",

      "role": "language",

      "runtime": "llama\_cpp",

      "languages": \["en", "fr"\],

      "min\_ram\_gb": 4,

      "license": "Apache-2.0",

      "description": "Writes the report. Good balance of quality and size.",

      "files": \[

        \{

          "kind": "main",

          "file\_name": "model-q4\_k\_m.gguf",

          "url": "https://huggingface.co/\<org\>/\<repo\>/resolve/\<commit-hash\>/model-q4\_k\_m.gguf",

          "size\_bytes": 0,

          "sha256": "\<fill in from the file\>"

        \}

      \]

    \}

  \]

\}

Rules:

- **Pin a commit hash** in the URL, not main. A file replaced upstream would break the stored checksum and the instructions in this document. The exact repositories, files and checksums are filled in when the models are chosen. 

- engine is present for decision models, and files may include a projector. 

- **Installed detection** is done by checksum: a catalog entry shows "Installed" when a registered model has a main file with the same SHA-256, whatever its source (a model received from a neighbor counts). catalog\_id is set only for models downloaded from the catalog, which keeps its unique index valid. 

- Entries whose role, engine and runtime are not supported by InferenceRegistry.supports are shown as "Not available in this version". 

### 10.3 Download (path 1)

Uses background\_downloader, which continues when the app is in the background and can resume.

1. **S8a → D7.** D7 shows the size, the free space (with margin, 5.5) and a warning if connectivity\_plus reports mobile data. 

2. InstallManager creates the models row (status downloading) and enqueues one DownloadTask per file, **one after another**: 

   - taskId = "model:\<modelId\>:\<kind\>", baseDirectory: applicationSupport, directory staging/downloads/\<modelId\>, allowPause: true, updates: statusAndProgress. 

3. Progress updates feed installProgressProvider(modelId): bytes done across all files, current file, speed if available. 

4. When a file completes, its SHA-256 is verified in an isolate against catalog.json. A mismatch deletes the file and raises ChecksumMismatch. It is not retried automatically, because it would repeat. 

5. When all files are done: ModelRegistrar.register (rename to models/\<id\>/, transaction, ready). 

6. **Pause, resume, cancel** from S6 and S8a. Cancel deletes the staging folder and the models row. 

7. **App restart or process kill:** at startup InstallManager reads the stored download\_task\_id values and reconnects to the downloader's own records. Interrupted downloads continue from where they stopped, if the server supports ranges. We assume the Hugging Face CDN does, and the spike (10.12) confirms it. 

8. Network errors keep the row in downloading with a "Waiting for network" state and the downloader's retry. After a manual cancel or an unrecoverable error the row becomes failed and S6 offers "Try again". 

### 10.4 Import (path 2)

S8b is a form whose fields depend on the choices above it.

**Step 1: pick the file.** saf\_util file picker. In the same step the app reads the name, the size and the file extension, and suggests a runtime: .gguf → llama\_cpp, .onnx → onnx, .tflite → tflite. The user can correct it.

**Step 2: location.** "Copy into Pomcat" or "Use in place" under the rules of 5.4.

**Step 3: metadata.**

| Field | Shown when | Validation |
| :-: | :-: | :-: |
| Name | always | Not empty. Prefilled from the file name (and from the GGUF header's general.name if we implement the optional reader below) |
| Role | always | decision, language, translation |
| Runtime | always | Must be supported for the role (InferenceRegistry.supports) |
| Decision engine | role = decision | systemOne or imageClassifier, restricted to supported combinations |
| Class labels file | engine = imageClassifier | A labels.json in the format of 8.4. Validated: indices contiguous from 0, every kb\_id exists in the KB, preprocess present, at most one class per KB id |
| Languages | role = language | At least one. Multi-select from languages.json |
| Target languages | role = translation | At least one |
| Projector file | runtime = llama\_cpp and role = decision, optional | A second picked file |

**Step 4: process.** With "Copy": space check (5.5), native copy through saf\_stream.copyToLocalFile into staging/imports/\<id\>/, SHA-256 in an isolate, then register. With "Use in place": persist the permission, read the size, hash the stream (5.7), then register.

**Duplicates.** If the SHA-256 of the main file already exists, the import stops with D8 "This model is already installed as \<name\>".

**Optional enhancement (nice to have):** read the first kilobytes of a .gguf file to prefill the name and architecture. The header format is simple, but it is a feature we cut first if time is short.

### 10.5 Nearby sharing: stack and roles

The nearby\_connections plugin wraps Google's Nearby Connections API for Android. It supports bytes and files, and its documentation says location services must be on, otherwise devices may disconnect more often.

- **Roles.** The **receiver advertises** ("ready to receive") and the **sender discovers**, picks a receiver in S9 and requests the connection. This matches the flows F7 and F8. 

- **Strategy:** P2P\_POINT\_TO\_POINT (one sender, one receiver), which Google's strategy guide describes as the highest-bandwidth option. To confirm during the spike, since the plugin examples use P2P\_STAR. 

- **Service id:** cm.pomcat.share (constant). Both ends must use the same value. 

- **Names:** the advertised name is device\_name from preferences. 

- **Permissions** (via permission\_handler, rationale in D2): location on Android 8 to 11, the Bluetooth scan, advertise and connect permissions on Android 12 and above, and NEARBY\_WIFI\_DEVICES on Android 13 and above. The manifest block from the first dependency list stays, and must be rechecked against the plugin's README for the version installed. The **location switch must also be on**, and D2 has a variant that sends the user to the system setting. 

- **Google Play services are required** by the Nearby Connections API. A phone without them cannot use paths 3. This is why path 2 (import) remains the universal fallback, and S8c shows a message with that suggestion when advertising fails to start. 

### 10.6 Sharing protocol

Control messages are UTF-8 JSON in **bytes payloads**. Files are **file payloads**. Every message has "v": 1 and a "type".

| Message | From → to | Content |
| :-: | :-: | :-: |
| offer | sender → receiver | transfer\_id, app\_version, model (below) |
| accept | receiver → sender | transfer\_id |
| reject | receiver → sender | transfer\_id, reason: user\_declined, already\_installed, no\_space, unsupported\_here, bad\_offer |
| file\_map | sender → receiver | transfer\_id, kind, payload\_id, sent just before each file payload |
| result | receiver → sender | transfer\_id, status: ok or checksum\_mismatch or failed |

model inside the offer:

\{

  "name": "Qwen3.5 4B (Q4\_K\_M)",

  "role": "language",

  "engine": null,

  "runtime": "llama\_cpp",

  "languages": \["en", "fr"\],

  "labels": null,

  "files": \[

    \{ "kind": "main", "file\_name": "model-q4\_k\_m.gguf", "size\_bytes": 2700000000, "sha256": "…" \},

    \{ "kind": "projector", "file\_name": "mmproj.gguf", "size\_bytes": 0, "sha256": "…" \}

  \]

\}

labels embeds the whole labels.json object for classifiers, because it is small, so there is no separate file transfer for it. Wire strings are system\_one / image\_classifier, llama\_cpp / onnx / tflite, decision / language / translation, main / projector, and ModelWireMapper converts them. A receiver that meets an unknown value rejects with unsupported\_here.

**Sequence**

Receiver (S8c)                         Sender (S9)

 startAdvertising ───────────────────► startDiscovery, list shown

                                        user picks receiver, requestConnection

 onConnectionInitiated ◄──────────────► onConnectionInitiated

 both screens show the same 4-digit code; both users tap "Match"

 acceptConnection                        acceptConnection

                          ◄──── offer ────

 D14 "Receive \<name\> (size) from \<device\>?"  + pre-checks

                          ──── accept ───►   (or reject + reason, then disconnect)

                          ◄── file\_map + file payload (per file, in order) ──

 progress ◄────────────────────────────►  progress

 copy, hash, register

                          ──── result ───►   sender shows "Sent"

The 4-digit code is the authentication token that Nearby computes for the connection. It lets both users confirm they are connected to each other and not to a stranger's phone in the same room. The plugin exposes this value in ConnectionInfo. Confirm the exact field name at implementation.

### 10.7 Receiving pipeline

The plugin stores an incoming file in the Downloads folder under .nearby/, with a generic name, and the app must move it and rename it. A convenience method copies the file to a chosen location and deletes the original. The bytes and the file payload can arrive in any order, so the file is only treated as complete when both the name message and the file are in. Consequences for the design:

1. **Pre-checks before **accept**:** 

   - InferenceRegistry.supports(role, runtime, engine), otherwise unsupported\_here. 

   - findByChecksum(main.sha256), otherwise already\_installed. 

   - Free space for the **whole offer** (see below), otherwise no\_space (D12). 

   - Sanity limits on the manifest: at most 3 files, sizes positive and under 16 GB, strings under 200 characters. 

2. For each file payload, wait for both the file\_map message and the payload's SUCCESS update. 

3. copyFileAndDeleteOriginal(uri, staging/incoming/\<transferId\>/\<kind\>.\<ext\>). The destination name is **built by us** from the file kind and a whitelisted extension (.gguf, .onnx, .tflite), never from the name the sender gave. 

4. Verify size and SHA-256 against the offer (in an isolate). A mismatch deletes everything and sends result: checksum\_mismatch (D9). 

5. ModelRegistrar.register with source = received, origin\_peer = sender's device name, always **internal**. 

6. Send result: ok. 

**Space requirement.** While the plugin's file sits in Downloads/.nearby/ and our copy is being made, both exist at once. A receiving phone therefore needs **about twice the model size** plus the margin, not once. This corrects the table in 5.5. If the double requirement proves too heavy on cheap phones, a small native File.renameTo replaces the copy. Both locations are on the same internal volume, so the move is instant. That is a cheap optimization we keep in reserve.

### 10.8 Sending pipeline

1. S6 menu → "Share" → S9. Pre-conditions: model ready, and for an external model ExternalFileProbe returns ok. 

2. Build the offer from the DB (ModelWireMapper, with labels.json embedded if present). 

3. **Internal model:** Nearby().sendFilePayload(endpointId, path) directly on the file in models/\<id\>/. The plugin sends a file payload from a file path. 

4. **External model (SD card, other folder):** the plugin has no way to send from a content URI. v1 **copies the file into **staging/outgoing/\<transferId\>/ first (space check, progress shown as "Preparing"), sends it, then deletes the copy. If spike G shows that the /proc/self/fd/\<n\> path works with sendFilePayload, the copy is skipped. 

5. Send the files one at a time, each preceded by its file\_map message. 

6. Wait for result. Show "Sent" only after ok. 

The sender never loads a model that is being sent, and a model that is being sent **cannot be deleted** (same lock as a loaded model, 2.5).

### 10.9 TransferController

sealed class TransferState \{ const TransferState(); \}

class TIdle           extends TransferState \{\}

class TWaitingForPeer extends TransferState \{\}                       // advertising or discovering

class TPeers          extends TransferState \{ final List\<Peer\> peers; \}   // sender only

class TConfirmCode    extends TransferState \{ final String code; final String peerName; \}

class TOffered        extends TransferState \{ final IncomingOffer offer; \}  // receiver, D14

class TPreparing      extends TransferState \{ final double? progress; \}     // external copy / verification

class TTransferring   extends TransferState \{ final int done; final int total; final String fileKind; \}

class TVerifying      extends TransferState \{\}

class TDone           extends TransferState \{ final String modelId; \}

class TFailed         extends TransferState \{ final Failure failure; \}

- **S8c** (receiver) and **S9** (sender) watch the same provider and show the state with the same layout: header, one status line, progress bar, "Cancel". 

- **Timeout:** no progress update for 60 seconds raises TransferFailed (D9). 

- **Cancel / disconnect** by either side: the sender stops sending, the receiver deletes staging/incoming/\<transferId\>/, and both screens return to idle. 

- Only one transfer at a time, in either direction. 

- Starting advertising or discovery is **tied to the screen**: leaving S8c or S9 always stops it (stopAdvertising, stopDiscovery, disconnectFromEndpoint), so the phone is not left visible. 

### 10.10 Security and robustness

- **Peer confirmation:** the code match plus an explicit accept on the receiver. Nothing is written to the model registry before the checksum matches. 

- **Untrusted input:** the manifest is validated (limits above), file names and paths from the peer are never used, and the declared size must match the bytes received. 

- **Model files are data parsed by native code.** A damaged or malicious file could trigger a bug in a parser such as llama.cpp's. The checksum only proves the file was not changed in transit, not that it is safe (AI Orientation 7.8). Mitigations: user confirmation, accepting models only from people the user chooses, and keeping the inference libraries up to date. 

- **No cloud, no account, no tracking.** The app does not send anything to a server. Downloads fetch files and send only the request. 

### 10.11 Offline guard

To make the offline claim easy to prove in the exam:

- Only files under lib/data/network/ may import an HTTP-capable package (background\_downloader, dart:io's HttpClient, http, dio). A unit test scans lib/ for such imports elsewhere and fails the build. 

- A debug-only "Offline check" in S11 lists which features need the network (only "Download from catalog"). 

- The demo script uses airplane mode and the screen recording required by the exam shows it. 

### 10.12 Additional spikes

| ID | Question | Pass criterion | If it fails |
| :-: | :-: | :-: | :-: |
| **F** | Does a 2 GB or larger file transfer reliably through the plugin between two real phones, including an Android 8 phone and a recent one? What speed, and does the app survive in memory? | Completes, checksum matches, speed reported | Lower the supported model size for sharing, or recommend the SD-card path |
| **G** | Can sendFilePayload read from /proc/self/fd/\<n\> of an SAF document? | Transfer works from an SD-card file with no copy | Keep the staging copy |
| **H** | How does the app behave on a phone without Google Play services? | A clear message, no crash | Message and fallback to import |
| **I** | Does the Hugging Face CDN allow resuming a download after a pause or process kill? | Resumes from the stored offset | Re-download, and warn about the size in D7 |


Two findings before the batch:

- flutter\_markdown has been discontinued. Foresight Mobile maintains flutter\_markdown\_plus, its continuation, so the report renderer in Section 13 uses that package. 

- A third-party package page claims that a recent Flutter release deprecates package:flutter/material.dart in favor of a separate package. I could not confirm this in Flutter's own release notes. Check the notes of the Flutter version you install, because it would change imports across the project. 

## 11. Feature implementation

Each feature lists its entry points, the steps to implement, the edge cases and an acceptance test. Section references point to the batches above.

### 11.1 Bootstrap and first run

**Steps**

1. main(): WidgetsFlutterBinding.ensureInitialized(), load preferences, open AppDatabase (4.5), build StorageLocator, run KbSeeder (4.6), then runApp(ProviderScope(overrides: \[...\])) with these objects injected. 

2. After the first frame, start StartupCleanup (5.8) without awaiting it, and call ImagePicker().retrieveLostData() (see 11.2). 

3. routerProvider redirects to /setup while first\_run\_completed is false (3.6). 

4. S10 lists the three roles. "Done" and "Skip for now" both set the flag. The flag also becomes true automatically when missingRolesProvider is empty. 

**Edge cases.** The seeder runs inside one transaction, so a crash leaves the old KB intact. A database that fails to open (corruption) shows a plain error screen with "Delete app data and restart", never a blank screen.

**Accepts when:** a fresh install opens S10, the KB has all entries, and a second launch skips both seeding and setup.

### 11.2 Photo selection (S2)

**Steps**

1. capturedPhotosProvider holds at most 4 entries (kMaxPhotos = 4). "Add photos" opens D1 (camera, gallery). 

2. **Camera** uses image\_picker with ImageSource.camera. This opens the system camera app, so **Pomcat does not declare the **CAMERA** permission** and needs no camera permission dialog. D2 therefore only concerns the nearby permissions. 

3. **Gallery** uses pickMultiImage(limit: remaining). 

4. Each selection is copied by the picker into cache/picked/. S2 shows the photo with a remove button. 

5. "Diagnose" is enabled with 1 to 4 photos. 

**Edge cases.** On low-memory phones Android may kill the app while the camera app is open. retrieveLostData() at startup restores the photo, and the app returns to S2. Selecting more than the allowed number shows a short message and keeps the first ones.

**Accepts when:** a fifth photo cannot be added, removal works, and a photo taken just before a forced app kill is recovered.

### 11.3 The diagnosis pipeline (S3, S4)

This is the core feature. DiagnosisController.start() does the guards and the setup, then DiagnosisPipeline.run() produces the events of 7.3.

**Guards in **start()** (before creating anything)**

1. missingRolesProvider not empty → ModelMissing (D6). 

2. languageCoverageProvider(reportLanguage) is translateMissing → D10. "Report in English this once" re-calls start(..., languageOverride: 'en'). 

3. Another diagnosis is running → return. 

**Setup**  
4. Create the diagnoses row with status running, the language, and the **model name snapshots** of the three assigned models.  
5. PhotoStore.store(...) (5.6), one photo at a time, then insert diagnosis\_images.

run()

Stream\<DiagnosisEvent\> run(DiagnosisJob job) async\* \{

  final timer = StageTimer();


  // 1. Prepare

  yield StageStarted(Stage.prepare);

  final options = await kb.activeOptions();                       // ordered, ids + names

  final request = DecisionRequest(

    images: job.storedImages, options: options,

    stateText: DecisionPromptBuilder.build(options));


  // 2. Decide

  yield StageStarted(Stage.decide);

  final dLease = await runtime.acquireDecision();

  final DecisionResult decision;

  try \{

    decision = await timer.time(Stage.decide, () =\> dLease.engine.decide(request, job.cancel));

  \} finally \{ await dLease.release(); \}

  job.cancel.throwIfCancelled();


  final entry = await kb.getEntry(decision.topId);                 // disease or special state

  await diagnoses.saveDecision(job.id, entry.id, decision.probabilities, timer.ms(Stage.decide));

  yield DecisionReady(entry.id, decision.probabilities);


  // 3. Write (+ optional translate)

  final direct = coverage.isDirect(job.language);                  // 'en' always counts as direct

  final writeLang = direct ? job.language : 'en';

  final prompt = ReportPromptBuilder.build(entry, writeLang);


  yield StageStarted(Stage.write);

  final wLease = await runtime.acquireText(ModelRole.language);

  final buffer = StringBuffer();

  try \{

    await for (final chunk in wLease.engine.generate(prompt, params.report, job.cancel)) \{

      buffer.write(chunk);

      if (direct) yield ReportDelta(chunk);                        // visible only on the direct path

    \}

  \} finally \{ await wLease.release(); \}

  timer.stop(Stage.write);


  String finalText = buffer.toString();

  String? textEn;


  if (!direct) \{

    textEn = finalText;

    yield StageStarted(Stage.translate);

    final tLease = await runtime.acquireText(ModelRole.translation);

    final out = StringBuffer();

    try \{

      await for (final chunk in tLease.engine.generate(

          TranslationPromptBuilder.build(textEn, job.language), params.translation, job.cancel)) \{

        out.write(chunk);

        yield ReportDelta(chunk);

      \}

    \} finally \{ await tLease.release(); \}

    timer.stop(Stage.translate);

    finalText = out.toString();

  \}


  await diagnoses.complete(job.id, text: finalText, textEn: textEn, translated: !direct, timings: timer.all);

  yield ReportFinished(finalText, textEn);

  yield PipelineFinished(job.id);

\}

**Rules**

- **Silent text.** On the pivot path the English text is held back and delivered once in ReportFinished.textEn. The farmer only sees the translated stream. 

- **English is always direct.** Every language model is assumed to write English, so en never triggers translation. 

- **The special states** go through the same code. ReportPromptBuilder switches to the short variant when entry.kind != disease (8.5). 

- **One model resident.** Each Leased is released in finally before the next stage loads (2.5). 

- **Cancellation.** job.cancel is checked between stages and inside the adapters. On cancel the controller calls DiagnosisRepository.delete(id) (row and photo folder) and sets DiagCancelled (3.4). 

- **Errors.** Any exception is mapped to a Failure, the row is marked failed, then deleted by the same rule, and the controller sets DiagFailed. In debug builds the technical message is logged. 

- **A report cut by **maxTokens**.** If the adapter reports that generation stopped because of the token limit, the pipeline appends nothing, but the diagnosis is saved with a flag in the debug log, so the limit can be raised after measurement. 

- **Sanity limit.** Report text is saved only if non-empty. An empty generation raises ModelLoadFailed("empty output"). 

**S3 and S4 behavior**

- S3 shows the stage list from StageStarted events: *Preparing*, *Deciding*, *Writing* and *Translating* (the last two only when relevant). 

- When visibleText first becomes non-empty, S3 calls context.go('/report/\<id\>'). 

- S4 for a running id shows the controller's text, a "writing…" indicator and a "Stop" action (D3). 

- When the state becomes DiagDone, S4 switches to the saved row and the indicator disappears. 

**Accepts when:** (a) with fake adapters and a supported language, events arrive in the order prepare, decide, write, finished, and the row has all timings; (b) with an unsupported language, the translation stage runs and report\_text\_en is filled; (c) cancel at each stage leaves no row, no photo folder and no resident model; (d) with a real model on a phone, the first words appear on S4 after the decision, without waiting for the end.

### 11.4 History (S1)

1. historyProvider streams completed diagnoses, newest first, joined with the thumbnail of position 0. 

2. A history card shows the thumbnail, the result chip (9.2), the date and the language. Tapping opens /report/\<id\>. 

3. Delete from the card menu and from S4 through D4: row first, then the photo folder (5.7). 

4. Empty state as in 9.6. 

**Accepts when:** a new diagnosis appears at the top without a manual refresh, and deleting one removes its folder.

### 11.5 Report language (S7)

1. Source of the list: the bundled assets/languages.json (code, English name, native name). Initial content to confirm: en, fr, wes (Cameroonian Pidgin), sw, yo, ha, ig, am, zu, ar. 

2. languageCoverageProvider(code) returns direct if code == 'en' or the assigned language model lists it, translateReady if the assigned translation model lists it as a target, translateMissing otherwise. 

3. Each row shows its status line from that value. Selecting a translateMissing language is allowed but opens D10 right away ("Get a translation model", "Keep anyway"). 

4. The choice is saved in preferences. 

**Accepts when:** changing the assigned models updates the status lines immediately.

### 11.6 Model management (S6, S6a)

1. **Slots.** Three cards, each showing the assigned model name or "Not set". Tapping opens a bottom sheet of the registered models of that role (modelsByRole), and choosing one calls ModelRepository.assign(role, id). 

2. **List.** All registered models with size and a location badge. External models run externalAvailabilityProvider and show "Unavailable" with the reason when not ok. 

3. **Details (S6a).** Metadata, files with checksum, location, which role it is assigned to, "Locate file again" for external models (F15) and "Share". 

4. **Delete (F12, D5).** Blocked with a snackbar if the model is loaded or being sent. An internal model is removed from the DB and disk, an external one only releases the persisted permission. 

5. **Assignment rules.** A model of the wrong role cannot be assigned. Deleting an assigned model empties its slot (the foreign key cascade). 

6. **Status filter.** downloading rows show progress, failed rows show "Try again" and "Remove". 

**Accepts when:** removing an SD card turns the model's badge to "Unavailable" without a crash, and reinserting it makes the badge disappear after the next refresh.

### 11.7 Catalog download, import, sharing

Implemented as specified in Section 10:

| Feature | Entry class | Final step |
| :-: | :-: | :-: |
| Download (10.3) | InstallManager.download(CatalogModel) | ModelRegistrar.register |
| Import (10.4) | InstallManager.importLocal(ImportRequest) | ModelRegistrar.register |
| Receive (10.7) | TransferService.receive(IncomingOffer) | ModelRegistrar.register |
| Send (10.8) | TransferService.send(Model, Peer) | none |

ModelRegistrar.register(draft) is the only code that moves staging files to models/\<id\>/ and writes the registry rows (5.7). Having one implementation is what lets us test all three paths with the same assertions.

### 11.8 Disease guide (S12, S12a)

1. kbDiseasesProvider lists active entries of kind disease, with search over the display name. 

2. S12a shows the four fields with reportBody typography and the sources line. It reads only the KB, so it works with no model installed. 

### 11.9 Storage (S13)

storageUsageProvider sums folders in an isolate (5.9). "Clear cache" deletes cache/picked/ and cache/preprocessed/. "Delete all history" opens D13, then calls DiagnosesDao.deleteAll() and removes every folder in photos/.

### 11.10 About and credits (S11)

Static screen built from assets/credits.json: group names, course, libraries (name, license), datasets (name, source, license), models offered by the catalog (with license), fonts. The exam requires crediting every library, dataset and model. A test checks that every direct dependency in pubspec.yaml has an entry in credits.json.

### 11.11 Permissions

| Permission | When requested | Where |
| :-: | :-: | :-: |
| Nearby set (13.4) | First time S8c or S9 opens | D2 |
| Location service on | S8c, S9 | D2 variant |
| Persisted SAF access | At import with "Use in place" | System picker |
| Camera | Never (system camera app) | n/a |

A refusal never blocks the rest of the app. S8c and S9 explain what is missing and offer "Open settings".

## 12. Code structure

### 12.1 Folder layout

pomcat/

├── lib/

│   ├── main.dart

│   ├── app/

│   │   ├── app.dart                    MaterialApp.router, themes, l10n

│   │   ├── router.dart                 GoRouter, guards (3.6)

│   │   └── bootstrap.dart              startup sequence (2.6)

│   ├── core/

│   │   ├── failures.dart               sealed Failure (2.4)

│   │   ├── cancel\_token.dart

│   │   ├── constants.dart              kMaxPhotos, kPhotoMaxSide, kInPlaceMinBytes, ...

│   │   ├── utils/                      hashing.dart, formatters.dart, isolate\_helpers.dart

│   │   └── ui/

│   │       ├── theme/                  color\_schemes.dart, pomcat\_colors.dart, text\_theme.dart, app\_theme.dart

│   │       └── widgets/                result\_chip.dart, role\_slot\_card.dart, size\_text.dart, ...

│   ├── domain/                         no Flutter UI, no Drift, no plugins

│   │   ├── entities/                   enums.dart, model.dart, model\_file.dart, kb\_entry.dart, diagnosis.dart, catalog\_model.dart, language.dart

│   │   ├── repositories/               kb\_repository.dart, model\_repository.dart, diagnosis\_repository.dart (abstract)

│   │   ├── inference/                  contracts.dart, resolved\_model.dart, inference\_registry.dart,

│   │   │                               runtime\_manager.dart, inference\_config.dart

│   │   ├── prompts/                    decision\_prompt\_builder.dart, report\_prompt\_builder.dart, translation\_prompt\_builder.dart

│   │   └── services/                   diagnosis\_pipeline.dart, model\_registrar.dart, language\_coverage.dart,

│   │                                   install\_manager.dart, transfer\_service.dart, stage\_timer.dart

│   ├── data/

│   │   ├── db/                         app\_database.dart, tables/, daos/, converters.dart, kb\_seeder.dart

│   │   ├── repositories/               \*\_repository\_impl.dart (DAOs + files)

│   │   ├── storage/                    storage\_locator.dart, photo\_store.dart, startup\_cleanup.dart, storage\_stats.dart,

│   │   │                               external\_file\_probe.dart, model\_file\_resolver.dart

│   │   ├── saf/                        saf\_service.dart                (saf\_util, saf\_stream)

│   │   ├── prefs/                      preferences\_backend.dart

│   │   ├── assets/                     kb\_source.dart, catalog\_source.dart, languages\_source.dart, credits\_source.dart

│   │   ├── network/                    catalog\_downloader.dart         ← the only file allowed to import an HTTP-capable package

│   │   ├── nearby/                     nearby\_service.dart, wire\_protocol.dart, wire\_mapper.dart

│   │   └── inference/adapters/         tflite\_classifier\_adapter.dart, llama\_text\_adapter.dart,

│   │                                   system\_one\_llama\_adapter.dart, system\_one\_onnx\_adapter.dart (stubs until spike B)

│   ├── providers/                      composition root (riverpod\_generator): infra\_providers.dart, repo\_providers.dart,

│   │                                   stream\_providers.dart, derived\_providers.dart, controllers/\*.dart

│   ├── features/                       presentation only, imports providers/, domain/entities, core/

│   │   ├── home/            home\_screen.dart, widgets/history\_card.dart

│   │   ├── diagnose/        select\_screen.dart, thinking\_screen.dart, report\_screen.dart, dialogs/

│   │   ├── models/          models\_screen.dart, model\_details\_screen.dart, add\_model\_screen.dart,

│   │   │                    catalog\_screen.dart, import\_screen.dart, receive\_screen.dart, send\_screen.dart, dialogs/

│   │   ├── settings/        settings\_screen.dart, language\_screen.dart, storage\_screen.dart, about\_screen.dart

│   │   ├── setup/           setup\_screen.dart

│   │   └── guide/           guide\_screen.dart, disease\_detail\_screen.dart

│   └── l10n/                app\_en.arb

├── assets/

│   ├── kb/kb.json

│   ├── catalog/catalog.json

│   ├── languages.json

│   ├── credits.json

│   ├── fonts/               Inter-\*.ttf, SourceSerif4-\*.ttf (subsetted)

│   └── branding/            logo files

├── android/app/src/main/kotlin/…/StorageChannel.kt      freeBytes, memory sampling, optional native move

├── ml/                       training and export scripts (exam: data and preparation scripts)

│   ├── README.md             data sources, licenses, splits

│   ├── train\_classifier.ipynb

│   ├── export\_labels.py      writes labels.json (8.4)

│   └── eval/                 evaluation notebooks, confusion matrix, calibration

├── tools/                    subset\_fonts.sh, make\_catalog\_checksums.py, check\_credits.dart

├── test/                     unit, DAO and widget tests (14.1)

├── integration\_test/         on-device tests

├── l10n.yaml

├── pubspec.yaml

└── README.md

### 12.2 Dependency rules (checked by a test)

| From | May import | Must not import |
| :-: | :-: | :-: |
| features/ | providers/, domain/entities, core/ | data/, domain/services directly |
| providers/ | everything (composition root) | n/a |
| domain/ | core/, Dart core libraries | package:flutter/ widgets, drift, any plugin, dart:ui |
| data/ | domain/, core/, plugins | features/, providers/ |
| data/network/ | HTTP-capable packages | n/a (only place that may) |

test/architecture\_test.dart scans the import lines of lib/ against this table and fails on a violation, the same way as the offline guard of 10.11. It is cheap, and it gives an objective answer if the lecturer asks how the layers are enforced.

### 12.3 Conventions

- Files snake\_case.dart. One main class per file, named after the file. 

- Riverpod providers are written with @riverpod and generated into \*.g.dart (committed or not, but consistently). Run dart run build\_runner build --delete-conflicting-outputs after changes. Drift also generates code the same way. 

- Entities are immutable (final fields, copyWith). Sealed classes for states and failures. 

- No print. A small logger wrapper writes to debugPrint in debug and nothing in release. 

- Public APIs of services and repositories carry short doc comments. This helps the viva: each member must be able to explain the code they wrote. 

- UI strings only from AppLocalizations (9.8). 

- Constants in core/constants.dart, tunables for inference in InferenceConfig (8.8). 

## 13. Dependencies and build

### 13.1 Packages

| Purpose | Package |
| :-: | :-: |
| State | flutter\_riverpod, riverpod\_annotation (+ dev: riverpod\_generator, custom\_lint, riverpod\_lint, build\_runner) |
| Navigation | go\_router |
| Database | drift, drift\_flutter (+ dev: drift\_dev) |
| Files and paths | path\_provider, path, saf\_util, saf\_stream |
| Preferences | shared\_preferences |
| Images | image\_picker, image |
| Hashing, ids | crypto, uuid |
| Download | background\_downloader, connectivity\_plus |
| Sharing | nearby\_connections, permission\_handler |
| Inference | tflite\_flutter (classifier), one llama.cpp binding for the text adapter, see below. ONNX Runtime package only if spike B selects it |
| Report rendering | flutter\_markdown\_plus |
| Localization | flutter\_localizations (SDK), intl |
| Device info | device\_info\_plus (default device\_name) |
| Dev tooling | flutter\_launcher\_icons, flutter\_native\_splash, mocktail, integration\_test (SDK) |

**llama.cpp binding.** The first dependency list suggested llama\_cpp\_dart. Two other packages are worth including in spike E: llamadart, which runs GGUF models through llama.cpp on Android and offline once the model is on the device, with streaming completions and multimodal GGUF projectors, and llm\_llamacpp, which advertises isolate-based inference that does not block the UI. The adapter hides the choice behind TextGenerator, so pick the one that passes spike E (load time, tokens per second, stability) and loading from the paths we produce. None of them supports decision models (8.3).

**Removed from the first list:** file\_picker (replaced by the SAF packages), camera (system camera app instead), share\_plus (not used in v1), dio (the downloader covers all network use), flutter\_gemma and llama\_cpp\_dart as the only option.

### 13.2 Commands (replace the earlier list)

flutter create --org cm.pomcat --platforms=android --project-name pomcat pomcat

cd pomcat


\# state, navigation

flutter pub add flutter\_riverpod riverpod\_annotation go\_router

flutter pub add --dev riverpod\_generator build\_runner custom\_lint riverpod\_lint


\# database, storage, preferences

flutter pub add drift drift\_flutter path\_provider path shared\_preferences saf\_util saf\_stream

flutter pub add --dev drift\_dev


\# images, hashing, ids

flutter pub add image\_picker image crypto uuid


\# acquisition and sharing

flutter pub add background\_downloader connectivity\_plus nearby\_connections permission\_handler


\# inference (pick the llama binding after spike E)

flutter pub add tflite\_flutter

flutter pub add llamadart            \# or: llama\_cpp\_dart


\# UI, l10n, device

flutter pub add flutter\_markdown\_plus intl device\_info\_plus

flutter pub add flutter\_localizations --sdk=flutter


\# dev tooling

flutter pub add --dev flutter\_launcher\_icons flutter\_native\_splash mocktail

flutter pub add --dev integration\_test --sdk=flutter


flutter pub get

dart run build\_runner build --delete-conflicting-outputs

dart run flutter\_launcher\_icons

dart run flutter\_native\_splash:create

Run flutter pub outdated and read each package's Android notes before locking versions. Some of these packages have native build requirements that change between releases.

### 13.3 pubspec.yaml essentials

flutter:

  uses-material-design: true

  generate: true                       \# gen-l10n

  assets:

    - assets/kb/

    - assets/catalog/

    - assets/languages.json

    - assets/credits.json

    - assets/branding/

  fonts:

    - family: Inter

      fonts:

        - asset: assets/fonts/Inter-Regular.ttf

        - asset: assets/fonts/Inter-Medium.ttf

          weight: 500

        - asset: assets/fonts/Inter-SemiBold.ttf

          weight: 600

    - family: SourceSerif4

      fonts:

        - asset: assets/fonts/SourceSerif4-Regular.ttf

        - asset: assets/fonts/SourceSerif4-Italic.ttf

          style: italic

        - asset: assets/fonts/SourceSerif4-Medium.ttf

          weight: 500

        - asset: assets/fonts/SourceSerif4-SemiBold.ttf

          weight: 600

l10n.yaml: arb-dir: lib/l10n, template-arb-file: app\_en.arb, output-localization-file: app\_localizations.dart.

### 13.4 Android configuration

android/app/build.gradle(.kts)

android \{

    defaultConfig \{

        minSdk = 26                              // Android 8.0

        ndk \{ abiFilters += listOf("arm64-v8a") \} // baseline device (1.3); drops 32-bit phones

    \}

    buildTypes \{

        release \{

            isMinifyEnabled = true

            isShrinkResources = true

        \}

    \}

\}

AndroidManifest.xml

- android:allowBackup="false", android:fullBackupContent="false", cleartext traffic off. 

- Permissions: INTERNET, ACCESS\_NETWORK\_STATE, and the Nearby set from the first dependency list **without **CAMERA. Check them against the Nearby plugin's README for the installed version. 

- image\_picker may need a \<queries\> entry for the camera intent on Android 11 and above. Check its README. 

**Installer size.** The 30 MB budget will be driven by native libraries (Flutter engine, llama.cpp, TFLite, and ONNX Runtime if spike B selects it). I do not trust a size estimate here, so measure early.

flutter build apk --release --target-platform android-arm64 --analyze-size

Track the result at the end of milestones M1 and M3. If the budget is exceeded, the options are: an App Bundle for distribution (the exam still needs the APK), dropping the ONNX runtime, or relaxing the budget with justification in the report. The noCompress entries from the first dependency list are not needed.

## 14. Testing, measurement and roadmap

### 14.1 Automated tests

| Level | What | Tools |
| :-: | :-: | :-: |
| Unit | Prompt builders (exact strings for a sample entry), ModelWireMapper (round trip, unknown values), labels validation, softmax and photo averaging, requiredWithMargin, language coverage truth table, StorageLocator.resolve rejecting .., StageTimer | flutter test |
| Data | Drift in memory: CHECK constraints (engine, storage), cascades, role assignment rules, KB seeding (upsert, retire), activeOptions order, startup cleanup with a temporary directory | flutter test |
| Pipeline | Fake adapters: direct path, pivot path with silent English, special states, cancel at each stage, failure at each stage, missing role, event order, timings written | flutter test + mocktail |
| Controllers | DiagnosisController state mapping, InstallManager progress and cancel, TransferController transitions | flutter test |
| Widget | S2 limit of 4 photos, S7 status lines, D6 and D10 triggers, S6 unavailable external model, result chips with icons | flutter test |
| Architecture | Import rules (12.2), offline guard (10.11), credits cover dependencies (11.10) | flutter test |
| On device | A full diagnosis with a tiny model, import with copy, import in place from an SD card, an interrupted download, a transfer between two phones | integration\_test + manual |

**Development models.** For pipeline and UI work, a very small GGUF (for example a 135M-parameter model) is enough to test streaming and cancellation. It is not used in any evaluation.

### 14.2 Measurement protocol (exam: model size, memory, response time)

| Metric | How | Report |
| :-: | :-: | :-: |
| Installer size | --analyze-size output | APK size and breakdown |
| Model size | Files on disk (model\_files.size\_bytes) | Per model and total |
| Response time | StageTimer values saved in diagnoses | Median and 90th percentile over at least 30 diagnoses, per stage, cold (just launched, model not cached) and warm, with and without translation |
| Time to first words | report\_ms start to first ReportDelta | Median |
| Memory | Peak resident memory per stage via the native sampler, cross-checked with adb shell dumpsys meminfo \<package\> | Peak per stage and overall |
| Battery | Percentage drop over 20 consecutive diagnoses from the same charge level, same brightness, airplane mode | Per diagnosis |
| Storage | S13 breakdown after a full installation | Total |

**Conditions.** At least two phones: one low-end (about 4 GB, Android 8 to 10) and one mid-range (6 to 8 GB, recent Android). Airplane mode for every run. Same photos for every run. Record device model, Android version, RAM, the model files and the InferenceConfig values.

### 14.3 Evaluation of the AI

**Decision model**

- **Data.** Split the dataset into train, validation and test before any tuning (earlier discussion). PlantVillage contains several images per leaf, so a random file split can leak near-duplicates into the test set. Split by leaf or source where the dataset allows it, and state the limit in the report if it does not. 

- **Metrics.** Accuracy, per-class precision, recall and F1, macro F1, confusion matrix, top-2 accuracy, and **calibration** (reliability curve and expected calibration error), since probabilities are part of the output. 

- **Domain shift.** Test separately on real field photos (PlantDoc and your own photos), because clean-background accuracy overstates field performance. 

- **Multiple photos.** Compare one photo against sets of two to four photos of the same plant. 

- **Special states.** A small set of healthy leaves, non-tomato plants (pepper, eggplant) and non-plant images. Report how often the system answers *healthy*, *non-tomato* and *unknown* correctly. For the classifier engine, report the expected failure (8.4). 

- **Baselines.** Majority class, and the classifier against the System One model if both exist. 

**Report quality**

- **Faithfulness.** For at least 30 generated reports, check against the KB entry whether any product, dose or advice appears that the entry does not contain. Report the count. 

- **Structure.** Are the five sections present, in order? 

- **Language.** For each tested language beyond English, a native speaker rates readability and correctness on a short scale. Report who rated and how many reports. 

- **Translation.** The same checks, plus a comparison of the pivot path against direct generation where the language model supports the language. 

**Error analysis.** For the diseases with the lowest recall, show examples of misclassified photos, the model's probabilities, and the likely cause (similar symptoms, lighting, background).

### 14.4 Roadmap

Ordered by dependency. Each milestone ends with something that runs.

| \# | Milestone | Content | Gate |
| :-: | :-: | :-: | :-: |
| **M0** | Skeleton | Project, theme, DB, StorageLocator, preferences, router, KB seeder, empty screens | App launches, KB seeded, routes work |
| **M1** | Feasibility spikes | **D, E first**, then A, B, C (8.10), then F to I (10.12) as phones allow. Measure APK size | **Decision gate:** choose the decision engine, the language binding and the models. Record the results for the report |
| **M2** | Model registry | ModelRegistrar, import with copy, role assignment (S6, S8b), ExternalFileProbe and in-place import if spike A passed | A model imported from storage appears and can be assigned |
| **M3** | Core diagnosis | Photo selection, DiagnosisPipeline with fake adapters, then the real classifier and text adapters, S2 to S4, history | A full diagnosis on a phone in airplane mode |
| **M4** | Languages | Coverage logic, S7, D10, translation stage | A report in a language through the pivot path |
| **M5** | Catalog | catalog.json with checksums, downloader, S8a, D7, resume | An interrupted download resumes and verifies |
| **M6** | Sharing | Nearby service, protocol, S8c, S9, D14 | A model moves between two phones with no internet |
| **M7** | Polish | Disease guide, Storage, About, Setup flow, empty and error states, accessibility pass, icon, splash | All screens of the navigation map exist |
| **M8** | Evaluation and delivery | Measurements (14.2), AI evaluation (14.3), report, README, screen recording with network off, demo rehearsal | Submission zip complete |

**The viva rule drives the split of work.** Every member is questioned alone, so give each person a vertical area they own end to end and can explain, and make everyone able to explain the pipeline and the AI orientation. A suggested split, adjustable to your group size:

| Area | Covers |
| :-: | :-: |
| Data and ML | Dataset, classifier training and export (ml/), evaluation (14.3), KB content and sources |
| Inference | Section 8: contracts, adapters, runtime manager, prompts, spikes A to E |
| Models and storage | Sections 4, 5, 10: DB, storage, registrar, download, import, sharing |
| UI and flows | Sections 3, 9, 11: screens, theme, controllers, accessibility |
| Quality and delivery | Section 14: tests, measurements, report, README, recording (shared with another area) |

### 14.5 Exam criteria map

| Exam criterion | Where it is met | Evidence to prepare |
| :-: | :-: | :-: |
| Problem identification and relevance (6) | AI Orientation 1.2, KB content | Interview notes with farmers or an extension officer, current practice described |
| AI approach (8) | AI Orientation 3, 4, 6; Design 8 | Rejected alternatives (fine-tuning, single model), model comparison table |
| Working system (10) | Design 11 | APK, README, demo |
| Offline and resource-constrained (7) | Design 2.5, 5, 10.11, 14.2 | Airplane-mode recording, measured size, memory, time |
| Evaluation and results (6) | Design 14.3 | Metrics, confusion matrix, error analysis |
| Report (4) | Report structure from the exam sheet | Contribution table |
| Originality and creativity (4) | BYOM, System One decision model, conditional translation | Registration sheet, AI Orientation |
| Demonstration and viva (25) | Roadmap rule | Rehearsal with questions for each member |

**Submission checklist:** final\_project\_\<GroupName\>.zip with the source, the data and preparation scripts (ml/), the README (names, course, title, installation and run steps), the APK, the PDF report of 10 to 15 pages, and a short screen recording with the network disabled. Credit every library, dataset, model and code fragment (S11 and the report). Send before the deadline to the instructor's address given in the exam sheet.

### 14.6 Open items outside the document

1. High-resolution logo (transparent PNG or SVG)

2. KB content: cause, manifestations, local treatments and prevention for each disease, with sources, ideally checked by an agronomist. 

3. The final model choices after spikes C, D and E, and the catalog entries (repository, file, commit, size, checksum). 

4. Classifier training and export (labels.json with preprocessing), if the transitional engine is used. 

5. Registration sheet for the instructor: this design reuses the AI Orientation's problem, users, technique, device and data description. 
