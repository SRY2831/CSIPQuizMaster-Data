# CSIPQuizMaster-Data

Dynamic subjects, chapters (topics), question sets, and app activation configuration for **CSIPQuizMaster**.

## Structure

- `app_config.json` — Controls which **subjects**, **admin email-prefix subject groups**, **chapters (topics)**, and **sets** are activated/visible in the app.
- `catalog.json` — Master index of all question sets and their `version` / `downloadUrl`.
- `computer_science/` — Computer Science question sets.
- `informatics_practices/` — Informatics Practices (IP) question sets.
- `economics/` — Economics question sets.

## Controlling Active Subjects, Admin Email Prefix Groups, Topics & Sets (`app_config.json`)

- **Default Subjects (`"activeSubjects"`):** Shown to Guests and regular users (e.g., `["Computer", "IP"]`).
- **Admin Email Domain (`"adminEmailDomain"`):** Domain suffix required for admin-created accounts (default `"@dbttech.in"`). Self-registration with this domain is blocked inside the app.
- **Email-Prefix Subject Groups (`"emailPrefixSubjects"`):** When an admin-created user signs in with an email ending in `@dbttech.in` AND starting with one of these prefixes (case-insensitive), email verification is skipped and only that group's subjects are displayed & unlocked:
  - `cs...@dbttech.in` → subjects listed under `"cs"` (e.g. `["Computer"]`)
  - `ip...@dbttech.in` → subjects listed under `"ip"` (e.g. `["IP"]`)
  - `csip...@dbttech.in` → subjects listed under `"csip"` (e.g. `["Computer", "IP"]`)
  - `art...@dbttech.in` → subjects listed under `"art"` (e.g. `["Economics"]`)
  - `com...@dbttech.in` → subjects listed under `"com"` (e.g. `["IP", "Economics"]`)
  - **Add or edit groups anytime:** Simply add new prefix keys (e.g. `"all": ["Computer", "IP", "Economics"]`) or add/remove subject names in any group list right here in `app_config.json` — no app update needed.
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
