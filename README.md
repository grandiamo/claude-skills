# Claude Skills

A collection of custom skills for [Claude Code](https://claude.ai/code).

Each skill lives in its own folder. To install one, copy the folder into your `~/.claude/skills/` directory.

---

## Skills

### show-dont-tell

**What it does:** Automatically draws diagrams in FigJam alongside any explanation — instead of describing a process, system, or flow in text alone, this skill opens FigJam and sketches it out like a colleague at a whiteboard.

**When it triggers:** Any time you ask Claude to explain something with structure — a process, a flow, a system, a decision, a hierarchy. Phrases like "how does X work", "walk me through X", "explain X", or "diagram X" will trigger it. It also fires when you seem confused after a text explanation.

**Requirements:** The [Figma MCP](https://www.figma.com/developers/mcp) must be connected in Claude Code.

**How to install:**

1. Copy the `show-dont-tell` folder into your skills directory:
   ```
   cp -r show-dont-tell ~/.claude/skills/
   ```
2. Restart Claude Code (or run `/reload` if available)
3. The skill is now active — just ask Claude to explain something

**How to trigger:**
- Type `/show-dont-tell` followed by your question
- Or just ask naturally: "How does OAuth work?" or "Walk me through the checkout flow"

---

More skills coming soon.
