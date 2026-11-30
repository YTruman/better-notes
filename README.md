# Better Notes

**English** | [中文](README.zh-CN.md)

![Better Notes. Make projects easy for people to read and for AI to pick up.](better-notes-cover.png)

> **Make projects easy for people to read and for AI to pick up.**  
> Bring the way people read project notes and the rules AI follows to resume work into one set of documents.

Better Notes is a skill for AI agents. It gives people and AI a shared set of rules for organizing and reading documents as a project progresses.

It covers where documents go, what to call them, what the AI reads first, where people can review the evidence, and where confirmed results go. A collaborator, a new AI session, or your future self can follow the same documents and see how the project got here.

It’s designed for people who work with AI on complex projects such as research, product proposals, consulting, and course development. The focus is on making each active project easy to understand and continue.

The prompts and document names below are English translations for illustration. The current skill rules and naming vocabulary are in Chinese and specify Chinese naming conventions; English-language naming and prompts have not been separately validated. The diagrams contain Chinese text.

Current version `v1.0.1` · [Skill rules](SKILL.md) · [Naming vocabulary](REFERENCE.md)

## Why can it get harder for people to stay involved as AI does more?

When you start a new AI session on a complex project, you may have to explain the background, what’s already been decided, why it was decided, and what comes next. Give the AI too little, and it fills gaps with guesses. Give it everything, and the context gets hard to work through.

AI needs well-organized context to handle a complex project. When it generates and maintains that context on its own, people can have trouble reading it, finding the source of a problem, or making changes. Notes organized around one person’s habits can present a different challenge. That person knows how the pieces fit, while a new AI session may still need the background explained.

![Two ways of organizing a project and their trade-offs. AI-managed context can be hard for people to review or debug. Notes arranged around personal habits can leave new AI sessions needing additional context.](better-notes-context-tradeoffs.png)

Better Notes records the project goals, groups and dependencies, summaries and details, current conclusions, and deprecated material in the directory structure, file numbering, names, and document contents.

**People review the same project documents that AI uses as working context.**

![Two workflows share the same Markdown project documents. People read, check evidence, and decide what stands. AI reads in numbered order, opens relevant details, and writes back confirmed results.](better-notes-human-ai-context.png)

## Three ways to use it

| What you have | What Better Notes can help you do | What you keep |
| --- | --- | --- |
| An old project that has become disorganized | Work out where files belong and which versions are current. Propose a structure, list proposed renames and missing summaries, and flag decisions for you. | A project structure that people can understand and AI can pick up. |
| A long article, a batch of materials, or an AI conversation with useful results | Put background, source material, analysis, proposals, and retrospectives into documents. Add an entry point that guides readers through them. | Project context you can review and work from after the original conversation ends. |
| A new project that will keep moving | Start with the `00` top-level document. Add groups by milestone, read the relevant materials each round, and write confirmed results back. | A structure that grows with the work and records where to resume after each round. |

Each use gives scattered material enough structure for people and AI to follow it, check it, and build on it.

## What changes when you reorganize an old project?

Better Notes first reads the materials and proposes how to group, name, summarize, and retain them. Once you confirm the plan, the agent can work through the files in batches.

The project structure should tell people and AI **why the project started, where things stand, which conclusions still hold, and what to read next**.

Take a user interview project. At first, readers have to work out which file to open first and which proposal is current. After reorganization, `00` introduces the project, research and proposals each have a summary, and source material, analysis, and old proposals have clear places.

![Before and after organizing a user interview project. On the left are 17 files mixed together. On the right are 11 example documents grouped by project entry point, research, proposals, and closeout.](better-notes-before-after.png)

Read the original documents before deciding what to merge and what to keep. Use the material you already have to write the missing entry point and summaries. Set aside uncertain versions or classifications for a person to decide.

The counts in the illustration are specific to this example. The new structure lets readers follow and check the relationships among the documents.

## How numbering sets the context and reading order

The same numbers and document levels help people understand the project and check its evidence. They help AI read in a consistent order, open details as needed, and record results where the next session can find them.

| Project structure | For people | For AI |
| --- | --- | --- |
| `00` · Project entry point | See the goal, background, document map, current status, and next step. | Get the project context and reading order first. |
| `X0` · Group summary | See what the group has concluded before opening individual documents. | Find the relevant group and choose which details to read. |
| `X1–X9` · Detailed documents | Open the evidence or the document you want to revise. | Read the source records, analysis, or proposals relevant to the task. |
| `90 / 95` · Retrospective and deprecated material | Distinguish lessons learned, current conclusions, and retired proposals. | Keep the closeout record and use current evidence for new work. |

People can get the overall picture from `00`, and AI can use it to find the right group summary for the next round. People can follow the same path to set the scope and check what the AI read and wrote.

