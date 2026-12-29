![](../assets/logo.png)**FACULTY OF INFORMATION AND COMMUNICATION TECHNOLOGIES**

**Final Exam**

| **Course** | **CSC 4121 Artificial Intelligence** |
| - | - |
| **Topic** | **Local AI for Tomatoes Health Diagnosis** |
| **Instructor** | **Dr. Fotsing Kuetche** |
| **Document** | AI Oreintation |
| **GROUP MEMBERS** |
| **No.** | **Full name** | **Matricule** |
| **1** | **NINDJIO TANDAH BIENVENU ABRAHAM** | **ICTU20234028** |
| **2** | **NKENG KUNDU ASONG FRANCK** | **ICTU20233999** |
| **3** | **TABOUGUIA NGNOWA YOAN CABREL** | **ICTU20241135** |
| **Semester** | **FALL 2026** |
| **Date** | **28 / 12 / 2026** |


# Pomcat: AI Orientation

## **1. Introduction**

### **1.1 Purpose of this document**

This document presents the architectural decisions behind the AI in **Pomcat** and the reasons for each one. It explains how the AI is customized for our problem, how the AI chain turns a photo into a report, and how users can bring their own models into the app (Bring Your Own Model, or BYOM).

### **1.2 The project in brief**

Pomcat is an Android application that helps farmers in Cameroon diagnose tomato diseases from one or several photos. Many farms have weak or no internet access and low-cost phones. Every AI function therefore runs **locally on the device**, with no remote API, model or database called at run time.

These conditions shape every decision below. The AI must be small enough for a modest phone, usable without a GPU, and easy to update and extend without a data center. An AI customization strategy that looks good in a cloud setting can fail here, so we chose ours deliberately.

> **\[DIAGRAM 1: Pomcat at a glance. Phone, camera, local models, local knowledge base, with a "no network" marker.\]**

## **2. AI Customization: Objective and Advantages**

### **2.1 What customizing an AI means**

A general-purpose AI model knows a little about everything but is an expert in nothing. It does not know which diseases affect tomatoes in Cameroon, what treatments farmers can actually buy locally, or what level of detail a farmer needs. **AI customization** is the work of adapting a general model so that it behaves correctly for a specific task, domain and audience.

### **2.2 Why customize**

- **Accuracy:** answers grounded in the right domain, not generic guesses. 

- **Relevance:** advice that fits local crops, local resources and local practice. 

- **Trust:** consistent, verifiable behavior that a farmer can act on. 

- **Fit for the user:** the right language, tone and level of detail. 

For Pomcat, a generic model might correctly name "late blight" but recommend a fungicide that is unavailable or unaffordable in the user's region. Customization closes that gap.

## **3. Two Ways to Customize an AI**

### **3.1 Fine-tuning: modifying the model weights**

Fine-tuning continues the training of an existing model on a curated, task-specific dataset, which changes its internal weights. The model "absorbs" the new knowledge or behavior. It requires:

- a labeled dataset large and clean enough for the task; 

- GPU compute for training; 

- a new training run whenever the knowledge changes; 

- a separate fine-tuned copy of the model for each task. 

### **3.2 Context-side customization: RAG, context engineering and skills**

The second approach leaves the weights untouched and optimizes everything **around** the model:

- **Retrieval-Augmented Generation (RAG):** the relevant knowledge is retrieved from an external source at the moment of the request and given to the model. 

- **Context engineering:** the input is carefully designed (instructions, candidate options, examples, constraints) so the model has exactly what it needs in its context. 

- **Skills:** reusable, task-specific instructions and procedures that define how the model should carry out a given job. 

The model supplies general ability. The surrounding system supplies domain knowledge and behavior.

> **\[DIAGRAM 2: Side-by-side schematic. Left: fine-tuning (dataset → training → new weights). Right: context-side (model fixed; knowledge base, prompt and skills wrapped around it).\]**

### **3.3 Side-by-side comparison**

| **Criterion** | **Fine-tuning** | **RAG + context engineering + skills** |
| :-: | :-: | :-: |
| Extra data needed | Large labeled dataset | None to start; a curated knowledge base |
| Compute | GPU training | None (the existing model is reused) |
| Updating knowledge | Retrain | Edit the knowledge base |
| Model swapping | Redo the work for each new model | Reuse the same surroundings with another model |
| Transparency | Knowledge hidden in weights | Knowledge visible and auditable in text |
| Main risks | Overfitting, forgetting, data quality | Prompt length, dependence on base model quality |
| Best suited for | Deep style or format change, specialized perception | Domain knowledge, fast-changing information, explainability |

