# Production for Webstory

Work in the medium that serves the brief. A creator might want a script for a person to film, an executable 3D scene, finished renders, interactive designs, a photo sequence, an edit of supplied footage or a mix. Keep the output useful independently of the dashboard.

## Write for the screen

For each reel, separate what the visitor sees, what they hear and what they can tap. Choose a first frame that identifies the subject immediately. Write for the actual speaker, then read the lines aloud against the available time. Let a visible demonstration carry some of the explanation. Include pauses for reading, comparing and acting. Do not rely on dialogue continuing automatically into another reel.

Use the fields for different jobs.

| Field | Purpose | Current limit |
|---|---|---|
| Reel title | Name the topic for navigation and links. The main reel names the chapter. | 150 characters |
| Teaser, called `closed_caption` in the MCP | A line that invites someone to expand the caption | 30 characters |
| Expanded caption | Details, context or a concise transcript where appropriate | 500 characters |
| Subtitles | Synchronized speech. Generate or upload a .vtt in the dashboard, then review names, timing and line breaks. | Separate track |
| Button label | Describe the result of the tap in a few words | 150 characters through the connector |

For instance, a chapter called “Choose your size” could have the teaser “Measure from this edge”, a caption explaining the measurement, spoken subtitles and a “See sizes” button that opens the actual options. Keep the interface legible alongside subtitles. If the creator already supplied video with burned-in subtitles, avoid doubling them.

## Framing and design

- Compose for a portrait phone. 1080 × 1920 (9:16) is a useful working frame. Backgrounds scale to cover the viewport and can crop at the edges. Check a short phone, a tall phone and desktop. Keep faces, hands, labels and the visible result clear of controls.
- Reserve space for the actual brand mark, sound, side controls, navigation, lower caption, subtitles and any offer. Use the Reel Editor preview to decide safe placement. A single fixed pixel margin will not fit every layout.
- Favor real buttons, dynamic prices and product panels where those values can change. Avoid baking a fake interactive control into a video. Deliver a clean visual master when the creator will add live elements.
- Check taps, contrast, timing and motion. The editor flags issues such as targets below 44 CSS pixels or elements visible for less than two seconds. Treat those figures as checks. Give dense instructions more time. Include enough context for sound-off viewing.
- For filming, plan the subject's action, camera position, light, continuity and B-roll that proves the point. For a still or a design, use hierarchy, legible type and one obvious focal point. A simple diagram can explain a relationship faster than a moving shot.

## When producing 3D or animated footage

Start with real references, dimensions or supplied models when product accuracy matters. Separate approved geometry and materials from illustrative choices. If the brief calls for a concept, state what is illustrative. Do not invent internal mechanisms for an actual product or present a simulated result as measured evidence.

Plan geometry, materials, lighting, camera, movement and the relationship between shots. Keep scale, lens, orientation and finishes consistent across comparisons. Use physically plausible motion, contact, reflections and shadows. Prefer genuine 3D geometry and camera motion when the requested result depends on depth, parallax or disassembly.

**Worked example — an 11-second fictional nesting tray demonstration**

| Time | Scene and camera | Optional voiceover |
|---|---|---|
| 0–2 s | Three trays fill a desk. A locked three-quarter view shows their rims. | “These three trays take up my whole desk.” |
| 2–7 s | Lift the small tray clear, align it above the middle one and lower it. Move both into the largest. Keep the contact points visible. | “The small one sits inside the middle one. Both fit here.” |
| 7–11 s | Hold the nested result. A sketchbook slides into the cleared space. Leave room for the real button. | “Now the sketchbook fits.” |

For a sales reel, add a live “Choose a set” action if the product exists. For an instruction reel, hold on the seated rims, label the orientation and let the owner compare. Render a separate detail angle for a side path only if it answers a real question.

When tools allow, render a few representative frames first. Inspect transitions for intersections, jumps, clipped text and unreadable details. Then render the animation, review playback including the loop seam, and export one usable file per reel. For production work, provide editable source files when useful. A shot list is a planning deliverable. Identify any footage that still needs to be made.

## File checks and handoff

| Asset | Current requirements |
|---|---|
| Video | Portrait, displayed height greater than width, up to 60 seconds per file. MP4, MOV, WebM or MKV. Direct agent ingestion up to 200 MB per file. For larger videos, use the dashboard Library or a signed-in upload page, subject to storage. |
| Photo | PNG, JPEG or WebP. Standard Library uploads and agent imports up to 10 MB. Agent ingestion has a 40-megapixel limit. The one-time programmatic photo upload link has a 4 MB limit. |
| Picture added as an editor element | PNG, JPEG or WebP up to 5 MB. |
| Static reel | A photo or design has its own 1–60 second timeline for timed elements, default 10 seconds. |

Inspect actual dimensions, orientation metadata, duration, size, format and playback. If a clip is too long, split at meaningful beats or edit for pace. If it is wide, reframe deliberately around the subject. Keep originals. For multiple deliveries, use filenames that map to chapter and reel order and give the intended captions, subtitles and live actions alongside the assets.

[Webstory reels](https://docs.webstoryapp.com/reels) · [Library](https://docs.webstoryapp.com/library) · [Current agent limits](https://docs.webstoryapp.com/agents/limits)
