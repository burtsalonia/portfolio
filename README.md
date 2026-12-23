# Salonia Burt: portfolio

Selected work, how I think through problems, and a career summary: **[burtsalonia.github.io/portfolio](https://burtsalonia.github.io/portfolio/)**

The main project is The Sixth Dashboard. Its full product brief is below, and the site has [a short version](https://burtsalonia.github.io/portfolio/#brief).

---

# The Sixth Dashboard: product brief

**[Open the app](https://burtsalonia.github.io/portfolio/sixth-dashboard/)** · December 23, 2026 · I set the problem, product direction and rules, and built it with Claude Code.

[![The Sixth Dashboard on Homebrew’s data. A chart shows Intel Macs falling from 40% to 11% of installs, which supports a past decision.](sixth-dashboard/preview.jpg)](https://burtsalonia.github.io/portfolio/sixth-dashboard/)

**The Sixth Dashboard is a product decision observability platform that evaluates proposed features against customer demand, existing capabilities and historical decisions—then continuously monitors whether those decisions remain valid.**

## Problem

**When a product keeps adding versions of the same thing, the team hasn’t agreed on what problem it solves.** Each new version sounds like demand (“customers want better visibility”), so it gets approved.

Picture a product with five overview dashboards. People skip them, open the detail page for a single item and export its data to a spreadsheet. The dashboards show what is generally important, not what people need to see. Should the team build a sixth?

- **User:** a product leader with an idea to look into, their own or someone else’s.
- **Promise:** before you build, see who has asked, what already exists and what to try first. Afterward, know when the decision stops holding up.

## What it does

1. **Connect what the team knows.** Features, past decisions, company history, customer notes and support messages. You can import your own as CSV files, and view or export every record.
2. **Pick or describe what you’d like to create.** The public copy offers prepared ideas to choose from. With your own data, you describe it in your own words.
3. **Get a path forward first.** Use what exists, improve it, build small, test first, learn more, or keep an earlier decision. The path is at the top of the page, with next steps, what the numbers mean and what happens either way.
4. **Answer a question if it helps.** Questions are optional, and only ones that could change the path are asked.
5. **Check the evidence.** Below the path: what was decided before, how many customers ask and how recently, and how much current tools are used.
6. **See what it would take.** The path shows a range for effort, cost, time and staffing, based on what similar past projects really took. Each similar project comes with the reason it’s comparable. With fewer than three, it says there isn’t enough history.
7. **Save it and keep watching.** When current data crosses the goal or threshold a decision depends on, the decision is flagged.

Fixed rules do the counting and choose the path. AI is used only to read a request and find related evidence, and any quote that doesn’t match its source word for word is dropped. **This public copy doesn’t call an AI model.** Its sample workspaces offer 46 ideas with readings prepared in advance, and there’s no box for typing your own. If you import your own data, you can type a request, but it’s only matched by shared words, so results are rougher.

## Old demand isn’t current demand

GitLab and GitHub issues show when each vote was cast, so the app can tell the two apart:

| Request | All votes | Last 12 months | What the app says |
| --- | --- | --- | --- |
| GitLab: choose which runner takes a job first | 1,259 | 49 | Check the need is still there |
| Homebrew: ask before counting installs | 120 | 0 | Check the need is still there |
| Mastodon: choose who can reply | 1,116 | 177 | Build a small first version |

## How past decisions are judged

A decision can be sound when it’s made and wrong ten years later. A team of five is right to patch what breaks and keep moving. At 100 people, the same company may be right to split its code into services. Calling the first choice “legacy” throws away the reason it was made.

The app keeps each decision with what it relied on, checks that against today’s numbers and gives it one label:

| Label | Meaning |
| --- | --- |
| Valid | What it relied on is still true, even if the style looks old |
| Outdated | It was right at the time, but what it relied on has changed |
| Fell short | It didn’t reach its own goal, or didn’t stay there |
| Retry | It faded before, but what it lacked is now in place |
| Watching | It’s too early to tell |
| Time to check | Someone has to say whether it’s out, or whether it’s working |
| Untracked | Nothing was recorded that could be checked |

Improvement programs often come back under a new name without anyone asking why the last one faded. The app matches them by goal, then asks what’s different this time. A real answer leads to a small trial.

## Seven real projects

One workspace is a fictional booking company with made-up people and data. The other seven use public data from open-source projects, saved on December 22 and 23, 2026.

- **GitLab, release times:** it said too few people used Visual Reviews, a settings page and design uploads, but gave no numbers. For Facebook sign-in it did, fewer than 0.1%, so anyone can check that call.
- **Blender, release times:** work on Vulkan, a newer way to draw graphics, began in 2022. It stopped being experimental in July 2025, and is now the default on Windows and Linux.
- **Python, clear reasons:** in 2022 it rejected a way to load code only when it’s first used, because it could split the community. In 2025 it accepted a version people switch on line by line, and released it in October 2026. The recorded reason showed what had to change.
- **Home Assistant, good records:** its Supervised install method fell below 5% of counted installations by January 2024. The project ended support in May 2025, about 17 months later. A watch set at 5% would have raised it sooner.
- **Dark Reader, few records:** ratings of one or two stars on Firefox rose from 14% to 25% in spring 2026, and many reviews mentioned slow pages. For a request to make it faster, GitHub issues alone show 5 people asking. Adding reviews brings that to 23.
- **Homebrew, published install counts:** it stopped making ready-made packages for Intel Macs in September 2026, and people still ask for them back. Intel Macs fell from 40% of installs in July 2023 to 11% now, so that decision is still valid.
- **Mastodon, clear reasons but no feature usage:** it refused quote posts in 2018 because people used them to pile on. In 2025 it built them, with controls that answer that worry.

### How long features took

GitLab, Blender and Python publish enough to tie code changes to a release, so the app shows two times for each of 30 features. Both start at the first merged code change.

| Project | Features | Typical observed development window | Typical time to release | Shortest and longest to release |
| --- | --- | --- | --- | --- |
| GitLab | 10 | 26 weeks | 27 weeks | 7 weeks (inputs for whole pipelines), 64 weeks (new merge request homepage) |
| Blender | 9 | 16 weeks | 28 weeks | 12 weeks (asset shelf), 141 weeks (Vulkan graphics) |
| Python | 11 | 14 weeks | 33 weeks | 23 weeks (template strings, Zstandard compression), 72 weeks (deferred annotations) |

- **Observed development window:** from the first to the last merged change before release. Work may have started before the first merge, so this isn’t total development time.
- **To release:** from the first merged change to release day.
- **From proposal to release:** Python also dates each written proposal. Counting from there, the typical feature took 53 weeks. Many were nearly finished when first merged, so this is the fuller measure.
- **What’s missing:** GitLab and Blender changes are found by title, so some are missed. Python’s are found by issue number. Planning, and work before the first merged change, isn’t counted.

None of the seven projects publishes hours or costs by feature, so their estimates use code changes, historical contributors and weeks instead. Contributors aren’t full-time staff, so 12 contributors doesn’t mean a team of 12. Eight of their 28 prepared ideas have enough similar work to estimate. The other 20 say they don’t.

I chose the levels being watched, such as 5% for Home Assistant, with the outcome already known. Requests and reasons are summaries that link to their sources. Reasons the projects didn’t state are marked “Inferred.”

## Keeping it trustworthy

- **Health checks:** each source has a refresh schedule, an age limit and a delay for new records, so a release that’s reverted and patched doesn’t count. If a refresh fails, the page shows which decisions depend on it and how to fix it.
- **Upcoming work (Tidewell only):** shows every idea that’s ready to build next to the people free to do it, by role. Turn ideas in or out to see what fits, who keeps waiting and which team would get several changes at once. Work with too little history to estimate is counted apart. The app doesn’t rank the ideas or give them a score. The seven real projects don’t publish hours or team capacity, so they don’t have this page.
- **Review dates:** the 30-day check starts when people get the feature, not when it was decided. A decision to build starts with an expected release date, taken from the middle of at least three similar projects. If that date passes, the app asks whether it’s out. A late release moves the check with it.
- **Current demand:** only requests and votes from the last 12 months can meet the threshold. If an idea has enough demand only because of older votes, the app says to check the need is still there before building. When a source doesn’t date its votes, the app says so.
- **Controls:** each team sets how much demand is enough to build, such as 1 large account or 5 of any size. Before a change is saved, the app shows which requests it would affect.
- **Principles:** teams list and rank what they’ve agreed to. Principles inform a path but never override the evidence.
- **Change history:** every change shows who made it, their role, the setting before and after, and why. Changes by anyone but the page’s owner wait for approval.

The goal is to supplement leaders’ judgment, not replace it.

## What’s tested, and what isn’t

| Check | Status on December 23, 2026 |
| --- | --- |
| The path changes sensibly as answers change, and can be “build” | Passes in automated tests on the 46 prepared ideas |
| Work without an estimate is never reported as fitting | Passes in automated tests |
| Checks count from release, and a late release moves them | Passes in automated tests |
| Old votes alone never lead to building | Passes in automated tests |
| Estimates match the records behind them, and stop below three similar projects | Passes in automated tests. Tidewell’s effort numbers are made up |
| Invented sources and altered quotes are dropped | Passes in automated tests |
| Old, failed and held-back data are handled correctly | Passes in automated tests, with simulated failures |
| Every screen works from phone to desktop | 187 screens pass at eight simulated sizes, not yet on physical devices |
| AI finds the right evidence for a brand-new request | Not tested |

**Pending build:** live connections to company tools, scheduled refreshes, shared workspaces, real accounts and alerts outside the app.

## Assumptions to challenge

- **An export alone isn’t a sign of unmet need.** It could be routine reporting. It should count as a workaround only when people do extra work on it, such as matching rows by hand.
- **One large account or five of any size is enough demand to build.** That’s a starting judgment, not data, and each team can change it.
- **Demand counts as current for 12 months.** That’s a starting judgment too. A slower-moving product may need longer.
- **Three similar projects are enough for a rough range.** Three is a starting judgment too. The range shows what past work took and doesn’t adjust for a new team or tool.
- **A path is easier to accept than a “no.”** If the app still feels like a gatekeeper, product leaders will go around it.
- **One number can tell you whether a decision still holds.** Some decisions rest on several reasons, and this version watches only one.

---

## About this repository

- `index.html` and `style.css`: the home page. To add work, copy one `<a class="card">` block and change its link and text.
- `sixth-dashboard/`: a finished copy of the app. The working source is kept elsewhere.
- `operating-thesis/`: The Operating Thesis in Practice, a playable set of fictional work problems. One page, with its shapes drawn by three.js.

The site has no tracking and no sign-in. The app keeps your work in your own browser and loads its typeface from Google Fonts.

Home Assistant, Dark Reader, Homebrew and Mastodon are not involved in this site and don’t endorse it. Their names belong to their owners.
