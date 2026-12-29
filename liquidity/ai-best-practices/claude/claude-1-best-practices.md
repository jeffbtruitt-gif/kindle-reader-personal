---
title: "Claude Guide 1: Best Practices"
section: liquidity/ai-best-practices/claude
type: evergreen
summary: How to ask Claude for what you want, pick a model and check the result.
---

Last refreshed: December 29, 2026.

Claude is an AI assistant made by Anthropic. It works best when you give it context, a clear finish line and a way to check itself. Several older tricks no longer help, and they are listed below.

## The series

- Part 1: Best practices (this page)
- [Part 2: Tips and tricks](claude-2-tips-and-tricks.html)
- [Part 3: Products and what's new](claude-3-products-and-whats-new.html)
- [Part 4: How people use it](claude-4-how-people-use-it.html)
- [Part 5: Further reading](claude-5-further-reading.html)

## Ask clearly

Anthropic's own advice is to think of Claude as a brilliant new employee who does not know how you work. Its test: show your request to a colleague with little background. If they would be confused, Claude will be too.

- **Be specific about the output.** Name the format, length and audience.
- **Explain why.** "This will be read aloud, so avoid abbreviations" works better than "no abbreviations."
- **Say what to do, not only what to avoid.** "Write in short paragraphs" beats "don't use bullets."
- **Give examples.** Anthropic suggests three to five for a style or format you care about.
- **Ask for the full version if you want it.** Claude tends to do what was asked and stop there.

## Work with long documents

- Put the documents first and your question last. Anthropic's tests found this can improve answers by up to 30%.
- Ask Claude to pull the relevant quotes before it answers.
- Label each document if you share several, so Claude can say which one it used.

## Research and numbers

- Say what a good answer looks like, and ask Claude to confirm facts in more than one source.
- Ask it to separate what it found from what it is guessing.
- For a calculation, ask it to work through the steps before giving the number. Anthropic found this cut errors in Opus 5.6.

## Choose the model, then the effort

Claude comes in several models. As of December 2026:

- **Sonnet 5.6:** everyday work, and the default on the free plan.
- **Opus 5.6:** harder work. Anthropic suggests starting here for most office tasks if your plan offers it.
- **Fable 5.2:** the hardest projects.

**Effort** is a setting for how long Claude thinks. If a result falls short, raise effort before you change models. If Claude is slow or you are running into usage limits, lower it.

## Let Claude check itself

Give Claude something to test against: a total that must match, a checklist or a template. Then ask for proof, such as the two figures it compared. "I checked it" is not proof.

## Habits you can drop

Anthropic lists these as outdated for Claude Code, its coding tool. The reasoning carries over to ordinary chats.

- **Writing in ALL CAPS or adding "IMPORTANT."** Plain wording works, and shouting makes Claude overdo the rule.
- **Adding "think harder" or "be thorough."** Use the effort setting instead.
- **Telling it to keep going.** Current models usually finish. If one stops early, say "continue."

## A prompt to copy

"I need [the result] for [the audience]. It will be used to [the purpose]. Use the attached files as your only source. Before you start, repeat the task back to me and ask about anything unclear. When you finish, list anything you were unsure of."

## Sources

- [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)
- [Choosing a Claude model for work](https://academy.claude.com/tutorials/choosing-a-claude-model-for-work)
- [Opus 5.6 and Sonnet 5.6 announcement, December 21, 2026](https://www.anthropic.com/claude-opus-5-6)
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
