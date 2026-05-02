# Family Planner — Specification

A file-based, Claude Code-powered weekend activity planner. Personalizes event recommendations using family member profiles, activity history, and curated local sources. Designed to run entirely from the terminal via Claude Code skills.

**Why file-based?** Claude Code can read, write, and reason over plain markdown files directly. Storing all data as files means no database, no backend, and no API keys — just a folder Claude can work with natively. It also means everything is human-readable, git-trackable, and portable.

---

## Project Structure

```
family-planner/
├── .claude/
│   └── skills -> ../skills       # symlink (relative) to project skills dir
├── .gitignore                    # ignores .DS_Store
├── CLAUDE.md                     # context file read by Claude on startup
├── README.md                     # human-facing project overview
├── SPEC.md                       # this file
├── planner.md                    # main planner profile (created by /setup)
├── profiles/                     # one .md file per family member
│   └── .keep
├── history/                      # one .md file per month of activity history
│   └── .keep
├── skills/                       # Claude skill definitions
│   ├── setup/
│   │   └── SKILL.md
│   ├── add-family-member/
│   │   └── SKILL.md
│   ├── add-source/
│   │   └── SKILL.md
│   ├── weekend-planner/
│   │   └── SKILL.md
│   └── log-weekend/
│       └── SKILL.md
├── sources/                      # curated event source list
│   └── .keep
└── output/                       # generated weekend plans
    └── .keep
```

---

## Components

### `.claude/`

**Role:** Project-level Claude Code configuration directory.

**Why it exists:** Claude Code looks for a `.claude/` directory at the project root to load project-specific settings and skills. Without it, the skills defined in this repo would not be available as slash commands when working in this project.

**Why the symlink?** Skills live in `./skills/` so they are version-controlled alongside the rest of the project. The symlink at `.claude/skills -> ../skills` is a relative pointer that tells Claude Code to load skills from the project's own `skills/` directory. This avoids duplicating files and keeps skills co-located with the project they belong to.

```bash
mkdir .claude
ln -s ../skills .claude/skills
```

---

### `CLAUDE.md`

**Role:** The AI's orientation document — loaded automatically by Claude Code at the start of every session.

**Why it exists:** Without `CLAUDE.md`, Claude has no awareness of the project's structure or purpose. It would treat the directory as a generic folder and require the user to explain the context on every session. `CLAUDE.md` eliminates that overhead by telling Claude what each folder means, what it should do when asked about weekend activities, and how the pieces fit together.

**What it contains:** A directory map with descriptions of each folder's purpose, and a simple four-step workflow Claude should follow when generating activity recommendations.

---

### `planner.md`

**Role:** The master configuration for the planner — who is running it, where they live, what their constraints are, and what a good weekend looks like to them.

**Why it's separate from family profiles:** The planner is the operator of the system, not just a participant. Their profile contains logistics (location, travel radius, budget, planning window, recurring commitments) that shape every recommendation, independent of any individual family member's preferences. Keeping it separate makes it easy to update planner-level settings without touching family profiles, and makes the distinction clear to Claude when it loads context.

**Created by:** `/setup`

```markdown
# Planner Profile

**Name:** [name]
**Location:** [city, neighborhood or region]
**Max Travel Distance:** [e.g. 30 minutes, open to day trips]
**Budget:** [e.g. free–$50 per outing, no limit]
**Planning Window:** [e.g. Friday evening for the weekend ahead]

## Great Weekend
[A sentence or two describing what a great weekend looks like]

## Recurring Commitments
- [commitment 1]

## Notes
[Anything else relevant to planning]
```

Omit any section with nothing to say.

---

### `profiles/`

**Role:** The personalization layer. One markdown file per family member, describing who they are and what they like.

**Why it exists:** Generic activity recommendations are low-value — they optimize for the average person, not your family. Profiles give Claude the context it needs to filter and rank activities specifically for the people who will actually attend. A toddler's profile will filter out long hikes; a teenager's will filter out children's museum events. The more detailed the profiles, the more tailored the output.

