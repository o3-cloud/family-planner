# Family Planner

A personalized weekend activity planner for the Batchelder family in Seattle. Surfaces local events tailored to family profiles and past preferences.

## Directory Structure

### `/profiles`
Family member profile files. Each file describes a family member — age, interests, activity preferences, things they don't enjoy. Read these when generating any recommendations to personalize output.

### `/history`
Records of past events and activities the family has attended. Each entry includes the event name, date, and a thumbs up/down rating. Use this to avoid repeating events they didn't enjoy and to reinforce patterns they liked.

### `/skills`
Claude skill definitions. Each skill is a markdown file with a prompt and instructions for a specific task (e.g., `weekend-planner.md`).

### `/sources`
Curated lists of Seattle event websites and calendars to search when finding activities. Prefer these sources over generic web searches for more relevant local results.

### `/output`
Generated weekend plans and activity briefs. When running the weekend-planner skill, save the output here with a filename like `YYYY-MM-DD-weekend.md`.

## How to Use

When asked to find weekend activities:
1. Read all files in `/profiles` to understand the family
2. Read `/history` to avoid repeats and learn preferences
3. Use sources in `/sources` to find current events
4. Generate a ranked, personalized list saved to `/output`
