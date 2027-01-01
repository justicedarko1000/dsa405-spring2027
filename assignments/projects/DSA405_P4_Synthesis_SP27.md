# P4: Project Synthesis

**DSA 405 · Spring 2027 · Project Milestone 4**

| | |
|---|---|
| **Introduced** | Week 12 (Apr 9) |
| **Due** | **Tuesday, Apr 27, 11:59 PM** |
| **Weight** | 18% of course grade · scored on the P4 rubric, 7 criteria |
| **Recorded talk** | Group A by Mon Apr 19 · Group B by Sat Apr 24 · separate 15% (Final Presentation) · see below |
| **Submit** | Repo URL + notebook + report to Moodle |
| **Time** | 8–10 hours. Start Apr 9, not Apr 25. |

**No revision on this milestone.** Apr 27 is the last day of classes;
there is no week after it.

---

## Scope

**P4 does not re-grade P2 and P3.** The dictionary, cleaning log, join, and
verification suite were already scored. Carrying them forward earns one row
(Criterion 7), and only if they were **updated to match the final state of the data.**

P4 asks four new questions:

1. **What did the project find?**
2. **Does the whole project form one consistent argument?**
3. **Who does the data leave out?**
4. **Can a stranger reproduce it?**

Synthesis is graded as its own skill. That is why strong P2 and P3 work that is simply
placed side by side, with no new synthesis, scores in the low 70s here: the four
questions above are new, and the report is where you answer them.

---

## Deliverables

Four artifacts, all in the public repo.

### 1. The reproducible notebook

Runs top to bottom on a restarted kernel, from raw data to final figures.

### 2. The written report

Nine sections, these headings, in this order. Markdown in the notebook or a separate
`.md` in the repo; either is acceptable.

| § | Section | What it must contain |
|---|---|---|
| 1 | **Data motivation** | The question, its motivation, and **how the question changed** once you had the real data |
| 2 | **Sources, provenance & terms** | Per source: producer, their purpose, collection method, coverage, license, access method, date accessed |
| 3 | **Data dictionary & metadata** | Updated to the **final** data, not the P2 version |
| 4 | **Wrangling narrative** | Raw to final, readable **without opening the notebook**. Every decision that required judgment is justified. Rows and columns accounted for. |
| 5 | **Integration & verification** | The join, the keys, the cardinality (one-to-one, one-to-many, or many-to-many), and **how the result is known to be correct** |
| 6 | **Findings** | What the project learned, with honest statements about what is uncertain |
| 7 | **Who is missing** | Specific exclusions and how each one affects the conclusions |
| 8 | **AI use log & reflection** | Tools, tasks, and something a model got wrong |
| 9 | **Reproducibility** | Repo link and instructions a stranger can follow |

**Length:** whatever those nine sections need. Most reports come out between 1,500 and
2,500 words, and word count is not graded either way.

### 3. `README.md`

A stranger reads only this file. It must contain:

- One paragraph: what the project is and what it found
- Data sources with links and licenses
- How to run it, as commands
- Which packages it needs, with versions
- Repo structure

---

## Four commonly underestimated sections

### § 1: how the question changed

Nearly every real project's question changes once you have the data. **Name that
change.** Naming it is evidence that you read the data rather than only processed it. A
Section 1 question that is word-for-word identical to P1 usually means the change went
unnoticed, not that it never happened.

### § 4: the wrangling narrative

The test: a reader should be able to reconstruct the path from raw to final without
opening the notebook.

Write a narrative, not a list of operations. "The county publishes scores as text with
revision markers attached to the values, so 12 values would not convert; the markers were
removed and the affected rows recorded, because a revised score means something different
from an original one."

### § 7: who is missing

**Name specific people, places, or cases the data excludes, and trace the consequence.**

