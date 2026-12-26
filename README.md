# Woodrow First School Parent Carer Noticeboard

A simple, mobile-friendly noticeboard for parent carers at Woodrow First School, shared by Worcestershire Parent Carer Forum (WPCF).

It has three sections:

- **What's on**: workshops, coffee mornings and other events. They're sorted by date, marked "Today", "Tomorrow" or "This week" as they get close, and moved to "Past events" once the date has gone. Parents can add an event to their calendar or share it.
- **News**: short updates.
- **Projects**: what the parent carer community is working on, with a status (In progress, Coming soon or Completed).
- **Learning**: videos, shown on the page so parents can watch without leaving it.
- **Useful links**: local support such as SENDIASS and the SEND Local Offer.

## How to update the noticeboard

All the content lives in **`notices.json`**. You don't need to touch any other file.

1. On GitHub, open `notices.json` and tap the pencil (✏️) to edit.
2. Add, change or remove a notice (see the templates below). Each notice sits between `{ }` and is separated from the next one by a comma.
3. Tap **Commit changes**. The site updates within a minute or two.

### Event template

```json
{
  "type": "event",
  "title": "Coffee morning",
  "date": "2027-01-20",
  "time": "09:00–10:30",
  "location": "Woodrow First School",
  "description": "A relaxed drop-in for parent carers.",
  "link": "",
  "pinned": false
}
```

- `date` must be written as **YYYY-MM-DD**, for example `2027-01-20`.
- Write `time` like `09:00–10:30` and the calendar button will use those exact times.
- Add `"host": "school"` to show the Woodrow crest and "Hosted by the school".
- Set `"pinned": true` to keep a notice at the top with a pink border.

### News template

```json
{ "type": "news", "title": "…", "date": "2026-12-16", "description": "…", "link": "" }
```

### Link template

```json
{ "type": "link", "title": "…", "description": "…", "link": "https://…" }
```

### Project template (Projects tab)

```json
{ "type": "project", "status": "In progress", "title": "…", "description": "…", "involve": "…", "when": "", "link": "" }
```

- `status` can be `In progress`, `Coming soon` or `Completed`.
- `note` (optional) shows a highlighted label, for example `Impact Case Study coming soon`.
- `involve` (optional) shows under "How you can help".
- `when` (optional) is free text, for example `Spring term 2027`.
- `link` (optional) adds a "Get involved" button, such as a link to a form.
- `id` gives the project its own page (`project.html?id=…`) and a "View project" button. Use short lowercase words with hyphens, e.g. `middle-school`.
- `details` (optional) is a longer write-up for the project page. If it's missing, the page uses `description`.
- `timeline` (optional) is a list of steps: `{ "date": "Spring term 2027", "label": "…", "done": false }`.
- To link an event to a project, add `"project": "<the project's id>"` to the event. It then shows on the project page, and the event card gets a "Part of: …" link.

### Video template (Learning tab)

```json
{ "type": "video", "title": "…", "video": "https://youtu.be/…", "description": "…" }
```

Paste any YouTube link into `video`. The share link from the YouTube app works.

### Contact button

Put an email address in `"contactEmail"` at the top of the file to show a "Get in touch" button. Leave it as `""` to hide the button.

## Privacy

This repository is **public**. Never add pupils' names, family details, phone numbers or anything personal. Stick to general community information.

## Hosting

The site is served by GitHub Pages from the `main` branch (Settings → Pages).
