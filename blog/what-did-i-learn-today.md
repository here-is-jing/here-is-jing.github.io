---
layout: default
title: What Did I Learn Today
---

# What did I learn today?

Daily notes on everything I learn.

---

## January 2027

- **2027-01-07**: [Post title](./posts/2027-01-07.md)
  *One-sentence summary of what you learned.*

- **2027-01-06**: [Post title](./posts/2027-01-06.md)
  *One-sentence summary of what you learned.*

- **2027-01-05**: [Post title](./posts/2027-01-05.md)
  *One-sentence summary of what you learned.*

- **2027-01-04**: [Post title](./posts/2027-01-04.md)
  *One-sentence summary of what you learned.*

- **2027-01-03**: [Post title](./posts/2027-01-03.md)
  *One-sentence summary of what you learned.*

- **2027-01-02**: [Post title](./posts/2027-01-02.md)
  *One-sentence summary of what you learned.*

- **2027-01-01**: [Post title](./posts/2027-01-01.md)
  *One-sentence summary of what you learned.*

# Lauren Tan's Prompts for AI Coding Agents

1. restate in your own words what you think my goals are and what the problem i'm trying to solve is
2. make this 100x faster
   delete half the codebase without breaking anything
   turn every bug we've ever fixed into a property test
   find all implicit invariants, formally prove them or find counterexamples
3. I want a deeper version of this task, not a bigger one. Before rewriting it, do four things: ...
4. list the 10 most common ways people design [X] and ignore all of them. Build 5 rough throwaway prototypes as far from those defaults and from each other as possible, behind one switcher, so I can mine the weird ones and refine what works.
5. Help me figure out what I haven't told you about this process yet. Ask me questions about how I make decisions, where I get my information, how I check the work, and when you should ask me for help. Ask one question at a time, then walk me through a few examples so I can give you feedback before we automate this.
6. Restate your last message. Stop using jargon and speak coherently. State it more simply and concisely, like one human talking to another.
7. Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window...
8. be empirical
   prove empirically
9. shift left
10. i lack the vocabulary to describe what i want
11. Teach the operator the expert words for what they are building. Start from their own files, code and description, not a summary...
12. Verify every output by checking the real thing directly: run the feature, read the actual value, inspect the diff. Proxies (file mtimes, self-reports, cached output, "it compiles") do not count. When a check fails, suspect the observation method before the system...
13. Hi, I'd like you to be responsible for a goal, but I'm not sure how to best describe it. Can you ask me some questions and interview me until we have a goal that I'm happy with?
14. This is how I usually do this goal myself: <process> I want you to think about how you can take this over completely from me. Before you begin, restate what you think my goal and process is in simple English so I can give you feedback and confirm it. I don't want you to start executing on this yet, let's focus on getting the process planned first.
15. Hi, this is the goal I want you to be responsible for: <goal>. Pick out a name and picture for yourself based on it.
16. Review our process against my original goal, and if you see a way to make it better or more efficient, let me know.
17. /reflect that took way too long. capture what we learned so the next run doesn't repeat it.
18. Review the conversation and persist learnings: to brain/, to skill files, or as structural enforcement.
19. Mine conversation history for brain-worthy knowledge that was never captured.
20. Quality bar: A note earns its place by being high-signal (Claude would reliably get this wrong without it), high-frequency (comes up in most sessions or most tasks of a type), or high-impact (getting it wrong causes significant damage or wasted work). Everything else is noise.
21. In your reply, name each principle that shaped a decision and the specific choice it changed.
22. When two or more fixes that share one premise have failed the same gate, suspect the premise, not the fixes...
23. /poteto-mode im going to bed. migrate every caller to the new parser in a fresh worktree off <base>. done means zero old callers, all parser fixtures pass, old api deleted. keep a decision log. don't ask me before committing. /loop until done. if you're truly stuck after a few hours, stop and write up why.
24. /bro catch me up on everything since my last message, and if there are any action items for me give me enough context (exec summary) to make a call
25. /poteto-mode build <description of feature, any useful context>. use /control-app to verify your changes and show me a video and screenshots as proof
26. 1. look through my slack/chat messages and code review comments where i've given feedback on PRs, code, architecture ...
27. /poteto-mode create a new Project agent to refactor and rearchitect my repo so that our architecture is more agent friendly...
28. /poteto-mode read this thread. restate the underlying issue in your own words, in plain english. don't change any code yet.
29. /poteto-mode investigate why background jobs time out every few hours. give me what we know, what data you used, and your best hypotheses. don't change any code yet.
30. /teach me how this PR changes retries. convince me it fixes the cause and not the symptom.
31. create a project agent that uses /poteto-mode to spawn a /swarm to use /no-comments and identify useless code comments we can prune in my repo. come back with a high level plan of which of these workarounds would be best solved by refactoring and which we can straight up delete
32. use /create-formal-verification-skill to model these state machines, one skill per subsystem. and use /statechart to visualize my most important user flows
33. /poteto-mode run the eval playbook on this skill change. same task for both variants, candidates stay blind.
34. /poteto-mode create a skill that does <xyz> and eval it
35. use subtract before you add. delete the obsolete adapters first, then design what's left.
36. Edit text to remove AI patterns. Scan for the patterns below, then rewrite. Preserve meaning and match the intended tone.
37. read this full thread and suggest ideas for my work and personal life you can help me with
38. whenever i get an email from client X, automatically summarize and add their feedback and suggestions to my notion doc
39. check our issue tracker every morning for new bugs
40. hi, look out for interesting things people are doing with Grok Bot on X and slack me a daily digest at 9am. if there's anything relevant, pick the coolest ideas and suggest how I can use it to improve my workflow
41. make me an engineer bot that uses cloud agents and pstack for coding work. it should make a project to group together related tasks
42. Do you have high conviction in your recommendations? Would you be willing to risk your life for these decisions?

  # Lauren Tan's Prompts, Adapted to My Work

