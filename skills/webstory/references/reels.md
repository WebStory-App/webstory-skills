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

### What visitors see when fields are empty

| Closed caption | Caption | Viewer behaviour |
|---|---|---|
| Present | Present | Shows the closed caption. A tap replaces it with the full caption. Tap again to collapse. |
| Present | Empty | Shows the closed caption as a static line. There is nothing to expand. |
| Empty | 1–29 characters | Shows the full caption immediately as static text. |
| Empty | 30 characters or more | Generates a preview from the first 30 characters of the text, trims trailing sentence punctuation and adds an ellipsis. Tap to expand. |
| Empty | Empty | Shows no caption control. |

The viewer strips markup for the automatic preview length check. Exactly 30 characters in the full caption triggers a preview when the closed caption is empty. For a short standalone line, the closed caption field can hold all 30 characters.

### Example on one reel

Suppose the chapter is **Will it fit?** The closed caption could read **Check the drawer first**. On expansion, the caption could read **Measure the space between the underside of the desk and the top of the drawer. Compare it with the clearance shown in the size guide.** The button **See measurements** can jump to the relevant reel.

The expanded text replaces the teaser, so it should make sense on its own. A teaser promising more needs a full caption. Keep essential warnings visible without a tap. If the creator asks for “closed captions” for speech, use the subtitle track. When the intent is unclear, distinguish the reel teaser from timed dialogue before editing. Check for burned-in subtitles to avoid doubling them.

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
