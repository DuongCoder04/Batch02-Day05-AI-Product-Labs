# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This repository is a Day 05 / Day 06 AI Product lab workspace for the Yumi food-ordering concept. The repo is primarily documentation and planning material rather than an application codebase.

The core narrative is:
- Day 05: find a real problem, collect evidence, narrow scope, and write a thin spec
- Day 06: build a small prototype from that spec

The main product theme is Yumi, a conversational ordering assistant for food delivery.

## Important docs

- `README.md` — entry point for the lab structure and how the Day 06 submission folders are organized.
- `Spec.md` — product spec for Yumi: problem statement, solution, AI architecture, roadmap, and metrics.
- `Core.md` — deeper technical design for the AI layer: system prompt, intent classification, tool calling, recommendation, memory, and conversation flow.
- `Plan.md` — condensed lab plan with the intended MVP scope, team split, API contract, and timeline.
- `Idea.md` — higher-level product framing and rationale for Yumi.
- `01-invidual-workshop/app-teardown.md` — individual workshop artifact for the app teardown exercise.
- `02-group-spec/` — templates and artifacts for the group spec workflow.

## Working shape of the repo

- This repo currently contains markdown artifacts only; there is no application source tree to build or run.
- Most changes will be edits to product/spec documents, templates, or submission artifacts.
- When updating the spec, keep `Spec.md`, `Core.md`, and `Plan.md` aligned because they describe overlapping parts of the same product and lab plan.
- `README.md` is the canonical reference for the Day 05/Day 06 folder structure and should stay consistent with any submission layout changes.

## Common commands

There are no project-specific build, lint, or test commands in this repository because it is documentation-focused.

Useful local checks:
- `git status` — inspect changed files
- `git diff` — review edits before handing off
- `find . -maxdepth 2 -type f | sort` — inspect repository contents quickly

If a future implementation adds code, document the exact build/test/lint commands here.

## Content guidance

- Keep the Day 05 / Day 06 flow consistent across docs.
- Preserve the Yumi terminology unless the underlying product direction changes.
- Treat the API contract and scope statements in `Plan.md` as the narrow MVP reference for the lab exercise.
- When editing the spec, prefer tightening the existing narrative over adding new unrelated product ideas.
