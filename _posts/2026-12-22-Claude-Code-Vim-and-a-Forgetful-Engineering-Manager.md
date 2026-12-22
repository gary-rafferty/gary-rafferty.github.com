---
layout: single
title: "Claude Code, Vim and a Forgetful Engineering Manager"
categories: [ai]
tags: [ai, agents, engineering-management, claude-code]
---

I've accumulated quite a collection of notebooks over the years. I don't have a particularly good memory, as my wife will happily attest, having reminded me to do the same thing a hundred times on more than one occasion.

As a result, I've developed a habit of writing things down. Meeting notes, ideas, questions, diagrams and to-do lists have all found their way into physical notebooks or, more often in recent years, a collection of text files edited in Vim.

![A stack of my notebooks from 2020 to 2026](/assets/images/engineering-management-operating-system/notebooks.jpg){: .align-center width="400" style="width: 400px; max-width: 100%; height: auto;"}

*Seven years of notes. Grep'ing them is another matter entirely.*
{: .text-center}

I'm reasonably good at capturing information. I'm considerably less good at remembering when or where I captured it.

Throughout my time in engineering management, I've experimented with different approaches to organising this information, with varying degrees of success. I generally find myself gravitating back towards the simplicity of plain text files and a terminal.

More recently, I've been experimenting with Claude Code as a means of improving these existing workflows, rather than replacing them entirely.

What started as a relatively simple setup has gradually evolved into something resembling a personal engineering management operating system.

In this post, I'll walk through how I've structured it, how I use it throughout the day, and some of the lessons I've learned along the way.

## A deliberately boring foundation

Despite the AI component, there's nothing particularly sophisticated about the underlying setup.

I use Claude Code from the terminal, with Claude and Vim running alongside one another in tmux. Both are open throughout my working day.

![Claude Code and Vim running alongside one another in tmux, illustrated using fictional data.](/assets/images/engineering-management-operating-system/claude-vim-tmux.png)

*My typical working environment, illustrated using fictional data.*

Everything is stored in Markdown files, version-controlled using local Git repositories. There's no database or additional application to maintain.

I've separated my workspaces into three distinct areas:

- **Leadership** - meeting notes, actions, open questions, stakeholders, initiatives and private people management notes.
- **Organisational context** - shared knowledge about the organisation, its systems, strategy and terminology.
- **Experiments** - technical investigations, learning exercises and hands-on engineering work.

The distinction between the first two is particularly important. Whilst organisational context is useful across my various workspaces, I don't want my 1:1 notes being pulled into a technical investigation.

![Workspace structure: shared user instructions, separate leadership and experiment workspaces, and shared organisational context.](/assets/images/engineering-management-operating-system/workspace-structure.svg)

A user-level `CLAUDE.md` file defines my general preferences and working principles. Each workspace then has its own instructions, with a small subset of shared organisational context imported automatically.

I've deliberately kept this shared context small. More detailed information is retrieved as needed rather than loaded into every conversation.

Claude also has access to a number of integrations, including Slack, Outlook, Confluence, Jira and GitHub. These are read-only by default.

## A day in the life

One of the more useful features of Claude Code is the ability to codify repeatable workflows as skills. I've created a couple of these around the natural bookends of my working day.

### Starting the day

I begin by invoking `/daily-start`.

Claude reviews my calendar, outstanding actions, recent messages and anything I'm waiting on from other people. It identifies commitments that are due or overdue, highlights anything that might require my attention and suggests some priorities for the day.

The priorities are suggestions rather than decisions. That's still my job.

### Capturing and processing

Throughout the day, I keep an `inbox.md` file open in Vim.

It's deliberately lightweight. I'll capture rough meeting notes, questions that occur to me, observations and things I'd like to investigate further.

Ahead of a meeting, I can ask Claude to populate the relevant section of my inbox with useful context, outstanding questions or previous discussions.

When a meeting finishes, I'll simply tell Claude that I've finished with it. It then processes my notes, extracts actions, updates the relevant initiative files and identifies any new organisational knowledge worth capturing.

The original notes are archived verbatim, so I can always go back to the source.

One thing I've learned is that processing notes immediately after a meeting is considerably more useful than doing it at the end of the day. If Claude needs clarification, the conversation is still fresh in my mind.

The biggest benefit, however, became apparent almost immediately.

I no longer needed to remember where or when I'd written something down. I could ask about a previous discussion or an outstanding question and Claude could bring together the relevant information, often from several different files and external sources.

For somebody with a memory like mine, this alone made the experiment worthwhile.

### Wrapping up the day

When I worked at Lonely Planet, we used to share short daily wrap messages on Slack. We worked across multiple time zones and it was a useful way of communicating what we'd accomplished.

I used to curate mine from the various notes I'd taken throughout the day.

I've recreated something similar with a `/daily-wrap` skill.

Claude reconciles my actions, highlights what I've completed and what has slipped, processes any outstanding notes and prepares my inbox for the following day's meetings.

It also commits the changes to Git and backs up the repositories.

There's something quite satisfying about seeing what you've accomplished during a busy day, particularly on days when you've spent most of your time in meetings. It's equally useful to acknowledge what hasn't been completed and ensure it carries forward.

![Daily workflow: morning briefing, capturing notes in Vim, processing with Claude, maintaining context and the evening wrap.](/assets/images/engineering-management-operating-system/daily-workflow.svg)

## Specialist subagents

I wanted to explore whether Claude could also help improve the quality of my thinking, rather than simply help organise it.

There are two specialist subagents that I've found particularly useful: a Staff Engineer and a Critical Reviewer.

Each is defined in a Markdown file within the `.claude/agents/` directory, with its own instructions, permitted tools and boundaries on what information it can access.

