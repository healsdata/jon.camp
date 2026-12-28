---
title: "My Current Agentic Coding Process"
date: 2026-04-26T09:00:00-05:00
lastmod: 2026-12-27T20:47:09-05:00
author: Jon
layout: post
slug: my-agentic-coding-tools
tags:
  - agentic coding
summary: "This is my current process for building software with Claude Code as my daily driver."
---

This is my current process for building software with Claude Code as my daily driver.

## Ideate and Research

A lot has been written about how the job of software developers has changed from writing the code to planning what to write. I'd argue that, while that's true, the most effective developers have always done that. There's so much to be said about picking the right thing to build, and the right way to build it, to meet the current needs of the user, business and system. Agentic coding didn't invent that -- it simply made it the default, even for engineers who didn't previously engage in anything outside of picking up a ticket and crunching out some code.

### High-Level Planning 

[Claude Desktop](https://claude.ai)

I don't think there's a huge difference between doing this in Claude Code and Claude Desktop, but I've picked up the habit of using Claude Desktop to research new topics, pore through Slack and Notion, and ultimately write tech specs and RFCs. 

I have a project for each team I work with, as well as specific ones for multi-team projects. This allows me to stash documents and other context related to the project.

Usually I'll also use the same project and/or session to generate tickets in Linear or Jira when it's time to put pen to paper.

### Kicking off a Ticket

[superpowers](https://github.com/obra/superpowers)

For most tickets, I start with either `brainstorming` or `systematic-debugging` depending on whether it's a feature or a bug. In both cases, the skill directs the agent to dig into the code base and the [Datadog MCP](https://docs.datadoghq.com/mcp_server/) for starting information. If there are Notion pages or Slack threads mentioned in the ticket, it will also pull those.

Either way, it will present a summary of the task to be accomplished and then step through a series of questions to clarify the approach. It will usually offer a recommendation on which path to take, but this is a step where paying attention and considering each answer becomes crucial. This is where the model may become lazy, overemphasize a factor that's not important, etc.

If the change isn't small, the skill will create a spec document for review.

### Pressure Test the Spec

[grill-me](https://github.com/mattpocock/skills)

> They help you align with the agent before you get started, and think deeply about the change you're making. Use them every time you want to make a change.
>
> -- Matt Pocock

In a separate session, I run this skill against the spec superpowers created. It does another pass at examining the code and supporting documents, then goes through an interview. It presses on the weaker parts of the spec, catches issues the first didn't, and also gives me another chance to scrutinize the details.

### Read the Spec

Once both sessions are done with the spec, it's time to read it. The way superpowers works, you can hand edit the spec and it will pick up the changes before working on implementation.


## Implementation

### TDD

[superpowers](https://github.com/obra/superpowers)

The superpowers skill bundle has multiple skills included for implementation, but my favorite among them is the TDD skill. It ends up running a bit slower than just having Claude Code go to town, but it actually writes a test, checks that it fails, writes the code that makes it pass, and then runs the test again.

I've gotten annoyed sometimes that it takes longer than one might expect, but in my experience, it results in better code. One of my most common findings on others' pull requests is tests that don't fail if you comment out the code under test, so I've put more emphasis on the TDD skill.

When the implementation is done, superpowers opens a draft PR.

### Refactor

[code-simplifier](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md) is a lightweight refactoring skill that does a solid job of finding
dead code, duplicate code, etc. I've used it less since noticing a handful of times it caused breaking changes and the agent didn't run the tests after refactoring.

I have a thought to tell it to refactor either the tests or the code, but never both in the same pass. I haven't tried that yet.

### Automated Review

I've tried many code review tools and I find the most effective is the [Code Review Plugin](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-review/README.md). (I've even used my past review findings vs. those from my company's PR review bots to create evals, and still couldn't make a version that performed better.)

I always run this in a new session. It could be made up, but I like the idea of a context-free review instead of using the existing context.

The code review plugin launches five subagents with different prompts to find potential issues in the PR. It then reviews the findings to verify they're accurate and to assign them a score. It defaults to only
posting comments with a score of 80+, but I've found that skips too many noteworthy findings. I will typically prompt it to send all the issues that scored 50+ directly to the implementation session. From this point, the two sessions message each other, making fixes and re-reviewing.

### Manual Review

Similar to when I managed engineers or led a team, I sit down to review both the PR and the functionality of the code. I still find Claude Code is pretty shaky at creating a fully functional, fully refined feature.
So this often looks like me finding a bug or UX oddity, asking Claude to fix it, and then repeating that until I'm happy with everything. 

Once I'm satisfied, I mark the PR as ready for review and share it with the team. 


## Upkeep

### debrief

I have a custom `debrief` skill based on the article [How to get dangerously good with AI agents (Claude, Grok Bot, Gemini etc)](https://archive.superhuman.ai/2128546860163879229). I know there are existing skills that accomplish the same thing, but a former co-worker told me he had a lot of luck just telling Claude to "set up the brain" from that article, so I had Claude build mine the same way.

> Before you finish, update the brain. What did you learn about me, this project or this person that you'd want to know next time? Add it to the right file with today's date. If something in there is now wrong, fix it and say what changed.
>
> -- Greg Isenberg

My skill goes through my sessions for places I've had to steer the agent, and through my PRs for feedback I've received. In both cases, it will suggest a change to my collection of memories and instructions to avoid similar issues in the future. I set it up to have a "hold" option that doesn't change anything but saves the finding in case it happens again.

### chezmoi

I use [chezmoi](https://www.chezmoi.io) to manage my dotfiles as well as my Claude files. The Claude files include my CLAUDE.md, user settings, and memory files. This lets me transfer them to any new computer I get at work, as well as share them with my co-workers so they can crib from my tools. 


## TL;DR

* [Claude Desktop](https://claude.ai)
* [superpowers](https://github.com/obra/superpowers)
* [Datadog MCP](https://docs.datadoghq.com/mcp_server/)
* [grill-me](https://github.com/mattpocock/skills)
* [code-simplifier](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md) 
* [Code Review Plugin](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-review/README.md)
* [chezmoi](https://www.chezmoi.io)


## Things I've Stopped Using

### Awesome Claude Code Subagents

When I first wrote about using [domain-specific subagents](https://github.com/VoltAgent/awesome-claude-code-subagents), I mentioned I honestly didn't know how much more 
effective they were than running a generic subagent with the same model and prompt. Over time, I found the results of
the generic subagents were on par with those from the specialized agents.

### JetBrains MCP

I still have this installed and configured because it was supposed to save tokens over grep, but the agents stopped reaching for it. Additionally, I have my IDE open less and less these days. It doesn't make sense to keep it open just so Claude Code can use its index when it'll default to grep anyway.
