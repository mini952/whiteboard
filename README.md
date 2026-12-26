# Chief of Staff Whiteboard

Glance-only Brave app for the Chief of Staff plan. Version 1.0.3.

The app code is public. The plan is not. On open or reload, the app reads `plan.json` from the private repo `mini952/whiteboard-data` through the GitHub contents API, with the cache skipped.

The read-only key is pasted into the app and stored only in that browser's `localStorage`. It is never part of this repo.

If no key is saved, the app shows a quiet place to paste one. If the read fails, it says so and keeps the last plan this browser already loaded, if there is one.

Circles are display only. This version does not check items off, edit them, or move them.

## Install

After this is merged and GitHub Pages is on for this repo, open the Pages address in Brave and install it as an app, the same way NewDay is installed. Then paste the read-only key.

## plan.json

Alfred updates `plan.json` on `main` of `mini952/whiteboard-data`. The next open or reload shows that file.

Use this shape. Text is shown as written. Empty notes are hidden. `done` only changes how the circle looks.

```json
{
  "title": "Weekend Plan for Saturday, Jan 9 – Sunday, Jan 10, 2027",
  "updated": "Updated Jan 8, 2027, 8:15 PM ET",
  "priorities": [
    { "rank": "01", "project": "Garden shed", "next": "Pick a paint color" },
    { "rank": "02", "project": "Spring trip", "next": "List three towns" },
    { "rank": "03", "project": "Photo album", "next": "Sort the December pictures" }
  ],
  "days": [
    {
      "day": "Saturday",
      "date": "Jan 9",
      "fixed": "Quiet weekend · keep it light",
      "items": [
        { "text": "Daytime · Garden shed, ~2 hours", "meta": "Compare paint samples", "done": false },
        { "text": "Later, if there's time · Photo album, ~1 hour", "meta": "Sort the December pictures", "done": false }
      ]
    },
    {
      "day": "Sunday",
      "date": "Jan 10",
      "fixed": "Quiet weekend · keep it light",
      "items": [
        { "text": "Afternoon · One priority, ~2 hours", "meta": "Spring trip if Saturday ran long, otherwise the photo album", "done": false },
        { "text": "Rest of the day · Free", "meta": "No extra sessions", "done": false }
      ]
    }
  ],
  "weekendNote": "Light weekend. The shed comes first on Saturday. A priority session is only if there's time.",
  "generalNote": "Glance-only board. Ask Chief of Staff in chat to cross items off, tweak times, or update the whiteboard."
}
```

| Field | Meaning |
| --- | --- |
| `title` | Plan title, the large heading. |
| `updated` | Updated time, shown under the title. Include the zone, such as ET. |
| `priorities` | Top priorities row. Each item has `rank`, `project`, and `next`. |
| `days` | Plan columns. Each day has `day`, `date`, `fixed`, and `items`. |
| `items` | Each item has `text`, `meta`, and `done` (`true` or `false`). |
| `weekendNote` | Note under the day columns. |
| `generalNote` | Second note under the day columns. |

The example above is made up. Do not put the real plan in this public repo.
