---
name: why-it-worked
description: Use when the user shares a viral Short, TikTok or Reel and asks why it worked, or wants to make their own version from one of their long videos. Requires the ClipAI MCP.
license: MIT
metadata:
  author: clipai
  version: "0.1"
  requires: clipai-mcp
---

# Why It Worked

## Overview

Explain a clip that performed, in terms the user can copy, then find the same shape in their own footage. A pattern is the repeatable part: the hook type, how fast the point lands, where the payoff sits. The topic is not the pattern.

**Without ClipAI:** no score, no hook type, no search through the user's own video. The advice becomes generic.

## Workflow

1. Score the clip with `analyze_clip_url`. One call per link.
2. Name the pattern in one line: hook type, the first line word for word, what the viewer is promised, and when that promise pays off (in seconds).
3. Check the promise. If the opening promises something, the clip must show it. Note the second it lands and whether the clip ends right after it.
4. If the user has a long video in ClipAI (`list_videos`), run `find_moments` with the hook pattern as the topic, not the original clip's subject. Example: "a specific money number in the first line, then how it happened", not "crypto".
5. Poll `list_clips` until the new clips are scored, then show the best three against the original pattern.

## Output Format

```markdown
# Why "{clip title}" worked

- **Score:** {score} ({band}) · **Hook:** {hook type}
- **First line:** "{verbatim}"
- **Promise:** {what the viewer expects} · **Pays off at:** {seconds}s
- **Copy this:** {the pattern in one sentence}

## Your versions
1. **{clip title}** · {score} · first line: "{verbatim}" · {why it matches, or what is missing}
```

- About 300 words. Plain, short sentences.
- Every number comes from a tool response. Never invent a score or a view count.

## Common Pitfalls

- Do not copy the topic. Copy the shape.
- Do not call a clip viral from the score alone. If the user gave view counts, use them; otherwise say "predicted".
- Do not run `find_moments` more than twice on one video in one conversation: searches are limited.
