---
layout: essay
title: "Fully Tailored ADE — the why"
subtitle: "Why I’m building my own ADE despite vendor offerings and an abundance of open-source alternatives"
date: 2026-12-27
status: draft
---

<details class="ai-disclosure">
  <summary>AI disclaimer</summary>
  <p>I used AI to help develop and edit this post. I checked every generated sentence; the experiences and opinions are my own.</p>
</details>

Agents make coding almost instant, making human attention and cognitive capacity scarce resources. The environment we use to drive agents should help us make the best use of those resources. But today’s ADE landscape has several shortcomings:

- Off-the-shelf ADEs target broad needs, creating daily quality-of-life friction for individual preferences.
- Existing ADEs rely on batch-like chat turns and mostly textual output, leaving me disengaged and overwhelmed.
- Open-source alternatives are feature bloated and introduce security risks.
- The ADEs I examined organize work around individual GitHub projects, while my assignments often span multiple subsystems of a SaaS product.
- In an enterprise setting, security and procurement requirements prevent you from using just any ADE.

With a reasonable investment of time and AI tokens, the same agents that make coding fast can help you build your own ADE—one shaped around how you think, how you manage your work, and the constraints you operate under.

Ultimately, fluent work with agents requires owning the UX, so you can tailor it as much as you need. In this post, I’ll share the main friction points I encountered while working with agents.

## Organizing agent work around tasks

**Context.** Working on a task for me is never a continuous AI agent session interaction. It is talking to product manager, consulting peers, getting PR review. So the agent interaction is scattered over time. But the task state is more than agent session and worktree state - it is all intermediary agent artifacts, decisions, open items, planned follow-ups and previous vendor sessions.

**Friction.** The ADEs I examined have no native way to group sessions and the rest of a task’s context into a unit of work; at best, they group sessions by GitHub project. This gets even harder when a task spans multiple repositories, since these ADEs are oriented around work in a single repository.

<details class="folded-note">
  <summary>Workarounds: branching, worktrees</summary>
  <p>Classic approaches to managing project checkouts don’t fit working with agents well when I need to return to the same task repeatedly.</p>
  <p>With one shared checkout per project, sessions for different tasks run in the same directory. Their notes and other artifacts can get mixed together, and it becomes difficult to find the sessions that belong to a particular task. Branches help separate code changes, but they don’t by themselves group sessions or give each task’s paperwork a home.</p>
  <p>Per-session worktrees give each agent an isolated checkout. But when a task continues in another session, it can get another worktree, leaving the task’s context scattered across temporary directories. There is no persistent, visible place where I can return to the task and find its sessions and artifacts together.</p>
</details>

## Switching between sessions with less distraction

**Context.** I typically have four or five agent sessions in progress. When an agent is busy or a task is waiting for something external, I want to switch to the highest-priority session that needs my input.

**Friction.** A constantly visible session list breaks my focus: every status update raises the question of whether I should switch. Hiding the list helps me concentrate, but when I’m ready to switch, I face a long list of sessions without information that helps me choose.

<details class="folded-note">
  <summary>Workaround: pinning sessions</summary>
  <p>I tried using the pinned section to keep the most relevant sessions close. But maintaining it was manual work, and it still showed sessions whose agents were busy or whose tasks were waiting. Those sessions stayed in sight even when I wanted to choose one that needed my input.</p>
</details>

## Staying focused on a Slack thread

**Context.** Slack is my main communication channel at work. When I’m working on a task with an agent, I want to read one or more related Slack threads without leaving the task context.

**Friction.** The Slack web client, even when opened in an embedded browser, surrounds each thread with the channel and a sidebar full of activity badges. Those signals pull my attention toward other conversations when I only need the ones relevant to the task.

## Making agent responses engaging

**Context.** Technical work often involves structures, relationships, and flows that are easier to grasp visually.

**Friction.** Agents usually explain them in long Markdown responses. These often leave out details I need while including many that are redundant. Reading through the text is inefficient and doesn’t engage my mind as much as a visual explanation. Sometimes a picture really is worth a thousand words.

**Acceptable solution.** I can guide an agent to respond with a visual HTML flyer, or ask for one when I need it. I use annotation mode as a makeshift way to follow up on individual parts.

**Futuristic solution.** What if I could interact with the visual itself, and its content expanded and evolved dynamically throughout the interaction, with an agent behind it?

## Working through long agent turn outputs

**Context.** Agent turn outputs can be long. As I read through one, I often have several follow-up questions or points to discuss.

**Friction.** In a chat, the original output scrolls away as soon as I start discussing the first point. That makes it harder to keep the output in view and track which parts I’ve already addressed.

## Keeping track of the context stack

**Context.** As I work with an agent, a task gradually breaks into smaller pieces. I may dive into a question or aspect, then into another within it, while each parent goal waits for me to return. That creates a stack of contexts: what I was working on at each level and where I left off.

**Friction.** The chat is linear, so the context stack stays implicit. When I return from a deeper topic, I have to search through the conversation to recover the parent goal and where I left off, with no way to collapse the completed sub-goal conversation chunk.

## Capturing the next point

**Context.** While discussing a point with an agent, I often think of another point I want to address later.

**Friction.** There is no quick place to write it down and keep it visible. I used the composer as a scratchpad, but I also needed it for follow-up messages about the current point.

## Continuing work in a new session

**Context.** I sometimes need a fresh session before the task is finished: either the current session is running out of context, or I want to sanitize the context rather than rely on arbitrary compaction.

**Friction.** I used a handoff skill to carry the work’s context forward, but switching sessions still meant manually carrying over the IDE state, linking the new session to the work item, and keeping track of its connection to the previous session.

## Connecting agent sessions to the work list

**Context.** I keep a work list with priority buckets to track what needs my attention.

**Friction.** Even if my work list is a file that agents can read and update, the ADE has no way to visually connect its items and priorities to agent sessions. I have to use session naming conventions and manually arrange the session list to replicate the work list.

## Keeping the interface focused

**Context.** When I’m focused on a session, I want to give my attention to the work at hand.

**Friction.** Persistent titles, tabs, and controls remain visible even when I don’t need them. A session title tells me what I already know; a tab bar makes me wonder what else I have open and whether I meant to return to it. Each extra element competes for my attention.