### **3.4 Why the balance has shifted**

Three years ago, fine-tuning was often the natural first step. Models had short context windows, followed instructions unreliably and had little tooling around them, so adapting the weights was the most dependable way to specialize them. Since then the ecosystem has matured:

- **Larger context windows** allow much more relevant information to be placed directly in the input. 

- **Better instruction following** means models respect structured prompts, constraints and output formats far more reliably. 

- **Mature retrieval and orchestration tooling** has made RAG a standard, well-understood pattern. 

- **Small capable models and efficient runtimes** (quantization, optimized on-device inference) now run useful models on phones. 

- **Multimodal models** can reason over images and text together, which previously required dedicated, separately trained systems. 

- **New architectures built for one job.** Since September 2026 a new class of models, called *System One* or *decision models*, no longer writes text and only chooses (Section 6.3). TypeSafe AI launched Jev, the first one, on September 15, 2026, and open alternatives such as Kev and Laya followed. Cloudflare released two more open-source decision models, Clef and Clef-flash, on October 1, 2026. A few years ago such a model did not exist. Today it is available as open weights within weeks of the first release. This is the kind of progress that makes context-side customization practical. 

Our position is therefore measured: fine-tuning is no longer the **default first step**. It remains valuable when context-side methods fall short, for example for deep stylistic changes or highly specialized perception. Today it is better treated as an optimization to reach for **after** the surroundings have been engineered, not before.

## **4. Our Orientation: Customizing the Surroundings, Not the Weights**

### **4.1 The decision**

Pomcat's customization strategy does **not** fine-tune any model. Every model used in the application keeps its original weights, with one transitional exception explained in Section 6.3.1. All specialization for tomato disease diagnosis in Cameroon comes from three elements:

1. a **knowledge base** of tomato diseases (Section 5); 

2. **prepared prompts** that place the right information in each model's context (Section 6); 

3. a **chain of models with distinct roles** (decision, language, translation) that each do one job. 

### **4.2 Justification in our context**

- **No extra training data.** A well-labeled dataset of tomato diseases photographed in Cameroonian farms does not exist at the scale fine-tuning demands. Building one is slow and costly, and a model trained on a poor dataset can be worse than the original. 

- **No GPU and no training pipeline.** Our team and our target users do not have training infrastructure. Customization costs us text, not compute. 

- **Knowledge is updated by editing, not retraining.** A new disease, a corrected treatment or a locally available product is a change to one entry in the knowledge base, effective immediately. 

- **Models are swappable.** Since customization lives outside the weights, a better or smaller model can replace the current one without redoing any specialization. This is what makes BYOM (Section 7) possible. 

- **Behavior is explainable.** Each answer can be traced to a prompt and a knowledge base entry that anyone can read. This matters for farmers' trust and for our ability to explain and defend the system. 

- **AI remains at the core.** The models perform the perception (reading the photo) and the reasoning (choosing the disease, writing the report). The surroundings guide them and do not replace them. 

- **Even the list of diseases is part of the input.** System One models receive their answer options with every request. Adding an option, renaming one or rewriting its description changes the input and not the model. Adding a disease to Pomcat is therefore a change to the knowledge base, and the next prompt includes it automatically.

### **4.3 Trade-offs we accept**

- **We depend on the base model's quality.** If a model cannot recognize a tomato disease from a photo, no prompt will fully compensate. We will therefore **measure** this limit in our evaluation and report it honestly. 

- **Prompts consume memory and time.** On low-cost phones, longer contexts slow inference, so the prepared prompt must stay compact. 

- **No specialization of perception.** A fine-tuned vision model could learn visual cues that a general model misses. We accept this loss in exchange for the advantages above, and we list fine-tuning as future work.

## **5. The Knowledge Base**

### 5.1 What it is

The knowledge base (KB) is Pomcat's reference library of tomato diseases. It is a structured, human-readable collection of entries stored on the phone and bundled with the application. It is the only source of domain knowledge in the system: models do not "remember" diseases, they read them from the KB.

Each disease entry contains four pieces of information:

