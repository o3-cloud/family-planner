# Family Planner

A personalized weekend activity planner powered by Claude. Finds and ranks local events based on your family's profiles, interests, and activity history.

## Structure

```
family-planner/
├── .claude/
│   └── skills -> ../skills   # symlink to project skills
├── .gitignore
├── CLAUDE.md
├── planner.md                # main planner profile (created by /setup)
├── profiles/                 # family member profiles
├── history/                  # past events with ratings
├── skills/
│   ├── setup/                # first-time setup wizard
│   ├── add-family-member/    # add or update a family member
│   ├── add-source/           # add event sources or research new ones
│   ├── weekend-planner/      # generate a ranked weekend plan
│   └── log-weekend/          # record and rate what you did this weekend
├── sources/                  # curated event websites and calendars
└── output/                   # generated weekend plans
```

## Getting Started

Run the setup wizard once to create your planner profile, add family members, and seed your event sources:

```
/setup
```

## Skills

| Skill | Description |
|---|---|
| `/setup` | First-time setup — creates planner profile, family profiles, and sources |
| `/add-family-member` | Add or update a family member profile |
| `/add-source` | Add an event source by URL, or have Claude research new ones |
| `/weekend-planner` | Generate a ranked, personalized weekend activity plan |
| `/log-weekend` | Record and rate activities from a past weekend |

## How It Works

1. `/setup` interviews you one question at a time to build your planner profile, family profiles, and source list
2. `/weekend-planner` reads all profiles, history, and sources — then searches for events and ranks them by family fit
3. After the weekend, run `/log-weekend` to record what you did and rate it — ratings are written to `/history` and improve future recommendations

## Requirements

- [Claude Code](https://claude.ai/code) desktop app
