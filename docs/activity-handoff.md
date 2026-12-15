# Activity charts handoff

Profile README for GitHub `madelinben`. Counts of activity and languages only. No organisation names, no repository names, no employer names, in the README, the images, `activity/data.json`, or this file.

This file is local context. Do not commit it to the public profile repository.

Pull request (open, not merged): https://github.com/madelinben/madelinben/pull/1

Branch `activity-charts`, based on `master`. Commits:

- `248e85a` add glanceable activity and technology charts
- `8541ab9` show GitLab activity as a day-by-day heatmap
- `b07b311` store GitHub and GitLab activity as separate data

Figures are as of **30 November 2026**.

## What was asked

A top-level log of GitHub and GitLab history (commits, merges, projects, day-by-day tiles) suitable for a profile README. Published output must be glanceable charts. Published output must be counts and technologies, with the two hosts stored and drawn as separate series, and also shown together without adding their units into one number.

## Accounts

| Host | Identity | Starts | How it was read |
|---|---|---|---|
| GitHub | `madelinben`, created 2020-05-02. Public email on the README is `ben.madelin@ntlworld.com`. `gh` is logged in as this user. | 2020-05-02, first contribution the same day | `gh api graphql`, `viewer.contributionsCollection`, one query per calendar year |
| GitLab | Username `ben.madelin`, user id 41, account created 2023-11-13. `glab` is logged in on the working host. `gitlab.com` has no token (401). | 2023-11-13. No events in 2023. | `glab api users/41/events`, paged, `after` / `before` windows |

The GitHub token does not have the `user` scope, so the account email list could not be read. Do not request that scope unless Ben asks.

## 2016

This GitHub login does not go back to 2016.

- `contributionsCollection` for 2016, 2017, 2018, 2019, and 1 January–1 May 2020 is 0.
- Commit search for `author-email:ben.madelin@ntlworld.com` starts 2020-09-04 (public commits only; total 1,697 at the time of the search).
- User search for Ben Madelin returned this login only. `madelinb` exists, was created 2021-05-24, has no name and no public repositories. It is not a 2016 history.
- Do not invent an earlier account. Say the login starts 2 May 2020.

## Files

| Path | Role |
|---|---|
| `activity/data.json` | Source of truth. `github`, `gitlab`, and `languages` are separate objects. Days with a zero count are omitted. |
| `activity/combined.png` | Both hosts on one calendar. Colours stay distinct. Counts are not summed. |
| `activity/github.png` | GitHub contribution heatmap. |
| `activity/gitlab.png` | GitLab event heatmap. |
| `activity/languages.png` | GitHub repositories by primary language. Single-repo languages are grouped as Other. |
| `README.md` | Activity section sits under the intro and social links, before Notable Projects. |

`activity/activity.png` was removed when the chart was split. Do not bring it back.

The images were drawn from `activity/data.json` with Pillow (`/tmp/chart-venv`). The drawing script was not committed. Rebuild the images from the JSON. Do not hand-edit the PNGs.

## Units

Do not add a GitHub contribution to a GitLab event.

- **GitHub contribution.** Commit, pull request, review, or issue on the contribution calendar, including private activity as a count with no repository. `privateContributions` is `restrictedContributionsCount`. `commits` on this object is `totalCommitContributions`, which does **not** include most private commits. In 2026 that is 55 commit contributions against 1,618 private contributions and 1,692 calendar contributions.
- **GitLab event.** One push, review, comment, or merge from the events feed. Not a commit.
- **GitLab commits in pushes.** `push_data.commit_count` summed onto the event's day. A commit pushed more than once is counted again.

GitHub tile scale: 0, 1, 2–4, 5–9, 10+.

GitLab tile scale: 0, 1–4, 5–14, 15–39, 40+.

The combined chart is presence, not volume. Left half of a day is GitHub (green if that day is in `github.days`, grey if the account existed and the day is empty). Right half is GitLab (blue / grey) from 13 November 2023. Days before an account exists are not drawn. Years before 2023 show an em dash for GitLab, not a zero. 2023 is a real zero.