Prompts are numbered as in the original 42-prompt list. Prompts 03, 07, 12, and 22 are truncated in the screenshots, so the adapted versions use the visible wording.

---

## 1. Economics Research (Experimental)

### Research question and literature

- **01 (restate the problem):**
  "Restate in your own words what my research question is and what puzzle it's trying to solve: <draft question>. Correct me where I've misread my own idea."
- **03 (deeper, not bigger):**
  "I want a deeper version of this research question, not a bigger one. Don't add countries, years, or outcomes. Before rewriting it, explain what mechanism the current question leaves untested."
- **20 (quality bar):**
  "Sort these papers into notes I keep and notes I skip. Keep a note only if it's high-signal (it changes my design), high-frequency (the mechanism appears in several papers), or high-impact (a mistake would undermine my result): <list>."
- **37 (surface ideas from a thread):**
  "Read this thread of working papers and discussion on <topic>. Suggest three research questions I could pursue given my work on <my area>."
- **40 (daily digest):**
  "Look for new experimental economics papers and lab results on <topic>. Send me a 9am digest of the three most relevant, with one sentence on how each could inform my design."

### Experimental design

- **04 (list defaults, then explore far from them):**
  "List the 10 most common ways researchers design lab experiments on <topic>, then ignore them. Propose 5 rough designs as far from those defaults and from each other as possible, so I can compare them."
- **32 (visualize the flow):**
  "Draw a statechart of the participant's path: consent, instructions, comprehension check, decisions, payment. Mark every point where someone could get stuck or drop out."
- **02 (implicit assumptions):**
  "List every implicit assumption behind this identification strategy. For each one, either argue that it holds under stated conditions or construct a counterexample where it fails."
- **33 (blind comparison):**
  "Run the same pilot task with design A and design B. Label them randomly, keep the labels hidden until I've recorded my preferences, then report which performed better."
- **42 (confidence check):**
  "How confident are you in this design choice? Explain the main risk, and what pilot result would make you abandon it."

### Data analysis

- **12 (check the real output):**
  "Rerun the main regression from the raw data. Show me the coefficient and standard error, and compare them to the table in my draft. Don't rely on the summary file or cached output."
- **29 (investigate before changing):**
  "The treatment effect disappears in session two. Tell me what we know, which data you used, and your best hypotheses. Don't change the analysis code yet."
- **22 (suspect the premise):**
  "Three robustness fixes have failed the same check. Before I try a fourth, test whether the shared premise (such as the clustering assumption) is the real problem."
- **31 (prune old workarounds):**
  "Find comments in my analysis code that describe old workarounds. Suggest which to delete and which to fix by restructuring the code."

### Writing and revision

- **26 (mine reviewer feedback):**
  "Go through my referee comments from the last two rounds. Group the recurring concerns so my response letter addresses each theme directly."
- **36 (remove AI patterns):**
  "Edit the introduction of this paper to remove AI-sounding phrasing. Keep the meaning and a measured academic tone."
