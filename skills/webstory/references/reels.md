# Reel requirements

## Text in the viewer

A reel can have both a closed caption and a caption. In Webstory, “closed” describes the collapsed state of the caption. Use subtitles for timed dialogue.

| Field | Purpose | Current limit |
|---|---|---|
| Reel title | Name the topic for navigation and links. The main reel names the chapter. | 150 characters |
| Closed caption (`closed_caption`) | A line that invites someone to expand the caption | 30 characters |
| Caption (`caption`) | Details, context or a concise transcript where appropriate | 500 characters |
| Subtitles | Synchronized speech. Generate or upload a .vtt in the dashboard, then review names, timing and line breaks. | Separate track |
| Button label | Describe the result of the tap in a few words | 150 characters through the connector |

For instance, a chapter called “Choose your size” could have the teaser “Measure from this edge”, a caption explaining the measurement, spoken subtitles and a “See sizes” button that opens the actual options. Keep the interface legible alongside subtitles. If the creator already supplied video with burned-in subtitles, avoid doubling them.

## How the viewer displays a reel

- Compose for a portrait phone. 1080 × 1920 (9:16) is a useful working frame. Backgrounds scale to cover the viewport and can crop at the edges. Check a short phone, a tall phone and desktop. Keep faces, hands, labels and the visible result clear of controls.
- Reserve space for the actual brand mark, sound, side controls, navigation, lower caption, subtitles and any offer. Use the Reel Editor preview to decide safe placement. A single fixed pixel margin will not fit every layout.
- Favor real buttons, dynamic prices and product panels where those values can change. Avoid baking a fake interactive control into a video. A button drawn into the image has no tap action of its own.
- Check taps, contrast, timing and motion. The editor flags issues such as targets below 44 CSS pixels or elements visible for less than two seconds. Treat those figures as checks. Give dense instructions more time. Include enough context for sound-off viewing.

## Media limits

| Asset | Current requirements |
|---|---|
| Video | Portrait, displayed height greater than width, up to 60 seconds per file. MP4, MOV, WebM or MKV. Direct agent ingestion up to 200 MB per file. For larger videos, use the dashboard Library or a signed-in upload page, subject to storage. |
| Photo | PNG, JPEG or WebP. Standard Library uploads and agent imports up to 10 MB. Agent ingestion has a 40-megapixel limit. |
| Picture added as an editor element | PNG, JPEG or WebP up to 5 MB. |
| Static reel | A photo or design has its own 1–60 second timeline for timed elements, default 10 seconds. |

Check displayed orientation, duration, file size, format and playback when assessing existing media. Longer videos can span multiple reels. Keep essential steps on the main path so visitors can follow them without exploring a branch.

[Webstory reels](https://docs.webstoryapp.com/reels) · [Library](https://docs.webstoryapp.com/library) · [Current agent limits](https://docs.webstoryapp.com/agents/limits)