Combined headline, computed from the day keys: **331** days on either host, **66** days on both (`211 + 186 - 66`).

## Totals in `activity/data.json`

GitHub, calendar contributions:

| Year | Contributions | Active days | Commit contributions | Private contributions |
|---|---:|---:|---:|---:|
| 2020 from 2 May | 109 | 29 | 92 | 0 |
| 2021 | 165 | 34 | 104 | 43 |
| 2022 | 76 | 18 | 71 | 1 |
| 2023 | 20 | 6 | 16 | 0 |
| 2024 | 2 | 1 | 0 | 2 |
| 2025 | 139 | 15 | 106 | 23 |
| 2026 to 30 Nov | 1,692 | 108 | 55 | 1,618 |
| Total | 2,203 | 211 | 444 | 1,687 |

Pull requests over the whole span: 36. Reviews: 2. Issues: 0.

GitLab events:

| Year | Events | Commits in pushes | Active days |
|---|---:|---:|---:|
| 2023 from 13 Nov | 0 | 0 | 0 |
| 2024 | 699 | 1,407 | 60 |
| 2025 | 299 | 688 | 13 |
| 2026 to 30 Nov | 2,199 | 4,727 | 113 |
| Total | 3,197 | 6,822 | 186 |

Event names on that fetch, not stored per day: pushed to 1,366, opened 427, pushed new 400, commented on 353, deleted 310, accepted 303, closed 27, approved 10, updated 1.

Languages (`languages.counts`), GitHub primary language across 69 repositories the token can see (owner, collaborator, organisation member). 8 have no language. The chart groups the six singles (CSS, HTML, Kotlin, Rust, Svelte, Swift) as Other. GitLab languages were not collected.

## How the JSON was filled

GitHub: for each year, `contributionsCollection(from, to)` with `contributionCalendar.weeks[].contributionDays` plus the yearly totals. Range ends 2026-11-30. Keep a day only when `contributionCount > 0`.

GitLab: `users/41/events?per_page=100` for windows 2023-11-01/2024-01-01, 2024, 2025, and 2026-01-01/2026-12-01. The first attempt timed out mid-2025 and wrote nothing. The file is from the retry that finished. Aggregate by `created_at` date. Add `push_data.commit_count` when it is an integer.

`gitlab.com` is not in the file. Only the authenticated `glab` host is.

## Rules for the public page

- README order: intro, social links, Activity (combined, GitHub, GitLab, link to `activity/data.json`, languages), then the existing Notable Projects and skill badges. Leave those badges alone.
- Alt text states the counts. The images are PNG so GitHub renders them. Do not rely on inline SVG.
- Cards are white, so they stay readable on a dark profile.
- No repository names, organisation names, employer names, or private project titles, including in alt text and in this handoff.
- Local clones elsewhere on the machine include organisation remotes. Their names stay off the profile. Private GitHub work is already inside `privateContributions` and the calendar totals.

## Known gaps

- GitLab 2025 is 13 active days and 299 events in the events feed, while GitHub shows 106 commit contributions that year. The feed can drop older events. Do not describe 2025 as a quiet year until a `git log` by author date says so.
- There is no committed refresh script. A new `asOf` means a new fetch, a rewritten `activity/data.json`, and PNGs redrawn from that file.
- Project spans, a language-first-seen timeline, and GitLab language counts were discussed and not built.
- The combined chart does not encode volume. Volume stays on the two host charts, because the scales differ.
- December 2026 is not in the data. Later days need a new fetch.

## Continue from here

1. Read `activity/data.json`. Treat `github` and `gitlab` as separate series.
2. Redraw `combined.png`, `github.png`, and `gitlab.png` from that file. Do not invent days.
3. To extend the range, repeat the GraphQL and `users/41/events` fetches, replace the JSON, set `asOf`, and redraw.
4. Push further chart work to `activity-charts` on the open pull request. Do not merge unless Ben asks.
5. Leave this handoff uncommitted.
