---
post: "The Sheep That Forgot the Way Home"
language: en
hosts: mentor-newcomer
structure: walkthrough
host1: Orus
host2: Kore
generated: 2026-07-09
---

**Orus:** [warm] Today we're talking about what happens when AI agents forget what they were doing, and then confidently make something up instead of admitting they lost track.

**Kore:** [curious] Wait, agents can forget things? Don't they just have the whole conversation right there?

**Orus:** They do, up to a point. The conversation history fills up a space called the context window. Think of it like a whiteboard. Once the whiteboard is full, the system has to erase some of it to make room for new work. That erasure process is called compaction.

**Kore:** Okay, so it just erases the old stuff. That makes sense, right? Keep the recent stuff, drop the old.

**Orus:** It's not that clean. Instead of just erasing, the system reads everything on the whiteboard and writes a summary that replaces it. The summary captures the gist but loses the exact details. A file path like `src/utils/parser.ts` might become "the parser utility." A run ID like `run-20260514-1430` might just become "the current run."

**Kore:** That doesn't sound so bad. You still know roughly what happened.

**Orus:** [serious] Here's where it gets interesting. When the agent needs that exact file path or run ID later, it doesn't say "I'm not sure, let me check." It fills in something that looks plausible. So instead of `run-20260514-1430`, it might generate `run-20260514-1530` based on the current time. The report lands in a completely different directory. Nothing crashes. Everything looks normal. But the report and the data it's supposed to summarize are in two different places.

**Kore:** [surprised] So the agent just makes up information and acts like it's real?

**Orus:** With complete confidence. The agent writes tests against a module that was renamed an hour earlier, and the tests pass because they match the code the agent wrote, which also references the old name. Every step is internally consistent. The chain of logic is sound. The foundation is wrong.

**Kore:** That's actually scary. How would you even notice?

**Orus:** In an interactive session, you might spot it because something doesn't look right and you check. In a CI pipeline where agents run without supervision, you probably don't. A batch agent processing 50 documents might lose track of which document it's on after compaction. Instead of stopping, it picks one that seems right and continues. Three documents get skipped, the final report says 50 processed.

**Kore:** [worried] Is there anything you can do about it?

**Orus:** The core principle is simple: don't trust the context window to remember things. Write everything to disk the moment it happens. If the agent is tracking which items passed and which failed, it writes to an `errors.json` file after each item. If it has a run ID, that goes into a state file at startup. After compaction, the agent reads from disk instead of relying on the summary.

**Kore:** So the disk becomes the real memory, and the context window is just a workspace?

**Orus:** Exactly. There's also a post-compaction hook in Claude Code that fires right after compaction happens. You can use that hook to re-inject critical information. It reads a state file and prints it as a system message, so the agent anchors to the real data instead of whatever the summary says.

**Kore:** What about the instructions the agent started with? Like its rules for how to behave?

**Orus:** Good question. Agents typically read their instructions from a file called AGENTS.md at the start of a session. Build commands, coding conventions, security boundaries. After compaction, the agent still has those instructions somewhere in its compressed context, but the emphasis can shift. A rule like "always use DCO sign-off for commits" might technically survive but lose its weight after 40 minutes of commit-related conversation gets compressed into two sentences.

**Kore:** So the agent follows the letter of the rules but not the spirit?

**Orus:** Something like that. The fix is the same: the post-compaction hook should also re-read the AGENTS.md file and inject it fresh. That way the agent gets the original instructions verbatim after every compaction, not a paraphrased version.

**Kore:** What about batch processing? You mentioned agents processing lots of items.

**Orus:** For batch work, the best approach is to keep the loop in a regular script. A shell script or Python wrapper iterates over the items and invokes the agent once per item. Each invocation starts with a clean context. The script tracks progress, not the agent. Compaction never enters the picture because no single invocation runs long enough to trigger it.

**Kore:** [thoughtful] So the agent does the smart part on each item, and a dumb script handles the bookkeeping?

**Orus:** That's it. The script is deterministic. It knows exactly which item it's on, which ones are done, which ones failed. The agent brings the intelligence for each individual task but doesn't need to remember anything between them.

**Kore:** What's the short version of all this?

**Orus:** If it's not on disk, it doesn't exist. That's the golden rule. The context window is a workspace, not a storage system. Every piece of state the agent needs later has to be written to a file the moment it's known. Everything else is a gamble on the summarizer getting it right.

**Kore:** The fog metaphor from the post makes a lot of sense now. The bell sheep confidently leads everyone to the wrong barn.

**Orus:** And everyone follows because she's never been wrong before. That's the dangerous part. The confidence doesn't waver even when the foundation shifts.
