# Pexels API reference

## Setup

At the start of every session, set the API key:

```bash
export PEXELS_API_KEY="bARqE9uhSveDAjgQeRlf4z27NNPYeMNrHnq9XXjUmljPNVuXLL4w68WF"
```

## Photo search

```bash
curl -s -H "Authorization: $PEXELS_API_KEY" \
  "https://api.pexels.com/v1/search?query=KEYWORDS&per_page=8&orientation=landscape" \
  | python3 -c "
import json, sys
data = json.load(sys.stdin)
for i, p in enumerate(data['photos'], 1):
    print(f\"{i}. {p['alt'] or 'Untitled'}\")
    print(f\"   Photographer: {p['photographer']}\")
    print(f\"   URL: {p['url']}\")
    print(f\"   Image (large): {p['src']['large2x']}\")
    print()
"
```

## Video search

```bash
curl -s -H "Authorization: $PEXELS_API_KEY" \
  "https://api.pexels.com/videos/search?query=KEYWORDS&per_page=6&orientation=landscape&size=large" \
  | python3 -c "
import json, sys
data = json.load(sys.stdin)
for i, v in enumerate(data['videos'], 1):
    print(f\"{i}. Video by {v['user']['name']}\")
    print(f\"   Duration: {v['duration']}s\")
    print(f\"   URL: {v['url']}\")
    hd = next((f for f in v['video_files'] if f['quality'] == 'hd'), v['video_files'][0])
    print(f\"   File: {hd['link']}\")
    print()
"
```

## Download asset locally

Always download Pexels assets to `assets/images/` — never reference the CDN URL directly in production:

```bash
curl -s "[pexels large2x URL]" -o assets/images/[filename]
```

## Search rules

- Never ask the user to choose between keyword options. Choose keywords yourself. Run the search. Show actual photos.
- Be accurate to the subject, not over-specific on style. "bubble tea drink" not "boba milk tea close up marble surface natural light".
- If results are poor, try different keywords silently — run 2–3 searches internally before presenting.
- Only show results worth picking from.

## Presenting results

```
[Section name] — results:

1. [description] — [Photographer]
   [Pexels URL]
2. [description] — [Photographer]
   [Pexels URL]
...

My recommendation: #[n] — [one line reason].
Pick a number or say "show more".
```

## Attribution

Every Pexels asset must be credited in the site footer and in DECISIONS.md:
*Photo by [Photographer] on Pexels* with a link to the photo page.

## Image slots — what adds value

**Images add value when they:**
- Establish atmosphere or emotional tone
- Show the product or service in context
- Create visual texture in a sparse section
- Support a narrative

**Images do not add value when:**
- The section is already dense with content
- A flat colour serves the composition better
- The image would be decorative rather than compositional

**Video — only when:**
- The subject genuinely benefits from motion
- It is short, silent, and loops cleanly
- It clearly outperforms a still in that context
- It will not noticeably slow the page