These conventions apply to new and old projects, long articles, meeting notes, and AI conversations. In each case, the rules specify numbers, names, reading order, and where results go.

## Start a new project with three documents

In a user interview project, start with `00` (the project entry point), then add `01` (background) and `02` (scope).

When the interviews and analysis reach a milestone, summarize the research under `10`. Use those findings to develop the proposals in group `20`. At closeout, put the retrospective and deprecated proposals in group `9`.

**Create the entry point first and fill it in as the work progresses. Add groups when the project needs them.**

![Three stages of a user interview project. Start with 00–02. Add 10–13 after interviews and analysis. Add 20, 21, 90, and 95 for proposals and closeout.](better-notes-project-growth-v06.png)

Here is an English translation of what the directory can look like later. The files sit in one folder, so you can start with the few required for the current stage. The English names illustrate the structure; they have not been validated against the current Chinese naming rules.

```text
User interviews/
├── 00. Overview：Project navigation and reading order.md
├── 01. Background：Why we are conducting these interviews.md
├── 02. Scope：Questions for this round.md
├── 10. Research：Research summary and reading guide.md
├── 11. Records：Interview guide and participant overview.md
├── 12. Records：Original interview notes.md
├── 13. Analysis：User needs and points of disagreement.md
├── 20. Proposals：Proposal summary and reading guide.md
├── 21. Proposal：Initial product improvements.md
├── 90. Retrospective：Project review and records.md
└── 95. Deprecated：Previous interview plan.md
```

In some groups, you can draft the summary first, then write the details. For interviews, you might record the material first and add the summary when the findings are clear. Use `00` to record which groups run first and what later groups need from them.

**The numbers record milestone dependencies. A reader can trace later work back to the evidence it used.**

## Let filenames explain their purpose

For related documents, the structure is `NN. Short label：Description`, using a full-width colon. In the illustrative translation `13. Analysis：User needs and points of disagreement.md`, `13` identifies a detailed document in group `1`, `Analysis` marks its role, and the rest names its subject.

Independent clippings, daily reports, and inspection records can use `YYMMDD-Topic`, as in `261119-User interview guide.md`. Date prefixes order parallel material. Numbers show relationships within a project. The [naming vocabulary](REFERENCE.md) and exact naming rules are currently in Chinese; English labels are illustrative, not a validated adaptation.

## Read from the entry point down to the details you need

Start with `00` to find the summary for your task. Then open the detailed documents you need.

![Start at 00, the project entry point. For research, read 10 and open 11, 12, or 13 as needed. For a proposal, read 20 and then open 21.](better-notes-reading-path-v06.png)

This is an agreed reading order. Check which material the AI actually read and whether it understood it correctly.

## How to use Better Notes with an agent

Put the whole `better-notes` folder, including [SKILL.md](SKILL.md) and [REFERENCE.md](REFERENCE.md), in your agent’s skills directory by following its instructions. You can also place the folder in your workspace and ask the agent to read `SKILL.md`, then refer to `REFERENCE.md` for the naming vocabulary as needed. An ordinary local Markdown folder works for the project itself.

