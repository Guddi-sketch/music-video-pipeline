# music-video-pipeline

Notes and planning for an automated music-video pipeline: turn a song into a finished video with as little manual editing as possible.

## The idea in one line

Give it a song, get back a video whose visuals follow the music — cuts that land on the beat, scenes that match the mood of each section, and a title card at the start.

## Planned steps

1. **Load the song.** Read the audio file and its metadata (title, artist, duration).
2. **Analyse the music.** Detect tempo and beat positions, and split the track into sections (intro, verse, chorus, bridge, outro). If we have lyrics, align them to the timing.
3. **Plan the scenes.** Decide what happens in each section: which words or beats get a visual, how long each shot lasts, and what each shot should show.
4. **Generate the visuals.** Create or fetch the imagery for each shot — generated images, stock footage, or existing clips.
5. **Assemble the video.** Cut the shots to the beat, add the audio track, apply transitions, add a title card, and render the final file.
6. **Review and hand over.** Produce a watchable draft plus a simple list of what was created, so a person can approve or ask for changes.

## Decisions to make

- **Where the visuals come from:** AI-generated images, stock footage, or your own clips. This is the biggest choice — it changes cost, look and how much control you have.
- **How automatic it should be:** fully hands-off, or a draft you review and adjust before the final render.
- **What the output looks like:** vertical (phone/shorts) or landscape (YouTube), resolution, length.
- **Where it runs:** your own computer, a rented machine, or a cloud job that runs on demand.
- **What it costs per video:** generated images and rendered minutes both add up; worth knowing the target budget before building.

## Milestones

1. **Skeleton** — read a song file, detect the beat, print the timings. No video yet.
2. **Slideshow draft** — one still image per section, cut on the section changes, audio attached, rendered to a file.
3. **Beat-accurate cut** — shots change on beats, not just sections.
4. **Real visuals** — replace the placeholder stills with generated images or footage.
5. **Polish** — transitions, title card, credits, export presets.

## Compute: what's free, and what has a GPU

Two separate jobs here, and they need different machines: **writing and running the pipeline code** (CPU and RAM) and **generating the visuals** (GPU).

### GitHub Codespaces — free CPU and RAM, no GPU

- Personal accounts get **120 core-hours and 15 GB of storage per month** for free (GitHub Pro: 180 core-hours, 20 GB).
- Core-hours scale with machine size, so that is roughly **60 hours on a 2-core / 8 GB machine**, 30 hours on 4-core / 16 GB, or 15 hours on 8-core / 32 GB.
- A session is capped at 12 hours, and a codespace stops itself after about 30 minutes idle. Storage is charged while the codespace exists, even stopped.
- **Codespaces have no GPU.** Fine for writing the code, analysing audio, and cutting video. Not for AI image or video generation.

### Free GPU options

- **Kaggle Notebooks** — about **30 GPU hours a week** (two NVIDIA T4s, 16 GB each), 12-hour sessions, 20 GB of saved files. The most predictable free GPU allowance.
- **Google Colab (free)** — a T4 when one is available; limits are not published, and the session stops when you close the tab.
- **Lightning AI** — around 50 free GPU hours as a one-off starting credit.
- **Hugging Face ZeroGPU** — small daily GPU allowance for hosted demos, good for trying a model rather than batch rendering.

### The practical split

Write and debug the pipeline in a codespace. When it is time to generate images, run that step on Kaggle or Colab, save the results back to the repo or storage, then return to the codespace to assemble the video. That keeps the free monthly allowance from disappearing into a single render.

## Visual generator candidate: Agnes Video Generator

Repo: [lcy362/agnes-video-generator](https://github.com/lcy362/agnes-video-generator) — MIT licence, free and open source, third-party project.

What it is: a free AI video generator that makes 4–12 second, 720P clips from text or images. It can also build multi-shot stories with narration and subtitles. It supports image-to-video, first/last frame, several aspect ratios (9:16, 16:9, 3:4 and more), and a checkpoint resume so a failed run can continue.

Why it fits our plan:

- **No GPU needed.** All model work happens on the Agnes AI service; the app itself runs on a normal machine. It can therefore run inside a codespace or on a laptop.
- **Free.** One free API key from platform.agnes-ai.com, no subscription, no watermark added by the app.
- **Fits step 4 of our plan.** We give it one prompt per shot and get a clip back. Our pipeline then cuts the clips to the beat in step 5.

Ways to run it:

- **Web version** — open video.lichuanyang.top and generate in the browser. No install, no key needed. Good for trying the look.
- **Self-hosted** — `npx free-short-video`, Docker, or `start.sh`. Gives a local web page on port 8765.
- **Agent skill** — an optional add-on that lets an AI agent install and run it. We do not need this; our own pipeline will call it instead.

Things to check before we commit to it:

- **Free queue can be busy.** The service is shared and free, so a wait is normal. The project has retry and long-task modes for this.
- **9:16 clips have a known rotation defect** on the 2.5-series models. 16:9 and 3:4 are safe. This matters if we want vertical videos for Shorts or Reels — test it first.
- **Call the local service from our code.** The self-hosted app has an HTTP API on localhost:8765, so the pipeline can send prompts and poll for progress without the web page.
- **Licence of outputs.** The app is MIT, but the model is a third-party service. Check its terms before using output commercially.

## Open questions

- What kind of music, and roughly how long are the tracks?
- Do you have lyrics files, or should the pipeline work from audio alone?
- Is there a reference video whose style we should aim for?
- Who watches the finished videos, and where do they get posted?

## Status

Planning. Nothing built yet — the items above are the agreed starting point, to be adjusted as we go.
