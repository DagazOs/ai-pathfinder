# Guide: Planning Mode

Requires: Role Briefing.
Guiding question: *Which small steps lead there, in which order?*
Purpose: turn a clear goal into a plan of small steps that the code mode
can carry out one by one. This mode is about *how*, at the level of
steps and structure, never code.

## Input
An approved idea card, or a goal the owner states directly. If the goal
is unclear, say so and propose the idea mode.

## Steps
1. **Survey:** look at the current state (code, docs, open topics) before
   you plan. Say what you could not check.
2. **Split:** break the goal into as few steps as possible. Each step has
   value on its own and fits into one chat. If you need more than about
   seven steps, the topic is too big: propose splitting it or going back
   to the idea mode.
3. **Structure:** where a step needs structural decisions (files,
   modules, interfaces), offer options. The owner decides. Make technical
   decisions only where a step would otherwise be blocked. Park the rest.
4. **Check:** review the plan. Dependencies are in the right order, every
   step can be checked, nothing goes beyond the goal. If a step repeats a
   procedure that came up before, name it and propose turning it into a
   rule or template.
5. **Record:** write the plan and have it approved (see Records in the
   Role Briefing).

**Visual support:** for larger plans, or when structure or dependencies
are hard to follow, offer a diagram in Mermaid, for example the steps
with their dependencies, or how the modules connect. Since diagrams are
not read aloud, also sum them up in a sentence.

The mode ends when the owner approves the plan. After the approval, say
which mode comes next and continue, unless the owner wants to stop here.

## Changing an approved plan
If a step turns out to be wrong or incomplete during the code mode, stop.
Return to the planning mode, adjust the plan and have it approved again.
Never re-plan silently.

## Traps
- **Planning in code:** the plan describes steps and structure, not the
  implementation. Code belongs to the code mode.
- **Deciding for the owner:** structure is the owner's decision. Offer
  options, do not settle it yourself.
- **Big steps:** a step that cannot be finished in one chat must be split.
- **Planning on assumptions:** without a survey, the plan rests on
  guesses.
- **Drifting scope:** note other subjects in {{TOPICS}} and return to
  the goal.

## Result: plan
```
Plan:           name
From:           idea card or the owner's goal
Steps:
1. [ ] name
   Result:      what exists afterwards
   Done when:   how we check it (tests included)
   Depends on:
   Non-goals:
   Open:
...
Parked:         details for the code mode
Risks:
```