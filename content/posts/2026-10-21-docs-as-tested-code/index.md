---
title: "Docs as Tested Code"
date: 2026-10-21
slug: "docs-as-tested-code"
description: "Keep AI-written docs aligned with their source and tested against reality: pin every source to a commit, verify every statement, and run the commands for real."
tags: ["documentation", "docs-as-code", "ai", "claude-code", "testing", "source-verification"]
keywords: ["docs as code", "tested documentation", "source verification", "AI documentation", "claim ledger", "documentation drift", "stale docs", "coding agents", "cc-guide"]
series: ["Documentation as Tested Code"]
images: ["/images/docs-as-tested-code/og.jpg"]
license: "CC BY 4.0"
draft: true
---

Picture a developer opening a project's quickstart to set up a local environment. Step four says to run a command that no longer exists. The flag was renamed two releases back, the output format changed, and the paragraph describing what should appear on screen describes something the tool stopped printing a year ago. Half an hour goes into reverse-engineering what the author must have meant. By the time it works, nothing else on the page gets the benefit of the doubt. That scene is imaginary, but only in the details. Some version of it happens to all of us, more often than it should.

<!--more-->

{{< figure src="/images/docs-as-tested-code/hero.jpg" alt="Retro-technical 1950s illustration. An eager tin robot proudly holds up a thick owner's manual it has just written. Beside it, a seasoned woman engineer in work clothes holds the manual open against the actual machine on the bench and stamps the pages: most get a green VERIFIED, one is crossed out where the manual and the machine disagree. On the wall, pinned blueprints, each tagged with a small commit label." >}}

Stale documentation is an old problem. What's new is how fast we can now manufacture more of it. A language model will write you a beautiful, confident quickstart for a tool it has only half understood, and it reads so smoothly that nobody questions it until step four fails. The prose is fluent. The facts are a coin toss. That combination is worse than documentation that's visibly broken, because fluent-and-wrong earns your trust first and spends it later.

I'm exploring a fix for this, and cc-guide is my workhorse while I work it out: a Claude Code plugin I'm developing that turns source repositories, transcripts, and notes into source-verified guides. cc-guide is the example here, not the subject. The subject is the technique, and it's portable. This is the first of a four-part series; the later parts go deep on the claim ledger, the live testing, and the economics.

## Treat documentation like code that ships

The usual reaction to stale docs is to treat them as content: write it, publish it, patch it when someone complains. That loop is reactive by design. The reader is the test suite, and the reader is annoyed.

Let's treat documentation the way we treat code that ships instead. Code that ships is pinned to a known version of its dependencies, checked statement by statement by a compiler and a test suite, and run against something real before anyone depends on it. Documentation can have all three: pinned to a known commit of its source, verified claim by claim against that source, and tested against a live system before a reader relies on it.

I'm not the first to point this way. [Doc Detective](https://www.docsastests.com/) runs the procedures in your docs against the live product and fails the build when a step breaks. [Swimm](https://docs.swimm.io/features/keep-docs-updated-with-auto-sync/) couples docs to code and flags them in CI when the referenced code moves. AI tools like [DeepWiki](https://deepwiki.com/) generate repository wikis with line-level citations back to source. Each one nails a single axis. What I hadn't seen was a method that combines them: every prose statement grounded in a specific commit, the documented commands executed against real infrastructure, and the whole verification effort recorded so a long run can resume where it left off. That combination is what the rest of this post describes.

{{< mermaid >}}
flowchart TD
  I["Interview: humans set<br/>personas and scope"] --> P["Plan pages, reviewed"]
  P --> D["Draft each page<br/>from pinned sources"]
  D --> V{"Verify every statement<br/>against the pinned commit"}
  V -->|backed| PG["Verified page"]
  V -->|mismatch| F["Finding"]
  F -.fix.-> D
  PG --> B["Build the guide"]
  B --> T["Test commands<br/>on a live cluster"]
  T --> U{"Source changed later?"}
  U -->|yes| R["Drift check: re-verify<br/>only what the change touched"]
  R --> V
  classDef good fill:#43a047,stroke:#2e7d32,color:#ffffff;
  classDef finding fill:#e53935,stroke:#b71c1c,color:#ffffff;
  class PG good;
  class F finding;
{{< /mermaid >}}

*The loop: a human sets the structure, the machine drafts, and every statement is checked against a pinned commit before anything ships. When the source moves later, only the statements the change touched get re-verified.*

## Start with an interview, not with the machine writing

Let's have a look at where a guide comes from, because the first surprise is that it doesn't start with the machine writing.

It starts with an interview. A human decides the structure: who the readers are (the personas), what sections exist, what belongs in scope and what gets cut. Only after that does the machine draft the pages, one planned unit at a time, from that scope plus the pinned sources. The skeleton is human. The pages are derived. And the plan gets reviewed before a single page is written.

The split matters because it puts each party on the work it's good at. Deciding what a confused newcomer needs to read first, and in what order, is judgment. A human is better at it, and a model tends to produce a plausible-looking table of contents that misses the one thing that trips people up. Turning an agreed outline and a pile of source files into clean prose is grind: a model is good at it, and a human finds it tedious. Get the division wrong and you get either a tidy structure full of wrong facts or a pile of correct facts nobody can navigate.

## Pin the source, then verify every statement

Here's the part that does the real work. Every source a guide draws on is pinned to a full commit SHA. Not "the repo," not "main," but one specific commit. When the guide says the server listens on port 8080, that sentence is checked against the code at that commit, and the guide records which file and which commit back it up.

