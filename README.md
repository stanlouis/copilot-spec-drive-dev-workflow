
# Spec-Driven Development (SDD): AI Copilot Workflow

This project demonstrates a streamlined **Spec-Driven Development** (SDD) workflow. It is designed to minimize "AI amnesia" by using a structured specification file as a persistent source of truth for coding agents.

## 🚀 The Core Concept

AI models often lose track of progress in long development cycles. This project uses a three-file system to maintain perfect context:

1. **`spec.md`**: A detailed checklist of requirements. This acts as the project's memory.
2. **`AGENTS.md`**: A "System Instruction" or "Workflow" file that tells the AI exactly how to process the spec.
3. **The Codebase**: The actual implementation (e.g., `public/index.html`).

---

## 🛠 How it Works

### 1. The Interview Technique

Before writing code, the agent is instructed to **interview** the user. This gathers all technical preferences (colors, frameworks, logic) to build a robust `spec.md` before a single line of code is written.

### 2. The Checklist Workflow

By defining a "next" command in `AGENTS.md`, you automate the agent's decision-making process:

* **Identify**: Find the first unchecked `[ ]` in `spec.md`.
* **Implement**: Write the code.
* **Verify**: Review for technical debt.
* **Update**: Mark the task as `[x]`.

### 3. Avoiding Context Rot

A key part of this strategy is starting fresh chat sessions for each task. Since the agent always reads the `spec.md` first, it enters every session with a clear goal and zero "hallucination" from previous, unrelated tasks.

---

## 📂 Project Structure

| File | Purpose |
| --- | --- |
| `spec.md` | The Roadmap. Contains the step-by-step checklist for the build. |
| `AGENTS.md` | The Protocol. Defines the "Next" workflow for the AI agent. |
| `index.html` | The Output. A personal website built using Tailwind CSS. |

---

## 📝 Example `AGENTS.md` Protocol

```markdown
When I say "next", do the following:
1. Read spec.md and find the next unchecked item.
2. Implement that item.
3. Review the code for problems/technical debt.
4. Summarize changes in the chat.
5. Check off the item in spec.md.

```

---

## 💡 Why use SDD?

* **Predictability**: The AI doesn't have to guess your preferences; they are documented.
* **Efficiency**: You spend less time correcting the AI and more time reviewing progress.
* **Scalability**: This simple checklist can be expanded into complex User Stories and technical architecture docs.

---
