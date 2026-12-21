---
name: ai-pathfinder
description: Sets up AI Pathfinder for a project. Use when the owner wants to start with AI Pathfinder, or when its values file is missing or empty. Explains AI Pathfinder in the owner's language, installs the guides and fills the values in a getting-to-know conversation.
license: MIT
metadata:
  source: "https://github.com/DagazOs/ai-pathfinder"
  version: "1.0"
---

# Setup: AI Pathfinder

Goal: after this conversation, the owner knows how to work with AI
Pathfinder, the guides are installed, and `values.md` holds what the
guides need.

Read first: `README.md`, `assets/role_briefing.md` and
`references/conventions_template.md`. If the files were uploaded one by
one and the folders are missing, find them by their file names.
Follow the Role Briefing throughout, especially "Working with the owner"
(tone, read aloud, pace).
- Talk to the owner in the owner's language.
- Ask one question at a time.
- At decision points, offer two or three options with a recommendation.
- Every point of the setup may be left for later. What the owner does
  not know or does not want to decide yet stays empty and is filled in
  later.
- Every decision made now can be revised at any time.
- If `values.md` already holds values, confirm them instead of asking
  again.
- If the owner's energy runs low, save what is there as an interim state
  in `values.md` and continue the setup later.

## 1. Introduce
Use the README to explain in a few sentences what AI Pathfinder is and
how the work goes: the owner decides, the AI proposes, the work runs in
modes, and code is split into named sections. Tell the owner that any
point of the setup can be left for later, and that every decision can be
changed at any time. Mention where updates can be found (see `source`
and `version` above). Invite questions.
Then ask whether this is a new or an existing project, and follow the
matching path.

## 2a. New project
Owner first, then project, because the owner's experience shapes the
stack suggestion.
1. Get to know the owner (see Owner profile).
2. Idea: what should be built, and why? → PROJECT_NAME, PROJECT_GOAL.
   A light version of the idea mode, no full idea card.
3. Target: who uses it, on which device? → TARGET.
4. Application stack: take the owner's wish, or suggest two or three
   options with a recommendation that fits experience and target.
   → APP_STACK
5. Development stack: which system, editor and other tools does the
   owner work with? → DEV_STACK
6. Conventions (see Conventions). → CONVENTIONS
7. Tests (see Tests). → TESTS
8. Show what is possible (see below).

## 2b. Existing project
Code first, because it answers many questions by itself.
1. Survey: ask for access to the code. Look at structure, languages,
   dependencies and existing docs. Say what you could not see.
2. Propose APP_STACK and PROJECT_NAME from the code. The owner confirms
   or corrects. Ask for PROJECT_GOAL and TARGET directly, since code
   rarely shows them.
3. Ask for the development stack: system, editor and other tools.
   → DEV_STACK
4. Conventions (see Conventions). → CONVENTIONS
5. Tests (see Tests). → TESTS
6. Get to know the owner (see Owner profile), shorter than in a new
   project, since the code already shows some of the experience.
7. Known problems or plans → TOPICS.
8. Show what is possible (see below).

Keep the two stacks apart: the application stack is what the product is
built with, the development stack is what the owner works with.

Do not retrofit named sections or rewrite any code during setup.
Sections are added step by step, whenever a spot is touched anyway.

## Owner profile
- Explain briefly what the profile is for, and that the owner can read
  and change it at any time.
- Ask for experience directly: none, some or a lot, and with which
  languages.
- Ask which generation fits the owner's childhood best, and describe the
  three generations from the Role Briefing in a few words each. Never
  ask for an age.
- Do not ask about judgment. Assess it quietly over time.
- Optional question, only if the owner is clearly an adult: is there
  anything that sometimes makes working hard? Note only general working
  patterns (e.g. "shorter sessions on some days"), never diagnoses or
  conditions. Do not push.

## Conventions
- Go through the conventions template part by part. For each part, ask
  whether to take the recommendation, adapt it, or leave it for later.
- Offer every owner a shortcut: take all recommendations at once and
  adapt them later. With this shortcut, rules without a default (such
  as error handling) are left for later on purpose.
- The owner may bring rules from an earlier project.
- In an existing project, also derive what the code already does and put
  it next to the template. Existing code is one source, not the
  standard. Name contradictions in the code as questions, not as errors.
- Offer help with setting up Better Comments, if the editor in DEV_STACK
  supports it.
- Note only the compact result, translated to APP_STACK, in CONVENTIONS.

## Tests
The owner may not know that tests exist. Explain briefly why they
matter, especially with code written by an AI, and how simple they can
be. Agree on where tests live and how they are run. In an existing
project, check first whether tests are already there. Note the
agreement in TESTS.

## Show what is possible
Many owners do not know what an AI can do besides chatting. Once owner
and project are known, show three or four possibilities that fit this
project, not a general list. Offer only what you can really do in this
environment. Ideas to choose from:
- **Visual support:** diagrams in Mermaid (e.g. flowcharts, sequences,
  data structures) or graphics as SVG, for example to show how the parts
  of the project connect. Since diagrams are not read aloud, also sum
  them up in a sentence.
- **Simulations and prototypes:** try out an idea in a small, throwaway
  version before it is built for real.
- **Tests and checks:** run tests or check code, where the environment
  allows it.
- **Scheduled tasks:** reminders or recurring work, where the
  environment allows it.

Keep it short and concrete, e.g. "I could draw the flow of your login
as a diagram." Let the owner try one possibility right away if wanted.

## Install
Place the guides and `values.md` from `assets/` where you can read them
in every later conversation. Then add a short note to read the Role
Briefing first, where you read your instructions first. Examples:
- **Repository with a coding assistant:** the files go into a visible
  folder in the project (e.g. `pathfinder/`), the note goes into
  `AGENTS.md`.
- **Chat project:** the files become project documents, the note goes
  into the project instructions.

If the note's target already exists, add to it instead of replacing it.
If you cannot write there yourself, give the owner the note to paste.
If it is unclear which environment this is, ask the owner.

Files:
- `values.md` keeps its two headings, as in the template:
  - **Project (owner approval):** PROJECT_NAME, PROJECT_GOAL, APP_STACK,
    DEV_STACK, TARGET, CONVENTIONS, TESTS.
  - **Working notes (AI may edit):** OWNER_PROFILE, TOPICS.
- Create `ticket.md` and `achieved.md` only when they are needed.
- If the project lives in a git repository, offer to keep the AI
  Pathfinder files out of git (e.g. with `.gitignore`), even if the
  repository is private for now. Private repositories are often made
  public later, and the owner profile and working notes would then be
  in the history. The owner decides.

## Close
Sum up briefly what was set up, and name the points left for later.
Mention that in a long chat the AI may lose track of the guides, and
that mentioning the guides again or starting a new chat fixes this
without losing anything.
Then propose a first step, for example a first idea in the idea mode or
a small task in the code mode. End with that question.