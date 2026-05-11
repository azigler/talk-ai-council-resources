<p align="center">
  <img src="assets/banner-header.png" alt="" width="100%" />
</p>

<h1 align="center">5 Lessons from the Classroom for Evaluating Agents</h1>

<p align="center">
  <strong>AI Council 2026</strong> &middot; Analytics &amp; Data Science Track &middot; May 13, 2026<br/>
  <a href="https://aicouncil.com/talks26/5-lessons-from-the-classroom-for-evaluating-agents">aicouncil.com</a> &middot; San Francisco Marriott Marquis &middot; Yerba Buena Ballroom
</p>

<p align="center">
  A talk by <strong>Andrew Zigler</strong>
</p>

---

Hey. You scanned the QR. Glad you came.

This is the appendix to my AI Council talk. The slides, the paper that backs the methodology, where to find me online, the toolchain the talk leans on, and the academic research behind every one of the five lessons. Help yourself &mdash; pull whatever's useful and ignore the rest.

If you want the TL;DR before going deeper: the talk maps five teaching practices onto eval-design patterns for AI agents. The connecting principle is **back pressure** &mdash; every framework is a way to capture signal from problems and route it to where it can actually drive change. Self-correcting systems, not self-reporting ones.

---

## 🎯 The five lessons

<table>
<tr><td width="200" valign="top"><strong>Backward design</strong></td><td>Build the holdout set <em>first</em>. Then grade the synthetic against it. Prevents overfitting, simulates production, gives you independent evaluation. The validation step gets designed before the model.</td></tr>
<tr><td valign="top"><strong>Rubric design</strong></td><td>Pass-fail criteria, composed into meaning by <em>combination</em>. Not multi-axis subjective scoring &mdash; combinations of binary criteria reveal the actual shape of failure. <code>CLAUDE.md</code> is the agent's syllabus; the rubric is what makes the syllabus assessable.</td></tr>
<tr><td valign="top"><strong>Formative assessment</strong></td><td>Tail the bead's <code>Notes</code> field while the agent works. Intervene mid-process, not at the end. The substrate is what makes the intervention possible.</td></tr>
<tr><td valign="top"><strong>Error analysis</strong></td><td>Walk a real failure backward. Investigation over judgment. The category of <em>why</em> is the eval insight &mdash; not the symptom, the cause.</td></tr>
<tr><td valign="top"><strong>Differentiated feedback</strong></td><td>Match the <em>type</em> of feedback to the receiver's readiness. Confident agents get sharp corrections. Uncertain ones need scaffolded guidance. New tools need descriptive observation. One signal type doesn't fit every receiver.</td></tr>
</table>

> **Back pressure** is the connecting principle. Every framework above is a mechanism for capturing signal from problems and routing it where it can drive change.

---

## 📄 The talk

