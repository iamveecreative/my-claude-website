# ACEPREP

Practice-test website for the **CLEP Introduction to Educational Psychology** exam: topic practice, timed full practice tests, detailed answer explanations, progress dashboard, study tools and a study plan.

> The 18 questions included are **original sample questions**. They are not College Board questions, and practice scores are not official CLEP scores.

It is plain HTML, CSS and JavaScript. There is no build step and nothing to install.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Framework

Plain **HTML, CSS and vanilla JavaScript**. It is not React or Vite. There are no dependencies, no `package.json` and no build step, so the folder you upload is the finished website. All paths are relative, so it works at `https://<user>.github.io/<repo>/` and on a custom domain.

## Deploy to GitHub Pages

1. Create a new **public** repository on github.com (for example `aceprep`). Do not tick "Add a README".
2. Unzip the download. Upload the **contents** of the `site` folder (so `index.html` is at the top level of the repository) using **Add file, Upload files**, or with git:
   ```bash
   cd site
   git init
   git add .
   git commit -m "ACEPREP first version"
   git branch -M main
   git remote add origin https://github.com/<your-username>/aceprep.git
   git push -u origin main
   ```
3. In the repository go to **Settings, Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose branch **main** and folder **/ (root)**, then **Save**.
4. Wait one to two minutes, then open `https://<your-username>.github.io/aceprep/`. The Pages settings screen shows the exact link once it is live.

If the page is blank or unstyled, check that `index.html` is in the repository root and not inside a subfolder. After any later change, upload or push again and wait about a minute.

Optional: `.github/workflows/pages.yml` deploys with GitHub Actions instead. To use it, set **Source** to **GitHub Actions**.

## Project structure

```
index.html            Page shell: header, <main id="app">, footer, script tags
css/styles.css        All styling (colours are variables at the top, with dark mode)
data/
  sample-question.json  Example of the question format for the admin importer
js/
  data/
    topics.js         The nine content areas and weights
    questions.js      The question bank (add questions here)
    study-content.js  Theorists and comparison cards
  helpers.js          localStorage helpers (L, S), escaping, formatting
  engine.js           Starting tests, shuffling, scoring and submission
  actions.js          What each button does (data-a="name" calls A.name)
  progress.js         Per-topic stats, streak, status labels
  pages.js            Page templates (one function per route)
  test-ui.js          Timer ticks and the live test screen
  router.js           Navigation, hash router, click handler (loaded last)
```

Script order in `index.html` matters. The files share one global scope, so data loads first and `router.js` loads last.

## How it works

- **Routing:** `#home`, `#guide`, `#topics`, `#topic-0` to `#topic-8`, `#tests`, `#mocks`, `#take`, `#results`, `#progress`, `#tools`, `#about`, `#book`, `#profile`, `#admin`.
- **Timer:** a saved end timestamp (`end` in the saved session) is compared to the clock every half second, so refreshing never restarts it. Warnings appear at 15 and 5 minutes on tests of 20 minutes or more. The test auto-submits at zero.
- **Storage:** progress lives in the browser's `localStorage` (keys start with `ap_`). Reading and writing go through `L()` and `S()` in `helpers.js`, so you can swap those for Supabase calls later.

## Add questions

**Option A: edit the file.** Add a row to `js/data/questions.js`:

```js
["S019", 2, "Intermediate", "Question text",
 ["Option A", "Option B", "Option C", "Option D"], 1,
 "Explanation of the correct answer.",
 ["Why A is wrong", "Why B is right", "Why C is wrong", "Why D is wrong"],
 "Exam clue", "Related concept"],
```

The second value is the topic index (0 = Individual Differences, 1 = Cognitive, 2 = Development, 3 = Testing, 4 = Behavioral, 5 = Motivation, 6 = Pedagogy, 7 = Research, 8 = Multiculturalism). The sixth value is the index of the correct option (0 = A).

**Option B: use the admin page.** Open `#admin`, paste JSON in the format of `data/sample-question.json` and click Import. These questions are saved only in that browser.

## Before launch

- **Admin page:** `#admin` has no access control. Put it behind real authentication (for example Supabase with an admin role) or remove it.
- **Accounts:** there is no login. Add Supabase auth and a progress table to sync across devices.
- **Mock exams:** five slots are locked until the bank has about 100 questions.
- **Companion book:** add the link in the `book` page in `js/pages.js`.
- **Never** put secret API keys in these files. Use a backend or environment variables.