If you’re new to Better Notes, ask “How do I get started with Better Notes?” The agent uses the [first-use instructions](SKILL.md#第一次怎么用) to give you a simple example based on what you have. If you already have a task in mind, tell the agent what you want to do.

For higher-stakes tasks or larger sets of documents, add review points before letting the agent change files.

### 1. Ask for a plan first

Start here with an old project, a long document, a batch of materials, or a finished conversation.

```text
Please use better-notes to organize the old documents in [test directory].
Read the material first, then suggest categories, a directory structure, proposed renames, missing entry points or summaries, and anything I need to decide.
For this round, provide a plan only. Do not create, move, rename, or delete any files.
```

If you’re using the files directly from the workspace, replace the first sentence with this prompt.

```text
Please read SKILL.md in the better-notes folder first. Consult REFERENCE.md if you need the naming vocabulary, then give me your recommendations.
```

Review how the proposed documents relate to each other. Confirm the categories, where things go, and the scope of the work before letting the AI proceed in batches.

### 2. Specify project-specific rules

You can set milestones, explain which groups depend on others, and specify how to write the content.

```text
Please use better-notes to organize the project as 00 overview → 10 research → 20 proposals → 90 retrospective.
For group 10, write the summary first, then expand it into source records and analysis.
Have group 20 refer to the confirmed conclusions from group 10. Keep facts, inferences, and open questions separate.
First give me two organizational options and explain how they differ. Wait for me to choose before writing any files.
```

If the project will take several rounds, agree on the goal, scope, and milestones with the agent. For each round, decide what to solve, what to read, and what to write. Close the current group before opening the next one.

### 3. Carry confirmed results into the next round

When a project already has dozens of documents, use the level of detail the task calls for. Each level serves a different purpose.

| Document | Its role in the current round |
| --- | --- |
| `00` · Project entry point | Goal, current status, document map, reading order, and next step. |
| `X0` · Group summary | What the group has concluded and where to find the details. |
| `X1–X9` · Detailed documents | Source records, analyses, proposals, and work results. |
| `90 / 95` · Retrospective and deprecated material | Lessons learned and proposals or conclusions that have been retired. |

Here is one way to run a round of work.

```text
You set the goal and scope for this round.
        ↓
AI reads 00 to understand where the project stands.
        ↓
AI reads the X0 summary relevant to the task.
        ↓
AI opens the documents it needs to check or edit.
        ↓
AI produces a result for you to review.
        ↓
AI records the confirmed result in the detailed document.
        ↓
AI updates the X0 summary and, if needed, the project status in 00.
        ↓
The next round or new session picks up from the documents.
```

**Give the AI enough context for the task and record the confirmed result where the next round will find it.** You decide what the AI needs to read, which conclusions hold, and what should become part of the project record.

#### An example: reviewing a product proposal

Suppose the project already has thirty documents, and this round you only want to revise the product proposal. The AI doesn't need to reread every interview record.

You could say:

```text
For this round, just take a look at 00, 20, and 21. Leave the rest for now. Can you check whether this version of the proposal misses any confirmed user needs, and where the evidence might be thin? Tell me what you find, what it's based on, and which other document you'd need to read. Don't change any files yet.
```

If the AI says it needs to check the research evidence, you can follow up:

```text
Okay, take a look at 13 too. Just check the proposal against the user needs; no need to go through all the original interview records.
```

Once you're happy with the conclusions, you can say:

```text
That looks good. Put what we've agreed on back into 21 and update the summary in 20 too. If the project's next step has changed, update 00 as well. Leave everything else alone for now.
```

I call this **context micro-management**. You define the scope, and the AI reads, evaluates, and records the result. For straightforward tasks, the AI can use the rules to choose what to read. Defining the scope yourself is more useful when the task is important, the project is large, or a change will affect other work. It gives you specific points to review while the AI handles more of the work.

In my own projects, once I started using documents to manage context this way, I found it hard to go back to relying on long conversations alone. That reflects my experience on those projects.

## How these rules were developed

I started with my own project history. I looked for naming patterns across **more than 5,000 of my documents**, then ran **10 sets of cases** repeatedly. The AI organized the materials, I scored the results, and I revised the rules where the results fell short. I did this over **more than 50 rounds**.

![How Better Notes was developed. Review historical documents for naming patterns, have AI organize test cases repeatedly, inspect and score the results, and use the feedback to revise the skill rules.](better-notes-development-process.png)

Those iterations changed the written skill rules. The model weights stayed the same.

In my own work, Better Notes now handles most routine organization. By my own judgment, the result feels about **80% as good as what I would organize by hand**. I still make the project decisions, judge important conclusions, and review the final result. That figure is a personal estimate from my own use, without a cross-user evaluation.

## Scope and limits

Long sessions, RAG, vector databases, agent memory, and workflows can handle storage, retrieval, and recall. Better Notes provides the shared project documents that people and AI use to read, review, and resume the work.

- **Project organization.** The rules are for active projects with a goal. Keep using your own tools for editing, search, clippings, sync, and backups.
- **Review before reorganizing.** Read old documents before deciding how they relate and what should go into their summaries. For an existing knowledge base, back up first, try a small sample, confirm changes in batches, and check existing links.
- **Check the work.** Review the facts and conclusions as well as the filenames. Verify which documents the AI actually read.
- **Keep decisions with people.** You set the goal, judge the result, and approve what gets written back.

The agent needs read access to the workspace. Set the directory and scope before it writes. Afterwards, check the categories, links, and contents.

If some material is hard to classify or a project is still difficult to pick up after reorganization, share a sanitized directory listing, the request you gave the agent, and the result.

---

**As AI takes on more work, people should still be able to understand and review the project.**

If you’re setting up context for a complex project, pick one real project. Write the `00` entry point first, then have a new AI session try to pick up the work from there.

Better Notes puts the practices people use to read project notes into a structure AI can follow. Each round starts from an entry point and its supporting material, and leaves the next round with confirmed results and a place to resume.

## Better Family & Roadmap

This repository represents one role on an org chart: `truman-skills`, a collection of job descriptions for an AI-powered business management team, released on the same day as this repository.

Three criteria for inclusion: **effective enough, rare enough, and exemplary enough as a best practice**. The number of stars determines how quickly we open-source more.

## Author

**YTruman** — CEO @ Yitang, a research organization in the guise of an education company. Y stands for Y-shaped entrepreneur. I have spent nine years studying the scientific principles of business.

## License

[MIT](LICENSE)