- **Slides (PDF)** &mdash; <code>&lt;OWNER: paste URL once uploaded&gt;</code>
- **YouTube recording** &mdash; <code>&lt;OWNER: paste URL when AI Council publishes&gt;</code>
- **AI Council talk page** &mdash; [aicouncil.com](https://aicouncil.com/talks26/5-lessons-from-the-classroom-for-evaluating-agents)

## 📑 The research paper

The methodology in this talk is formalized in a peer-reviewed paper at **VibeX 2026** (co-located with EASE 2026, Glasgow).

- **Mise en Place for Agentic Coding** &mdash; the paper. arXiv preprint dropping summer 2026: <code>&lt;OWNER: paste arXiv URL when live&gt;</code>
- **Zenodo artifact bundle** &mdash; [10.5281/zenodo.19868258](https://doi.org/10.5281/zenodo.19868258)
- **The CFP repo behind the paper** &mdash; [`github.com/azigler/cfp-mise`](https://github.com/azigler/cfp-mise) (the harness that became the paper)

---

## 👋 Find me

- **LinkedIn** &mdash; <code>&lt;OWNER: paste URL&gt;</code>
- **LinearB** (where I work) &mdash; <code>&lt;OWNER: paste URL&gt;</code>
- **GitHub** &mdash; [`azigler`](https://github.com/azigler)

## 🎙️ Dev Interrupted

The weekly podcast and Substack on AI-native development and agentic orchestration. If the talk's voice landed for you, you'll get more of it here.

- **Substack** &mdash; <code>&lt;OWNER: paste URL&gt;</code>
- **Apple Podcasts** &mdash; <code>&lt;OWNER: paste URL&gt;</code>
- **Spotify** &mdash; <code>&lt;OWNER: paste URL&gt;</code>
- **LinkedIn page** &mdash; <code>&lt;OWNER: paste URL&gt;</code>

---

## 🧰 The agentic toolchain

The methodology rests on a small set of well-named primitives. Read these and you'll have the vocabulary for everything in the talk.

- **Steve Yegge &mdash; *Welcome to Gas Town*** &mdash; The foundational case for bead-typed task tracking as the substrate for agent work. <code>&lt;OWNER: paste URL&gt;</code>
- **Beads** (Steve Yegge's original) &mdash; The repo that started it. <code>&lt;OWNER: paste URL&gt;</code>
- **`beads_rust`** by Jeffrey Emanuel &mdash; The Rust implementation that powers the orchestrator pattern referenced throughout the talk. <code>&lt;OWNER: paste URL&gt;</code>
- **`beads_viewer`** by Jeffrey Emanuel &mdash; The graph-aware triage companion. <code>&lt;OWNER: paste URL&gt;</code>
- **Goose** by Block &mdash; The open-source AI agent that anchored the No Keyboards Allowed hackathon. <code>&lt;OWNER: paste URL&gt;</code>
- **CodeTV** &mdash; The community where the hackathon was hosted. <code>&lt;OWNER: paste URL&gt;</code>

---

## 🏆 The three hackathons

The talk's case studies are real. These are the events I'm referencing on stage.

<table>
<tr><td width="280" valign="top">
  <strong>America's Next Top Modeler</strong><br/>
  <em>Theory Ventures, November 2025</em><br/>
  <small>The wake-up moment. Top 20 of ~100 teams; the run where I learned "examples beat rules."</small>
</td><td valign="top">
  &middot; <a href="https://theoryventures.com">Theory Ventures</a><br/>
  &middot; Luma event: <code>&lt;OWNER: paste URL&gt;</code><br/>
  &middot; My artifact repo: <a href="https://github.com/azigler/coding-jams/tree/main/theory-ventures/antm-hackathon"><code>azigler/coding-jams</code></a>
</td></tr>
<tr><td valign="top">
  <strong>No Keyboards Allowed</strong><br/>
  <em>Goose &amp; CodeTV, late 2025</em><br/>
  <small>The voice-only hackathon. Pure agent orchestration; no fallback to typing.</small>
</td><td valign="top">
  &middot; Luma event: <code>&lt;OWNER: paste URL&gt;</code>
</td></tr>
<tr><td valign="top">
  <strong>The Atlantic / Infactory / Hacks &amp; Hackers</strong><br/>
  <em>The Atlantic, January 2026</em><br/>
  <small>First place. Four parallel agents, sixty-four beads, one-hundred-and-eighty-four minutes of execution. The validation case study in the talk.</small>
</td><td valign="top">
  &middot; Luma event: <code>&lt;OWNER: paste URL&gt;</code>
</td></tr>
</table>

---

## 📚 The classroom research behind each lesson

The five definitions aren't made up. Here are the receipts.

| Lesson | Source |
|---|---|
| **Backward design** | Wiggins &amp; McTighe, *Understanding by Design*. Read chapter one if you read nothing else. |
| **Rubric design** | [Sheridan Center at Brown &mdash; Designing Grading Rubrics](https://sheridan.brown.edu/resources/course-design/feedback-student-learning/grading-criteria-rubrics/designing-grading) &middot; [InsideHigherEd &mdash; The Syllabus as Instructional Tool](https://www.insidehighered.com/blogs/gradhacker/syllabus-week) |
| **Formative assessment** | The broader tradition &mdash; Black &amp; Wiliam's *Inside the Black Box* is the canonical reference. <code>&lt;OWNER: paste URL or leave as-is&gt;</code> |
| **Error analysis** | [Edutopia &mdash; Teaching Error Analysis in Math Classes](https://www.edutopia.org/article/teaching-error-analysis-math-classes/) |
| **Differentiated feedback** | [AMISA &mdash; Feedback Differentiation: How Do They Connect?](https://www.amisa.us/post/feedback-differentiation-how-do-they-connect) |

---

## License + attribution

This repo is published under [CC-BY-4.0](./LICENSE). Reuse the rubric, quote the framework, remix the language. Leave the attribution so other people can find their way back to the source. If you build something with this material, I want to hear about it &mdash; LinkedIn's the place.

<p align="center">
  <img src="assets/banner-footer.jpg" alt="" width="100%" />
</p>

<p align="center">
  <sub>Threaded together by <strong>Andrew Zigler</strong> &middot; May 2026 &middot; The beads carry the meaning.</sub>
</p>
