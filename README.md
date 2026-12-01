# Local AI Assistant — website

The website for a tutorial series that builds a local AI assistant on your own computer, one
capability per lesson.

This repository holds **only the site**: two pages, one stylesheet, and the lesson video. No
assistant code, no engine, no model file.

## Pages

| File | What it is |
|---|---|
| `index.html` | Lesson list, how to work through a lesson, what to have ready before starting |
| `day-01.html` | Lesson 01 — a 27B model answering on the CPU: objectives, setup, walkthrough, options, failure table, self-check |
| `assets/style.css` | The whole stylesheet: white, one blue, system fonts |
| `media/day-01.mp4` | The 2:58 walkthrough embedded in Lesson 01 |

## Publishing

*Settings → Pages → Build and deployment → Source: Deploy from a branch*, branch **`main`**,
folder **`/ (root)`**. The first build takes about a minute, then the site is at:

```
https://lets-make-AN-OFFLINE-LOCAL-AI-ASSISTANT.github.io/lets-make-AN-OFFLINE-LOCAL-AI-ASSISTANT/
```

There is no build step. Edit a file, commit, push to `main` — Pages redeploys. `.nojekyll` keeps
GitHub from running the files through Jekyll, so they are served exactly as written.

## What is not here

The assistant's code, the llama.cpp engine, and the 7.6 GB model live outside this repository.
The lesson ZIPs (`day1-code.zip`, `day1-complete.zip`) are attached as **release assets**, and the
download links on the lesson pages point at `releases/latest/download/…`; if the code moves to
another repository, repoint those three links in `index.html` and `day-01.html`.