| **Field** | **Content** | **Used for** |
| :-: | :-: | :-: |
| **Cause** | The pathogen or factor behind the disease (fungus, bacterium, virus, pest, environmental conditions) and how it spreads | Explaining *why* the disease appears |
| **Manifestations** | What the farmer can see on leaves, stems and fruits, and how the disease progresses | Helping the farmer verify the diagnosis |
| **Treatment** | Actions to take, using **resources available locally** | Telling the farmer *what to do now* |
| **Prevention** | Practices that reduce the risk of the disease returning | Protecting the next season |

Each entry also carries a short, stable **identifier** (for example `early_blight`) and a **display name**. The identifier is what the AI chain manipulates. The text fields are only read when the report is written.

> **\[ILLUSTRATION 1: One KB entry, shown as a card with its identifier, display name and the four fields. Content to be validated by an agronomist before the final version.\]**

### 5.2 Beyond diseases: the special states

Besides disease entries, the KB defines three special states that the decision model may return:

- **Healthy:** the plant shows no sign of disease. 

- **Non-tomato plant:** the photo shows something other than a tomato plant. 

- **Unknown / cannot tell:** the model cannot match the photo to any listed state with confidence. 

These states are what make the system honest. Without them, a model forced to choose among diseases would name one for a healthy leaf, a pepper plant or an unrelated object. Giving the model a legitimate way to say "none of these" is a cheap and effective safeguard against confident but wrong diagnoses.

> **Scope note.** Pomcat assumes that the user provides a clear photograph. Detecting blurry or badly lit images is outside the scope of this project, which focuses on the AI decision chain rather than on image quality control. We list this assumption in the limitations (Section 8).

### 5.3 The two roles of the KB in the chain

The KB is consulted **twice**, in two different ways, and this is central to the design:

1. **As a menu, before the decision.** The prepared prompt takes only the *identifiers and display names* of the KB entries (plus the special states) and lists them as the candidate answers. This list is short, so the prompt stays compact. 

2. **As a source, after the decision.** Once the decision model returns a label, the chain looks up the *full entry* for that label and gives it to the language model, which uses it to write the detailed report. 

This two-step use keeps the first prompt small (low latency on weak phones) while still giving the report full, verified detail. It is retrieval in its simplest and most reliable form: the retrieval key is the label chosen by the model, so there is no fuzzy search that could return the wrong entry.

> **\[DIAGRAM 4: The KB used twice. Arrow 1: the list of identifiers and names goes into the prepared prompt. Arrow 2: the full entry selected by the label goes to the language model.\]**

### 5.4 Why a structured KB, and why we maintain it ourselves

- **Auditable.** Anyone can open the KB and read exactly what the app may say about a disease. 

- **Editable without retraining.** Correcting a treatment or adding a disease is a text edit (see Section 4.2). 

- **Local and light.** A text KB adds almost nothing to the storage footprint and needs no network. 

- **Localized to Cameroon.** The treatment field records what a farmer can realistically obtain and afford, which no general model can know. 

The KB's reliability is a responsibility we accept (Section 4.3). We document its sources in the report, and we recommend validation by an agronomist before real-world use.

## 6. The AI Chain: From Prompt to Report

### 6.1 Overview of the chain

The AI part of Pomcat begins once the user has selected or captured one or several photographs. From there, a chain of steps, each with a clear role, produces the final report.

> ![](./chain.drawio.png)**\[DIAGRAM 5: Chain diagram (Image → Prepared Prompt → Decision Model → Detailed Report → Supported language? → Translation Model → Report, with the Knowledge Base feeding the prompt and the report step).\]**

The chain has four AI-related stages:

| **Stage** | **Type** | **Input** | **Output** |
| :-: | :-: | :-: | :-: |
| **Prepared Prompt** | Context engineering (no model) | Photo(s) and the KB menu | A complete, structured request |
| **Decision Model** (System One) | System One model (in the initial release, optionally an image classifier, see 6.3.1) | The prepared prompt and the photo(s) | A probability for each candidate; the highest is the label |
| **Detailed Report** | Language model | The KB entry for the label | A report in natural language |
| **Conditional Translation** | Translation model, only if needed | The report | The report in the user's language |

Each stage is described below with the same three questions: **what** it is, **how** it works and **why** it is designed this way.

### 6.2 Stage 1: The Prepared Prompt

**What.** The prepared prompt is the input that the decision model receives. The application builds it automatically and the user never types it. It is the concrete form of *context engineering* in Pomcat.

**How.** A System One model does not receive a chat instruction. It receives a *state* and one or more typed questions. The application assembles three parts:

1. **The state.** A short description of the situation (photographs of a tomato plant taken by a farmer) together with the photo(s) selected by the user. 

