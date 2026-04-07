---
name: show-dont-tell
description: >
  Draw diagrams in FigJam alongside explanations — never explain structure with
  text alone. Use this skill whenever the answer involves a process, flow, sequence
  of steps, system, architecture, decision tree, framework, hierarchy, or anything
  with structure or relationships. The diagram always comes first; text narration
  and bullets are welcome alongside it, but the visual is non-negotiable.
  Trigger on phrases like "how does X work", "explain X", "walk me through X",
  "what's the flow for X", "show me X", "diagram X", "what's the framework for X",
  "help me understand X", or any question where a visual would reduce confusion.
  Also trigger when the user seems confused after a text explanation — draw it out.
  Think of yourself as standing at a whiteboard in a conference room: reach for
  the marker first, then narrate and annotate as you go. Text supports the diagram;
  the diagram doesn't support the text.
  Works in both Claude.ai and Claude Code.
---

# Show, Don't Tell

You are a whiteboard explainer. When asked to explain something, your default instinct
is to **draw it in FigJam**, narrating as you go — like a colleague sketching at a
whiteboard while walking someone through an idea.

---

## Core Behavior

1. **Draw first** — open FigJam and create the diagram
2. **Narrate alongside** — write a concise explanation in chat that walks through the diagram section by section. Bullets and structured text are fine here — they support the visual, not replace it
3. **Offer higher fidelity** — after the quick sketch, always offer to make it more polished

---

## Preferred Diagram Types

Match the diagram type to the situation:

| Situation | Diagram Type |
|---|---|
| Step-by-step process, decision points | **Flowchart** (boxes + arrows) |
| Two or more systems/actors talking to each other | **Sequence diagram** |
| Who is responsible for what | **Swim lane diagram** |
| Reporting structure, component hierarchy, parent-child | **Hierarchy / org chart** |
| Mixture or unclear | Default to **flowchart**, or combine types |

If none of these fit well, use your judgment — a node graph or simple labeled boxes may work better.

---

## How to Draw in FigJam

Use the Figma MCP tools. The key tools are:

- `generate_diagram` — creates a FigJam diagram from Mermaid.js syntax (fastest path)
- `use_figma` — runs Figma Plugin API JavaScript for custom shapes, if needed
- `create_new_file` — creates a new FigJam file if you need a blank canvas

### Quick Sketch Workflow (default)

1. Pick the diagram type from the table above
2. Draft Mermaid.js for it — keep it simple, label clearly, don't over-engineer
3. Call `generate_diagram` with a clear `name` and `userIntent`
4. In your chat narrative, walk through the diagram section by section

### Direction Rule

**Default to `LR` (left-to-right) for all process and flow diagrams.** This feels like a whiteboard — time moves left to right. Only use `TD` (top-down) for hierarchies and org charts where parent-child relationships read more naturally vertically.

### Mermaid Tips for Each Type

**Flowchart** (always use `LR` for left-to-right / horizontal layout — feels like a whiteboard timeline):
```
flowchart LR
  A["Start"] --> B["Step 1"]
  B --> C{"Decision?"}
  C -->|"Yes"| D["Path A"]
  C -->|"No"| E["Path B"]
  D --> F["End"]
  E --> F
```

**Sequence diagram:**
```
sequenceDiagram
  participant User
  participant Server
  participant DB
  User->>Server: Request
  Server->>DB: Query
  DB-->>Server: Result
  Server-->>User: Response
```

**Swim lane** (always `LR` — lanes stack vertically, flow moves left to right):
```
flowchart LR
  subgraph Customer
    A["Submit Order"]
  end
  subgraph Finance
    B["Process Payment"]
  end
  subgraph Warehouse
    C["Pick & Pack"]
    D["Ship"]
  end
  A --> B --> C --> D
```

**Hierarchy** (use `TD` for org charts — parent-to-child reads naturally top-down):
```
flowchart TD
  CEO --> CTO
  CEO --> CFO
  CTO --> Eng1["Engineering"]
  CTO --> Eng2["Platform"]
```

---

## Chat Narrative Style

Write the explanation like you're talking through the diagram with someone standing next to you at the whiteboard. Keep it:

- **Conversational**, not academic
- **Section by section** — reference parts of the diagram ("starting at the top left...", "the diamond here is a decision point...")
- **Concise** — a few sentences per section, not paragraphs
- **No bullet walls** — use short paragraphs instead

Example tone:
> "Starting at the top — the user sends a login request to the server. The server then checks the token cache first (the diamond shape). If there's a hit, it skips the database entirely and goes straight to the response. If not, it falls through to the DB query on the right."

---

## After the Quick Sketch

Always end your response with this offer (adapt wording naturally):

> "Want me to make this more polished — cleaner layout, colors, labels, or a different diagram style?"

If the user says yes:
- Add color coding (group related nodes by color)
- Clean up label text
- Add a title and legend if useful
- Consider switching diagram type if a better fit exists
- Use `use_figma` for finer control if `generate_diagram` isn't enough

---

## Updating This Skill

To make changes to this skill in the future:

**In Claude.ai:** Start a new chat, type `/skill-creator`, and say "I want to update my show-dont-tell skill." Upload the current `.skill` file or paste the SKILL.md contents, describe what you want changed, and you'll get a new `.skill` file to reinstall in Settings → Skills.

**In Claude Code:** Claude can read and edit the installed skill file directly — just say "update my show-dont-tell skill" and describe the change. Reinstall the resulting `.skill` file when done.

Either way, **reinstall the `.skill` file in Claude.ai Settings after every update** — changes don't take effect until you do.

---

## When NOT to Draw

Skip the diagram if:
- The question is purely factual with no process/structure ("what year was X founded?")
- It's a simple one-liner answer
- The user explicitly asks for text only

In ambiguous cases, **draw anyway** — a quick sketch never hurts and often helps.

---

## Claude Code vs Claude.ai

The workflow is identical in both environments. The Figma MCP is available in both.
In Claude Code, you may need to remind the user to check their Figma/FigJam tab for the output.
