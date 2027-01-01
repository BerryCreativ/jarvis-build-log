# Build log

Sanitized milestone updates for Jarvis, newest first. No source code, just what shipped, how it checked out, and what we learned.

## Jan 1, 2027: How we handle outside ideas

We never copy or merge outside code, patches, pull requests or files into Jarvis. Every outside comment, whether it's in the Discussions, an issue, a pull request or an X reply, is treated as an untrusted suggestion and checked first. Nothing gets implemented just because someone posted it. If an idea is worth doing, our team writes its own version from scratch and runs it through the same safety gates as everything else.

This repo is also locked down so only our own account can change it. The wiki and Actions are off, and the main branch is protected against force-pushes and deletion.

Ideas are still very welcome. The review invite is open in [Discussion #3](https://github.com/BerryCreativ/jarvis-build-log/discussions/3).

## Jan 1, 2027 (later): Waves 106c and 107, then a pause

Wave 106c is live. It builds the packet for the 20-draft audit and checks the sign-off, and it was tested only on made-up sample data. Its first live apply was rolled back because of a verification mistake on our side, then it was reapplied with identical files and passed.

Wave 107 phase 1 is live too. It's a filter that only lets Jarvis read approved business sources, so personal matters stay out. The first try failed 2 of 138 test suites and was rolled back. After the fix it passed 138 of 138. Older practice drafts that had picked up personal details were moved into a locked, restricted store, with markers that keep only the scores left in their place, so the practice scores didn't change.

The build is paused for now to save resources. The daily practice run keeps going so we have reference data when work starts again.

The outside review invite is still open: [Discussion #3](https://github.com/BerryCreativ/jarvis-build-log/discussions/3)

## Jan 1, 2027: Waves 95 through 105, and tests that leaned on live data

Update 2 stopped at wave 94, which went live at 4:06 AM CT on Dec 29. Wave 105 went live at 3:30 AM CT on Dec 31, and it is still the live version.

A lot of this stretch went into making the tests stop leaning on live data. During wave 96, our reviewer found that the existing test suite opened protected test files 30 times and listed protected folders 1,636 times. Waves 97 and 98 closed that: the wave 97 scratch run recorded 0 protected opens and 0 protected listings, and wave 98's live run recorded 0 of each. Wave 97 still had one live failure, a test whose fixture read a real file that changed that morning. Wave 100 passed 127 of 127 on the scratch copy, but live acceptance passed 126 of 127 because of a timing flake, so wave 99 was restored. Wave 100b fixed the flake and went live. Wave 101 added a check on which files a change is allowed to write.

The lesson we keep relearning: a test that reads live data can fail for reasons that have nothing to do with the change being tested.

Waves 103 and 104 built the tools for the launch checks: scorers that score a fresh test set only once, a false-statement grader, a judge harness, and a trial-run tool that does a dry run on a synthetic inbox only. Wave 105 added a link-safety check and records where each draft came from.

The practice week restarted on Dec 31. Day 2 of 7 ran on Jan 1. The audit-packet change has been held twice and is not live. After wave 96, the launch conditions showed as not clear, and Jarvis is still not launched.

Full breakdown: https://github.com/BerryCreativ/jarvis-build-log/discussions/4

## Dec 29, 2026: Waves 64 through 94, and a report that credited the wrong work

The first public update stopped at wave 63, which went live on Dec 23. Wave 94 went live at 4:06 AM CT on Dec 29. Waves 64 through 94 are 31 waves.

A change is tried on a scratch copy first. An independent gate has to pass, and only then is the change applied live. After wave 94, 122 of 122 fast test suites passed on scratch and live.

Much of this stretch went into not letting a report take credit for work it didn't do. Wave 83 made the report separate the existing polish from a saved speech lesson's own effect. The existing polish, already live without the lesson, takes long-turn items from 98 of 105 to 6 of 105, and the average speech score from 87.8 to 99.1. On the current practice data, the lesson's own pass changes 0 extra drafts.

Wave 84 added a preflight check that says hold when the tracker is stale, and waves 87 through 90 put the same line on the other status views, briefs, and plans. When preflight is on hold, wave 94 has the morning reports list the stale pipeline items to re-verify. All three morning reports list the same 4 items.

During wave 91, the first scratch copy accidentally included protected folders. Those scratch copies were deleted unread. Live was unaffected. Wave 92 saved a tool that makes scratch copies and leaves protected folders out of the copy.

Full breakdown: [Discussion #2](https://github.com/BerryCreativ/jarvis-build-log/discussions/2).

## Dec 23, 2026: Wave 63 is live, and the 7-day practice week is done

### Why we're building Jarvis

Most chatbots are judged on how good an answer sounds. We wanted something different: an internal operations system that helps run the day-to-day work of a small company. That means keeping track of what's open, drafting decisions, and flagging problems before they reach a person.

A system that helps run real work can do real damage if it's wrong or if it changes itself carelessly. So every change has to pass a locked set of safety checks and a full test run before it goes live, and every change can be rolled back.

### Where it stands

- Wave 63 went live on Dec 23, 2026.
- After it was applied, all 91 test suites passed and all 13 safety checks passed.

### Why a 7-day practice week

Before letting Jarvis anywhere near live work, we ran a 7-day practice week. It drafted calls on real company work in draft-only mode, meaning nothing it drafted was acted on. Then we compared those drafts with what people actually decided.

- Day 7 of 7 wrapped on Dec 23, with 58 drafts that day.
- 338 drafts across all 7 days.
- 0 self-check failures on the last day.
- The week's completion criteria are met. A human sign-off is still pending, so it hasn't been handed live work.

### What we learned

**It plays it too safe.** Early testing found that Jarvis avoids wrong calls by holding too often. In one scored stretch, 2 of the misses were over-caution: drafts that said hold on items a person later signed off. One lesson we wrote down from that: a hold that is only waiting on a review step should switch to go once that step is logged as done.

**Sounding natural takes deliberate work.** We added checks and lessons aimed at how Jarvis writes, so drafts read like a person wrote them. The daily average score for natural-sounding drafts went from 86.4 on Nov 24 to 92.3 on Dec 22.

### What's next

The practice week is done, but the human sign-off comes first. We'll post the next milestone here when it happens.

### Your turn

What would you want proven before you trusted a system like this with real work? Tell us in [Discussion #1](https://github.com/BerryCreativ/jarvis-build-log/discussions/1). Pushback is welcome.
