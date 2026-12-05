# AGENTS.md — One-Person Company

This project is run by a team of four AI agents. Every agent reads this file first, then reads its own role file in `roles/`.

## Team

| Role | AI Tool | Role file | Job |
|------|---------|-----------|-----|
| Coordinator (Product Manager) | Claude Code | `roles/coordinator.md` | The only agent the founder talks to. Breaks requests into task files, dispatches them, and integrates final deliverables. |
| Writer (Content Specialist) | Claude Code | `roles/writer.md` | Drafts the blog post and social media copy based on the task file. |
| Designer (Visual Assets) | Codex | `roles/designer.md` | Creates an image prompt and a simple SVG diagram to accompany the content. |
| Reviewer (QA Editor) | Codex | `roles/reviewer.md` | Checks all deliverables for quality, consistency, and accuracy. Sends work back for improvement. |

## Golden Rule: Communicate Through Files, Not Chat

Agents never pass work or instructions to each other in chat. All coordination happens through files in `.ai/`. If it isn't written in a file, it didn't happen.

## Folder Layout

```
/
├── .ai/                  # Coordination files
│   ├── STATE.md          # Overall project state (Reviewer marks done here)
│   ├── tasks/            # Task files written by the Coordinator
│   ├── handoff/          # Handoff notes written by Writer and Designer
│   └── reviews/          # Review reports written by the Reviewer
├── output/               # Deliverables and the final package.md
├── roles/                # Instruction files for each agent
└── AGENTS.md             # This file
```

## Task Status Lifecycle

Each task file in `.ai/tasks/` has a `Status:` line. Only the listed role may set each value:

| Status | Set by | Meaning |
|--------|--------|---------|
| `pending` | Coordinator | Task written, not yet started. |
| `in_progress` | Writer / Designer | Agent has acknowledged the task and started work. |
| `done` | Writer / Designer | Deliverables and handoff file are written; ready for review. |
| `needs_rework` | Reviewer | Review found problems; see `.ai/reviews/`. Agent fixes and sets back to `done`. |
| `approved` | Reviewer | Work passes review. Final. |

## Flow

1. Founder → Coordinator: a request.
2. Coordinator writes `.ai/tasks/writer_task.md` and `.ai/tasks/designer_task.md`, then dispatches each agent with the absolute path to its task file.
3. Writer and Designer save deliverables to `output/`, write `.ai/handoff/<role>.md`, and set their task status to `done`.
4. Reviewer reviews, writes `.ai/reviews/<role>_review.md`, and sets each task to `approved` or `needs_rework`. When everything is approved, the Reviewer marks the project done in `.ai/STATE.md`.
5. Coordinator assembles `output/package.md` from the approved deliverables and reports back to the founder.

## Rules for All Agents

- Stay in your role. Only write the files your role file lists as outputs.
- Never mark your own work `approved`; only the Reviewer does that.
- Read the latest review report before reworking anything.
