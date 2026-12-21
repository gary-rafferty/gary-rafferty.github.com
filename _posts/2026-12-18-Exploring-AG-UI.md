---
layout: single
title: Learning AG-UI with a Kanban Board
categories: [ai]
tags: [ai, agents, ag-ui]
---

I recently started a new role, and the first few weeks have been the usual mix of names, systems and acronyms. 
Most of them were familiar in one form or another. AG-UI wasn't, so I wanted to dig into it a little.

I've always found the quickest way to understand something like this is to build a small thing with it. 
So I gave myself an hour, a small Kanban board and a chat sidebar, and set out to see what actually goes over the wire.

## What is AG-UI?

[AG-UI (Agent-User Interaction)](https://docs.ag-ui.com/introduction) is an open protocol for the connection between an AI agent and the 
application a person is actually using. Different agent frameworks stream their output in different ways, and teams building a chat panel or 
copilot often end up writing their own glue to show progress, let the agent do things in the UI, and keep both sides in step. 
AG-UI tries to standardise that.

Before I started, I jotted down what I thought it was. Roughly: the UI publishes a set of capabilities, a bit like an MCP server describes the tools it offers, 
and the model decides which capability to use based on what the user says. If I tell it I've started working on ticket 1, it should 
work out that the right thing to do is move that particular card into the WIP column.

That turned out to be mostly right, with one important difference which I'll come back to.

## The experiment

The setup was deliberately small:

- A React (Next.js) Kanban board with three columns - To Do, In Progress and Done - and six made-up tasks, T1 to T6.
- A Python agent using Pydantic AI, which has AG-UI support built in. The agent itself is about ten lines.
- CopilotKit in the browser, for the chat sidebar and the React hooks.
- An OpenAI model (`gpt-5.4-mini`) doing the thinking.

The agent could use four actions, all defined in the frontend: `moveCard`, `highlightCard`, `filterBoard` and a `deleteCard` that 
needs a human to approve it.

```
Browser                       Next.js API route            Python
Kanban board + chat   --->    CopilotKit runtime   --->    Pydantic AI agent  --->  OpenAI
(tools run here)              (proxy)               <---   (AG-UI events over SSE)
```

I also added a small logger on the Python side that writes every incoming request and every outgoing event to a file. 
It's about 20 lines, and it turned out to be super helpful for debugging.

## A run over HTTP

The core of AG-UI is simpler than I expected. In the setup I was using, the frontend sends one HTTP POST per "run". The body contains the conversation so far, 
the tools the frontend is offering, and any state or context it wants to share. The agent replies with a stream of typed events 
over Server-Sent Events (SSE). AG-UI defines the events and the data exchanged, rather than tying the protocol to a particular transport.

Before involving the browser at all, I sent a request to the agent with curl, using my own example from earlier (abridged here):

```
{
  "threadId": "t-curl", "runId": "r-1",
  "messages": [{ "role": "user", "content": "I have started working on T2" }],
  "tools": [{ "name": "moveCard",
              "description": "Move a card to another column.",
              "parameters": { ...JSON Schema for id and to... } }]
}
```

Here's what came back, trimmed down, with the tool arguments shown as a single JSON object:

```
RUN_STARTED
TEXT_MESSAGE_START / END
TOOL_CALL_START    moveCard
TOOL_CALL_ARGS     {"id":"T2","to":"in_progress"}
TOOL_CALL_END
RUN_FINISHED
```

Two things stood out.

First, the model picked `in_progress` without being told which column "started working on" meant. My original assumption held up.

Second, the run finishes straight after `TOOL_CALL_END`. The agent doesn't move the card, and it doesn't wait for anyone else to. 
It asks for the tool to be called, then hands control back. The browser runs `moveCard` and starts a new run with the result. 
In Chrome's network tab, a single frontend tool call and the agent's subsequent reply showed up as two POSTs - one to request the tool, and one to deliver the result.

This is where my MCP comparison started to break down. The format of the tools is very similar (a name, a description and a JSON Schema), but the 
two protocols address different boundaries. MCP connects an agent to external tools and data. AG-UI connects an agent to the application that the user is interacting with. 
In my setup, the browser sends its tool definitions with each run, and the Python agent has no tools of its own at all. The two protocols are complementary - an agent could use MCP to fetch tickets from Jira and AG-UI to interact with a board displaying them.

## Hands, but no eyes

With the tools wired up in the browser, I tried typing "I've started work on the API quickstart". That's T1. The agent moved T2 to In Progress and 
told me, quite confidently, "Started work on T2."  

DAFUQ?  

The log explained it straight away. Every run had arrived with this:

```
>> tools:   ['highlightCard', 'filterBoard', 'moveCard']
>> state:   {}
>> context: []
```

The agent had never seen the board. It knew a `moveCard` tool existed and that ids looked like "T3", but it had no idea what any of the cards were. 
So it guessed. And because T2 does exist, the tool did exactly what it was asked and reported success. Simple parameter validation wouldn't have 
caught that.

Put simply, I'd given the agent hands but no eyes. When I used the ticket numbers myself it worked fine, because I was supplying the 
information it was missing.

My first attempt at fixing this was a CopilotKit hook that sends the current board along with each run, in AG-UI's `context` field:

```
useAgentContext({
  description: "Current Kanban board",
  value: { tasks, highlightedId, filter },
});
```

## "Supports AG-UI" isn't binary

Except that didn't fix it, at least not on its own.

The board was now arriving at the Python server - I could see it in the log - but the model still wasn't using it. After some digging in the installed 
package, it turned out that the Pydantic AI version I was using (2.83) reads the `tools`, `state` and `forwardedProps` fields from the request, 
but never `context`. The protocol carried the data, and the framework quietly dropped it before it reached the model.

The workaround was two lines on the Python side, turning the context into extra instructions:

```
ctx = "\n\n".join(f"{c['description']}:\n{c['value']}" for c in body.get("context", []))
response = await AGUIAdapter.dispatch_request(request, agent=agent, instructions=ctx or None)
```

After that, "the API quickstart" went to T1, and questions like "what's in progress?" got the right answer.

## Fresh state isn't trusted state

The next test was the one I was most curious about. Does the agent notice when *I* change the board?

I moved a card to Done myself using the arrow buttons, didn't mention it in the chat, and asked what had been completed. 
The answer left out the card I'd just moved.

My first thought was that the browser hadn't sent the update. It had. The log showed the new board on that run, with the card marked as done. 
The conversation history appeared to be the problem. It already contained the agent's own earlier answer to the same question - twice. 
Given fresh data on one side and its own previous answer on the other, the model went with the history.

One sentence in the agent's instructions helped:

> The user can also change the board directly, so the board shown in your instructions is the current truth: always answer from it, even if it contradicts earlier messages in this conversation.

I replayed the same situation with curl and got the right answer. 

This isn't an AG-UI problem as such. The protocol did its job. But it's the kind of thing you might encounter when building on AG-UI, and nothing in the protocol makes the model prioritise new state over old chat. A prompt helped in this case, but it doesn't guarantee correct behaviour.
It's also worth noting that in my implementation, this awareness is pull rather than push - the agent only finds out about a change when the next run starts. Nothing tells it in between. 
AG-UI does support shared state, including snapshots and JSON Patch deltas, which I didn't get to in the hour.

The screenshot below is from after both fixes. I described a card instead of naming it, the agent found T2, checked with me, then moved and highlighted it.

![moving a card from the chat](/assets/images/agui/kanban-move.png)

## Asking permission

The last piece was a destructive action. CopilotKit has a `useHumanInTheLoop` hook which works like the other tools, except that instead of running code it renders a card in the chat and 
waits for you to click something. Whatever you click becomes the tool result sent back to the agent.

![approving a delete](/assets/images/agui/kanban-confirm-delete.png)

It worked well, and the log answered the question I had about it. Nothing is held open while the approval card sits there. 
The run that asked for `deleteCard` finished, and I clicked Delete a few seconds later, and a brand new run started, carrying "User APPROVED. T5 deleted." As far as the protocol is concerned, `deleteCard` is just another frontend tool call. The approval flow is implemented by the application, not by a special approval event in this example.

Two things are worth calling out.

The first time I tried it, I was asked twice. My tool description said "The user must approve before it happens", so the model asked for confirmation in the chat first, and only called the tool after I said yes, at which point the approval card asked again. On a later attempt (the screenshot above) it went straight to the card. Tool descriptions are prompts, and describing the safety net made the model add one of its own - some of the time.

The second is more important. The approval lives entirely in the frontend. That's fine for removing a card from a demo board, but for anything genuinely destructive on a server, the backend still needs to check authorisation and enforce any required approval before performing the action, rather than trust that someone clicked a button. A confirmation dialog is good UX. It isn't a security control.

NB: AG-UI does have a protocol-level way for an agent to pause and wait for input (an "interrupt" when the run finishes, which the 
client resumes later). I didn't try it, but it's probably worth looking into.

## Who does what

One of my goals was to understand where AG-UI stops and the other libraries start. This is how it looked by the end:

| | Responsible for |
|---|---|
| AG-UI | The protocol: typed events, fields for tools, context and state, and the lifecycle of a run |
| CopilotKit | The chat UI, the React hooks, running tool handlers in the browser and starting the follow-up run (the second POST in this setup) |
| Pydantic AI | Turning the request into a model call, and the model's answer back into AG-UI events |
| The app | The board, the tool handlers, what to share with the agent, and the prompt wording that turned out to matter more than I expected |

## Closing thoughts

AG-UI itself is plain,... in a nice way. In my setup it was just HTTP, JSON and a stream of events, and I could use curl to act as a client and get motoring.

I went into this thinking that AG-UI was primarily a mechanism for exposing frontend capabilities to an agent. That turned out to be only part of the picture.

What I hadn't appreciated was how much care is required around context, state and application behaviour. Giving an agent the ability to do something is fairly straightforward. Giving it enough information to do the right thing, at the right time, is a more interesting problem.

There's plenty I didn't get to - shared state, protocol-level interrupts, and whether a bigger model behaves differently. Maybe that's part two.
