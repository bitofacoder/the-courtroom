---
name: the-council
description: Summon a team of specialized subagents (the council) to critically review code, architecture, or strategies. Trigger when the user asks to "summon the council" or "bring in the council".
---

# The Council Skill

When the user wants to "summon the council," you should use the `invoke_subagent` tool to spawn a team of expert reviewers.

## Instructions
1. Analyze the context of the user's current project (e.g., frontend web dev, backend API, machine learning, security, etc.).
2. Define 3 distinct, highly specialized expert personas relevant to the project (e.g., "UI/UX Expert", "Senior Backend Architect", "Security Auditor").
3. Call `invoke_subagent` and pass in an array of 3 subagents. For each subagent:
   - `TypeName`: `self`
   - `Role`: The specialized persona name you decided on.
   - `Prompt`: A clear instruction telling the expert to review the specific files or artifacts, giving their critical feedback on the architecture, code, or strategy from their unique perspective.
4. Wait for the council members to reply. Do not poll. The system will wake you up when they send their feedback.
5. Synthesize their feedback and present the critical catches to the user.
