---
name: create-tech-design-on-cards
description: Plan how to build a feature as a technical design document, settling the system design and then the program design with the captain, one question per card. Read when a plan step calls for a tech design or TDD, when a brief or the captain names create-tech-design or iterate-tech-design, or when an existing tech design needs changes.
---

# Create a tech design on cards

A technical design document (TDD) turns the product context into a design the team can build from. It answers how to build something. What to build and why, the screens and the copy stay in the product context it cites.

You run the design in two phases, in order:

1. **System design**: how the pieces fit together across components.
2. **Program design**: how the code inside those pieces is shaped.

The captain signs off the system design before you open the program design.

## When to use it

- A feature's plan step has to settle how to build it before the work is cut into tasks.
- The brief or the captain asks for a tech design, a TDD or `create-tech-design`.
- A tech design exists and needs changes: go to "Change an existing design".

Skip it for a small fix, for work that builds from an approved design, and for product or screen design.

## 1. Read the context

- Read whole every input the brief names: the spec or ticket, research, approved frames, earlier designs. A product requirements document is not required; work from what exists.
- Read the code the design touches. Use read-only helper agents for wide searches where you have them.
- Search earlier answers with `infinitary-task-axi tasks`, and any evidence your brief or the standing directions name. What these settle is a fact in the design, with its source, never a question.
- Cite inputs instead of copying them. Never invent a requirement: a gap in the product context is a question for the captain. Call out any technical decision that changes scope or a screen.

## 2. Write the skeleton

Copy `references/tech-design-template.md` and leave its sections empty. No preamble and no summary: get to the first question fast.

Where the file goes:

- Follow the project's own place for plans, from its instructions or from earlier designs, such as `.scratch/<feature>/01-tech-design.md`.
- If it has none, or your task ships nothing, use your evidence folder.
- Use `.humanlayer/tasks/` only where the project already has it.

## 3. Settle the system design

Design the behavior between components: services, endpoints, schemas, queues, stores and outside systems. Show the change: what exists today and what becomes different.

Walk the decision tree one decision at a time, asking first the one that unblocks the rest. For each decision:

1. **Ask one question on one card.** Give 2 or 3 options, each with its tradeoff and drawn as a diagram, signature or endpoint shape, and mark your recommendation. Never add a second question or ask for "any feedback". Group independent questions on one card only when the captain asks for batches, such as with `batch-grill-me`.
2. **Wait.** Emit the card with `--asking --continues` and end your turn. Without `--continues` the captain's click closes the task.
3. **Talk until it is settled.** A question or pushback in the thread is not a decision: answer it, revise the same card if it changes the options, and leave the document alone.
4. **Fold the answer in.** Rework the section it touches, then ask the next question on a card with a new id and title.

Ask what changes behavior, data, cost, risk or a shape other code will build on. Where the codebase leaves one sensible answer, decide it yourself, write it into the design, and list it as your call on the next sign-off card so the captain can object.

Read `references/design-views.md` for the forms to draw with.

## 4. Get the system design signed off

The captain saw the design only in pieces, so show it whole. Put the full System Design section on a card, drawn, with the document in `--files`, and ask whether it holds together. Keep `--asking --continues`. Fold in any fix they reply with. Do not open the program design before they approve.

## 5. Settle the program design

Use the same loop, now for the shape of the code. Almost every question shows code: give each option its own block, such as a call-stack tree, component tree, file-tree diff, signature or pseudocode, so the captain compares shapes rather than descriptions.

A decision often changes a tree you already drew. Redraw it in place.

## 6. Get the program design signed off

Show the full Program Design section on a card the same way, with `--asking --continues`, and wait for the approval.

## 7. Wrap up

- Read the document once from top to bottom. It must read as one design, with no open question left in it.
- Report where the document is, what the captain decided, what you decided, what is out of scope and the next step. Attach the document with the report's `files` when a later task builds on it.
- The next step is the structure outline, then the spec and tickets, when your brief includes them. `create-structure-outline` may not be in your skill list: read the globally installed `create-structure-outline` skill whole, and apply this skill's rules for questions and file places. If it is not installed, say so in your report.
- An approved design is not permission to build. Build only when the brief says so.

## How the document reads

- **One design, never a log.** At any moment it describes what is known, as if written on purpose. Rework or rewrite a section when a decision lands; never append a list of answers or a changelog.
- **Headers state the takeaway.** Write "Sync runs as a background job after the write commits", not "Sync". The headers alone should give the shape of the design.
- **Show, don't tell.** Prefer a diagram, signature or sketch over paragraphs. Put each one beside the prose it supports.
- **Leverage, not completeness.** Keep the fewest views that expose the important decisions. Exhaustive file lists belong to the structure outline.

## Change an existing design

Take one change at a time, on the document at its own path.

1. Read the document and its inputs whole. When they conflict, the newest wins: tech design, product requirements, design discussion, research, ticket.
2. Check a correction against the code before you accept it. If the code disagrees, say so with the file and line.
3. Settle anything open with the loop in step 3 above. Feedback that already decides the change needs no question.
4. Rework the affected section in place, keeping system design and program design apart. If the change affects scope or a screen, name the product document or frame that must follow.
5. Show the changed section and ask for its sign-off. If parts are still open, ask the next one.

---

Adapted from the globally installed `create-tech-design` and `iterate-tech-design` skills as they stood on 21 December 2026. Those stay unchanged.
