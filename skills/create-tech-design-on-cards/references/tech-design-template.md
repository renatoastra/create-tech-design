# Tech design template

Copy the block below. Fill `repo`, `branch` and `sha` from git, or drop them when there is no repository. Leave the sections empty until a decision fills them.

```markdown
---
type: design-tdd
status: draft
repo: [repository]
branch: [branch]
sha: [git rev-parse HEAD]
---

# [Title]

### System Design

### Program Design

### Patterns to Follow
```

What each section holds once it is built out:

- **System Design**: the architecture across components and how it changes from today. There is no separate current state or end state section; today's reality is told here, once.
- **Program Design**: the code shape that implements it, in the few views that make the change clear.
- **Patterns to Follow**: existing patterns the build should copy, each with its file and lines and a short snippet.
- **What We're Not Doing**: optional. Add it before Patterns to Follow only when a decision rules something out.

Break each section into `####` parts whose headers state the takeaway. Set `status: approved` after the program design is signed off.
