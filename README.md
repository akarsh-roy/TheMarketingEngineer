[day-02-gtm-datalayer-ga4-git.md](https://github.com/user-attachments/files/35532850/day-02-gtm-datalayer-ga4-git.md)# TheMarketingEngineer
This repo is for document my learning journey. 1 note everyday

[Uploading day-02-g# Day 2 — Tags, Triggers, Variables, dataLayer Events, Debugging, and Git

> **Goal of Day 2:** By tonight you should be able to (1) explain how GTM decides *when* to fire something, (2) push your own events into the dataLayer, (3) send them to GA4 through GTM, (4) prove it works using Preview mode and DebugView, and (5) save all your notes in a Git repo.
>
> **Prerequisite (Day 1):** You already met GTM, the dataLayer, GA4 events/parameters, and browser-side vs server-side. Day 2 is where you actually *build*.
>
> **Time plan (~12 h):** Layer 0 (30m) · Layer 1 (1.5h) · Layer 2 (2h) · Layer 3 (2h) · Layer 4 (2h) · Layer 5 (1.5h) · Layer 6 (1.5h) · Layer 7 (1h) · Review (30m)
>
> **Note on resources:** Links below were checked at the time of writing. For YouTube I give the **channel + exact search title** instead of a raw URL, because video links change; search that title on YouTube and pick the one from that channel.

---

## Layer 0 — Setup (do this first, 30 min)

You need a **sandbox website** to practice on. Never practice on a client's live site.

**Option A (easiest):** Make a free one-page site on GitHub Pages (you will do this in Layer 7, so you can come back here).
**Option B:** Any simple HTML page on your laptop opened via a local server.

You also need:

| Thing | Where | Cost |
|---|---|---|
| GTM account + a *Web* container | tagmanager.google.com | Free |
| GA4 property + a *Web data stream* (gives you a `G-XXXXXXX` Measurement ID) | analytics.google.com | Free |
| Chrome browser | | Free |
| Git installed | git-scm.com | Free |
| Code editor (VS Code) | code.visualstudio.com | Free |

**Study:**
- 📺 YouTube — channel **Analytics Mania**, search: *"Google Tag Manager Tutorial for Beginners - With Google Analytics 4 Examples"* (chapters include account setup, installing GTM, and "Temporarily inject GTM container" which is handy if you have no site).

---

## Layer 1 — The GTM Machine: Tags, Triggers, Variables

### 1.1 The one-sentence version
> **A Tag is *what* to do. A Trigger is *when* to do it. A Variable is *the data* needed to do it.**

### 1.2 Analogy (kitchen)
- **Tag** = cooking a dish (send a GA4 event, fire a Meta pixel).
- **Trigger** = the order ticket arriving ("Table 5 ordered pasta").
- **Variable** = the details on the ticket (which dish, how spicy, table number).

No ticket → nothing gets cooked. A ticket with missing details → wrong dish.

### 1.3 Tags
- A snippet of code/config GTM runs on your page.
- Examples: *Google tag* (GA4 base), *GA4 Event*, Meta Pixel, LinkedIn Insight, Custom HTML.
- A tag **never fires on its own**. It needs at least one trigger.

### 1.4 Triggers
A trigger = **event type** + **optional conditions**.

| Trigger type | Fires when |
|---|---|
| Page View → Initialization / Consent Initialization / Page View / DOM Ready / Window Loaded | Page loads (these differ in timing) |
| Click → All Elements / Just Links | A user clicks |
| Form Submission | A form is submitted (unreliable on modern sites — dataLayer is better) |
| Scroll Depth | User scrolls 25/50/75/90% |
| **Custom Event** | A `dataLayer.push({event: 'xyz'})` happens with that exact event name |
| Timer, Element Visibility, YouTube Video, History Change | Self-explanatory |

**Key rule:** The **Custom Event** trigger is the bridge between *your website's code* and *GTM*. You will use it constantly.

**Conditions example:** "Fire on Custom Event `generate_lead` **only if** Page Path contains `/pricing`."

### 1.5 Variables
Two flavours:
- **Built-in variables** — GTM gives them free (Page URL, Page Path, Click Text, Click URL, Click ID, Click Classes, Scroll Depth Threshold…). You must **enable** them: *Variables → Configure*.
- **User-defined variables** — you create them. The most important ones for a marketing engineer:
  - **Data Layer Variable** — reads a key from the dataLayer (e.g. `product_name`).
  - **Constant** — store your GA4 Measurement ID once, reuse everywhere.
  - **Lookup Table** — "if X then Y" mapping.
  - **Custom JavaScript** — advanced; later.
  - **1st-party cookie / DOM Element / JavaScript Variable** — read from the page.

### 1.6 The firing logic (memorise)
```
Something happens on page
   → GTM sees an event (e.g. 'gtm.click' or your custom 'generate_lead')
   → Checks every trigger: does the event type match + conditions pass?
   → If yes → fires every tag attached to that trigger
   → Tags read Variables to fill in their settings
```

### 1.7 Exercise 1 (45 min)
1. In your container, enable all built-in **Click** and **Page** variables.
2. Create a **Constant** variable named `const - GA4 ID` with your `G-XXXXXXX`.
3. Create a **Google tag** using that constant, trigger: *Initialization – All Pages*.
4. Open **Preview**, enter your sandbox URL, confirm the tag shows under "Tags Fired".
5. Don't publish yet. Just observe.

### 1.8 Study
- 📺 **Analytics Mania** — search: *"Tags, Triggers, and Variables in Google Tag Manager - Lesson 4"* (~42 min, covers all three with demos).
- 📖 Official concept docs: search *"Tag Manager Help — Tags, triggers, variables"* on support.google.com/tagmanager.
- 📖 Simo Ahava's *"100 Google Tag Manager learnings"* — skim, don't read all: https://www.simoahava.com/analytics/100-google-tag-manager-learnings/

---

## Layer 2 — The dataLayer in Depth

### 2.1 What it is
A JavaScript **array** on the page, named `dataLayer`, where your website *drops messages* for GTM to read. GTM listens to it.

Think: a **mailbox** between your website and GTM.

### 2.2 The 3 rules that prevent 90% of bugs
1. **Create it above the GTM snippet:**
   ```html
   <script>
     window.dataLayer = window.dataLayer || [];
   </script>
   <!-- Google Tag Manager snippet goes AFTER this -->
   ```
2. **Never overwrite it.** `dataLayer = [{...}]` destroys earlier messages. Always use `.push()`.
3. **Names are case-sensitive.** `dataLayer` ≠ `datalayer`. `'pageTitle'` ≠ `'pagetitle'`. Variable names need quotes if they contain hyphens.

(Google's official troubleshooting section says exactly these.)

### 2.3 Two kinds of pushes

**A) Variable push (sets data, doesn't trigger anything by itself):**
```js
dataLayer.push({
  'pageCategory': 'pricing',
  'visitorType': 'customer'
});
```

**B) Event push (has an `event` key → can trigger tags):**
```js
dataLayer.push({
  'event': 'generate_lead',
  'form_name': 'contact_us',
  'lead_value': 50
});
```

### 2.4 How GTM processes it
- Messages are processed **one at a time, first-in-first-out**.
- If a message has an `event` key, GTM checks triggers *right then* and fires matching tags.
- GTM keeps an internal **data model**: for each key, it remembers the **most recent value**. This is what a Data Layer Variable reads (not the raw array).
- Variables set on one page **do not survive** to the next page. If it's needed on every page, push it on every page.

### 2.5 Why you must clear ecommerce data (preview)
For ecommerce (`items` arrays), the data model *merges* old and new objects. Fix = push `{ecommerce: null}` before each ecommerce push. We will do this properly on a later day; just remember the phrase.

### 2.6 Exercise 2 (1 h)
In your sandbox HTML page, add:
```html
<button onclick="dataLayer.push({
  'event': 'cta_click',
  'cta_text': 'Get Started',
  'cta_location': 'hero'
});">Get Started</button>
```
Then in the browser console (Chrome → F12 → Console) type:
```js
dataLayer
```
Click the button and type `dataLayer` again. You should see your object appear. **Screenshot it into your notes.**

### 2.7 Study
- 📖 **Official Google doc — The data layer:** https://developers.google.com/tag-platform/devguides/datalayer (read fully; it is short and exact)
- 📖 **Simo Ahava — The Data Layer:** https://www.simoahava.com/analytics/data-layer/
- 📖 **Simo Ahava — JavaScript 101 for GTM (Part 1):** https://simoahava.com/analytics/javascript-101-gtm-part-1 — read this because you are a beginner and the dataLayer is just JavaScript arrays/objects.
- 📺 **Simo Ahava** (YouTube channel) — search: *"Simo Ahava data layer explained"*; or **Analytics Mania** search: *"What is the Data Layer"*.

---

## Layer 3 — Connecting dataLayer → GTM → GA4

### 3.1 The full pipeline
```
Website button click
  → dataLayer.push({event:'cta_click', cta_text:'Get Started'})
  → GTM Custom Event trigger  (event name = cta_click)
  → GA4 Event tag (event name = cta_click, params from Data Layer Variables)
  → GA4 receives event with parameters
```

### 3.2 Build it, step by step
1. **Variables** → New → *Data Layer Variable*
   - Name: `dlv - cta_text` · Data Layer Variable Name: `cta_text`
   - Repeat for `cta_location`.
2. **Trigger** → New → *Custom Event*
   - Event name: `cta_click` (must match exactly) · Fires on: All Custom Events.
   - Name it `CE - cta_click`.
3. **Tag** → New → *Google Analytics: GA4 Event*
   - Configuration/Measurement ID: your `const - GA4 ID`
   - Event name: `cta_click`
   - Event parameters: `cta_text` → `{{dlv - cta_text}}`, `cta_location` → `{{dlv - cta_location}}`
   - Trigger: `CE - cta_click`.
4. Name everything with a **convention** (`type - description`). Future-you will thank you.

### 3.3 GA4 event naming rules (so GA4 doesn't ignore you)
- Use `snake_case`, letters/numbers/underscores, start with a letter.
- Don't use reserved names/prefixes (`google_`, `ga_`, `firebase_`).
- Prefer **recommended events** (`login`, `sign_up`, `generate_lead`, `purchase`, `search`) when one fits — GA4 gives them built-in meaning.
- A **custom parameter is NOT visible in reports** until you register it as a **Custom Dimension** (GA4 → Admin → Custom definitions). Data is collected without registering but won't show in standard reports/Explorations. This confuses everyone once.

### 3.4 Exercise 3 (1 h)
Build the pipeline above end-to-end. Then add a **second** push for `generate_lead` and wire it too (reuse the same pattern).

### 3.5 Study
- 📺 **Analytics Mania** — *"Google Tag Manager Tutorial for Beginners - With Google Analytics 4 Examples"* — chapters: "Introduction to Google Analytics 4 event tracking", "Triggers + event tracking in GA4".
- 📖 Google: GA4 event naming rules — search *"[GA4] Event naming rules"* on support.google.com/analytics.
- 📖 Analytics Mania blog (analyticsmania.com) — search the site for *"GA4 custom event GTM"* and *"custom dimensions GA4"*.

---

## Layer 4 — Debugging (the skill that makes you employable)

**Rule: if you didn't see it in Preview and DebugView, it doesn't work.**

### 4.1 GTM Preview mode (Tag Assistant)
- Click **Preview** in GTM → enter site URL → a connected Tag Assistant window opens.
- Left side = **timeline of events** (Container Loaded, DOM Ready, Window Loaded, your `cta_click`…).
- Click any event → tabs: **Tags** (fired / not fired), **Variables** (values at that moment), **Data Layer** (the pushed object), **Errors**.
- If a tag says **Not Fired**, click it → it shows *which trigger condition failed*. This is the fastest way to debug.

### 4.2 GA4 DebugView
- GA4 → Admin → **DebugView**.
- Turned on automatically when you use GTM Preview (Tag Assistant adds the debug parameter).
- Shows events **in real time** with their parameters. Click an event → see params.
- Won't show events if consent mode blocks analytics, or privacy controls block it.

### 4.3 Chrome console checks
```js
dataLayer                 // see the whole array
dataLayer.push({event:'test_event'})   // manually fire one
```

### 4.4 Common bugs checklist
| Symptom | Likely cause |
|---|---|
| Event in dataLayer, tag doesn't fire | Event name typo or case mismatch in trigger |
| Variable shows `undefined` | Wrong key name, or pushed *after* the tag fired |
| Works in Preview, not live | You forgot to **Submit/Publish** the container |
| Nothing in DebugView | Ad blocker, consent blocking, or wrong Measurement ID |
| Param missing in GA4 reports | Not registered as Custom Dimension (or 24h delay) |
| Everything broke after a dev change | Someone wrote `dataLayer = [...]` and overwrote it |

### 4.5 Exercise 4 (1 h)
Break things on purpose: change the trigger event name to `cta_clik`, observe "Not Fired" and the reason. Fix it. Repeat with a wrong variable key. **Write what you saw in your notes — this is the learning.**

### 4.6 Study
- 📖 Official: **Monitor events in DebugView:** https://support.google.com/analytics/answer/7201382
- 📺 **Analytics Mania** — *"Google Tag Manager Tutorial for Beginners"* chapters: "Testing tags + Preview mode" and "Preview and Debug mode".
- 📺 **Julius Fedorovicius / Analytics Mania** — search: *"GA4 DebugView how to use"*.

---

## Layer 5 — Publishing, Versions, and Workspaces (safe habits)

- **Workspace** = your draft area. Multiple people can have their own.
- **Submit** → creates a **Version** (a snapshot). Give it a clear name + description ("Added cta_click event, GA4").
- **Publish** = make that version live. **Rollback** = publish an older version.
- **Never** publish untested changes to a client container. Use Preview first, then a QA checklist.
- You can **Export container** as a `.json` file (Admin → Export Container). **That JSON is what you will store in Git** (Layer 6/7).

### Exercise 5 (30 min)
Submit your work as version 1 with a proper description. Then export it as JSON and save to your laptop.

### Study
- 📺 **Analytics Mania** — chapter "Publish tags" in the beginner course above.
- 📖 Search Google: *"Tag Manager Help — Create, preview, and publish container versions"*.

---

## Layer 6 — Git & GitHub From Zero

### 6.1 Why a marketing engineer needs Git
- **Version history** of your notes, tracking plans, GTM container exports, scripts.
- **Undo** anything.
- Agents (Claude Code etc.) work directly with Git repos — this is core to your long-term "multi-agent marketing team" goal.

### 6.2 Vocabulary (plain English)
| Term | Meaning |
|---|---|
| **Repository (repo)** | A project folder Git tracks |
| **Commit** | A saved snapshot with a message |
| **Branch** | A parallel copy to try changes safely (default is `main`) |
| **Remote** | The copy on GitHub |
| **Push / Pull** | Upload / download commits to/from the remote |
| **Clone** | Download a whole repo |
| **Pull Request (PR)** | "Please review and merge my branch into main" |
| **Staging area** | The waiting room before a commit |

### 6.3 The 6 commands that cover 80% of life
```bash
git init                      # make this folder a repo
git status                    # what changed?
git add file.md               # stage a file   (or: git add .  for everything)
git commit -m "Add day 2 notes"   # snapshot
git push                      # send to GitHub
git pull                      # get latest from GitHub
```
First-time setup (once):
```bash
git config --global user.name "Roy"
git config --global user.email "you@example.com"
```

### 6.4 Branching in 4 commands
```bash
git switch -c day2-notes      # create + move to new branch
# ...edit, add, commit...
git push -u origin day2-notes # publish branch
# then open a Pull Request on github.com and merge
```

### 6.5 The mental model
```
Working folder  --git add-->  Staging  --git commit-->  Local history  --git push-->  GitHub
```

### Exercise 6 (1 h)
1. Create a GitHub account (if not done).
2. Do the official **Hello World** tutorial in the browser (no command line needed): https://docs.github.com/get-started/using-github/hello-world
3. Then repeat the same idea locally with the 6 commands above.

### Study
- 📖 **GitHub Docs — Hello World:** https://docs.github.com/get-started/using-github/hello-world
- 📖 **GitHub Docs — Start your journey (account, profile, upload a project):** https://docs.github.com/get-started/quickstart
- 📖 **Beginner cheat-sheet repo:** https://www.github.com/Clifftech123/Git-and-GitHub-for-Beginners
- 📺 YouTube — **freeCodeCamp.org**, search: *"Git and GitHub for Beginners - Crash Course"*.
- 📺 YouTube — channel **Fireship**, search: *"Git it? Git explained in 100 seconds"* (short and clear) — optional.

---

## Layer 7 — Your Marketing-Engineering Repo (put it all together)

### 7.1 Suggested folder structure
```
marketing-engineering/
├── README.md
├── notes/
│   ├── day-01-gtm-ga4-basics.md
│   └── day-02-gtm-datalayer-ga4-git.md     <- this file
├── gtm/
│   └── containers/
│       └── sandbox-v1.json                 <- exported GTM container
├── tracking-plan/
│   └── events.md                           <- event names + parameters table
└── sandbox-site/
    └── index.html                          <- practice page with dataLayer pushes
```

### 7.2 Tracking plan template (`tracking-plan/events.md`)
A **tracking plan** is the single most professional artifact in this field. Start it now:

| Event name | Trigger (what the user does) | Parameters | Where fires | GA4 recommended? | Status |
|---|---|---|---|---|---|
| `cta_click` | Click hero button | `cta_text`, `cta_location` | Home | No (custom) | Built |
| `generate_lead` | Submit contact form | `form_name`, `lead_value` | /contact | Yes | Planned |

### 7.3 Commands to run
```bash
mkdir marketing-engineering && cd marketing-engineering
git init
# add this file under notes/
git add .
git commit -m "Day 2: GTM triggers, dataLayer, GA4 events, debugging, git"
# create empty repo on GitHub, then:
git remote add origin https://github.com/<your-username>/marketing-engineering.git
git branch -M main
git push -u origin main
```
> Tip: make the repo **Private** if it will ever hold client container exports. Never commit passwords, API keys, or client personal data.

### 7.4 Host the sandbox site (free)
GitHub repo → Settings → **Pages** → deploy from `main` branch. You get a public URL to test GTM Preview against.

### 7.5 Commit habit
Small commits, clear messages: `"Add cta_click GA4 event to tracking plan"` beats `"update"`.

---

## Day 2 Review — Self-Test (write answers in your own words)

1. What is the difference between a tag, a trigger, and a variable?
2. Why must `window.dataLayer = window.dataLayer || []` come before the GTM snippet?
3. Why is `dataLayer = [...]` dangerous?
4. What makes a dataLayer push able to fire a trigger?
5. Which GTM trigger type listens for your own pushed event names?
6. A tag shows "Not Fired" in Preview — what do you click first?
7. Where do you see events live in GA4?
8. Why might a custom parameter not appear in a GA4 report?
9. What is the difference between a commit and a push?
10. What file from GTM would you store in Git, and why?

## Day 2 Checklist
- [ ] GTM + GA4 + sandbox page ready
- [ ] Built Google tag with Constant variable
- [ ] Pushed `cta_click` from the page; saw it in console
- [ ] Custom Event trigger + Data Layer Variables + GA4 Event tag built
- [ ] Verified in Preview **and** DebugView
- [ ] Broke and fixed at least 2 things on purpose
- [ ] Submitted a named GTM version, exported container JSON
- [ ] Created GitHub repo, committed, pushed this file
- [ ] Started `tracking-plan/events.md`

## My Notes / Doubts (fill as you go)
-
-

## Preview of Day 3 (suggested)
Ecommerce dataLayer (`items`, `{ecommerce:null}`), consent mode basics, custom dimensions in depth, and what server-side GTM actually changes.
tm-datalayer-ga4-git.md…]()

