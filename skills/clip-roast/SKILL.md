---
name: clip-roast
description: Use when the user wants a blunt read on a batch of their clips, asks which clips to post first, or why their clips get no views. Requires the ClipAI MCP.
license: MIT
metadata:
  author: clipai
  version: "0.1"
  requires: clipai-mcp
---

# Clip Roast

## Overview

An honest ranking of a video's clips: which to post this week, which to fix, which to drop. Kind in tone, blunt in verdict. Posting fewer, better clips beats posting every clip.

## Workflow

1. `list_videos`, then `list_clips(video_id)` for the video the user names (or the latest).
2. Sort by score, then read the top ten reasons, not only the numbers.
3. Put each clip in one bucket: **Post** (strong hook, standalone, ends at the payoff), **Fix** (one change away, run the `hook-check` checks), **Drop** (needs context, no payoff, or repeats a better clip).
4. Name the one habit that costs the most across the batch, such as slow openings or clips that run past the payoff.

## Output Format

```markdown
# Roast: {video title} · {n} clips

**The habit costing you the most:** {one sentence}

## Post ({n})
1. **{title}** · {score} · {why, one line}

## Fix ({n})
1. **{title}** · {score} · {the one change}

## Drop ({n})
- **{title}** · {why}
```

- At most 12 clips listed. About 350 words.
- Never schedule anything. If the user wants to post, hand off with their yes for each clip.
