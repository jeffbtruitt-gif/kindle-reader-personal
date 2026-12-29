---
title: "Claude Guide 2: Tips and Tricks"
section: liquidity/ai-best-practices/claude
type: evergreen
summary: Projects, skills, memory, privacy settings and safe ways to let Claude take actions.
---

Last refreshed: December 29, 2026.

Most of the gain from Claude comes from setting it up once so you stop repeating yourself. This page covers where to put your instructions, how to control what Claude remembers and how to let it act safely.

## Put instructions in the right place

- **One-time request:** type it in the chat.
- **Background for one ongoing effort:** use a **project**. It is a workspace with its own files, instructions and chats.
- **A procedure you repeat anywhere:** make a **skill**. It is a saved set of instructions Claude loads when a task matches. If you keep retyping the same prompt, turn it into a skill.
- **Live information from another app:** add a **connector**. It links Claude to a service such as Google Drive or Slack.

You can ask Claude to help. Try: "Turn what we just did into a skill."

## Control what it remembers

- **Memory** saves useful facts between chats. It is on by default for personal plans. You can pause or reset it in settings. A reset cannot be undone.
- **Each project has its own memory,** so separate subjects stay separate.
- **Incognito chats** (the ghost icon) are not saved to your history or memory.
- **Deleting a chat does not delete memories** made from it.

## Check your privacy setting

On Free, Pro and Max plans, a setting controls whether your chats can help train future models. To turn it off, go to Settings, then Privacy, then "Help Improve our AI models." It applies to new chats. It cannot remove data from training already done.

Business plans have separate terms. For work material, use the account your employer approved.

## Let it act, with limits

**Cowork** is the part of Claude that carries out longer tasks with your files and apps. Anthropic's safety advice comes down to this:

- Make a working folder just for Claude. Keep financial records and passwords out of it.
- Use **Manual** mode, where Claude asks first, for anything sensitive or hard to undo. **Auto** mode keeps going, with automatic safety checks.
- Set tools that send messages to **Always ask**, if your account offers it.
- Do not use it in a browser to manage sensitive accounts.
- Start scheduled tasks with something harmless, such as a summary.
- Stop it if it drifts to an unrelated subject or asks for private information.

## Good first tasks to hand over

Anthropic suggests looking for work with several inputs, a file as the result, a regular schedule, a known "good" version and a tedious middle.

- Turn three months of meeting notes into a review deck.
- Update old formulas across several spreadsheets.
- Build the same weekly report from the same sources.

## Small prompts that help

- "Repeat my request back to me, then ask your questions."
- "Argue against this. What would a skeptic say?"
- "Check that every number in this deck matches the spreadsheet. List any that don't."
- "Read this as a board member would. What would you ask?"
- "Look at our past chats. Which of my tasks could you take over?" (Needs chat search, a paid feature.)
- "What did you leave out?"

## If you use Claude Code

Claude Code is the version for building software. Three tips matter most:

- Give it a test to run, so it can tell whether the work is done.
- Keep its instruction file (CLAUDE.md) short. Include only what it could not learn from the code.
- Name the file, the symptom and what "fixed" looks like.

## Sources

- [Skills explained](https://claude.com/resources/articles/skills-explained)
- [Understanding Claude's memory](https://support.claude.com/en/articles/11817273-understanding-claude-s-memory)
- [Privacy settings](https://privacy.claude.com/en/articles/12109829-what-are-my-privacy-settings)
- [Use Cowork safely](https://claude.com/docs/cowork/safety)
- [Getting started with Cowork, June 3, 2026](https://claude.com/blog/best-practices-for-getting-started-with-claude-cowork)
- [How Anthropic's finance team uses Claude, May 22, 2026](https://claude.com/resources/articles/how-anthropics-finance-team-uses-claude-to-shape-the-narrative-behind-the-numbers)
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
