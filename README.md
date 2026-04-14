# PLACE Hooks Skill for Claude Code

A Claude Code skill that generates scroll-stopping hooks for LinkedIn posts and blog articles using the **PLACE framework**.

![PLACE Framework](place-framework.gif)

## What is PLACE?

PLACE is a hook-writing framework by [Magali De Reu](https://www.linkedin.com/in/magalidereu/) (Personality-First Brands). Every strong hook uses at least 3 of 5 narrative ingredients:

| | Ingredient | What it answers |
|---|---|---|
| **P** | Person | Who is in the story? |
| **L** | Location | Where did it happen? |
| **A** | Action | What event took place? |
| **C** | Cost | What went wrong / why it matters? |
| **E** | Era | When did it happen? |

See the [original post](https://www.linkedin.com/posts/magalidereu_in-january-i-torched-200-hook-templates-share-7447217616743473152-ZY2A) for full context and more examples.

## How it works

Two modes:

**Fast mode** -- provide a topic inline:
```
/place-hooks I closed a $14k deal but felt nothing
```
Generates 5 hook variants immediately, each tagged with PLACE elements used.

**Interview mode** -- run without arguments:
```
/place-hooks
```
Asks you about the Person, Action, Cost, Location, and Era of your story, then generates 5 variants.

### Output example

```
Hook 1 (P+L+A+C+E):
At 35, I was mass-applying for jobs from my car. 40% of the emails bounced.

Hook 2 (P+A+C+E):
Last month I told you I'd be the #1 Personal Brand in 90 days. I lied.

Hook 3 (A+C+E):
Last week I closed a $14k contract. Awesome. So why don't I feel anything?
```

Each hook is tagged with its PLACE elements so you can see the composition.

## Installation

Copy the `SKILL.md` file into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/place-hooks
cp SKILL.md ~/.claude/skills/place-hooks/SKILL.md
```

Then invoke with `/place-hooks` in any Claude Code session.

## Works well with

- [founder-voice-ghostwriter](https://github.com/BayramAnnakov/founder-voice-ghostwriter) -- after picking a hook, hand off to the ghostwriter for the full post
- Any Claude Code writing workflow -- the skill references your existing voice and anti-pattern instructions if available

## Credits

PLACE framework by [Magali De Reu](https://www.linkedin.com/in/magalidereu/) / [Personality-First Brands](https://www.linkedin.com/posts/magalidereu_in-january-i-torched-200-hook-templates-share-7447217616743473152-ZY2A).

Skill built by [Mike Daykhin](https://www.linkedin.com/in/mdaykhin/).

---

Looking for a job or hiring? [TalentHunt](https://talenthunt.work) helps job seekers get visible to the right people. For recruiters, it surfaces verified work history and skills you can trust.
