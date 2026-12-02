# CSIPQuizMaster-Data

Dynamic subjects, chapters (topics), and question sets for **CSIPQuizMaster**.

## Structure

- `catalog.json` — Master index read by the app on startup to display all subjects, chapters, and sets.
- `computer_science/` — Computer Science question sets.
- `informatics_practices/` — Informatics Practices (IP) question sets.
- `economics/` — Economics question sets.

## How to Add or Update Content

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
4. To add a new **Subject** or **Chapter**, simply use the new `"subject"` / `"topic"` name in `catalog.json` — it appears automatically in the app without updating the APK. (For paid subjects via Google Play Billing, create matching product ID `unlock_<lowercase_subject>` in Play Console.)