**Why one file per person:** Separate files make it easy to add, update, or remove individual members without touching others. Claude can also load and reason over them independently, which makes it straightforward to note which specific family members an activity is best suited for.

**Created by:** `/setup` or `/add-family-member`

```markdown
# [Name]

**Role:** [e.g. child, parent, partner]
**Age:** [age or range]

## Interests
- [interest 1]

## Activity Preferences
- [preference 1]

## Avoid
- [thing to avoid]

## Constraints
- [constraint]

## Favorite Past Activities
- [activity]
```

Omit any section with nothing to say.

---

### `sources/sources.md`

**Role:** The trusted list of websites and calendars Claude searches when finding activities.

**Why it exists:** Without a curated source list, Claude would perform generic web searches and return inconsistent, poorly localized results. Curated sources are known to be locally relevant, regularly updated, and event-focused. They act as a signal that "these are the places worth checking" — the same way a local parent might say "always check The Stranger and Seattle's Child before looking anywhere else."

**Why user-curated rather than auto-generated:** The user knows their city and what sites they trust. A source that's great for one city may not exist in another. User approval also prevents low-quality or stale sources from polluting results. The `/add-source` skill makes it easy to add sources by URL or have Claude research options — but the user decides what gets saved.

**Created by:** `/setup` or `/add-source`

```markdown
# Sources

## [City / Region]

- [Source Name](URL) — [one-line description of what it covers]
```

---

### `history/`

**Role:** The memory layer. Records past events attended and whether the family liked them.

**Why it exists:** Without history, the planner has no way to learn. It would recommend the same events repeatedly, suggest things the family didn't enjoy, and have no sense of what patterns have worked. History enables the planner to get smarter over time — down-ranking repeats and anything similar to disliked events, up-ranking activities similar to ones rated positively.

**Why one file per month:** Monthly files keep history scannable and avoid a single file growing unwieldy. Claude can efficiently read the last few months of history without loading years of data. Older files naturally fade in relevance.

**Written by:** `/weekend-planner` when the user provides feedback

```markdown
## [Event Name]
**Date:** YYYY-MM-DD
**Rating:** 👍 / 👎
**Notes:** [optional]
```

---

### `output/`

**Role:** The archive of generated weekend plans.

**Why it exists:** Saving plans to files serves two purposes. First, it gives the user a record they can refer back to — useful when someone asks "what did we do that weekend in April?" Second, it gives Claude a persistent artifact from each planning session that could be used in future context if needed. Plans are not loaded automatically by Claude; they are reference documents.

**Filename convention:** `YYYY-MM-DD-weekend.md` using the Saturday date makes plans easy to find chronologically and unambiguous.

**Written by:** `/weekend-planner`

```markdown
# Weekend Plan — [Month Day–Day, Year]

## Why These Were Picked
[2–3 sentences on what was optimized for]

---

## Saturday, [Month Day]

### 1. [Event Name] ⭐⭐⭐
**When:** [time]
**Where:** [location]
**Cost:** [free / $X per person]
**Best for:** [family members]
**Why:** [1–2 sentences]
[URL]

---

## Sunday, [Month Day]

### 1. [Event Name] ⭐⭐⭐
...

---

## Also Worth Considering
[2–3 backup options with a one-liner each]
```

Star ratings: ⭐⭐⭐ great fit, ⭐⭐ good fit, ⭐ worth considering.

---

## Skills

**Role:** Skills are the verbs of the system — they tell Claude how to perform specific tasks. Each skill is a `SKILL.md` file inside `skills/<skill-name>/`, invoked as a slash command in Claude Code (e.g. `/setup`).

**Why skills instead of just prompting?** Skills make repeatable workflows consistent and shareable. Without a skill, the user would need to re-explain the same multi-step process every session. A skill encodes the behavior once and makes it available on demand with a single command. Skills are also version-controlled alongside the project, so they evolve with it.

---

### `/setup`

**File:** `skills/setup/SKILL.md`

