---
layout: single
title: "Reading Notes: Thinking in Systems in the Age of AI"
categories: [reading]
tags: [reading, systems-thinking, ai, agents]
---

I recently decided to revisit Donella Meadows' *Thinking in Systems: A Primer*. Published in 2008, it's a book approaching twenty years of age.

Much of my learning has been focused on AI and, more specifically, agentic systems. In rereading this book, what's struck me is how relevant many of its lessons remain when applied to technology that didn't exist when it was written.

Perhaps what interests me most is not what has changed in the intervening years, but what hasn't.

![My copy of Thinking in Systems: A Primer by Donella Meadows](/assets/images/thinking-in-systems/book-cover.jpeg){: .align-center width="260" style="width: 260px; max-width: 100%; height: auto;"}

## Understanding the whole

The opening pages recount the ancient parable of the blind men and the elephant. Each man encounters a different part of the elephant and forms an understanding of what it is. None, however, understands the elephant as a whole.

Meadows summarises the lesson nicely:

> The behavior of a system cannot be known just by knowing the elements of which the system is made.

This got me thinking about how we evaluate agentic systems. We might independently evaluate our models, prompts, tools and agents, but understanding the capabilities of each doesn't necessarily mean we understand the behaviour of the system they collectively form.

An agent and its tools might work well in isolation, but if the agent has an incomplete or outdated view of the system it's operating in, it may still make the wrong decision. Evaluating the interactions and information flows between components is just as important as evaluating the components themselves.

## Feedback loops

Meadows introduces two fundamental types of feedback loop: balancing and reinforcing.

### Balancing feedback loops

A balancing feedback loop counteracts deviation from a desired state.

I've been thinking about the use of agents in code reviews. An agent identifies defects in a piece of code, corrective changes are made, and the code is evaluated again.

![Balancing loop: unresolved defects increase review findings and corrective changes, which reduce unresolved defects.](/assets/images/thinking-in-systems/balancing-loop.svg)

The intention is to progressively reduce the gap between the actual and desired quality of the code.

Of course, the effectiveness of this loop depends on the review agent's ability to detect defects and the correctness of the subsequent changes.

### Reinforcing feedback loops

A reinforcing feedback loop amplifies change.

I use Claude Code as part of my day-to-day engineering management workflow, helping me manage notes, actions and organisational context (I promise to write a separate blog post about my setup!).

The more I use it, the more context I accumulate. As that context grows, subsequent interactions become more relevant and useful, which in turn encourages me to use it more frequently.

![Reinforcing loop: Claude usage builds context, improving assistance and perceived value, encouraging further usage.](/assets/images/thinking-in-systems/reinforcing-loop.svg)

I've come to think of this as *compounding context*.

It's worth remembering that reinforcing loops aren't inherently beneficial. An agent that accumulates and reinforces incorrect assumptions could exhibit much the same pattern.

## Stocks and flows

A stock is something that accumulates over time. Flows determine the rate at which it increases or decreases.

Consider the adoption of AI-assisted software development. If agents allow us to significantly increase the rate at which pull requests are created, what happens to the stock of outstanding pull requests if our ability to review and close them doesn't increase accordingly?

![Illustrative stock and flow: 20 new pull requests per day enter the backlog and 15 are closed, leaving five additional open PRs per day.](/assets/images/thinking-in-systems/stocks-and-flows.svg)

In this example, we're adding five pull requests to our backlog every day.

We've improved the performance of one component of the system, but have potentially just moved our bottleneck elsewhere.

I think this is an important consideration as we explore increasingly autonomous software delivery. We should be interested in the throughput of the system as a whole, not simply the rate at which we can generate code.

## Feedback and delays

Another interesting observation Meadows makes is that information delivered through a feedback loop can only influence future behaviour. Delays in a balancing loop can also cause oscillation.

Imagine we're tuning an AI code review agent. We discover that it has missed some defects, so we make its review criteria more stringent. Before we've had time to gather reliable feedback on those changes, more defects are reported from earlier reviews and we tighten the criteria again.

Eventually, we find that it's producing too many false positives. We relax the criteria, perhaps too far, and the cycle starts again.

![Illustrative oscillation in AI review strictness around a desired operating point, due to delayed feedback and repeated corrections.](/assets/images/thinking-in-systems/delayed-feedback.svg)

There's another dimension to this. AI-generated code might pass reviews and automated tests, but some defects only become apparent after deployment. By the time we learn about those defects, many more changes may have been shipped using the same approach.

As we increase the rate at which we produce software, it's worth considering whether our feedback loops are keeping pace.

## Closing thoughts

None of these concepts are specific to artificial intelligence, which is precisely what makes revisiting this book so interesting.

We're building systems with increasingly capable and autonomous components, yet many of the challenges we encounter remain familiar: incomplete information, local optimisation, unintended consequences and delayed feedback.

As the components of our systems become more intelligent, perhaps our ability to understand the behaviour of the system as a whole becomes even more important.
