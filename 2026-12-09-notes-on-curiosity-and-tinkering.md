---
layout: post
title: "Why Small Experiments Beat Big Roadmaps"
date: 2026-12-09
categories: [AI, Technology]
description: "Most interesting discoveries start as small, slightly impractical questions rather than grand plans."
tags: [experiments, tools, notes]
---

Most of the best things I've figured out on a computer started with a minor annoyance or an idle *"I wonder what happens if..."* rather than a formal project plan.

When you treat curiosity as a checklist, it turns into homework. When you leave room for small experiments—testing a local model on an odd task, poking at an old emulator configuration, or automating a tedious two-minute chore—you tend to stumble onto ideas you wouldn't have planned for.

## Keeping Friction Low

A personal journal only works if publishing a note takes less effort than writing it. That is the main reason this site is built as plain Markdown files on GitHub Pages:

- **No database to babysit.** Every article is just a text file in `_posts/`.
- **Clean typography by default.** Short observations and longer technical write-ups share the same quiet layout.
- **Automation-ready.** Whether a draft is written by hand or generated from a local script, it lands in the exact same folder.

> "Some things are useful. Some are interesting. Some just make you wonder."

## A Quick Formatting Check

Technical notes often need inline identifiers like `jekyll-feed` or fenced code blocks that remain legible without harsh dark-mode contrast:

```ruby
# Example: inspecting posts in a simple Ruby script
Dir.glob("_posts/*.md").sort.each do |path|
  puts File.basename(path)
end
```

That is enough scaffolding to get started. More notes, experiments, and rabbit holes ahead.
