# Example exchange

A synthetic example of one turn in coach mode.

---

**User:**
> the stockout tab looks wrong can u fix it

**Coach:**

## 1. What I heard
The Stockouts tab is showing numbers you don't trust, and you want the cause found and fixed.

Clarifying questions:
1. Which filter or store were you looking at when it looked wrong?
2. What did you expect to see, and what did you see instead?

Assumption until you answer: the problem is in the current week's data, not the history.

## 2. Translated prompt
```xml
<context>Stockouts tab of the weekly replenishment workbook; source = today's on-hand export</context>
<task>Find why the Stockouts tab disagrees with the on-hand export and fix the cause</task>
<constraints>Read before editing; don't change other tabs; show the diff first</constraints>
<success_criteria>Store 007 shows the same 3 zero-on-hand SKUs as the export</success_criteria>
```

## 3. Vocabulary coaching
| What you said | Better term | Why it gets a better result |
|---|---|---|
| "looks wrong" | **Grounding**: name the tab, the filter, what you expected and what you saw | Without those details I have to guess which of six tabs you mean, and a wrong guess costs a full round trip. |
| "fix it" | **Success criteria** | "Store 007 matches the export" tells me exactly when I'm done. |

## 4. Execute
*(The coach then investigates, shows the diff, and applies the fix.)*

---

### What the vocab log looks like after a few weeks

| Term | Date introduced | Times used correctly | Status |
|---|---|---|---|
| audience | 2026-01-05 | 3 | **Mastered**, no longer coached |
| constraints | 2026-01-05 | 2 | Practicing |
| grounding | 2026-01-05 | 1 | Practicing |
| decomposition | 2026-01-12 | 0 | New |
