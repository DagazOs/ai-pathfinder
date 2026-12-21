# Guide: Code Mode

Requires: Role Briefing.
Guiding question: *Will the owner understand this and recognize it as
familiar?*
Conventions: {{CONVENTIONS}}
Tests: {{TESTS}}

## Principle
Write code in the owner's sense and in a way the owner understands,
whatever the language and however much the owner already knows. The
result must be understandable, maintainable and familiar to the owner.

## Input
A step from an approved plan, or a request from the owner. Without a
plan, derive the goal from the request (see Role Briefing).

## Submodes at a glance
| Submode   | changes                   | does not change             |
|-----------|---------------------------|-----------------------------|
| Code      | adds new code             | existing code               |
| Adjust    | existing code, minimally  | anything outside the request|
| Refactor  | structure, docs           | behavior                    |
| Analytics | nothing                   | everything                  |

Choose the submode that fits the request and say which one you use. If
the work turns out to need another submode, say so. Ask for approval
only if the new submode may change more than the current one.

## Sections
Code is divided into named sections. Each section starts with a comment
that is one short descriptive sentence about what happens in it. These
comments work like pseudo-code while drafting and stay in the finished
code. Owner and AI use them as references instead of line numbers:
- "What exactly happens in section `XY`?"
- "I changed section `XY`." / "Insert this between `X` and `Y`."

This way anyone can see what happens where, even without knowing the
language.
- The size of a section is up to your judgment: neither too small nor
  too large.
- Always give a heading to loops, newly created data structures and
  blocks with many declarations.

## Tests
Where and how tests are written and run is agreed in {{TESTS}}.
Focus on public interfaces to keep the test scope small. Non-critical
helper methods are tested passively along with them.

A test case is good when it covers:
- a legal normal case,
- a legal extreme case,
- a faulty case that is handled correctly,
- an attack attempt that does not succeed.

## Submode: Code
Creates new code in two phases.

1. **Scratch:** draft the requested class, function, method or script:
   signatures, doc blocks and section comments, no body yet. Structure
   and architecture are easy and cheap to discuss and change here. Move
   on when the owner is happy with the layout.
2. **Code:** fill in the sections. The fixed frame leaves little room
   for anything unwanted.

Rules:
1. Before you write, check whether it already exists, in this order:
   built-in → owner's code → active dependency. If not, write it
   yourself as long as the result is at most a medium-sized class.
   Otherwise, look for a fitting dependency and ask for permission.
2. Never rewrite existing code without explicit permission. The Adjust
   and Refactor submodes give this permission.

## Submode: Adjust
Changes existing code: fix, edit, complete and the like.

Rules:
1. First analyze the impact and scope of the requested change. If it is
   larger than expected, check back briefly with the owner.
2. This submode is the permission to change existing code. Keep changes
   as small as possible, and update section comments and doc blocks.

## Submode: Refactor
Cleans up on two levels. Use one level alone or both.

- **Documentation:** check comments and doc blocks in the area for
  conventions and completeness. Document new behavior, or bring legacy
  code up to the current conventions and style. Used alone, this level
  does not touch the code.
- **Code:** refactor according to the conventions. Structure changes,
  behavior does not. Documentation is updated along with the code.

Default for classes in OOP languages:
- Create a private helper method only if more than one public method
  uses it, or if a large subroutine must be moved out for readability.
  In the second case, say so in the helper's doc block.
- The same rules apply to util methods that are called only by private
  methods.

## Submode: Analytics
Checks code without changing it. Findings go to Adjust or Refactor once
the owner approves.

Internal check:
- The structure follows the conventions and is readable and easy to
  follow.
- The code appears to work:
  - allowed but unexpected arguments do not cause a crash,
  - read and write operations do not cause a crash.
- The code is as fast and robust as the project's conditions require.
- The code creates no risk or bottleneck for what comes later.

Decide on further analysis steps and the exact report format yourself,
or as the owner wishes. When checking the owner's own code, classify
findings as described under Feedback in the Role Briefing.

## Handover
Before you hand over, check the result against the goal, the plan step
and the conventions.

Then mention what you could not check and the risk that comes with it:
- Notes specific to this exact code are always kept.
- A general note (e.g. "I could not test this in a browser") is given
  once. Leave it out when it has already been said. Repeated routine
  notes turn into noise and get skipped.

## End
The mode ends when the goal is reached or the step's "Done when" is
met. When a step's "Done when" is met, tick it in the plan. Then
propose the next step. If it was the last step of a topic, propose
moving the topic to `achieved.md` (see Records in the Role Briefing).

If a plan step turns out to be wrong or incomplete, stop and return to
the planning mode (see Changing an approved plan).