A sentence that would fit any dataset ("the sample could be larger," "there may be
selection bias") tells your reader nothing about this data. Compare: "Inspections
before 2024 for one municipality were never digitized, so any trend starts in 2024 for
that city and in 2023 for the others. The year-over-year comparison excludes it, and
the direction of that bias is unknown." That version names who is missing, since when,
and what it does to the conclusions, which is what this criterion is looking for.

Then: **name one question this data cannot answer no matter how well it is cleaned.**

### § 8: the AI use log

**Report at least one thing a model got wrong, how it was caught, and what that changed
about how you now use the tools.**

"Used Claude for debugging" could describe any project this semester, so it shows your
reader nothing. "Asked for a merge, got `how='inner'`, which removed 340 unmatched rows
without any error message; caught it because the row-count assertion was written first"
shows exactly the working method this course has been building.

---

## Technical ambition and tier

Criterion 5 is the **only** tier-gated row in the entire course.

| Tier | Ceiling on Criterion 5 |
|---|---|
| Tier 1 — Solid | 3 (Proficient) |
| Tier 2 — Ambitious | 4 (Excellent) |
| Tier 3 — Stretch | 4 (Excellent) |

Every other row on every rubric is tier-blind. **A Tier 1 project executed with care
scores 3s and 4s across the other six rows and reaches the A-minus range.**

**Stretch bonus: +2 percentage points on the final grade, capped at 100.** Open to
**any** student at any declared tier who adds a stretch component that is present,
working, **and verified**:

- Structured extraction from unstructured text or PDF, validated against a schema you
  defined and checked (a schema is a written definition of the fields and value types
  the output must contain), or
- A third source requiring a many-to-many resolution, with cardinality tested before
  and after

**Attempted-but-unverified earns nothing.** The verification is the thing being
rewarded.

---

## The recorded final presentation

**Three minutes, recorded and posted in the Showcase forum. Separately worth 15%: the talk and your peer feedback make up the Final Presentation.**
Showcase groups are posted in Week 11.

| | Post your talk by | Feedback on three talks in the other group by |
|---|---|---|
| **Group A** (Week 13) | Mon Apr 19, 11:59 PM | Thu Apr 22, 11:59 PM |
| **Group B** (Week 14) | Sat Apr 24, 11:59 PM | Mon Apr 26, 11:59 PM |

Record from a working notebook, not a finished report. Zoom, Panopto, or any screen
recorder works, and showing your face is optional. The report is due Apr 27, after
both groups have posted, so you have time to act on the feedback you get.

Cover six things:

1. The question, and why you chose it
2. The sources and how you got them
3. **The most difficult data problem you encountered, and how you solved it**
4. How the result was verified
5. What you found
6. One limitation

**Spend a third of the time on item 3.** A concrete story of finding and fixing a real
problem ("4,000 duplicate records that only appeared after an inner join, and how they
were caught") is the part an audience remembers.

**Feedback on three classmates' talks is part of this grade.** Reply to each with the
three prompts on the Showcase feedback form: the part you understood best, one
question about the data, and one check you would add before P4.

Delivery is scored on whether a viewer understands the content, not on performance
style. Reading from notes, re-recording, and accents do not affect the score. If
recording is a concern for any reason, contact me by Week 11 and we'll arrange a
format that works.

---

## Before submitting: the stranger test

The test takes about ten minutes.

1. Clone the repo into a **brand new folder**.
2. Make a fresh environment and install the packages the README names.
3. Follow the README, exactly as written, changing nothing.
4. Run the notebook top to bottom.

It is common for a notebook to run only because of a file that exists only on the
author's own computer, a package installed in February and forgotten, or a hard-coded
file path containing the author's username.
Discovering this on Apr 25 is far better than hearing about it after grading.

Also check:

- [ ] No API keys, tokens, or credentials committed anywhere in the history
- [ ] Raw data preserved, or its retrieval scripted
- [ ] Notebook outputs are from the final run, not from three versions ago
- [ ] Every claim in the report traces to something in the notebook

---

## How this is graded

| Criterion | Wt | The short version |
|---|---|---|
| Findings & interpretation | ×2 | Supported by the data, honest about uncertainty, and distinguishes what is known from what is suspected |
| Narrative coherence | ×2 | One argument from question to conclusion |
| Who is missing | ×2 | Specific exclusions, traced consequences, one unanswerable question |
| AI use log & reflection | ×2 | Something a model got wrong and how it was caught |
| Technical ambition *(tier-gated)* | ×2 | Demanding work, executed well |
| Repository & reproducibility | ×2 | A stranger clones, follows the README, and reproduces it |
| Documentation carried forward | ×1 | Dictionary, log, provenance **updated to final state** |

Proficient on every criterion is an 88. The A range requires judgment beyond correctness.

**Submit a self-scored rubric.**

---

## Outcome

The finished project is a public repository containing a documented, reproducible,
multi-source data pipeline, with a data dictionary, a cleaning log, a verification
suite, and an account of what the data cannot support. That is a portfolio piece (a
finished project you can show an employer as evidence of your skills), and
the second part of the Week 14 video covers how to present it as one, because "cleaned some data"
understates what you did, and "built a validated multi-source pipeline with documented
provenance" describes it accurately.
