---
title: "Product Management 3: Working with AI"
section: product-management
type: evergreen
summary: Where AI helps a product manager, where it misleads, and how to test a product that has AI inside it.
---

Last refreshed: December 29, 2026.

AI touches product management in two ways: as a tool for doing the job, and as a feature inside the product. The first needs good checking habits. The second needs a new kind of test, called an eval.

## Where AI helps

- Summarizing interviews, support tickets and survey comments.
- Drafting plans, release notes and status updates.
- Making a quick prototype.
- Listing assumptions, objections and ways an idea could fail.
- Preparing interview questions.

## Where to be careful

- **Summaries of customer conversations.** Product Talk describes how errors build up: if the notes from one interview are wrong, everything built on them is wrong too. Read some of the original transcripts yourself.
- **Mixed-up sources.** In the same account, test users of an AI research tool uploaded sales demos and even AI-written transcripts as "interviews." Check what went in before trusting what comes out.
- **Setting priorities.** AI does not know your politics, promises or strategy unless you tell it. Ask it for the case against your choice, then decide yourself.
- **Polish.** A clean document can hide a weak idea. AI makes everything look finished.
- **Private information.** Do not paste customer or company data into a tool your employer has not approved.

## Synthetic users

These are AI stand-ins that answer as if they were customers. Nielsen Norman Group reviewed three studies and suggests they can help with early, exploratory work.

It urges caution for high-stakes decisions, and where unusual cases or strongly divided opinions matter. The stand-ins cluster around the average, so they can miss the people who differ most. Those are often the ones you need to hear from.

## Evals, explained simply

If your product has AI inside it, the same question can produce different answers. You cannot test it once and move on.

An **eval** is a repeatable test that scores AI output. The set of examples it uses is often called a **golden dataset**: real inputs, each paired with a good answer or with rules for what counts as acceptable.

Lisa Murkin, a product manager writing at Mind the Product, suggests this start:

1. Pick one AI feature.
2. Write one sentence describing a good answer.
3. Collect ten real inputs.
4. For each, write what makes an answer acceptable.
5. Run the current system and grade the results.
6. Agree with the engineers on who will maintain the set.

Run it again whenever the system changes.

## Four ways to grade

Productboard, a product software company, lists these:

- **People.** Best when mistakes are costly. Slow.
- **Simple code checks.** Is the format right? Is a required field missing? Cheap, so run these first.
- **Comparison with a source.** Does the answer match the document it came from?
- **Another AI as judge.** Handles large volumes, but it needs checking against human grades.

## Limits of evals

- About thirty examples can catch obvious breakage. They do not prove the system works.
- A system can be tuned to pass the test and still fail real users. Add fresh examples regularly.
- A good score is not a business result. Track the outcome as well.

## Do you still need a written plan?

Yes, though it can be shorter. A **product requirements document (PRD)** describes what a product should do and why. Murkin argues that a dataset now does the job of specifying AI behavior, while a short, visual PRD still helps people share one picture.

A sensible set for an AI feature is one page on the problem and outcome, a prototype to test, and an eval to define quality.

## Before launching an AI feature

- What is the worst thing it could say or do, and who would be hurt?
- When does a person review the answer?
- How will users know it is AI, and how do they correct it?
- Can we turn it off quickly?
- Who watches quality after launch?

In a regulated business, bring risk and compliance staff in at the start. Late objections cost more.

## Next

- [Back to Part 1: Finding what to build](product-management-1-discovery.html)
- [Back to Part 2: Roadmaps, priorities and measures](product-management-2-roadmaps-and-measures.html)

## Sources

- [Product Talk on AI and interview synthesis, October 2026](https://www.producttalk.org/generating-opportunity-solution-trees-with-ai-how-vistaly-rebuilt-its-product-around-interview-synthesis-evals-and-repair-loops/)
- [Nielsen Norman Group on synthetic users, August 2025](https://www.nngroup.com/articles/ai-simulations-studies/)
- [Murkin: Evals are the new PRD, July 2026](https://www.mindtheproduct.com/evals-are-the-new-prd/)
- [Productboard: AI evals for product managers, November 2025](https://www.productboard.com/blog/ai-evals-for-product-managers/)
- The launch checklist is general advice, not taken from a single source.
