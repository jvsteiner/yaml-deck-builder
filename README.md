# yaml-deck-builder

A skill for building polished PowerPoint decks where content (YAML) is separated from presentation (a custom pptxgenjs JavaScript generator).

## What it does

When you ask Claude to build a deck — pitch deck, investor deck, sales deck, quarterly review, anything you'll iterate on — this skill kicks in and produces:

- A YAML file holding every word, number, and data point in the deck
- A JavaScript generator that reads the YAML and produces the `.pptx`
- A versioning protocol so each round of feedback creates new files without overwriting previous versions

You edit the YAML (or have Claude edit it for you), Claude runs the generator, and 2 seconds later there's a new deck. Five rounds of feedback in the time it takes to manually edit a deck once.

## When it triggers

The skill activates on phrases like "build a deck," "make a pitch deck," "create a presentation," "rebuild the deck," and similar requests for slide-based output that will go through multiple drafts.

Prefer this over the standard `pptx` skill when the deck will evolve.

## Requirements

Claude runs the generator in a Node environment with the following packages installed automatically as needed:

- `pptxgenjs` — the PowerPoint generator
- `js-yaml` — YAML parsing
- `sharp` (optional) — for image preprocessing and icon rendering
- `react`, `react-dom`, `react-icons` (optional) — for the icon pipeline

## Installation

### Codex CLI

From a machine with Git access to this repository, run:

```sh
codex plugin marketplace add jvsteiner/yaml-deck-builder
codex plugin add yaml-deck-builder@yaml-deck-builder
```

Start a new Codex session and select the YAML Deck Builder skill.

### Claude

Open the `.plugin` file in Claude Cowork or Claude Code and confirm install.
