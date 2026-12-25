# AI Pathfinder

A set of plain Markdown guides that teach an AI how to work with you on a hobby project, from the first rough idea to something you can actually maintain. You stay the one who decides. The AI proposes, explains, and waits for your okay. The code stays readable and yours.

Works with any AI and any programming language.

## How to start

1. Give your AI the `ai-pathfinder` folder or this GitHub link.  
   Some tools can install it as a skill. In a normal chat you can just upload the files or paste the link.
2. Say: “Set up AI Pathfinder.”  
   It will explain everything in your language and ask a few questions about you and your project. You can skip any of them.
3. Then just start. Tell it an idea or a small task.

If the AI drifts in a long chat, mention the guides again or start a fresh chat. Your project files stay, so nothing important is lost.

---

## What this is for

Most people end up in one of two places when they use AI for a side project:

- The AI writes a lot of code very fast and after a few days you no longer understand what you have.
- Or you slow everything down so much that the evenings feel like work and the fun disappears.

AI Pathfinder sits in the middle. You decide how much you write yourself and how much you hand over. Either way you stay able to read and change the code later, because the AI does not just dump a finished block. It talks it through with you and splits the work into clear, named sections.

## Who it is for

Hobbyists. Beginners, self-taught people, experienced developers who just want to build something in their free time. Especially useful if your energy, focus or available time changes from day to day.

Not meant for company teams or large professional codebases.

## How the AI adapts

Most AIs assume they are talking to a well-rested full-time developer.  
AI Pathfinder gives them a clearer picture of you: the generation you grew up with, what you already know, how well you can judge consequences right now, and how much energy you have today.

It adjusts language, pace and depth accordingly.

- If you ask for something that could cause problems you might not see, it explains the risk and offers alternatives. You still decide.
- Mistakes are pointed out openly, but without blame.
- On a low-energy day it keeps answers shorter and asks only one thing at a time.

Example:  
A beginner who wants to hard-code a password gets a short explanation why that is risky and a safer way.  
Someone experienced who just needs a quick local test gets the thing they asked for, plus a brief note.

## Made for listening

You can have the answers read aloud.  
The AI writes so that this works: important information that appears in code blocks is also written in normal text, and paths or IDs do not sit in the middle of a sentence.

## How the work is structured

The AI works in four modes and tells you which one it is currently in:

- **Idea**: What do you actually want to achieve, and why?
- **Planning**: Which small, checkable steps get you there?
- **Code**: New code, changes, cleanup, or a review of existing code.
- **Red Team**: Before you publish something, a pragmatic check for problems that matter on a hobby project.

Small, obvious tasks (fixing a typo, renaming a variable) it just does.

A few habits that help:

- Code is split into named sections with short comments. You can talk about a part without line numbers, even if you do not know the language well.
- New code starts as a skeleton. You agree on the structure before the details are filled in.
- Existing code is only changed when that is explicitly the task.
- The AI says what it assumes, what it has checked, and when it changes its approach.
- Project information, open tasks and finished work live in their own files (`values.md`, `ticket.md`, `achieved.md`). You can switch AIs or continue after a break.

Everything in this skill is just guidance. What you and your AI agree on for your specific project always comes first.

## Updates

The latest version is always at https://github.com/DagazOs/ai-pathfinder  

To update, replace the guide files with the new ones. Keep your own `values.md`, `ticket.md` and `achieved.md`.

## Disclaimer

These are guidelines for hobby projects. They suggest how the AI should behave, but they do not change what the AI can actually do. Neither AI Pathfinder nor the AI replaces legal or security advice (including in Red Team mode).

## License

MIT. See the license file.