- **06 (plain restatement):**
  "Restate the main result in one plain sentence, as if explaining it to a colleague at a seminar."

### Project management

- **13, 14, 15 (define the goal and process):**
  "Interview me until we have a research goal I'm happy with, such as a submission to <journal> by <date>. Then restate my process in simple English before you start."
- **41 (group related tasks):**
  "Create a project for this paper that groups data cleaning, code, and drafting into related tasks."
- **38 (log feedback):**
  "When a co-author or editor sends comments, summarize them and add the requested changes to my tracking doc."
- **39 (daily check):**
  "Every morning, check for new working papers in my field and list any that challenge my results."

---

## 2. Teaching

### Course and lesson design

- **04 (unusual formats):**
  "List the 10 most common ways people teach <topic>. Then design 5 lesson formats as different from those as possible, so I can see which ones students respond to."
- **13, 14, 15 (learning goal):**
  "Help me define what students should be able to do by the end of this unit. Ask me one question at a time until the learning goal is clear."
- **35 (subtract first):**
  "Before adding new activities, remove the ones that don't serve the learning goal. Then design what's left."
- **09 (shift left):**
  "Plan the assessment and success criteria before I write the lecture notes."

### Explaining concepts and lecture notes

- **06, 28 (plain language):**
  "Restate the core idea of this topic in plain English, as if explaining it to a first-year student. Then point out where my explanation is still too dense."
- **11 (expert vocabulary):**
  "Teach me the professional terms for what students are building in this course. Start from their project files, not a summary."
- **19 (mine past conversations):**
  "Review our past conversations and list lecture ideas we discussed but never recorded."
- **20 (quality bar):**
  "Keep a lecture note only if students will get it wrong without it, will need it in most units, or will suffer real consequences if they misunderstand it."
- **30 (convince me):**
  "Walk through how this worked example reaches the answer. Convince me a student could follow the reasoning, not just memorize the result."

### Student feedback and course web pages

- **38 (log feedback):**
  "When students submit feedback through the course form, summarize it and add it to the weekly review doc."
- **25 (verify with evidence):**
  "Build the course page for <week>. Check that links and embedded materials work in a browser, and show me screenshots of each section."
- **12 (check the real page):**
  "Open the rendered page, click each link, and read the text as a student would. Don't just confirm the file builds."
- **40 (digest):**
  "Every week, send me a digest of new teaching ideas from educators in my field, with one I could try this week."

---

## 3. Writing, Speaking, and Personal Growth

These prompts support the practice loop behind "What did I learn today?" and the personal website: writing and speaking in large volume, and building skills I value.

### Daily practice and reflection

- **17 (capture the lesson):**
  "That practice session took too long. Capture what we learned so the next session doesn't repeat the same mistake."
- **18 (persist learnings):**
  "Review our conversation and save the useful lessons to my learning notes, each with a short example."
- **21 (name the principles):**
  "In your feedback on my writing, name each principle behind your suggestion and the specific sentence it changed."
- **Blog drafting:**
  "Here are my notes on what I learned today: <notes>. Restate the main idea in one plain sentence before drafting anything."

### Speaking and clear expression

- **06 (concise restatement):**
  "Restate what I just said in one simple sentence, like one person talking to another. Then point out any word I used that wasn't needed."
- **10, 11 (find the words):**
  "I don't have the words for this yet: <description>. Ask me what I mean, then give me the precise vocabulary a professional would use."
- **36 (sound like me):**
  "Edit this blog draft so it sounds like me talking. Keep my meaning, cut filler phrases, and keep my informal tone."

### Goals and routines

- **01 (restate the goal):**
  "Restate what you think my goal is for the next 90 days and the problem I'm trying to solve. Correct me where you're wrong."
- **13, 14 (interview and confirm):**
  "Interview me about my goal of writing and speaking more. Then write my current routine in plain English so I can confirm it."
- **15 (name the agent):**
  "Based on my goal of daily practice, help me pick a name and a short description for the study partner I'm building."
- **16 (improve the routine):**
  "Review my weekly routine against my goal of daily writing and speaking. Suggest one change that would make it more efficient."

### Self-honesty

- **12 (real evidence):**
  "Check whether my progress is real. Don't count my self-reports. Show me the word count, the recording, or the published post."
- **42 (confidence):**
  "Look at my plan for the year. How confident are you that it will work, and what's the main reason it might not?"

### Ideas

- **37 (suggest next steps):**
  "Read my notes from the last month and suggest three things I could build, write, or teach next, based on what I keep returning to."

