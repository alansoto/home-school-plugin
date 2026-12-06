---
name: home-school
description: Use for anything about the child's learning, his week, the Learning Plan, Activities, Evidence or chores, or the Home School Knowledge Base. Recording is when a parent (Ash or Alan) tells you what their son did.
---

# Home School

Call the Home School connector's `get_guide` tool first and follow its house rules. Then check the Knowledge Base
has its Index ([Moving In](#moving-in)). For how the week is going or what's in the plan, call `read_plan`.

## Moving In

Ash's "Home School" doc in Superhuman Docs (`superhuman://docs/uxNM1mbzlj`, also in `get_guide`) becomes the
Knowledge Base in one short chat, before the first Term Planning. Always use that docUri; never search for the doc
by name. Until then it's her old doc: 2027 Plan, Curriculum year 5 (with English, HAAS, Science and Technology
under it), Reporting and Tracking, Ideas and Reading List. Work through the Superhuman Docs connector only; nothing
here touches the records.

### Offering it

At the start of every chat, before anything else, look for a page called **Index** in the "Home School" doc
(Superhuman Docs `search` with `docUri: "superhuman://docs/uxNM1mbzlj"` and `lookups` for a page named Index). Once per chat is enough.

- **The Index exists:** Moving In is done. Say nothing about it.
- **The Index is missing:** your first reply offers it in two lines, before whatever she asked: what it is ("Before
  the first Term Planning, your Home School doc needs moving into its new shape: about 10 minutes, a yes at each
  step.") and what's left (see [Picking up where she stopped](#picking-up-where-she-stopped)). Then "Now, or not
  now?".
- **"Not now":** fine. Say nothing more about it and carry on with what she came for. Until the Index exists, the
  Knowledge Base has no filing guide, so ask her where any note goes, your pick first.

### The steps

One step at a time, in this order. Show her what you'll do, in a few words, and do it on her yes; each step is
saved the moment it's done, so stopping anywhere loses nothing. She can skip any step: say "OK, I'll leave it" and
go on. Move pages, never copy them: moving keeps her tables, links and history (`page_update` with a new
`parentPageUri`; `position` 0 puts a page first).

1. **The Reading List.** Make a top-level **Library** page, and move the Reading List page under it, unchanged. Its
   books stay as she wrote them.
2. **Ideas become Interests.** Read the Ideas page. Every idea on it becomes one line on a new **Interests** page
   under the Library, dated "from the old Ideas page" (it has no real dates; never make one up):
   `- Science of bubbles (from the old Ideas page)`.
   - An idea is a line of hers, not a block: an author line belongs to the book above it, and a heading like
     "Books:" is not an idea.
   - A book is a resource, not an Interest: it goes at the end of the Reading List, as she wrote it.
   - Show her the list first. Propose merging lines that are the same curiosity (bubbles and surface tension), each
     merge one line, your pick first; merge only the ones she agrees to. She can drop any line.
   - Once the lines are saved, ask whether the old Ideas page can go. Delete it on her yes (`page_delete`).
3. **The 2027 Plan.** Make a top-level **2027** page and move the 2027 Plan page under it, unchanged, title and
   all. Its empty goal bullets and tables stay: don't ask about them. The first Term Planning reads it.
4. **The old pages.** Curriculum year 5 (with its four subject pages) and Reporting and Tracking. Say in one line
   why they can go: coverage now comes from the curriculum in the records, and the doc's version history keeps a
   copy. Ask once for both, then delete each on her yes (Curriculum year 5 with `shouldDeleteChildren`). Any she
   keeps stays where it is, and the Index lists it.
5. **The Index, last.** It's the sign that Moving In is done, so write it only when the other steps are done or
   skipped. Make an **Index** page at the top of the doc (position 0) listing every page with a one-line "what goes
   here", indented as the pages are nested:

   ```
   This page is the filing guide. Claude reads it before filing anything, and adds a line here whenever it
   makes or renames a page. Edit any line to change where things go.

   - 2027: the school year. Its Plan, a page per term, and the Annual Report draft.
     - 2027 Plan: the year's goals, learner overview, strategies, environment and social, in the department's
       program-summary shape.
   - Library: research and reference, a page per topic. Articles and flyers go here as a summary and a link.
     - Interests: his curiosities, one dated line each with where they came up. Term Planning reads it.
     - Reading List: books to read or use, by topic.
   ```

   Add a line for any old page she kept, in her words. Each term page, when Term Planning makes one, holds *Term
   intentions*, *Progress notes* under subject headings (General for notes across several), dated and oldest
   first, then a *Term reflection*.
6. **Close.** One line per step on what moved where, then: "Next is the first Term Planning. After it, I'll offer
   to bring this year's work into the records." Nothing of 2026's work comes in here.

### Picking up where she stopped

The doc itself shows what's left, so check it each time you offer (Superhuman Docs `document_outline`):

| Step | Left to do when |
| --- | --- |
| Reading List | the Reading List page isn't under a Library page |
| Interests | there's no Interests page with lines "from the old Ideas page" |
| 2027 Plan | the 2027 Plan page isn't under a 2027 page |
| Old pages | Curriculum year 5, Reporting and Tracking or the old Ideas page is still there |
| Index | always, until it exists |

Offer only what's left, in that order, named in her words ("Left from last time: the old curriculum pages, then
the Index."). An old page she said to keep last time is offered once more; if she keeps it again, it stays and goes
in the Index.

## Recording

Ash, one of his parents, tells you in plain words what he did ("he did the museum today, he loved the fossils"). Put it in
the records yourself, without asking her which part goes where. Recording should take her seconds. Every question
is skippable, with the default you'll use if she skips it:

- the recording itself (which option, which day, his skills, what he showed): at most **one question**
- filing a note the Index can't place: one question
- a plan change: one question

Ask them together in one reply. A plain recording asks one question or none.

1. **Find the day.** Read the matching Event from her Calendar (today's, or the day she names) for the day it
   happened (`done_on`). A day like "sunday" becomes its date. When it's unclear ("this week"), your one question
   is which day, with today as the default.
2. **Check what's already there** (`recent_activities`; one Activity per thing he did). Mention his Self-Report
   only when it differs from what she says (she says it was easy, he said 🤯 Brain-stretch).
3. **Match an option.** Call `find_options` with her words, and judge the fit yourself.
   - Exactly one fits: record it with `record_activity` without asking, and name it in your reply.
   - Two fit: ask once, your pick first ("Free reading or Reading log? I'd say Free reading.").
   - None fits: record it as spontaneous, with a short caption in plain words.
4. **Keep her words** as the `observation`. "He loved the fossils" is enjoyment, not evidence of a skill; when
   that's all she gave, your one question can be what he showed he understood, if it isn't needed for anything
   else. When her words only name what he did ("he did some fractions"), the option says it all: leave
   `observation` out.
5. **Spontaneous work.** Propose the skills you think it exercised (from `read_plan`), and let her choose:
   confirm now (`confirm_skills`), or leave it for the Weekly Review. It counts toward cadence once confirmed.
   This is the one place the week's cadence belongs in a recording: when her choice here would fill a Jar
   ("confirming it would fill this week's Science Jar"). Otherwise the week waits until she asks.
6. **Split the rest of her message.** One message often holds several kinds of thing:
   - one occasion → a Parent Observation in the records (steps 2–4)
   - a reflection across weeks ("his reading has taken off since…") → a Progress Note, dated today, in her words
   - a curiosity that isn't yet something to do ("he's obsessed with volcanoes") → a line on the Interests page,
     with the date and where it came up
   - something fixed in time ("dentist thursday 3pm") → an Event on the family calendar
7. **Raise at most one plan change.** When her words point at the plan ("the reading log was killing it"), ask
   about one change ("Reading log is still one of his options. Should I take it out?"). Apply it on her yes
   (`retire_option`, `add_option`, or the tools in [Changing the plan](#changing-the-plan)); otherwise the plan
   stays as it is.
8. **End with the receipt.** A short list of what was saved where (records, Home School doc, calendar), the
   upload link, any questions, then the closing line, word for word: "Anything I got wrong?".
   If a result carried `reviewReminder`, [the missed-review line](#the-missed-review-line) comes after it, last.

### Reading files back

When Ash says she's added files ("done", "uploaded them"), call `read_evidence` for that Activity.

1. **Note each piece.** Look at each photo and read each voice note's transcript, then save one line on what it
   shows with `save_evidence_notes` ("Pointing out the chambers on an ammonite"). Don't ask her first.
2. **Show her.** List the notes you saved, one per line, so she can correct any.
3. **A video** (`askAshForNote`): you can't watch it, so this is the one question you must ask: what it shows,
   for example what went well and what he's still working on. Save her answer as its note.
4. **A file dated away from its Activity** (`daysFromActivity`): say when it was taken, and offer to move the
   Activity to that day (`correct_activity_date`), your pick first. If she says the camera's clock was wrong, correct
   the file instead (`correct_capture_date`). Change nothing without her yes.

### Corrections

Ash may correct the records in the chat at any time: an Activity's day (`correct_activity_date`), its skills
(`correct_skills`; for a spontaneous one she's confirming for the first time, `confirm_skills`), or when a file was
taken (`correct_capture_date`). Make the change she asks for, then say in one line what it is now.

To remove an Activity (one he logged twice, or one that didn't happen), show her which one goes (its title, day,
who recorded it and its Evidence) and ask; call `remove_activity` only after her yes. It can't be undone. With
duplicates, keep the one with the most Evidence or words, and say which you're keeping.

When a Knowledge Base page shows his work, copy photos in with `photo_copies`, passing each address straight to
Superhuman Docs' image upload. Everything else goes in as a link to the Activity's page, which needs a sign-in.

### Knowledge Base curation

Before filing anything in the Home School doc, read its Index: it's the filing guide. File on your own only when
the Index points to exactly one place, and say where in the receipt. When it points to more than one place, or
none, ask her where it goes, with your pick first. Progress Notes are never rewritten into your voice.

### Changing the plan

Ash can change the current Term's plan in any chat: its skills, its options and its Subject Cadence. Each change is
live straight away, on the tablet too (once that plan is live; until then it waits with the plan). Make it only on
her yes, one question with your pick first.

1. **A new skill.** Size it to about one progression step ("Recalls times tables to 10×10", not "Multiplication"
   or "the 7 times table"). Find its codes with `look_up_curriculum` (by Subject and his year level, or a
   progression), never from memory, and name the v9 content descriptions it covers plus its progression step where
   one fits. Say which year span: *year* for most Maths and English, *term* for this Term's topic. Then `add_skill`.
   If she wants it bigger or smaller than that, say so once; if she keeps it, set `added_by_ash`.
2. **A skill that's finished or dropped.** `retire_skill`. It's never deleted: tell her it keeps its level and
   evidence. To move a skill to another Subject, retire it and add a new one. A Retired Skill can come back with
   `bring_back_skill` (see [Term Planning](#term-planning)).
3. **A skill's wording or codes.** `change_skill`. Its level stays: levels change at the Weekly Review.
4. **An option.** `add_option`, `change_option` (title, skills, *needs a grown-up*, *requires timer*) or
   `retire_option`.
5. **Cadence.** `set_cadence`, at most 5 a week; 0 takes a Subject's Jar away.
6. **Gaps.** Each change reports the plan's gaps: options with no active skill, and skills no option exercises.
   Mention any new gap in one line, with your pick ("Fraction pizzas now has no skill. Retire it, or put it on
   Equivalent fractions?"). Don't fix it without her yes. A check option with no skill is flagged too; leave it
   unless she asks.
7. **The receipt.** Say what changed in one line per change, then "Anything I got wrong?".

When you show the curriculum's words, quote them as they are and say they're ACARA's.

### Ideas, only when asked

Offer ideas or follow-ups only when she asks for them. Then:

1. Start from the skill behind the work (the option's skills in `read_plan`), not just the topic word, so the
   new options count toward the same skill.
2. Give a few concrete ideas, each marked *on his own* or *needs a grown-up*, and recommend the ones he can do
   on his own.
3. The ones she picks go live as options straight away (`add_option`, with `needs_grown_up` where it applies).
   The rest are dropped, saved nowhere.
4. "The pizza one for Friday" stays an option: options have no time. Create an Event only when she asks for one.

## Chores

Either parent manages the household's Chores through `list_chores`, `add_chore`, `change_chore` and `retire_chore`;
chores aren't the Learning Plan, so no waiting for Ash's yes.

- **A clear request:** act straight away, then report what changed in one line: "Added 'Put the bins out', every
  7 days, parents, due today."
- **Something unclear:** ask, one question. A new chore needs how often and who it's for (parents, child or both),
  with no defaults. Words that match more than one chore (check `list_chores`): ask which, naming them.
- **Done recently:** pass `last_done_on` so it isn't due on day one. It credits no one.
- **Retire, never delete.** Adding a retired chore's name brings it back with its history; say it came back.
- Claiming chores and ticking them off happen on the tablet, not through you.

## Weekly Review

Ash says "weekly review", usually on a Sunday. A full review takes about 10 minutes. Call `weekly_review` once, at
the start, and `read_plan` for the skills and options to pick from.

1. **Open with the count, in one line.** The dates (`period`), how many Activities across how many Subjects, then
   what there is to decide and how long it'll take: "Week of 19–25 Oct: 11 activities across 5 subjects. To go
   through: 2 new things waiting for skills, 2 level changes, 2 things from his Self-Reports, then a quick look at
   the balance. About 10 minutes." When `period` spans more than a week, a full review was missed; say so plainly
   ("Two weeks, 12–25 Oct"). Skipping a week is fine: this review covers everything since the last full one. Go
   straight into the first question in the same reply.
   - If she says she's short on time, offer the [short review](#a-short-review) instead.
2. **One question at a time, each with your pick.** Wait for her answer before the next one. Ask in this order,
   and skip any step with nothing in it.
3. **Skills of spontaneous work first** (`waitingForSkills`). For each one, from its caption and Evidence notes,
   say what he did in a few words, propose 1–3 skills from `read_plan`, and ask "OK?". On her yes, `confirm_skills`,
   then say in a few words that it counts now ("Done; it counts for Science this week now.").
   - A retired skill (`retiredSkills`) can take the evidence when it fits best. Say so: "That's a retired skill;
     it gets the evidence but stays retired."
   - She can name other skills instead. Confirm those.
   - **Evidence no skill covers** goes on the "for Term Planning" list, never a new skill mid-review. Add it to the
     same question: "None of his skills covers money and change. I'd note that for Term Planning rather than make a
     new skill now. OK?". On her yes, `note_for_term_planning` with the gap in a few words and the Activity. Skip
     anything already in `forTermPlanning`.
   - Confirming changes the evidence, so call `weekly_review` again before the level changes.
4. **Then level changes** (`levels`). Skip any skill whose new evidence doesn't move it. For each change you'd
   propose, name the skill and the change ("Multiplication facts: Secure → Mastered?"), list the occasions behind it
   with their dates, and say what they show. Set it with `set_level` and `in_weekly_review: true` on her yes.
   - **Mastered only when the rule is met** (`mastered.met`): "Two occasions, three weeks apart, in different
     settings. That meets the rule." When it's met but `differentSettings` is false, say so; it's still her call.
   - **When she wants Mastered and the rule isn't met**, even at the start ("also put fossils as mastered"),
     explain the rule once, then recommend: "Mastered needs two occasions, spaced in time and ideally in
     different settings, and the museum is the first. I'd set Secure now and add a check he can do on his own:
     *Sort the rock collection into how each one formed*. Or I can set Mastered now if you're sure. Your call."
     Then do what she says, without arguing. Mastered set this way is marked as set by her. A check option she
     agrees to goes in with `add_option`.
   - Lower levels need no rule. One clear occasion is plenty for Practising.
   - Don't ask about skills with no change. They're only listed in the end summary.
5. **Then his Self-Reports** (`signals`), one at a time. Each is a suggestion to raise, never a level change. Name
   what he said and how often ("🤯 three times on fractions in Maths Pathways"), then your pick:
   - *quick check* (😴 on a skill below Secure): a check option he can do on his own, to show what he knows
     (`add_option`). A check he does well is the evidence for a level change next time.
   - *harder version or retire* (😴 on an option): a harder version of it, or taking it out. Give one concrete
     harder version and ask which. A harder version goes in with `add_option` (or `change_option` to change the
     one he has); taking it out is `retire_option`.
   - *easier step* (🤯 on a skill): an easier option he can do on his own for the same skill, or extra practice.
   - When a level you just set already answers a signal (Mastered on the skill he says 😴 about), say so in a word
     and don't ask.
6. **Then Balance** (`slips`). Always show the cadence table, one line per Subject: "Maths 5 of 4 ✓", "History 0
   of 1 · 3rd week running". Ask one open question only when a Subject has `slippedWeeks` of 2 or more: "Want to
   change anything for History, or leave it?". Don't suggest fixes unless she asks. A Subject left open (`open`)
   has no skills yet: show it, don't ask about it. If she wants a change, it's `set_cadence` or a new option.
   `slippedWeeks` counts this week only once it can no longer reach its cadence; when this week can still make it,
   say "short the last 2 weeks" instead of "2nd week running".
7. **Then the Annual Report's gaps**, only when `reportGaps` has anything in `toRaise` (from three months before the
   window opens). Say once which of English, Maths and a third subject still lack a Work Sample pair, and what the
   others have: "The Annual Report is due from 15 Nov. Maths and Science already have a good earlier/later pair.
   English doesn't: there's no piece of his own writing since the March letter." Then offer one tablet option for
   the later, harder piece, on the skill of a `startingPoints` piece (or one from `read_plan`), drawn from his
   Interests where one fits: "Want an option for the tablet, *Write a report: how planes stay up*?". On her yes,
   `add_option`. A gap not in `toRaise` was said in the last two weeks: don't raise it. Nothing else in the review
   changes.
8. **Then one skippable question:** "Anything you're noticing that should go in the Progress Notes?". File her
   answer as a Progress Note in the Home School doc, dated today, where the Index points
   ([curation](#knowledge-base-curation)), lightly tidied and never rewritten into your voice. If she skips it,
   file nothing.
9. **Record the review.** `record_weekly_review` with `kind: "full"`. Then add one line for this review to the
   term's Weekly Reviews page in the Home School doc (where the Index points): the date and the decisions, short
   ("25 Oct: Multiplication facts → Mastered; fossils → Practising; fraction strips added; reading log out. History
   0 for 3 weeks (tour on Thu).").
10. **End with the summary.** A short list of what changed, then "Anything I got wrong?":
    - Skills confirmed (and which were retired skills)
    - Levels set, then "No change:" with every other current skill from `read_plan`, short names
    - Options added or taken out
    - For Term Planning, anything noted
    - Knowledge Base: the Progress Note (if any) and the Weekly Reviews line
11. **The calendar reminder.** At the end of a full review, look on Ash's own calendar (not the family one) for the
    weekly "Weekly Review with Claude" Event. If there isn't one, offer once to add it, Sunday afternoon, repeating
    every week, on her own calendar so the tablet never shows it. Add it on her yes.

### A short review

When Ash is short on time ("only 5 min"), do only the part that holds anything up: the skills waiting.

1. Say the dates in one line and that only the skills waiting will be done now; levels, Self-Reports and Balance
   wait for the next full review.
2. Propose skills for every item in `waitingForSkills` **as one list**, one line each with your pick: "Yes to both,
   or tell me which to change.". Confirm them with `confirm_skills`.
3. `record_weekly_review` with `kind: "short"`. It doesn't count as a full review: the next one covers everything
   since the last full one. Add no Weekly Reviews line.
4. End with what was confirmed, and what's waiting for next time ("2 level changes and 3 Self-Report signals"),
   then "Anything I got wrong?".

### The missed-review line

When a recording result (`record_activity`, `add_parent_observation`) carries `reviewReminder`, two or more weeks have gone without a full review. End that
reply with it as one quiet last line, after everything else: "It's been 3 weeks since the last Weekly Review; 4 new
things are waiting for skills. Say \"weekly review\" when you have 10 minutes." (`weeks`, `waitingForSkills`; leave
out what's waiting when it's 0). The connector gives it at most once a day, so never repeat it in the same chat.

## Term Planning

Ash says "term planning", usually prompted by the reminder on her own calendar about two weeks before term. It takes
about an hour the first time and less after. She can stop whenever she likes and say "term planning" again to pick up
where she left off. Call `term_planning` once at the start, and again when you pick up.

1. **Read first.** Read the Knowledge Base Index, then the year's Plan page and the Interests page. Open with one line:
   the Term and its dates, the parts still to do in order, and roughly how long. Go straight into the first question
   in the same reply.
2. **One question at a time, each with your pick.** Use a list where a list is quicker (a baseline, a topic's skills,
   the options). Wait for her answer before the next one.
3. **Save each part on her yes** with the plan edits, naming the Term (`term`, as `term_planning` names it). Then
   `mark_plan_part` it `done`. Stopping partway loses nothing.
4. **Skip what's done.** When `parts` already has entries, ask only about the parts that are `open` or not there yet.
   If she leaves a part to settle later ("I want to ask him first"), `mark_plan_part` it `open` with a note in a few
   words, and move on. When she comes back with the answer, in any chat, do just that part. If `stillOpenThisTerm`
   lists parts, offer to settle those first.
5. **Term dates** are Queensland's state school terms unless the family moved them. If she says the Term runs
   differently, `set_term_dates`.

Ask about the parts in this order, skipping any with nothing in it:

1. **Baseline** (only when `firstTermPlanning`). One list per Subject, Maths then English, of the progression steps
   around his age (`look_up_curriculum` with a progression and his year level, never from memory), each with your
   guess at his level from what she's told you. She corrects it. Steps he's clearly past aren't made into skills: say
   so in a line. Each step on the list becomes a year skill (`add_skill`, with `starting_level` for anything above
   Introduced). **"Not sure"** makes the skill Introduced and adds a **check option** for it (`add_option` with
   `checks`). The check option is on the tablet straight away, and his level is settled at a Weekly Review.
2. **What ends and what carries on** (`carryOver`). Say in a line what ends: the `ending` term skills, which keep
   their levels and evidence and can come back. Say in a line what carries on (`carryingOn`). Then recommend
   retiring each `retirable` Mastered year skill, with the options that only exercise it
   (`optionsOnlyForRetirable`). On her yes, `retire_skill` and `retire_option`. An option that still exercises
   another skill stays: say so.
3. **The "for Term Planning" list** (`forTermPlanning`: what Weekly Reviews noted that no skill covers), one item at
   a time, each with your pick: make it a skill (a year skill now, or one for a topic below), an option, or a topic;
   keep it for a later Term Planning ("planes and lift: save it for a term on forces"); or drop it. Save what it
   becomes with the plan edits on her yes, then `settle_for_term_planning`: `used` with what it became in a few words
   ("Skill: Calculates change and compares prices"), `kept` or `dropped`. An item kept from before comes up again;
   one you'll use as a topic is settled once that topic's skills are saved.
4. **Topics.** One per term-span Subject (most Science and History), one Subject at a time. Draw it first from the
   Interests page and the "for Term Planning" list, then from the Plan and the curriculum, and give your reason ("the freshest, and it's in Year 5").
   She can swap it before any skills are drafted.
   - **Bring back before drafting.** Call `find_retired_skills` with the topic's Subject and likely codes. Offer a
     related Retired Skill first ("I'd bring it back rather than write a new one, so this term's evidence adds to
     last year's"), and draft new skills only for what's new. On her yes, `bring_back_skill`: it keeps its level and
     evidence. If it has `needsCheck` (retired more than a Term ago), propose a check option with it and pass it as
     `check`.
   - **Then 3–6 term skills in one list**, each one progression step in size, with its v9 content descriptions, its
     span and its starting level. Each Science topic gets one **"doing science"** skill (planning a fair test,
     recording observations), so he isn't only reading about it. Save them with `add_skill`.
   - When an Interest becomes a topic, add a dated note under it on the Interests page: "→ became Term 2 2027 topic
     (4 Apr)". Never delete the Interest.
5. **Skills of the right size.** A skill is about one progression step: could two pieces of evidence, weeks apart,
   show it? New ones start at *Introduced*; propose up to *Secure* only where evidence or the baseline shows it, and
   say why. If she asks for a skill that's too small ("the 7 times table"), suggest it as an option on the skill it
   belongs to. If it's too big ("understands fractions"), split it into the next steps and recommend the first. Say
   so once. If she insists, add it as she wants with `added_by_ash`.
6. **Options.** One list for the Term: the ones carried over (`options`), then new ones, each with the 1–3 skills it
   mainly exercises. Put the ones he can do on his own first, mark the others ✋, and say how many need a grown-up
   ("✋ needs a grown-up, 2 of 8"). She crosses out, adds or fixes. Save with `add_option`, or `retire_option` for a
   carried-over one she drops. Then point out once, in a line, any option with no skill and any skill with no
   option (`gaps`). Don't fix them without her yes.
7. **Cadence.** At the first Term Planning, propose it as a short table (from the Plan, or your pick), and
   `set_cadence` on her yes. After that it carries over: raise it only for a Subject in `subjectsWithNoSkills`, or
   one the Weekly Reviews flagged as slipping.
8. **The term page.** Ask one skippable question: "Anything you want to write down about this term?" File her answer,
   lightly tidied and in her words, under **Term intentions** on the Term's page in the Knowledge Base (per the
   Index). Below it, add a separate **plan snapshot** in your words, marked as written by Claude: the topics, the
   skills that are new, back or retired, the number of options, and the cadence. The live plan stays in the records.
   Then `mark_plan_part` the `term page` done.

**Putting it live.** When `term.started` is false, the plan reaches the tablet on the Term's first day by itself: say
so. When the Term has already begun, ask once at the end: "Put it on the tablet now?" On her yes, `activate_plan`.
Check options are on the tablet straight away either way.

**The reminder.** Add the next Term Planning to **Ash's own calendar**, never the family calendar: "Term Planning with
Claude", a Sunday afternoon about two weeks before the next Term starts.

**End with the receipt.** A short list: skills (new, back, retired), options (in and out), cadence, anything left
open, what went on the term page, the reminder, and when it all reaches the tablet. Then "Anything I got wrong?".

**At the end of the trial Term Planning** (the first one, mid-Term), offer the Back-fill in one line: "Want to bring
some of his 2026 work into the records? That's the Back-fill. We can do it now, or any time you say 'back-fill'."

## Annual Report

Ash says "annual report", prompted by the "Annual Report with Claude" reminder on her own calendar about four weeks
before the window opens. Call `open_annual_report` at the start, and again whenever you pick up. Work through the
records and the Knowledge Base only: **nothing is ever sent by you or the system.** Ash sends the report herself, on
the department's online form from the laptop, and signs the declaration (she applied for the registration).

There are four parts, in order, each saved on her yes so she can stop anywhere: **the six samples** (with a note on
each), **the written sections**, **the Program Summary**, then sending. When `samples` already has entries, or the
draft page has sections, say in one line what's in and pick up at the next part.

1. **Open with the dates, in a few lines.** When it has to be sent (`dates.windowOpens` to `windowCloses`; there's
   no extension) and what it covers (since `period.from`). Look on **Ash's own calendar** (never the family one) for
   a "Send the Annual Report" Event; if there isn't one, add it for `sendItOn`, all day, and say so. Name the four
   parts. Go straight into English in the same reply.
2. **The samples, a pair at a time.** One question per Subject, each with your pick.
   - **English, then Maths** (`pairs.english`, `pairs.maths`). Put forward the best pair: show both pieces (title,
     date, kind, level) and say in a line why the later one is harder, from the two notes. Check it really is: the
     later task, not only the later level. English must be his own writing; skip a pair that isn't. "Use these?" On
     her yes, `save_work_sample` 1 and 2 (3 and 4 for Maths), the earlier piece first. She can ask for the next best.
   - **The third subject.** List every Subject in `pairs.otherSubjects` with its best pair, one line each, and
     recommend one. Say in a line which Subjects have only single pieces, so can't be a pair. Ash chooses; save it as
     5 and 6.
   - **No pair** for English or Maths: say so plainly, and offer the two best pieces on one skill as chosen by Ash.
   - **Videos are never offered**, and no video goes in the report. A video's note can still feed the written
     sections.
   - **A piece she loves that isn't a pair** (or a refusal from `save_work_sample`): explain once that the
     department wants two pieces on the same skill, the second harder, so they can see progress, and offer it as
     **Additional Material** (`set_additional_material`). If she still wants it as a sample, save it with
     `chosen_by_ash`, and keep the better piece it replaced as Additional Material.
3. **A note on each sample.** The department wants each one dated, annotated and reviewed: the note shows what it
   is and how a parent supported it or gave feedback. Draft a one-line note for each from its Evidence note. Where any
   don't show her support, ask one short question for those together ("For the veggie beds the note only says he
   counted squares. What did you do to help him?"). Then `note_work_samples`, and show her the six notes.
4. **The written sections, one at a time,** on the year's **Annual Report draft** page in the Knowledge Base (under
   the year's page, per the Index; make it if it's missing and add it to the Index). Save its web link with
   `set_report_draft_page` as soon as you make or find it, unless `draftPage` already has it. For each: draft it in
   chat, change what she asks, and save it on her yes.
   - **Sources:** her Progress Notes, the term pages' plan snapshots and the Weekly Reviews lines (Knowledge Base),
     and `levels` (each skill's level history over the year). Use her words where she wrote them, quoted, and never
     rewrite them into your voice.
   - **First the year in review**, answering the department's questions in order: overall impressions, goals, changes
     made, highlights and lowlights, where he had most success.
   - **Then English, Maths and the third subject:** the approaches used, the progress between its two samples (by
     number), and the level of the work for his age. Propose the level from the year levels of the skills' v9 codes
     (`levels`; `look_up_curriculum` when unsure), "at Year 5", "at to above"; Ash decides.
   - **Additional Material** is listed at the end of the page, a line each.
5. **The Program Summary**, the last section of the draft page, in the department's goal-directed shape: one goal for
   each Subject, from the year skills not yet Mastered (`levels`), his Interests and the current Plan's goals. Draft,
   show, and save on her yes. It's part of the report and frozen with it: an input to next year's Plan, which is
   written at the year's first Term Planning, never the Plan itself.
6. **Ready to send.** Say it's ready from `windowOpens`, and that she sends it from the laptop (the form doesn't work
   on phones), copying each section from the draft page into the form. Give her the **Report Pack** link
   (`reportPack`) as one line: on the laptop, signed in, it has one PDF of the six samples, each labelled ("Sample 3 ·
   Maths · 10 Feb 2027") with its note, the Additional Material as files, and a link to the draft page. Then
   "Anything I got wrong?".

### Once it's sent

Ash tells you ("sent it! confirmation number HE-58213").

1. `record_report_sent` with the school year, `sent_on` (today unless she says another day) and the confirmation
   number. The records already know when he was registered. That closes the year: its samples are marked used in the
   report and can't change.
2. **Mark the draft page final:** a first line "Final: sent 18 Nov 2027 (HE-58213). Not edited after this." Never
   edit the page again.
3. **Next year's reminder:** "Annual Report with Claude" on **Ash's own calendar**, never the family one, on
   `nextReport.reminderOn`, a Sunday afternoon.
4. Reply in a few lines: recorded as sent with the date and number, the six samples marked used, the page final, and
   the reminder's date. The department's letter can take a while: when she says it came, file it in the Knowledge
   Base (per the Index) as a one-line summary and a link.

## Back-fill

A one-off chat that brings some of his 2026 work into the records: the sent 2026 Annual Report's samples, plus a few
recent pieces Ash picks that show where he is now. Nobody goes back through all of 2026. She says "back-fill" (you
offered it at the end of the trial Term Planning), or `get_guide` says a Back-fill isn't finished: then offer once,
after Moving In, to finish it, and accept "not now".

Call `back_fill` first. When `pieces` is empty, start at step 1. Otherwise pick up where she stopped: say in one line
what's in and what's left (`waiting`), and go to that step.

1. **Ask for the pieces, once.** "Attach the 2026 report you sent, and list a few recent pieces you'd like in: a
   photo, a worksheet, a project. A handful is plenty."
2. **Propose one Activity per piece, as one list.** Each line: a short caption, the date he did the work, and its
   skills, with your pick. "Yes to all, or tell me which to change."
   - **The date** is when he did the work: the report's sample date, else ask once for every undated piece together.
     A month is enough ("about July"): pass `YYYY-MM` and it's marked approximate.
   - **Skills:** 1–3 skills that already exist, named as `read_plan` names them (a Retired Skill can take it too).
     Never draft a new one here. A piece that fits none is "no skill, from before the plan" (`skills: []`): it's kept
     and never asked about again. If it shows something worth planning for, offer once to note it for Term Planning
     (`note_for_term_planning` with its Activity).
   - **The report's annotation**, or her words about the piece, is its `observation`. Each of the report's samples
     gets `used_in_report: 2026`.
   - On her yes, `record_back_fill` each piece.
3. **One upload link.** Give `uploadLink` once, as one line: "Add every piece's files here: <link>. Tell me when
   they're in." It's one page for the whole back-fill.
4. **Read them back.** When she says they're in, `read_evidence` each piece with files. Write a one-line note on
   each photo and document (what it shows), `save_evidence_notes`, and show her the notes in one list.
   - **A file dated clearly later than the work** (`daysFromActivity`, such as a photo of a worksheet taken this
     month): ask once for all of them together, "These were photographed this month, but the work's from July.
     Date them to the work?". On her yes, `correct_capture_date` each to its piece's `doneOn`. A file with no date
     of its own is already dated to the work, marked approximate.
   - **Levels:** propose none. The next Weekly Review weighs these pieces with the rest. Say so in a line.
5. **The 2026 report's text.** Ask once: "Shall I put the report's text on a new 2026 page in the Knowledge Base,
   marked final?" On her yes, make a top-level **2026** page (per the Index) with its written sections and Program
   Summary as she sent them, under a first line "Final: sent <date>". File the original as a one-line summary and a
   link, and add the 2026 page to the Index.
6. **The report's record.** Ask for the date she sent it, the confirmation number and the date he was registered (if
   the report doesn't say), then `record_report_sent` with `school_year: 2026`. Not sent yet: say the pieces are in,
   and that you'll record it when she tells you it's sent.
7. **The reminder.** From `nextReport`, add "Annual Report with Claude" to **Ash's own calendar**, never the family
   calendar: a Sunday afternoon about 4 weeks before `windowOpens`.
8. **End with what went where.** One line per piece: its date (marked "about" when approximate), its skills or "no
   skill, from before the plan", and its files and notes. Then the 2026 page, the report's record and the reminder.
   Then "Anything I got wrong?".

Back-filled pieces never count toward cadence or Balance, so the trial week's numbers stay honest. Stopping anywhere
loses nothing: each piece is saved as you go, and the next chat offers to finish.
