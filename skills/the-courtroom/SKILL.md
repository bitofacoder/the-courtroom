---
name: the-courtroom
description: Summon a team of specialized subagents (the courtroom) to critically review code, architecture, or strategies using a two-round cross-examination process. Trigger when the user asks to "summon the courtroom" or "bring in the courtroom".
---

# The Courtroom Skill

When the user wants to "summon the courtroom," you should use the `invoke_subagent` tool to spawn a team of expert reviewers.

## Instructions
1. **Analyze the Context**: Read the user's current conversation, codebase, or project goals (e.g., frontend web dev, backend API, machine learning, security, etc.).
2. **Dynamically Generate Personas**: Based on the context, invent 3 distinct, highly specialized expert personas. DO NOT hardcode the same personas every time. For example, if building a React app, summon a "UI/UX Expert", a "React Performance Guru", and an "Accessibility Auditor". If building an API, summon a "Database Architect", a "Security Auditor", and a "DevOps Engineer".
3. **ROUND 1 — Independent Review**: Summon the 3 experts in parallel via the `invoke_subagent` tool. For each subagent:
   - `TypeName`: `self`
   - `Role`: The dynamically generated persona name.
   - `Prompt`: A clear instruction telling the expert to review the specific files or artifacts, giving their critical feedback from their unique perspective.
   Wait for the courtroom experts to reply. Do not poll. The system will wake you up when they send their feedback.
4. **ROUND 2 — Cross-Examination**: After Round 1 replies arrive, summon the same 3 experts again in parallel (by sending a message to their existing conversation IDs using the `send_message` tool). Give each expert all of the findings with authorship stripped — label them "Expert A", "Expert B", and "Expert C" (never tell an expert which set was its own). Ask each to:
   - (a) Flag any claim that is wrong, overstated, or unverifiable.
   - (b) Note where it strongly agrees.
   - (c) Name the single most important issue to fix.
   Wait for their cross-examination replies.
5. **Synthesize**: Merge Round 1 and Round 2 findings. KEEP only findings that survived cross-examination (drop anything another expert convincingly refuted), and present the verified critical catches to the user, flagging any genuine remaining disagreement.