**Role:** The front door. Gets the project from zero to usable in a single session without requiring the user to understand the underlying file structure.

**Why it exists:** A new user should not need to manually create `planner.md`, write profile files, or know where `sources.md` lives. Setup encapsulates all of that into a guided, conversational experience. The one-question-at-a-time approach prevents information overload and produces better, more thoughtful answers than presenting a form.

**Why three phases?** The planner profile (logistics), family profiles (personalization), and sources (search scope) are the three independent inputs the system needs before it can produce useful output. Setup collects all three in a logical order: establish the operator first, then the participants, then the search space.

**Phases:**

- **Phase 1 — Planner Profile:** Collects name, location, max travel distance, budget, planning window, recurring commitments, and a description of a great weekend. Saves to `./planner.md`.
- **Phase 2 — Family Members:** Asks who is in the family, then interviews each member one at a time using the same flow as `/add-family-member`. Saves each to `./profiles/<name>.md`.
- **Phase 3 — Sources:** Offers to research sources automatically based on location, or accepts URLs from the user. Saves to `./sources/sources.md`.

On re-run: reads existing files and skips already-answered questions. Offers to update instead of overwrite.

On completion: summarizes files created and prompts user to run `/weekend-planner`.

---

### `/add-family-member`

**File:** `skills/add-family-member/SKILL.md`

**Role:** Adds or updates a single family member profile at any time after initial setup.

**Why it exists:** Families change. A new child is born, a grandparent joins for the summer, a teenager's interests shift. `/add-family-member` allows the profile library to stay current without re-running the full setup wizard.

**Why conversational, one question at a time?** Profile quality matters more than profile completeness. Asking one question at a time produces more thoughtful, specific answers than presenting a form. It also allows Claude to adapt — if someone mentions a child loves soccer, Claude can ask which sports specifically rather than asking generic "interests" questions. A richer profile produces better recommendations.

Interview topics (woven naturally, not as a rigid checklist):
1. Name
2. Role / relationship
3. Age or age range
4. Interests and hobbies
5. Activity preferences (outdoor/indoor, active/relaxed, arts/sports, social/quiet)
6. Things they don't enjoy
7. Constraints (allergies, mobility, nap schedules, dietary needs)
8. Favorite past activities

Saves to `./profiles/<first-name-lowercase>.md`. Offers to add another member after saving.

---

### `/add-source`

**File:** `skills/add-source/SKILL.md`

**Role:** Expands the search scope by adding new trusted event sources.

**Why it exists:** The quality of weekend recommendations is directly tied to the quality of sources. A sparse or outdated source list produces generic output. `/add-source` gives the user an easy way to grow the source library over time as they discover new sites, or to let Claude research options when they don't have a specific URL in mind.

**Why two modes?** Different users have different starting points. A user who already follows local event sites can add them directly by URL. A user new to the area or unfamiliar with local resources can ask Claude to research options — Claude searches the web, filters for quality, and lets the user approve before anything is saved.

**Mode 1 — URL provided:**
1. Fetch and validate the URL as a useful event source
2. Ask what it's best for if not obvious
3. Check `./sources/sources.md` for duplicates
4. Append to `./sources/sources.md`

**Mode 2 — Research mode:**
1. Ask for city/region and focus areas if not clear from context
2. Web-search for 5–8 high-quality, locally focused, regularly updated event sources
3. Present list with one-line descriptions
4. Add user-approved sources to `./sources/sources.md`

Creates `./sources/sources.md` if it doesn't exist. Adds a new region section if needed.

---

### `/weekend-planner`

**File:** `skills/weekend-planner/SKILL.md`

**Role:** The core product. Synthesizes all context — planner profile, family profiles, history, and sources — into a ranked, personalized weekend activity plan.

**Why it loads all context first:** Recommendations without context are generic. By reading profiles, history, and the planner profile before searching, Claude can filter and rank from the moment it finds an event — it already knows who it's planning for, what they like, what to avoid, and what they've already done. This produces a much tighter, more relevant shortlist than searching first and filtering after.