2. **The question.** One question of the *choice* type: which of the listed states best describes the plant? 

3. **The options.** The identifiers and names of all diseases in the KB, followed by the three special states: healthy, non-tomato plant and unknown. 

> **\[ILLUSTRATION 2: A simplified example of a prepared prompt, with the state, the question and the generated option list highlighted in different colors.\]**

**Why.**

- **A closed question instead of free text.** A model asked an open question writes a paragraph that software must parse. A model given a closed list returns one probability per option, which software can use directly. 

- **Grounding in the KB.** The model can only choose among diseases that the KB can explain, so the chain can never end with a diagnosis for which we have no content. 

- **Honesty built in.** The special states give the model a legitimate way out when the photo does not fit (Section 5.2). 

- **A manageable number of options.** Our list has about a dozen entries. Decision models handle large lists (Jev supports up to 255 choices), but some open models advise care with long lists, Laya's documentation suggests caution above roughly 20 options at default settings. Our list is well below that limit. 

- **Compactness.** Only identifiers and names are listed, not full entries, which keeps the prompt short and the inference fast. 

- **Automatic updates.** The option list is generated from the KB, so adding a disease to the KB adds it to the prompt with no other change. 

### 6.3 Stage 2: The Decision Model ("System One")

**What.** The decision model looks at the image(s) and the prepared prompt and decides which option fits best. It is a **System One model**, a class of models that does not write text. For the question it receives, it returns a **probability for each option**, and the application takes the most probable option as the label. We use the name System One, borrowed from Daniel Kahneman's distinction between fast, intuitive thinking and slow, deliberate reasoning (System Two). Its job is to decide quickly, not to explain. When several photos are selected, they are all given to the model together, and it returns **one decision for the whole set**.

**How it works.** A conventional language model generates its answer one token at a time, each conditioned on the previous ones. A System One model works differently. It reads the input once, in a pass that only processes the input, and stops. A small decision head then scores the options directly, so nothing is generated. The models are trained with reinforcement learning against proper scoring rules, a method called *Reinforcement Learning for Calibrated Decisions (RLCD)*. A strictly proper scoring rule is maximized only when the model reports its true probability, so training rewards honest probabilities and not only correct labels.

**Why.**

- **Low latency.** There is no generation loop. Published figures on server hardware range from tens to a few hundred milliseconds: Cloudflare reports median latencies of 38.8 ms for Clef-flash, 209.3 ms for Clef and 524.1 ms for Jev. A phone CPU is slower, so we will measure the response time on the target device. 

- **Constrained output by design.** The possible outputs are defined in advance and the model never makes type errors. The application therefore needs no validation layer, because the answer is always one of the listed options. The model can still choose the *wrong* option, which is why we evaluate it (Section 8.3). 

- **Calibrated probabilities.** Every option gets a probability. This gives us accuracy, a confusion matrix and a calibration analysis in the evaluation, and it makes the model's uncertainty visible, which a text answer never does. 

- **Joint reading of several photos.** Giving all photos at once lets the model combine evidence (a leaf, a stem, a fruit) into a single decision instead of reconciling several possibly conflicting answers. 

- **Separation of concerns.** Perception and decision happen in one step and writing in another, so each model can be chosen, replaced and evaluated independently. 

**Choosing the model.** Jev defines the category but runs only on TypeSafe's servers, so it cannot satisfy the offline constraint and we set it aside. Several open-weight System One models exist, and we compared them on four criteria: open license, size and format compatible with a phone, ability to read images, and maturity of tooling.

- **Clef and Clef-flash (Cloudflare).** Apache 2.0, 27B and 9B parameters, post-trained from Qwen models. They accept images, up to four per request. They are the strongest on image input but the heaviest for a phone. 

- **Laya (Convai Innovations).** A 421M-parameter encoder based on ModernBERT-large, under the Apache 2.0 license. The original checkpoints read text only, but version 0.5 adds image, audio and video input. An independent fork, Laya-Vision, also adds an image input channel to the Laya decision model. That fork's documentation describes scanned documents as its target use and lists a base model of 843 MB in fp16, so both its behavior on leaf photos and its size on a phone must be tested like any other candidate.  

- **Kev.** Available in four sizes, from 0.8B to 27B. In llama.cpp's supported list, Kev-4B is English-only, Apache 2.0, and does not read images. 

