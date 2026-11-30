# Congo Wire

Make an app's front end actually work, in the user's own project with their
own accounts. Keep the app's design as it is. This works on any app, from the
Congo Library or not.

Fit the process to the job. Wiring one form or one service can go from a few
questions straight to building and testing it. The spec and tickets are for
wiring a whole app, or work that will run across several chats.

## Process

### 1. Explore

Go through the whole project before you change or ask anything. Congo
templates don't come with a map of their features; the code is the map.

### 2. Interview

Interview the user until you both understand what should work. Walk down the
decision tree, settling the decisions others depend on first. If the project
can answer something, look it up; the decisions are the user's.

Ask up to three questions at a time. Put your recommended answer first, give
a few real alternatives, and let the user answer in their own words. Keep a
running list of what's decided so you never ask twice. Don't build anything
until you both agree.

### 3. Write the spec

Write the spec at `.scratch/<feature-slug>/spec.md` using the template below.
Leave out file paths and code snippets; they go stale fast.

### 4. Break it into tickets

Break the spec into tickets. Each ticket makes one thing work end to end,
through every layer it needs, and can be checked on its own. Each is small
enough for one fresh chat. Give each ticket the tickets that must be done
before it can start.

Write one file per ticket at `.scratch/<feature-slug>/issues/<NN>-<slug>.md`,
numbered from `01` with blockers first, using the ticket template below.

Show the user the spec and the ticket list together, and wait for their OK
before you change any code.

### 5. Build

Work the next open ticket whose blockers are all done. Set its status to
`in-progress` when you start and `done` when it's finished, and tick its
boxes. The spec and tickets are the tracker: when a chat runs out, the next
one reads them and carries on.

Test first where it makes sense, run the tests often and the full set at the
end, review the work, and commit after each ticket. A ticket is done when
you've used what it built and it worked, not when the code builds.

Research only public sources: the original product's help pages and each
service's own documentation, never the original company's private systems.
The user signs up for services and adds keys themselves. Keys never go in
the code; on a Congo computer, they go in Secrets.

If the app needs a screen it doesn't have, find one in the Congo Library
under [the Congo skill](../SKILL.md).

<spec-template>

## Context

What the app is today: what's real and what's only for show.

## Problem Statement

The problem the user is facing, from the user's perspective.

## Solution

The solution, from the user's perspective.

## User Stories

A long, numbered list covering everything the app should do. Each one in the
format:

1. As an <actor>, I want a <feature>, so that <benefit>

## Implementation Decisions

The decisions made about how it will work.

## Critical Touchpoints

The parts of the app and the outside services this touches.

## Testing Decisions

How you'll check it works, and what done looks like for the user.

## Risks

Anything heavy, slow or costly, said up front.

## Out of Scope

What this spec doesn't cover.

## Further Notes

Anything else worth knowing.

</spec-template>

<ticket-template>

# <NN> - <Ticket title>

**What to build:** what this ticket makes work end to end, from the user's
perspective.

**Blocked by:** the tickets that must be done first, or "None".

**Status:** ready

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</ticket-template>
