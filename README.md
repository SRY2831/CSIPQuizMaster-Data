# CSIPQuizMaster-Data

Dynamic subjects, chapters (topics), question sets, and app activation configuration for **CSIPQuizMaster**.

## Structure

- `app_config.json` — Controls which **subjects**, **key-prefix subject groups**, **chapters (topics)**, and **sets** are activated/visible in the app.
- `catalog.json` — Master index of all question sets and their `version` / `downloadUrl`.
- `computer_science/` — Computer Science question sets.
- `informatics_practices/` — Informatics Practices (IP) question sets.
- `economics/` — Economics question sets.

## Controlling Active Subjects, Key Prefix Groups, Topics & Sets (`app_config.json`)

- **Default Subjects (`"activeSubjects"`):** Shown when the user is in Guest Mode or signed in without an activation key.
- **Activation-Key Prefix Subjects (`"keyPrefixSubjects"`):** Shown when the user signs in/activates with a key starting with that prefix (case-insensitive):
  - Keys starting with **`ART`** → shows subjects listed under `"ART"`
  - Keys starting with **`CS`** → shows subjects listed under `"CS"`
  - Keys starting with **`IP`** → shows subjects listed under `"IP"`
  - You can add or change any prefix and its subject list right here without rebuilding the app.
- **Activate / Deactivate a Chapter (Topic):** Add or remove the topic name under `"activeTopics"` for that subject (or use `["*"]` to show every topic from `catalog.json`).
- **Hide a Specific Set:** Add its `fileId` (or `"Topic/SetName"`) to `"inactiveSets"`, or set `"active": false` on that item in `catalog.json`.

## How to Add or Update Question Sets (`catalog.json`)

1. Upload your question JSON file into the appropriate folder (e.g. `computer_science/Python_Basic/Set5_Python_Basic.json`).
2. Add an entry to `catalog.json`:
   ```json
   {
     "subject": "Computer",
     "topic": "Python Basics",
     "setName": "Set5",
     "fileId": "computer_science/Python_Basic/Set5_Python_Basic.json",
     "version": 1,
     "downloadUrl": "https://raw.githubusercontent.com/SRY2831/CSIPQuizMaster-Data/main/computer_science/Python_Basic/Set5_Python_Basic.json"
   }
   ```
3. To update an existing question file, edit the JSON file and increment its `"version"` number in `catalog.json`.
4. To publish a new **Subject** or **Chapter**, add it to both `catalog.json` and `app_config.json` — it appears automatically in the app without updating the APK.