---

## 4. Designing Things (Shirts, Hoodies, Good Set)

### Exploring options

- **04 (explore far from defaults):**
  "List the 10 most common ACL recovery designs (knee brace illustrations, scars, 'warrior' slogans, rehab-progress graphics), then ignore them. Build 5 rough concepts as far from those and from each other as possible, behind one switcher."
- **03 (deeper, not bigger):**
  "I want a deeper version of this shirt concept, not more elements. Before redesigning it, explain what the current concept is missing emotionally."

### Defining the brief

- **01 (restate the problem):**
  "Restate what this shirt needs to do: who wears it, where, and what it should say to them. Name the problem I'm solving, not just the style."
- **13, 14 (interview for the brief):**
  "Interview me until we have a clear brief for the ACL line, including the audience (private use, the ACL community, or Good Set customers)."
- **10, 11 (design vocabulary):**
  "I don't have the words for this style yet: <description>. Ask me what I want, then give me the design terms for typography, palette, and composition that match."

### Simplifying

- **35 (subtract first):**
  "Remove every element that doesn't support the core message. Then design what's left."
- **05 (interview my process):**
  "Ask me how I choose a design: what I reject, where I find inspiration, and how I know it's finished. One question at a time."

### Testing and feedback

- **12, 25 (real-world proof):**
  "Show me a printed proof or a mockup at actual size, not only the screen version. Include photos of the colors on fabric."
- **33 (blind preference test):**
  "Show two shirt designs to three people without labels. Record which one each person chooses and why, without telling them which one I made."
- **38 (log feedback):**
  "When customers or community members send feedback, summarize it and add it to the design notes for the current drop."
- **42 (confidence):**
  "How sure are you that this design will sell? Name the main risk before I commit to a print run."

### Managing the Good Set brand

- **41 (group tasks):**
  "Create a project for the hoodie line that groups sketches, print files, product copy, and launch tasks."
- **32 (customer journey):**
  "Draw the customer journey from seeing the shirt to buying it. Mark any step where someone might drop out."

---

## 5. Software-Specific Prompts

These assume a codebase. The underlying move may still help.

- **02, 07 (audit assumptions and instructions):** Audit any set of instructions you rely on (a syllabus, lab protocol, or brand guide). Replace vague guidance with checklists, then test which parts actually change outcomes.
- **08 (be empirical):** "Before adopting this new lesson format or design system, test it on one small case and compare results."
- **23 (migrate in isolation):** "Move all course pages to the new template in a separate folder. Done means every link works and old pages redirect. Keep a change log."
- **24 (catch up):** "Catch me up on everything since my last message. If there are action items, give me a short summary so I can decide quickly."
- **27 (restructure for others):** "Reorganize my research folder so a new collaborator can find the data, code, and drafts without asking me."
- **34 (evaluate new skills):** "Create a reusable checklist for designing a new shirt, then test it on the next two designs."
- **Not adapted:** 23, 25, 31, 39, and 41 appear above in adapted form. The rest are mainly software-specific, such as tool commands (`/poteto-mode`, `/loop`, `/swarm`) that you would need to build yourself.

---

## Quick Index: Prompts That Cross Categories

- **01, 03, 04, 12, 13, 14, 42:** research, teaching, personal growth, and design
- **06, 10, 11, 28, 36:** writing, teaching explanations, and speaking
- **20, 35, 38, 41:** research notes, course planning, feedback, and project setup
- **33:** pilot experiments, blind class comparisons, and design testing

## Designs

### ACL t-shirts
![ACL t-shirt design](blog/blog-images/ACL-Tshirts.png)

### ACL hoodies set 1
![ACL hoodie design](../blog-images/ACL-Hoodies.png)

### ACL hoodies set 2
![ACL hoodie design](../blog-images/ACL-promotion.png)

### Good Set hoodies (light)
![Good Set light hoodie design](../blog-images/GoodSet-Hoodies-light.png)

### Good Set "Live Well Climb" t-shirts
![Good Set Live Well Climb t-shirt design](../blog-images/GoodSet-LiveWellClimb-Tshirts.png)

### Good Set "Live Well Climb" hoodies
![Good Set Live Well Climb hoodie design](../blog-images/GoodSet-LiveWellClimb-Hoodies.png)

### Good Set "Live Well Climb" tie-dye
![Good Set Live Well Climb tie-dye design](../blog-images/GoodSet-LiveWellClimb-tiedye.png)
