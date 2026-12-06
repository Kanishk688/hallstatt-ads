# Four ads for Hallstatt

Four vertical ads made for a real menswear brand, built from the brand's own
product photographs. No studio, no model, no shoot day.

**Live page:** https://kanishk688.github.io/hallstatt-ads

Made by Kanishk Kumar Verma, for the AI Generalist role at Kviss Apparels.

## What is in here

| | |
|---|---|
| `index.html` | the page itself, one file, no build step |
| `ad1.mp4` – `ad4.mp4` | the four finished ads (compressed for the web; masters are 1080x1920, 60 fps) |
| `p1.jpg` – `p12.jpg` | the twelve Hallstatt products that appear in them |
| `b1.jpg` – `b3.jpg` | the brand's own product photo, as it went in |
| `a1.jpg` – `a3.jpg` | a frame from the ad built out of it |

## How one ad is made

1. **Read the store** — `hallstatt.co.in/products.json`, the public product feed every Shopify store publishes. 243 products, all with photographs.
2. **Pick the garment** and download the photo the brand already paid for.
3. **Write the scene** — the room, the light, the man, what he does. The only step done by hand.
4. **Make the still** — Nano Banana Pro keeps the shirt exactly and builds a new man and room around it.
5. **Make it move** — Veo 3.1. Four seconds is its minimum; the first half is kept, because the end of a clip is where it drifts.
6. **Smooth it** — RIFE, 24 fps to 60 fps.
7. **Score and cut** — ElevenLabs Music writes the track, Remotion joins the clips and sets the name and price in real type.
8. **Set the volume** — ffmpeg, matched to what Instagram expects.

Steps 4, 5 and 7 run through **one paid ElevenLabs API key**
(`/v1/flows/image`, `/v1/flows/video`, `/v1/music`). Nano Banana Pro and Veo 3.1
are Google's models, but ElevenLabs hosts them, so everything is billed from one
pool of credits on one account. That is why the costs below are exact rather
than estimated.

## What it costs

The account is an ElevenLabs Scale plan, $2,990 a year, 1,800,000 credits a
month. At Rs 90 to the dollar that is **Rs 0.0125 per credit**.

| | Credits | Cost |
|---|---:|---:|
| One still (Nano Banana Pro) | 1,830 | Rs 22.80 |
| One 4-second clip (Veo 3.1) | 4,850 | Rs 60.42 |
| One music track | 400 | Rs 5 |
| **One finished 19-second ad** | **67,200** | **Rs 837** |

About 26 ads fit in one month's allowance. Roughly 45 minutes of machine time
each.

## Who wrote the code

Claude Opus 5.5, in Claude Code, directed by me. It wrote the scripts that read
the store, called the models, handled the failures and built the edit. I chose
the idea and the look, wrote every scene, watched every clip and threw out the
bad ones, and checked every number on the page against the real account before
publishing it.

## Note on the photographs

The product photographs belong to Hallstatt and are used here only to show the
work. No Hallstatt model or campaign image was used anywhere.
