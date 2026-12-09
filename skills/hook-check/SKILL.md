---
name: hook-check
description: Use before the user posts a clip, or when they ask if a clip's opening is strong enough, why a clip flopped, or how to fix its first seconds. Requires the ClipAI MCP.
license: MIT
metadata:
  author: clipai
  version: "0.1"
  requires: clipai-mcp
---

# Hook Check

## Overview

A pass or fix verdict on the first seconds of a clip, before it goes out. A feed autoplays the opening before anyone reads the caption, so the opening carries the clip.

## Workflow

1. Get the clip: `get_clip(clip_id)` for one of theirs, or `analyze_clip_url(url)` for a posted one.
2. Check five things, each pass or fix:
   - **Opens mid-action.** No greeting, no "so basically", no setup that needs earlier context.
   - **Unpredictable first line.** If a viewer could guess where it goes, it fails.
   - **Promise kept.** What the first line or on-screen title promises is shown in the clip.
   - **No long talking without a change.** If you can watch the clip or the user describes it, flag any stretch over about 10 seconds with no cut, zoom or new visual. Otherwise mark it "not checked".
   - **Ends at the payoff.** Anything after the payoff is a reason to scroll away before the loop.
3. For each fix, give the exact change: a new start time, a new end time, or a first line taken word for word from later in the clip.
4. Suggest a caption title under 50 characters that matches the promise. Never one the clip cannot back up.

## Output Format

```markdown
# Hook check: "{clip title}" · {score}

| Check | Verdict | Fix |
|---|---|---|
| Opens mid-action | ✅ / ❌ | {exact change} |
| Unpredictable first line | ✅ / ❌ | |
| Promise kept | ✅ / ❌ | |
| No long talking | ✅ / ❌ / not checked | |
| Ends at payoff | ✅ / ❌ | |

- **Post it?** {yes / fix first}
- **Caption title:** "{under 50 characters}"
```

## Common Pitfalls

- Do not rewrite what the speaker said. Trim or reorder only.
- Do not judge the topic. A dull topic with a sharp opening beats the reverse.
