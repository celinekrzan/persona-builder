---
name: persona-builder
description: >
  Build a detailed target customer persona across six dimensions: who they are,
  what they struggle with, what they want, how to message them, where to reach them,
  and what objections they have. Use this skill whenever the user wants to understand
  their customer better, define an ICP (ideal customer profile), build a persona for
  marketing or sales, or create audience profiles. Also trigger for phrases like
  "persona builder", "who is my customer", "build a persona", "target audience",
  "who should I be selling to", or "help me understand my customer". If the user has
  ABOUT ME context files, those are loaded automatically to ground the persona in
  their actual business.
---

# Persona Builder

Feed it your company context. Get a full target persona.

## What you're doing

Generate a complete target customer persona across these six dimensions:

1. **Who they are** — demographics, role, context (who is this person in their life/work)
2. **What they struggle with** — pain points and frustrations they feel right now
3. **What they want** — goals and desired outcomes, what success looks like to them
4. **How to message them** — language, tone, and hooks that land with this person
5. **Where to reach them** — channels, platforms, timing (where do they spend attention)
6. **What objections they have** — why they might say no, what makes them hesitate

## Step 1: Load context

Look for an `ABOUT ME/` folder in the user's workspace (the folder connected in
their Cowork session, or the current project folder in Claude Code). List what's in
it and read every file  -  you're looking for anything describing who they are, their
company, their target market, and their writing style. Filenames vary and may be
numbered or prefixed, so match on content, not on an exact filename.

- If the files exist, read them. Use the company description, target market,
  and goals to ground the persona in their actual business reality.
- If the files don't exist, ask the user: "Tell me about your company, product,
  and who you think you're trying to reach. Even rough notes are fine."

Don't build a generic persona. Build one anchored to this specific business.

## Step 2: Clarify (only if needed)

If the product or customer type is genuinely unclear after reading context files,
ask one focused question. Examples of things worth asking:
- "Are you targeting individual coaches or coaching organizations?"
- "Is this persona for marketing, sales outreach, or product decisions?"

Don't ask about things you can figure out from context.

## Step 3: Build the persona

Deliver it in a clean, scannable format — one section per dimension. Be specific.
Real pain points, not generic ones. Real language they'd use, not corporate speak.
Use the user's writing style if you found one in `ABOUT ME/`.

Format:

---
## [Persona Name] — [One-line description]

**Who they are**
[2–4 sentences. Demographics, role, day-to-day context. Specific enough to picture a real person.]

**What they struggle with**
[3–5 bullet points. Concrete frustrations. Use the language they'd actually use to describe the problem.]

**What they want**
[3–5 bullet points. Outcomes, not features. What does success feel like to them?]

**How to message them**
[2–3 sentences. Tone, vocabulary, what kind of hook or framing gets their attention. What to lead with.]

**Where to reach them**
[2–4 bullet points. Channels, formats, timing. Where are they when they're open to this message?]

**What objections they have**
[3–5 bullet points. Specific hesitations — budget, timing, trust, skepticism. What makes them say "not yet"?]

---

## What good looks like

- The persona sounds like a real person you could call by name.
- Pain points use the words the customer would actually say, not clinical summaries.
- The messaging section tells you the first sentence you should open with, not just
  abstract tone advice.
- Objections are specific enough to respond to in a sales conversation.
- Nothing is generic. If a line would apply to any product in any market, cut it
  and replace it with something specific to this business.

## Optional: Multiple personas

If the business clearly serves more than one distinct customer type, offer to build
a second persona. Ask first — don't generate a long list unprompted.
