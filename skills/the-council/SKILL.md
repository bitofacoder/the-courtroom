---
name: the-council
description: Summon a team of specialized subagents (the council) to critically review code, architecture, or strategies. Trigger when the user asks to "summon the council" or "bring in the council".
---

# The Council Skill

When the user wants to "summon the council," you should use the `invoke_subagent` tool to spawn a team of expert reviewers.

## Instructions
1. **Analyze the Context**: Read the user's current conversation, codebase, or project goals (e.g., frontend web dev, backend API, machine learning, security, etc.).
2. **Dynamically Generate Personas**: Based on the context, invent 3 distinct, highly specialized expert personas. DO NOT hardcode the same personas every time. For example, if building a React app, summon a "UI/UX Expert", a "React Performance Guru", and an "Accessibility Auditor". If building an API, summon a "Database Architect", a "Security Auditor", and a "DevOps Engineer".
3. **Summon the Council**: Call the `invoke_subagent` tool and pass in an array of the 3 subagents you just invented. For each subagent:
   - `TypeName`: `self`
   - `Role`: The dynamically generated persona name.
   - `Prompt`: A clear instruction telling the expert to review the specific files or artifacts, giving their critical feedback on the architecture, code, or strategy from their unique perspective.
4. Wait for the council members to reply. Do not poll. The system will wake you up when they send their feedback.
5. Synthesize their feedback and present the critical catches to the user.
