# VU23522 class paper

The student homepage for VU23522 Read and write simple informational texts (Term 1 2027).
It lists every `vu23522...` activity repo as cards inside nine lesson sections, in the North Shore News look.

Student link: https://teacherfrances.github.io/vu23522/

## How new activities appear

1. Make a new repo whose name starts with `vu23522` (capital letters are fine).
2. Upload the activity and name the file `index.html`.
3. Turn on GitHub Pages for it (Settings > Pages > Deploy from a branch > main > Save).
4. That's it. It shows on the homepage by itself.

Two things keep the list up to date:

- **The live check** in `index.html` asks GitHub for new repos when someone opens the page
  (every 10 minutes per device). Tap **Look for new activities** on the homepage to check straight away.
  A brand-new repo can take a few minutes to show, because GitHub needs time to switch on Pages and add the repo to its search.
- **The automatic update** (`.github/workflows/update-activities.yml`) checks your repos every 15 minutes
  and saves the list in `activities.json`, so every device gets it. To run it now: Actions tab > Update activity list > Run workflow.

GitHub pauses scheduled updates if a repo has no changes for 60 days (for example over the holidays).
If that happens, the Actions tab shows a yellow banner: click **Enable workflow**. The live check keeps working in the meantime.

## Suggested repo names

| Activity | Repo name |
|---|---|
| Lesson 1 The Newsroom | `vu23522lesson1newsroom` |
| Lesson 2 The Paper Round | `vu23522lesson2paperround` |
| Lesson 3 slides | `vu23522lesson3deck` |
| Lesson 3 revision | `vu23522lesson3revision` |

## How the homepage sorts things

| Repo name contains | Shown as |
|---|---|
| `lesson1`, `lesson2` ... (also `lesson_4`, `lesson-4`) | That lesson's section |
| no lesson number | Extra practice |
| `deck` or `slides` | Lesson slides |
| `jeopardy` or `board` | Double Jeopardy |
| `escape` | Escape room |
| `phone` | Phone game |
| `quiz` | Quiz |
| `record`, `sayit`, `pronun`, `speak` | Speaking practice |
| `write`, `writing`, `draft` | Writing practice |
| `game`, `newsroom`, `paperround`, `round`, `mystery`, `capsule`, `curator`, `market`, `story` | Story game |
| `revision`, `revise`, `review` | Revision |
| anything else | Activity |

- The card name comes from the `<title>` of the activity page. "The Newsroom: VU23522 Lesson 1 What's on?" shows as "The Newsroom".
- The nine lesson names are set in `settings.json`. Lessons with no activities yet show as "Coming soon".
- Activities made in the last 14 days show in **Stop press** and get a NEW tag.

## Changing things (settings.json)

```json
{
  "prefix": "vu23522",
  "hide": ["vu23522oldtest"],
  "titles": { "vu23522lesson2paperround": "The Paper Round" },
  "types": { "vu23522lesson4thing": "game" },
  "lessonNames": { "1": "What's on?", "2": "Get the gist" }
}
```

- `hide`: repos to leave off the homepage.
- `titles`: a different name to show for a repo.
- `types`: a different card type (deck, game, revision, jeopardy, escape, phone, write, quiz, speak, other).
- `lessonNames`: the name for each lesson section.

Saving this file runs the update straight away.

## The bookmark icon

`favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`
and `site.webmanifest` give the page its own icon in browser tabs, bookmarks and on a phone home screen.
Keep them in the main folder next to `index.html`.

## If the Actions tab is empty

The `.github` folder is hidden on most computers, so it often does not upload.
Make it by hand:

1. In the repo, click **Add file > Create new file**.
2. Type the name `.github/workflows/update-activities.yml`
3. Paste in everything from `setup/update-activities.yml` (it is the same file).
4. Click **Commit changes**.

Then go to Settings > Actions > General > Workflow permissions, choose **Read and write permissions**, and click Save.