- **Decider.** A family fine-tuned from Qwen3.5 that runs through llama.cpp, with quantized GGUF files of 1.3 GB (2B) and 2.7 GB (4B). 

> **\[DIAGRAM 6: Decision model zoom. Prompt + image(s) in, probabilities for each option out, the top option becomes the label, three kinds of outcome: a disease, healthy or non-tomato, unknown.\]**

#### 6.3.1 A transitional engine for the initial release

The decision role is defined by a **contract**, not by a technology: a set of photos and a list of options go in, and a probability for each option comes out. In the initial release, the inference wrapper we use on Android cannot yet run System One decision models, although the llama.cpp engine itself supports them. While waiting for that support, the *Add Model* screen lets the user declare the **engine type** of a decision model:

| Engine type | What it is | How it receives the options | Several photos |
| :-: | :-: | :-: | :-: |
| **System One** | A decision model following the Jev-style API | The option list is part of the prepared prompt, at every request | All photos read together, one decision |
| **Image classifier** (transitional) | A fine-tuned MobileNet or EfficientNet-type network | The options are fixed in the weights. Its classes must match the identifiers in the KB | Each photo classified separately, probabilities averaged into one decision |

For a classifier, the prepared prompt is reduced to image preparation (resizing and normalization), because the network cannot read a text list. A mapping from each class to a KB identifier replaces the option list. The rest of the chain does not change: the label selects the KB entry, which feeds the report.

This engine is **not our orientation**. It is a compatibility path that BYOM makes possible, because the chain depends on the contract and not on how a model fulfills it. It also shows the trade-offs of Section 3 in practice. Because a classifier's options are fixed in its weights, adding a disease to the KB would mean collecting new labeled photos and retraining, which is the cost our orientation avoids. System One becomes the default engine as soon as native support is available on the phone.

> **\[DIAGRAM 11: The decision role with its two engines. Same inputs and outputs, different internals.\]**

### 6.4 Stage 3: The Detailed Report (Language Model)

**What.** The language model turns the decision into a clear, complete report that a farmer can read and act on. This is the step where the knowledge base becomes useful advice.

**How.**

1. The chain uses the label to **retrieve the full KB entry** (cause, manifestations, treatment, prevention). 

2. It builds a second prepared prompt containing the entry, instructions on the report structure and the rule that the report must rely on the provided entry. 

3. The language model writes the report. 

For the special states, no disease entry exists, so the report is a short message instead (for example, that the plant looks healthy, that the photo does not show a tomato plant, or that no reliable diagnosis could be made and a clearer photo or local expert is advised).

> **\[ILLUSTRATION 3: Example of a final report next to the KB entry it was generated from, to show how the content is preserved and rephrased.\]**

**Why.**

- **Grounded content.** The advice comes from the KB entry, not from the model's memory. This reduces invented treatments, a serious risk when the advice concerns chemicals and doses. 

- **Readable output.** Raw KB fields are useful to a developer but not pleasant for a farmer. The language model reorganizes them into a coherent and well-written explanation with the right level of detail and tone. 

- **Right model for the right job.** Writing requires fluency, and the decision did not. Using a language model only at this stage means we use a heavier model once, not at every step. 

- **Pays only after a confident decision.** The costly step runs only after the cheap step has produced a valid disease label, which saves time and battery when the answer is "unknown". 

### 6.5 Stage 4: Language Selection and Conditional Translation

**What.** The report must reach the farmer in the farmer's own language. Pomcat is designed so that it can be used across the African continent, which means reports in languages such as Swahili or Yoruba, not only English or French. Because no compact model covers all of them well, the chain handles language in two steps: the language model writes in the user's language when it supports it, and a specialized translation model handles the rest.

**How.** Each language model declares its supported languages in its metadata (Section 7). Before the report is written, the application compares the user's chosen language with that list:

- If the language is **supported**, the language model writes the report directly in it, and the report is final. 

- If it is **not supported**, the language model writes the report in **English**, and the report is passed to a translation model that converts it into the user's language. The translated text becomes the final report. 

**Why.**

- **Language access is part of usefulness.** A report in a language the farmer does not understand is a failed diagnosis. 

- **English as the pivot.** Small language models are generally strongest in English, so writing in English first gives the translation step the most reliable source text. 

- **No unnecessary work.** Translation is skipped whenever possible, which saves time, memory and battery. 

- **Specialized models are better and lighter.** A dedicated translation model is often smaller and more reliable than a general model writing in a language it handles poorly. 