To give you a flavour of their instructions, here are simplified versions of the prompts.

**Staff Engineer**

> Approach the problem as an experienced Staff Engineer. Evaluate the technical feasibility, architectural trade-offs and operational implications. Validate assumptions against the available evidence. Your job is to exercise good technical judgement, not to agree with me.

**Critical Reviewer**

> Challenge the position being presented. Identify questionable assumptions, overlooked risks and the strongest arguments against it. Consider what might cause the proposed approach to fail. Be constructive, but don't agree for the sake of agreement.

I invoke them explicitly when I want another perspective on a particular problem. For example, I might ask the Staff Engineer to assess a technical design before asking the Critical Reviewer to challenge my own position on it.

One of the more interesting problems I encountered was how to brief these agents.

If the main Claude session has spent an hour discussing a problem with me and has arrived at a particular conclusion, it's quite easy for that conclusion to influence how it frames the question for another agent.

I now have Claude prepare a neutral brief containing the question, relevant constraints and pointers to supporting evidence. I review this before it's passed to the agent.

![Specialist subagent workflow: a human checks the brief before consulting the Staff Engineer or Critical Reviewer, then reviews the findings and decides what to do next.](/assets/images/engineering-management-operating-system/specialist-subagents.svg)

I've already had instances where the agents disagreed with both my position and the main Claude session, identifying technical details or stakeholder considerations that we'd overlooked.

That's precisely what I wanted from them.

## The limitations of independent review

During one of my earlier experiments, the Critical Reviewer challenged an assumption I'd made about a technical investigation.

Its reasoning appeared sound, and I accepted its conclusion.

It was only when I subsequently asked whether we'd read the comments on the associated Jira ticket that we discovered a link to the investigation's results. Neither the main session nor the reviewer had seen them.

The integration had returned a count of the comments rather than their contents. Both agents had inadvertently treated an absence of evidence as evidence of absence.

I've since updated the agents' instructions and made the relevant tool available to them, but I think there's a broader lesson here.

Two agents independently reasoning over the same incomplete information can arrive at the same incorrect conclusion. Their agreement doesn't necessarily make that conclusion any more reliable.

In this particular instance, it was a human asking a fairly mundane question that exposed the problem.

## Establishing some boundaries

Engineering management inevitably involves handling sensitive information, so I've spent some time establishing boundaries around what Claude and its subagents can access.

In addition to the instructions in the various `CLAUDE.md` files, I use permission rules and hooks to enforce those boundaries.

The distinction between instructions and enforcement is worth understanding. Telling an agent not to read a particular file is different from preventing it from doing so.

I've also established a few general principles:

- External integrations are read-only unless I explicitly authorise a particular action.
- Facts, observations, hypotheses and decisions are distinguished from one another.
- Recorded information should be traceable to its source.
- Original notes are preserved.
- Information is only promoted from experiments into shared organisational context with my approval.

Git has also proven particularly useful. I've encountered a few mechanical errors when Claude has been reorganising files, and having a complete history of those changes makes mistakes relatively inexpensive to correct.

## Compounding context

Whilst Claude is the tool I happen to be using, I think the more valuable asset is the collection of files that it's helping me maintain.

Interestingly, I rarely open most of them directly.

I interact with them primarily through natural language, but they're still ordinary Markdown files. I can read them in Vim, share relevant non-sensitive context with ChatGPT or, in theory, use them with an entirely different agent in the future.

As more information accumulates, subsequent interactions become more useful. A discussion from one day can inform meeting preparation the next. A technical investigation can help validate an assumption made several weeks earlier.

The system isn't simply helping me complete individual tasks. It's helping me build and maintain a usable record of what I've learned.

## Getting started

I wouldn't recommend trying to replicate my entire setup from day one. Much of it emerged organically as I encountered shortcomings in my original approach.

An inbox file, an actions file and a daily wrap skill would be a perfectly reasonable starting point.

I'd recommend being deliberate about where sensitive information lives and keeping a short log of what you change and why. Much of this post came from the log I've maintained whilst experimenting with the setup.

It's still evolving, and I expect it will look somewhat different in a few months' time.

For now, though, I spend considerably less time looking for information and more time doing something useful with it.

For me, that's been the biggest win.

## Appendix: A prompt to get started

If you'd like to experiment with something similar, the following prompt should give you a reasonable starting point. Create an empty directory, launch Claude Code from within it and try this:

```text
I'm an engineering manager and would like to use this workspace as a lightweight personal management system.

My goal is to reduce the cognitive load associated with capturing information, tracking commitments, preparing for meetings and reflecting on my day.

I'd like to use Markdown files and local Git version control rather than introduce additional applications or databases.

Help me establish a simple initial structure with:

- An inbox for unstructured notes, meeting observations, ideas and questions.
- An actions file that distinguishes my commitments from things I'm waiting on from others.
- A file for outstanding questions.
- A directory for archived original notes.
- A CLAUDE.md file that describes how we should work together.

I'd also like two reusable skills:

- /daily-start: Review outstanding actions, upcoming commitments and open questions, and suggest priorities for the day.
- /daily-wrap: Process my inbox, identify completed and outstanding actions, preserve my original notes and prepare for the following day.

Some important working principles:

- Preserve original notes verbatim.
- Don't invent information or commitments.
- Distinguish facts from observations and assumptions.
- Keep sensitive information separate.
- Treat connected external services as read-only unless I explicitly authorise a specific action.
- Keep the setup simple and introduce additional structure only when it becomes necessary.

Ask me a few questions about my role and existing working habits, then propose an initial setup for my review before creating any files.
```

You don't need to configure integrations, shared workspaces or specialist subagents immediately. Start small and allow the setup to evolve around the way you actually work.
