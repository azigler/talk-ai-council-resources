# 5 Lessons from the Classroom for Evaluating Agents — companion rubric

> Long-form companion to Andrew Zigler's AI Council 2026 talk.
> The talk's slides are photographable cheat sheets; this doc is the long version.

The talk maps five pedagogical frameworks onto eval-design patterns
for AI agents. Each lesson below covers four things:

1. **The teaching moment.** Where the framework comes from in the
   classroom, in plain language.
2. **The eval pattern.** How that framework maps onto evaluating an
   AI agent.
3. **Try this Monday.** One concrete thing you can do tomorrow with
   whatever agent or eval pipeline you already have running.
4. **Deeper.** Links into the methodology paper, the bead-typed
   workflow, and the Dev Interrupted episodes that go further.

The connecting principle across all five is **back pressure**. Every
framework is a mechanism for capturing signal from problems and
routing it to where it can drive change. Self-correcting systems,
not self-reporting ones.

---

## Lesson 1: Backward design

**The teaching moment.** *(2-3 sentence placeholder explaining the
classroom origin: Wiggins & McTighe's Understanding by Design,
defining mastery before designing curriculum, the discipline of
starting from "what does correct look like?" before you teach.)*

**The eval pattern.** *(Placeholder: how this maps onto eval-first
architecture for AI agents. Define success criteria, the rubric,
the failure modes, the regression tests, before writing the agent
that's supposed to be correct.)*

**Try this Monday.** *(Placeholder: one specific action. Sketch a
five-row rubric for the next agent task you're scoping, before any
code lands.)*

**Deeper:**
- *Mise en Place for Agentic Coding* paper: the methodology section on contextual grounding
- The beads spec format: `br create -t spec` as the eval-first artifact
- Dev Interrupted episode placeholder

---

## Lesson 2: Formative assessment

**The teaching moment.** *(Placeholder: formative vs. summative
assessment in classroom research; the difference between the
weekly quiz that informs tomorrow's lesson and the final exam that
informs nothing.)*

**The eval pattern.** *(Placeholder: continuous evaluation during
agent development, not end-of-pipeline. The eval as the steering
wheel, not the brake pad. Concrete shapes: per-task evals, per-PR
evals, the eval that runs every time the agent makes a tool call.)*

**Try this Monday.** *(Placeholder: pick one agent loop and add a
formative eval that fires on every iteration, not just at the end
of a run.)*

**Deeper:**
- *Mise en Place for Agentic Coding* paper: the case study on Atlantic hackathon eval cadence
- Dev Interrupted episode placeholder
- Anthropic on context engineering placeholder

---

## Lesson 3: Rubric design

**The teaching moment.** *(Placeholder: rubric design in classroom
research as the discipline of replacing letter grades with
multi-dimensional scoring. Pass/fail destroys information; a rubric
keeps it.)*

**The eval pattern.** *(Placeholder: multi-dimensional scoring for
agent outputs. Relevance, faithfulness, tool-use correctness,
reasoning quality. Each dimension is a separate signal. Same
output, different scores per dimension, different interventions.)*

**Try this Monday.** *(Placeholder: take an agent output you've
been pass/fail-grading and re-score it on three dimensions. Notice
where the agent passes the rubric overall but fails one dimension
hard. That dimension is your back pressure.)*

**Deeper:**
- *Understanding by Design*: Wiggins & McTighe on rubric construction
- *Mise en Place for Agentic Coding* paper: rubric examples from the case study
- Dev Interrupted episode placeholder

---

## Lesson 4: Error analysis

**The teaching moment.** *(Placeholder: error analysis as a
classroom discipline. Two students get the same wrong answer; the
intervention for each is different because the root cause is
different. The teacher who treats them the same way teaches
neither.)*

**The eval pattern.** *(Placeholder: failure-mode classification
for agent outputs. Same wrong answer, different root causes,
different interventions. The DS framing: this is a classification
problem, and confusion matrices apply.)*

**Try this Monday.** *(Placeholder: take the last 20 agent
failures you've seen and categorize them by root cause, not by
symptom. Count how many distinct root causes you find for the
same surface failure.)*

**Deeper:**
- *Mise en Place for Agentic Coding* paper: failure-mode taxonomy from ANTM
- Geoffrey Huntley on the Ralph Loop placeholder
- Dev Interrupted episode placeholder

---

## Lesson 5: Differentiated feedback

**The teaching moment.** *(Placeholder: differentiated instruction
in classroom research. Different learners need different feedback
channels; one feedback voice can't serve a heterogeneous classroom.)*

**The eval pattern.** *(Placeholder: three feedback channels for
agent systems. The agent gets one signal, the user gets another,
the knowledge base gets a third. Most teams only instrument the
agent. The other two channels are where compounding improvement
hides.)*

**Try this Monday.** *(Placeholder: list the three feedback
channels in your current system. If two of them are empty, the
question to answer this week is which one to wire up first.)*

**Deeper:**
- *Mise en Place for Agentic Coding* paper: the three-channel framing
- Steve Yegge on Beads / Gas Town placeholder
- Jeffrey Emanuel's beads_rust placeholder

---

## How to use this handout

If you came from the talk: pick one lesson, do the Monday prompt,
and report back. The office hours room is the right place to
report back in person; LinkedIn or GitHub work for asynchronous.

If you didn't come from the talk: the slide deck in
[`../slides/`](../slides) is the photographable version, and the
talk recording goes up on AI Council's YouTube channel after the
conference.