There's a distinction hiding in that sentence worth making explicit. Sources are the truth, and they're pinned. The transcripts and notes a guide also draws on are inputs, not truth: they're stored by reference only, never copied in, and every claim they carry is checked against the pinned sources before it earns a place on a page. A claim the source backs becomes a statement. A claim the source contradicts becomes a finding.

{{< mermaid >}}
flowchart TD
  S["Sources: code repositories<br/>pinned to a commit SHA"] --> V{"Verify claim<br/>against the source"}
  N["Inputs: transcripts, notes<br/>stored by reference only"] --> C["Claims"]
  C --> V
  V -->|backed by source| PG["Page statement"]
  V -->|contradicts source| F["Finding"]
  classDef good fill:#43a047,stroke:#2e7d32,color:#ffffff;
  classDef finding fill:#e53935,stroke:#b71c1c,color:#ffffff;
  class PG good;
  class F finding;
{{< /mermaid >}}

*Sources carry the truth and are pinned to a commit; inputs only carry claims. Every claim is verified against the source, and the ones that don't hold up surface as findings instead of quietly landing on a page.*

This matters more than it sounds. On one of the larger guides I've run this on, a verification pass after every page against the pinned sources found a factual error on nearly every page. Not typos. Wrong ports, renamed flags, parameters that no longer existed, behavior described from an older version of the code. The draft read beautifully. It was also wrong, page after page, in ways that only a check against the actual source would ever surface.

That's the whole argument in one data point. A reader can't tell a verified sentence from a confident guess by reading it, which is precisely why the verification has to happen before they do.

To make that check repeatable, every statement in a strict guide carries an id and a source. It's a test suite for prose: each claim either points at the code that backs it or it doesn't, and anything unmarked counts as unverified. That ledger earns a post of its own (it's Part 2), because it does something subtle. A full verification run can take hours, and the ledger lets that run restart without redoing the work it already proved.

## Test it against reality, then keep it current

Checking the prose against the code proves the guide matches the source. It does not prove the commands in it run. Those are different claims, and the second one fails all the time, because a command can be transcribed perfectly and still break against a real environment.

So the guide can point itself at a live cluster and execute what it documents. Read-only by default. The full, mutating run happens only against a cluster you've explicitly marked disposable, and then it confirms each change one command at a time. Anything that comes back different from what the page claims becomes a finding. This is the same argument I made for code in [Approved Isn't the Same as Trusted](/approved-isnt-trusted/): approval from reviewers, however many of them, is not the same as having run the thing. Docs are no different. (The live-testing mechanics are Part 3.)

Sources move, so a guide drifts the moment the code it describes changes. Staying current is not a rewrite. It's a drift check that compares the current source against the pinned commits, followed by re-verifying only the statements the change touched. You pay for the blast radius, not the diff. Most updates are cheap. A change that ripples through many pages is not, and the method tells you which kind you're looking at before you spend anything.

Building a guide this way also hands you something back. When verification turns up a problem that's wrong in the source itself, not just in the docs, that becomes an upstream issue or a pull request, filed only after I approve it. And because the guide is organized around customer personas, reading the finished result is a cheap usability audit. You see your own product the way a specific customer would, in order, with nothing assumed. More than once, the most valuable output of writing the docs wasn't the docs.

## Accuracy earns trust, craft earns a second page

Here's what keeps this from being merely a linter for prose. Code that compiles is not code people enjoy reading, and a doc that's accurate but joyless is a doc people close. So the rigor is paired with a craft layer: a consistent reading voice and a deliberate structure, enforced as carefully as the facts. The same per-page review that catches a wrong port also flags a page that drifted out of its section's voice, buried its one instruction under paragraphs of preamble, or named a product it never defined. Those are findings too, and they get fixed before the page ships. (In cc-guide, cc-prose handles the voice and superpowers runs the writing and the reviews, but the principle is tool-agnostic.) The accuracy earns a reader's trust. The craft earns their attention for a second page. You need both, and most docs pipelines pick one.

## What it costs, honestly

Let's be honest about the price, because none of this is free. A moderate guide cost me around $950 of model time to build. A larger one I iterated on for a couple of weeks ran into the low thousands. Most of those tokens are cache reads, billed cheaply, which is why the bill tracks how long the conversation runs and how many verification passes you dispatch, not how many words come out the other end. Updates are far cheaper than builds. I'll put real numbers behind all of that in Part 4, where the honest accounting turns out to be a story about the economics of any long agentic run, not just docs. And the method isn't finished: cc-guide's own backends aren't all tested the way I'd want before I'd call it done. I'd rather say that than sell you a tour of something polished.

## The combination is the point

No single trick here is novel. Pinning sources, verifying statements, running commands, tracking provenance: each exists somewhere. The method is the combination, and it isn't specific to cc-guide, or to Kubernetes, or even to AI-written docs. It's a way of treating documentation as an artifact with a source of truth and a test suite, the same way we treat the code it describes. Rigor earns the reader's trust; craft earns the second page. You need both.

The next time a quickstart burns an hour of your time, remember that it didn't have to. The machine can write the page. Our job is to make it prove the page is true, and then make it worth reading.

*Next in this series: Part 2, the claim ledger that makes "verify every statement" something you can audit and restart from.*

<div class="ai-attribution">

[AIA Ph SeNc Hin R Claude Opus 4.8 v1.0](https://aiattribution.github.io/statements/AIA-Ph-SeNc-Hin-R-?model=Claude%20Opus%204.8-v1.0)

</div>
