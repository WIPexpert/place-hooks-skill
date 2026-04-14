---
name: place-hooks
description: Generate scroll-stopping hooks using the PLACE framework (Person, Location, Action, Cost, Era). Produces 3-5 hook variants for a given topic. Use when the user wants "hooks", "openers", "scroll-stoppers", or says "write me a hook", "opening lines for a post", "stop the scroll", "first lines", "how to open this post".
argument-hint: "[topic or brief description of the story/post]"
---

# PLACE Hook Generator

Generate hooks that stop the scroll in under 2 seconds using the PLACE framework by Magali De Reu.

**PLACE** = 5 narrative ingredients. Use at least 3 in every hook:

| Letter | Ingredient | What it answers |
|--------|-----------|-----------------|
| **P** | Person | Who is in the story? |
| **L** | Location | Where did it happen? |
| **A** | Action | What event took place? |
| **C** | Cost | What went wrong / why it matters? |
| **E** | Era | When did it happen? |

## Before generating

1. Read `~/Desktop/4Agents/instructions/WRITING.md` — follow Mike's voice (understated, factual, confident but not arrogant)
2. Read `~/Desktop/4Agents/instructions/HUMAN-WRITING.md` — enforce all banned patterns
3. Identify platform from context or ask:
   - **LinkedIn**: first 2 lines before "see more." Must work standalone. Plain text only.
   - **Blog**: first paragraph, can be 2-3 sentences. Works as social share snippet.
   - **Telegram**: notification preview. Single punchy sentence.

## Mode 1: Fast (argument provided)

When invoked as `/place-hooks [topic]`:
- Parse the topic for implicit PLACE elements
- Generate 5 hook variants immediately
- Skip interview

## Mode 2: Interview (no argument)

When invoked as `/place-hooks` with no argument, ask in two rounds (AskUserQuestion supports max 4 questions per call):

**Round 1** (3 questions — the story core):
1. **Person**: "Who is in this story — you, a client, someone else?"
2. **Action**: "What is the single event or action?"
3. **Cost**: "What went wrong, what was the cost, or why does this matter? This is the tension."

**Round 2** (2 questions — context):
4. **Location**: "Where did it happen? Physical place, platform, situation."
5. **Era**: "When did this happen? Specific date, time, or period."

Cost is the most important question after Action — it creates the tension. Never skip it.

Then generate 5 variants.

## Generation rules

### Structure
- Every hook uses **at least 3 of 5** PLACE elements
- Prefer 4-5 element hooks. 3-element hooks are acceptable as contrast variants
- Tag each hook with its elements: `(P+A+C+E)`

### Variant strategy (produce exactly 5)
1-2 hooks: PLACE + "Outcome + Blindspot" pattern (truth the reader recognizes + thing they haven't noticed)
2-3 hooks: Pure PLACE (narrative/story-driven)
1 hook: PLACE + a WRITING.md opening pattern (Discovery moment, Counter-narrative, Specific problem, or Honest stake)

### Quality rules
- **Max 2 sentences** per hook. Ideally 1 sentence + 1 fragment, or 2 short sentences
- **Concrete over abstract**: "$14k contract" not "a big deal"; "7pm last Thursday" not "recently"; "mid-mozza stick" not "while eating"
- **Tension or gap required**: every hook must create an information gap. Either a contradiction ("Awesome. So why don't I feel anything?"), an unexpected detail ("Two different shoes"), or a reversal ("I lied")
- **First person** default. Third person only when the story is about someone else
- **No questions as hooks** unless the question IS the gap, following a concrete setup
- **Tone**: PLACE provides the ingredients, but tone follows WRITING.md. No melodrama, no performative vulnerability. Let facts speak

### Anti-patterns (enforced from HUMAN-WRITING.md)
- No banned openers ("In today's fast-paced world...")
- No negative parallelisms ("Not X. Not Y. But Z.")
- No puffery or superlatives
- No trailing participles (", highlighting...", ", underscoring...")

## Output format

```
Hook 1 (P+L+A+C+E):
[hook text]

Hook 2 (P+A+C+E):
[hook text]

Hook 3 (A+C+E):
[hook text]

Hook 4 (P+L+A+C):
[hook text]

Hook 5 (P+A+E):
[hook text]
```

Then ask: **"Which one lands? I can refine it or write the full post."**

If the user picks one, offer to continue with `/founder-voice-ghostwriter` for the full piece or write inline.

## Reference examples

These demonstrate the PLACE framework in action (original examples by Magali De Reu):

| Hook | Elements |
|------|----------|
| "At 35, I was crying in my car while mass-applying for jobs." | P+L+A+C+E |
| "I came to LinkedIn to build my brand. But it turns out it was me who needed building." | P+L+A+C |
| "My career ended at 7pm last Thursday. Mid-mozza stick. I looked down. Two different shoes." | A+C+E+L |
| "Last week I closed a $14k contract 6 months locked in. Awesome. So why don't I feel anything?" | A+C+E |
| "Last month I told you I'd be the #1 Personal Brand in the world in 90 days. I lied." | P+A+C+E |
| "Yesterday a creator asked me how I cope with declining LinkedIn reach. It's dead simple." | P+A+E |
| "3 months ago she wanted a keynote. Today, it's the smallest thing she sells." | P+A+C+E |
