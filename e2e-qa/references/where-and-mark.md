# Where + mark: check a prediction pack against the app

A prediction engine (for example 3io) sends you a **process pack**: a JSON file that lists the steps of a process, the facts that a prediction needs (`needed`), the risks and the outcome. Your job: for each fact, find where it lives in the app, and mark if a prediction can use it today.

You change only the `where` and `mark` of each entry in `needed`. Do not change any other part of the pack. Do not change the app.

## For each fact in `needed`

1. Read `what` and `source`. The source is a quote from your `APP-MAP.md`.
2. Find the fact in the app. Look in this order:
   - the code: the type, the store, the form field, the API answer (file and line);
   - a REA flow result: the body keys of the API answers (`scripts/rea-facts.mjs`);
   - the page: open the test copy and find the field. Reading is free, it is not a turn.
3. Write `where`: the screen, the field or the API path, and the source. Example: `task modal, field "duration" (src/components/TaskModal.tsx:42)`.
4. Write `mark`, one of 3:

| Mark | When |
|---|---|
| `ready` | The app keeps the fact now, and code can read it at the moment of the prediction. |
| `needs_change` | The app does not keep it, or keeps it in a place that code cannot read at that moment. Write the change in `where`, for example `not kept: add a "usual start time" setting`. |
| `not_possible` | The fact can never come from this app, for example a fact that only the user's bank knows. |

## Rules

- A fact that you did not find is `needs_change`, with `where` = `not found in <places you checked>`. "Not found" does not prove "not there", so name the places.
- A fact that the app keeps only in the browser of one device is `ready` for a prediction in that browser. Write "browser only" in `where`.
- Personal data: name the field, never copy a value from real data into the pack.
- When you are not sure, choose the weaker mark and write why in `where`.

## Done

Every entry in `needed` has a `where` and a `mark`. The engine side checks the file (in 3io: `checkPack(pack, { stage: "checked" })`). Then a person approves the pack.