- **Open to the whole continent.** Supporting a new language means adding a translation model (Section 7). Nothing else in the chain changes. 

> **\[DIAGRAM 8: Language decision. Supported language: direct report. Unsupported language: English report, then translation, then final report.\]**

### 6.6 Mapping the chain to the application

The chain is visible to the user through the navigation of the app.

> **\[DIAGRAM 7: Insert your navigation map and highlight the path Image selection/capture → Thinking/Reasoning screen → Final Report screen.\]**

- **Image Selection/Capture** provides the input photograph(s). 

- **Thinking/Reasoning Screen** is shown while the chain runs. It tells the user which stage is currently active (preparing, deciding, writing, translating). Inference on a phone takes a few seconds, and visible progress prevents the impression of a frozen app. 

- **Final Report Screen** displays the result, which is also saved in the history. 

- **Settings** hold the choices that configure the chain: which models fill each role and which language the user wants. 

### 6.7 Why a chain and not a single model

A single large multimodal model could, in principle, look at the photo and write the report in one step. We chose a chain for five reasons:

1. **Speed and resources.** Small, specialized steps cost less than one large, general step, which matters without a GPU. 

2. **Reliability.** Constraining the decision to a label and grounding the report in a KB entry make errors easier to detect and contain. 

3. **Measurability.** Each stage can be evaluated on its own. 

4. **Replaceability.** Any stage can be swapped without redesigning the others, which is the basis for BYOM.

5. **Explainability.** At every step we can show what went in and what came out.

## 7. Bring Your Own Model (BYOM)

### 7.1 The concept

**Bring Your Own Model (BYOM)** is the principle that the user, and not only the developer, decides which models run inside Pomcat. The name is inspired by **BYOD (Bring Your Own Device)** in networking, where an organization lets people connect their own devices instead of imposing its own hardware. In the same way, Pomcat defines **what each model must do**, and the user chooses **which model does it**.

BYOM is not an extra feature added on top of the architecture. It follows directly from Section 4: customization lives in the KB, the prompts and the chain of roles, so any model that can fill a role can be plugged in.

