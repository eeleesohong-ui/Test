# Compact instructions

When this chat is compacted or summarized, keep these word for word rather than paraphrased:

- Any list or recommendation the user was given (plugin lists, comparisons, picks), with each item and the reason for it.
- Decisions the user made, and options they turned down, with the reason.
- Deadlines, due dates and dollar amounts.
- Open items and anything promised but not yet done.
- IDs and links: Google Doc and Drive file IDs, thread IDs, branch names, PR links.
- The user's last request, in their own words.

Drop tool output, search results and file dumps once their findings are recorded.

# Shared memory

The user keeps a shared memory Google Doc (Drive file ID 10Rxoo0nYtg7fJdloNaOkBGDINB0x5-graWF8Fv06588) that claude.ai also reads. At the start of a personal, money or planning session, read it. When a list, decision or deadline is settled, write it to the doc's "Claude Code working notes" section right away, so it survives compaction. Never put personal details in this repository; they belong in that doc.

# Mac and cloud copies

This repo lives in three places: GitHub, the user's Mac at `~/Claude/test`, and a fresh clone in each cloud session. Nothing syncs on its own; GitHub is the go-between.

- At the start of a session, run `git fetch` and check this copy is not behind GitHub before editing.
- Cloud sessions are deleted when they end. Before ending a session with changes, commit and push them, then tell the user to pull on the Mac (or pull it yourself if the Mac is attached).
- When the Mac is attached through Remote Control, work on its copy at `~/Claude/test`. The Mac has no git name or email set, so commit and push from the cloud copy, then pull on the Mac.
- Standing instructions go in this file. Personal context goes in the shared memory doc, never here: this repository is public.
- When switching between Mac and cloud partway through a task, leave a short handoff (where it stands, what was tried, what comes next) in the memory doc's "Claude Code working notes" section, without personal details beyond what that doc already allows.

# Effort and subagents

Effortless picks the effort for each message, and for each subagent before it starts (medium or higher). Leave both on, and don't set a fixed effort in an agent file or an Agent call unless the user asks for one.

Effortless does not decide when to use a subagent. Decide that per task, without waiting to be asked:

- Use subagents when the work splits into independent parts (send them together), when it means reading many files or pages for one conclusion, or when a costly judgment needs a check by someone who didn't make it.
- Use `comparer` for prices, plans and options, `trip-planner` for travel, and `Explore` for wide searches.
- Work inline when it is a quick answer, a few lookups, or steps that depend on each other.
