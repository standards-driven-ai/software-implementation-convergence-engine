---
backlog_item_uuid: f8f0c212-1d39-4867-910b-bd04ce5fed70
backlog_item_slug: trials-of-model-arrangements
title: "Trials of model arrangements for implementing a design"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [idea]
discovered_on: 2026-12-01
discovered_by: "Planning the first implementations, 2026-12-01"
trigger: "This engine first implements a ratified design"
concerns: [efficiency]
related_records:
  - {record_kind: decision, record_uuid: 94329dfa-3ab7-4a57-b910-0a9d0abb3c99, record_title: "What this engine produces and takes in"}
---

# Trials of model arrangements for implementing a design

## What

Run trials of how models are arranged to implement a design, across several cases. Category: idea. The questions to answer:

- Are results cheaper and faster when one Opus agent does everything?
- Is it better for one Opus agent to diff the design versions into an action plan and fan it out to Opus workers, or to Sonnet and Haiku workers?
- Does Opus cost more per token but use fewer tokens?
- Do many subagents with small tasks cost more overall, paying full price for the same base context, than a few agents reusing prompt caching?
- Can agents reusing prompt caching use guided compaction after each task, dropping context relevant only to that task, so the base context stays cached without paying for the turns between?

## Why It Matters

The bar is convergent results that meet the design. The arrangement that meets it at the lowest cost and time is unknown, and the answer may differ by case.

## Context to Resume

- This is not settled before launch. A series of trials is run, across several cases, since cases may not all be handled alike.
- Experiment runners use Opus by default, a smaller model only when confident it can do the task (the standing rule for considerations, 2026-12-03).

## Intended Shape

A trial plan with several cases, each run under each arrangement, comparing convergence, cost (fresh and cached tokens) and time; the findings recorded as a Decision on how this engine arranges models.