**Why curated sources over open web search:** Sources are pre-vetted for local relevance and freshness. An open web search for "Seattle weekend events" returns inconsistent results dominated by aggregators and paid placements. Curated sources go directly to locally authoritative listings.

**Why 6–10 options rather than an exhaustive list?** More options create decision fatigue. The value of the planner is curation — surfacing the best-fit activities, not all possible activities. A short, confident list is more actionable than a long one.

**Why write history back?** The feedback loop is what makes the planner improve over time. Without it, every week starts from scratch. With it, the system learns the family's taste and the recommendations get progressively more accurate.

**Steps (run in order every time):**

1. **Load context** — reads `./planner.md`, all `./profiles/*.md`, all `./history/*.md`, and `./sources/sources.md`
2. **Determine the weekend** — identifies the upcoming Saturday and Sunday from today's date, or uses a user-specified weekend
3. **Search for events** — fetches each source, extracts events for the target weekend (name, date/time, location, cost, age suitability, description), filters by travel distance and recurring commitments
4. **Score and rank** — scores each activity on family fit, avoid lists, history (down-rank repeats, up-rank similar to positively rated), budget, and logistics. Targets 6–10 final options.
5. **Write the plan** — saves to `./output/YYYY-MM-DD-weekend.md` (Saturday date) and displays inline
6. **Collect feedback** — asks what looks good or what they attended. Writes feedback to `./history/YYYY-MM.md`.

Falls back to evergreen activities (parks, trails, venues) if event listings are sparse for the target weekend. Never recommends anything on a family member's avoid list regardless of score.

---

### `/log-weekend`

**File:** `skills/log-weekend/SKILL.md`

**Role:** The feedback mechanism. Records what the family actually did on a given weekend and captures a rating for each activity.

**Why it exists:** The `/weekend-planner` skill can collect feedback inline, but having a dedicated logging skill means the user can record a weekend at any time — even if they didn't use the planner that week. It also separates the act of planning from the act of reflecting, which is a more natural workflow. Over time, the history built by `/log-weekend` is the primary signal that makes recommendations more personal and accurate.

**Why conversational, one question at a time?** Logging should feel lightweight — if it feels like filling out a form, people won't do it. A short back-and-forth ("what did you do?" → "how'd it go?" → "anything else?") takes under two minutes and produces richer notes than a structured form would.

**Flow:**
1. Confirm the weekend date (defaults to most recent past weekend)
2. Ask what the family did — accepts free-form answers, extracts individual activities
3. For each activity: collect a thumbs up/down rating and optional notes
4. Loop until the user has nothing more to add

Appends each entry to `./history/YYYY-MM.md`. Creates the file if it doesn't exist.

```markdown
## [Activity Name]
**Date:** YYYY-MM-DD
**Rating:** 👍 / 👎
**Notes:** [what made it great, what didn't work, who enjoyed it, would you go back]
```

---

## How to Recreate This Project

```bash
# 1. Create the directory structure
mkdir -p family-planner/{profiles,history,skills,sources,output}
cd family-planner

# 2. Create .claude dir with symlink to project skills
mkdir .claude
ln -s ../skills .claude/skills

# 3. Add .keep files to empty dirs so git tracks them
touch profiles/.keep history/.keep sources/.keep output/.keep

# 4. Create .gitignore
echo ".DS_Store" > .gitignore

# 5. Create CLAUDE.md, README.md, SPEC.md
# (see file contents in this repo)

# 6. Create skill directories and SKILL.md files
mkdir -p skills/setup skills/add-family-member skills/add-source skills/weekend-planner skills/log-weekend
# (populate each SKILL.md per the skill definitions above)

# 7. Init git and push
git init
git add .
git commit -m "Initial project scaffold"
git remote add origin <remote>
git push -u origin main
```

## Requirements

- [Claude Code](https://claude.ai/code) desktop app
- Claude Max or Pro subscription (for web search in `/add-source` and `/weekend-planner`)
