# Build log

Sanitized milestone updates for Jarvis, newest first. No source code, just what shipped, how it checked out, and what we learned.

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
