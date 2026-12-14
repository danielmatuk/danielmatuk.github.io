---
# ==============================================================================
# Reusable Article Template - AI Explore
# ==============================================================================
# Filename convention: _posts/YYYY-MM-DD-article-title.md
# Compatible with manual authoring and automated Posting App workflows.
# ==============================================================================
layout: post
title: "Article Title"
date: 2026-12-09 09:00:00 -0500
# Optional: include last_modified_at when substantially updating an article
# last_modified_at: 2026-12-15 09:00:00 -0500
description: "Clear 140-160 character SEO summary used for search snippets and article listings."
categories:
  - AI
  - Technology
tags:
  - experiments
  - notes
author: "Daniel Matuk"

# Optional featured image (supports both nested object and flat string syntax):
# image:
#   path: /assets/images/posts/your-slug/hero.jpg
#   alt: "Concise descriptive alt text"
#   caption: "Optional caption shown below the image."
---

Opening paragraph. State what caught your attention, what you were trying to figure out, or the observation that prompted this note.

## Section Heading

Develop the idea, experiment, or technical walkthrough here. Keep paragraphs focused and readable.

- First observation or step
- Second observation or step
- Third observation or step

> Use a blockquote for a short takeaway, quote, or side note worth highlighting.

When adding inline images inside an article, use `relative_url`:

```markdown
![Descriptive alt text]({{ '/assets/images/posts/your-slug/inline-1.jpg' | relative_url }})
```

Closing thought or what you'd like to explore next.