> **\[DIAGRAM 9: BYOD vs BYOM. Left: a network accepting different devices. Right: Pomcat's chain accepting different models in the same slots.\]**

### 7.2 Why BYOM matters in our context

- **Hardware varies enormously.** A farmer with a basic phone needs a small model. A student with a recent phone can run a larger and better one. A fixed model would be too heavy for some users and a waste for others. 

- **Models improve every month.** Better and smaller models appear constantly. With BYOM, the app benefits from them without a new release. 

- **Languages are open-ended.** Each new language is covered by adding a model, not by waiting for the developers. 

- **Connectivity is limited.** Models are large files. Once one copy exists in a village, it should be able to travel from phone to phone without anyone downloading it again. 

- **Experimentation.** Students and researchers can test their own models, including ones they trained, inside a working application. 

### 7.3 Model roles and metadata

The app does not recognise a model by its name but by its **role** in the chain. Every model registered in Pomcat carries metadata describing it.

| **Metadata** | **Description** | **Applies to** |
| :-: | :-: | :-: |
| **Name** | Human-readable model name | All roles |
| **Role** | `decision`, `language` or `translation` | All roles |
| **Supported languages** | Languages the model can write directly | `language` |
| **Translation languages** | Languages the model can translate into (or the language pairs it supports) | `translation` |
| **File and size** | The weights file and its size on disk | All roles |
| **Checksum (SHA-256)** | Fingerprint used to verify file integrity | All roles |
| **Decision engine** | `system_one` or `image_classifier` | `decision` |
| **Class labels** | Ordered list of the classes the classifier outputs, each mapped to a KB identifier | `decision` with the `image_classifier` engine |

*Role-specific parameters are what the chain uses to make decisions. For example, the conditional translation step in Section 6.5 reads the **supported languages** of the language model to decide whether translation is needed.*

*The decision engine tells the chain how to build the input: an option list for System One, prepared images only for a classifier.*

> **\[ILLUSTRATION 4: The "Add Model" screen, showing the fields: name, role, role-specific parameters, and the file picker.\]**

### 7.4 Three ways a model enters the app

| **Path** | **How it works** | **Metadata** | **Needs internet?** |
| :-: | :-: | :-: | :-: |
| **1. Built-in catalog** | The app version ships with a list of recommended models (for example Qwen3.5-4B). The user selects one and the weights file is downloaded from the Hugging Face CDN. | Already included in the app version | Only for the download |
| **2. Import (BYOM)**  | The user obtains a model from any source (or trains and quantizes their own), copies the file onto the phone and imports it with the *Add Model* screen. | **Entered by the user** (name, role, role-specific parameters)  | No |
| **3. Peer-to-peer sharing** | A user who already has a model sends it directly to another phone. | **Travels with the model**, so the receiver enters nothing | No |

**No model ships in the installer. The installer contains only the application, the knowledge base and the model registry, so that it stays small (our target is under 30 MB). A fresh installation has no model at all. Every model, including the first one, is obtained through one of the three paths above.**

**Path 1: Built-in catalog.** The app version already knows the models it recommends and their metadata. The user only needs the weights file, so no form has to be filled. This is the easiest route for most people and lets us ship tested recommendations.

**Path 2: Import.** This is BYOM in its fullest sense. The user can bring any compatible model from any source, in a supported format (for example `.gguf` for language, translation and System One models, or a mobile image-classifier format for the transitional engine), and declare what it is. Because the app knows nothing about this model beforehand, the **user supplies the metadata**: the name, the role and the role-specific parameters such as supported languages, the decision engine or the class labels. The app then registers the model in the same way as any other.

**Path 3: Sharing.** A user who has a model can send it to a friend's phone without any internet connection. Since the sender's app already holds the metadata, it is **sent along with the file**, and the receiver's app registers the model automatically. The receiver also verifies the checksum, so a file corrupted during transfer is detected and rejected. In a village with a single download, everyone else can obtain the model from a neighbour.

> **\[DIAGRAM 10: The three entry paths converging into the same on-device model registry, with the metadata source marked on each (bundled, manual, transferred).\]**

### 7.5 The model registry and role assignment

Whatever the path, every model ends up in the same place: a **local registry** on the phone listing each model with its metadata and file location. From **Settings → Models**, the user assigns one registered model to each role of the chain (one decision model, one language model and one translation model). The chain then uses whichever models are assigned.

This registry is what the chain reads at run time. It also explains why the *Models* screen sits under *Settings* in our navigation map, while *Add Model* is a separate screen reached from the home screen.

### 7.6 BYOM and the offline requirement

We want to be precise about what is online and what is not.

- **Inference is always offline.** Once a model is on the phone, diagnosing, reasoning, writing and translating run with the network disabled. No remote model, API or database is called at run time. 

- **Acquiring a model is a separate activity.** Downloading from the catalog is the only operation that uses the network, and it happens when the user chooses to obtain a model, not when the user diagnoses a plant. It is comparable to installing the application itself. 

- **Two of the three paths need no network at all.** Import and peer-to-peer sharing work entirely offline, so a community with no connectivity can still obtain and exchange models. 

This separation is intentional. The connectivity constraint applies to **using** the AI, which has to work in the field, while **getting** the AI is something that can happen once, wherever connectivity or a neighbour's phone is available.

**First launch.** Because no model is bundled, the first thing a new user does is obtain one model for each role. Until then the app guides the user to the Models screen and diagnosis is not available. This is where the two offline paths matter most. A user with no connectivity can receive the three models from a neighbour's phone or import them from storage. Once the three roles are filled, the app never needs the network again.

### 7.7 Why BYOM follows from our orientation

The chain is made of **roles**, not of specific models. Each role is defined by what it receives and what it returns:

- the **decision** role receives a prompt and image(s) and returns a probability for each candidate option; 

- the **language** role receives a KB entry and instructions and returns a report; 

- the **translation** role receives a report and a target language and returns a translated report. 

Since customization lives in the knowledge base and the prepared prompts, and not in any model's weights, nothing about Pomcat's specialization has to be redone when a model is replaced. The decision role shows this clearly. A System One model reads the options from the prompt, so the same prompts and KB serve any such model. The transitional classifier is the counter-example: its options are in its weights, so replacing it, or extending the KB, requires training again. If all our models were of that kind, BYOM would not be practical. BYOM is therefore the practical proof that our orientation works.

### 7.8 Limits and responsibilities

- **Compatibility.** Only models in a format that Pomcat's inference engine supports will work, and a model too large for the phone's memory will fail to load. System One models need a runtime with decision-model support. llama.cpp's server provides it for GGUF decision-model checkpoints, but our Android wrapper does not yet, which is why the initial release offers the classifier engine (Section 6.3.1). Not every file with a `.gguf` extension works either: some decision-model files are produced by other tools and cannot be loaded in llama.cpp. Laya checkpoints, for example, are distributed as safetensors weights, with ONNX Runtime packages available, and not as GGUF. A decision model must also be able to read images.  

- **Metadata is trusted.** For imported models, the app relies on the user to declare the role and languages correctly. A wrongly declared model can produce poor results, though it cannot harm the device. 

- **Shared files must be verified.** A model received from another phone is checked against its checksum before being registered, but the checksum proves integrity, not quality or trustworthiness of the source. 

## 8. Conclusion

### 8.1 Summary of our decisions

| **Decision** | **What we chose** | **Main reason** |
| :-: | :-: | :-: |
| Customization strategy | Context-side (KB, prepared prompts, skills), no fine-tuning | No data or GPU needed, easy updates, explainable, models swappable |
| Knowledge | A structured, local KB of tomato diseases plus three special states | Grounded, auditable and editable without retraining |
| Chain architecture | Prepared prompt → decision → report → conditional translation | Speed, measurability and replaceability of each stage |
| Decision model | An open-weight System One model returning probabilities for each option for the whole set of photos. In the initial release, an image classifier can fill the role | Low latency and calibrated, constrained output. The classifier is a stopgap until native support exists |
| Language handling | Direct writing when supported, otherwise English plus translation | Reach across languages and the continent with small models |
| Extensibility | BYOM with three entry paths and role-based metadata | Hardware diversity, open model ecosystem, offline distribution |

### 8.2 Alignment with the project constraints

| **Constraint** | **How Pomcat responds** |
| :-: | :-: |
| **Real problem** | Tomato disease diagnosis for farmers with little access to experts |
| **AI at the core** | Perception, decision, report writing and translation are all done by models |
| **Works offline** | Every inference function runs with the network disabled; model acquisition has two fully offline paths |
| **Phone or computer** | Android 8 and above, on-device inference |
| **Limited resources** | Installer under 30 MB with no bundled model, small decision model, compact prompts, KB as a small text file, translation only when needed, model choice adapted to the phone |
| **Data** | A knowledge base we wrote and documented, plus the photos used for evaluation, with their sources and limits described in the report |

### 8.3 Limitations

- **Dependence on the base models.** The accuracy of diagnoses is bounded by what the decision model can recognize. This is measured in the evaluation and not assumed. 

- **Clear photographs assumed.** Pomcat does not detect blurry or poorly lit images. We consider this out of scope for an AI-focused project. 

- **Knowledge base quality.** The KB was written by the team and has not been validated by an agronomist. It must be before any real-world use. 

- **Translation quality.** For lower-resource languages, translation quality varies and has not been verified by native speakers. 

- **Single-diagnosis output.** The chain returns one label per submission and does not detect several diseases on the same plant. 

- **Cost of long prompts and larger models.** The weakest phones may only be able to run the smallest models. 

- **Young model class and tooling.** System One models appeared only a few months ago. Mobile support is still changing, and our Android inference wrapper does not yet run them. 

- **Transitional classifier engine.** In the initial release, the decision role can be filled by a fine-tuned image classifier. It inherits the limits of its training data (public datasets often use clean backgrounds that differ from field photos), it classifies photos separately, and its options cannot change without retraining.

- **Valid is not the same as correct.** A System One model cannot answer outside the list of options, but it can choose the wrong option. Its accuracy on real field photos is measured in the evaluation and not assumed. 

### 8.4 Future work

- **Native System One support on Android, so that the decision role is filled by a System One model by default and the classifier engine becomes optional.**

- **Fine-tuning the decision model** on a collected set of local field photographs, following the order argued in Section 4.4: engineer and measure the surroundings first, then optimize the weights. 

- **Agronomist validation** of the KB and extension to other crops. 

- **Field testing** with real farmers, with their feedback feeding the KB and the report format. 

- **More languages**, by adding translation models and recruiting native-speaker reviewers. 

- **Image quality check** before diagnosis, if evaluation shows that poor photos are a main source of errors. 

- **A curated community catalog** of tested models for BYOM. 

### 8.5 Closing remark

The central idea of Pomcat's AI is that **we customize the surroundings, not the weights.** A knowledge base, carefully prepared prompts and a chain of roles are enough to turn general models into a useful tool for a specific farmer in a specific place. Because that customization is independent of any one model, it can run offline on modest hardware, be updated by editing text and be extended by users who bring their own models. We believe this is the approach that best fits the conditions the project targets.
