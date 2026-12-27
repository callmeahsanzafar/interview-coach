# InterviewCoach PK — Practice Interview Q&A

A self-contained web app that helps AI / CS fresh graduates in Pakistan practise
job interviews: answer real questions by typing or speaking, and get instant,
honest feedback on every answer.

## Problem

Fresh graduates often know their subject but struggle to structure spoken
answers — too short, no examples, filler words, or missing key concepts.
Mock interviews are hard to arrange, and generic tips do not tell you what
*your* answer was missing. InterviewCoach PK gives repeatable practice with
specific feedback, in English with Urdu support.

## Features

- **18-question bank** — HR/common questions plus basic technical questions
  for AI/CS fresh graduates (machine learning, overfitting, evaluation
  metrics, APIs, Git, SQL vs NoSQL, data cleaning, data annotation).
- **Urdu hint toggle** per question, and a full **Urdu / English UI toggle**
  (Urdu renders right-to-left).
- **Type or speak** — voice answers via the Web Speech API
  (`SpeechRecognition`) where the browser supports it, with a clear fallback
  message where it does not.
- **Instant feedback per answer**
  - Length check (too short / good / too long, sweet spot 80–180 words)
  - Keyword coverage: expected concepts shown as covered / missed chips
  - Confidence markers: filler words (`um`, `uh`, `matlab`, …) and hedging
    phrases counted
  - Structure tip per question, plus checks for a concrete example and numbers
  - Sample strong-answer **outline** (points to cover, not a script to memorise)
- **Progress tracking** — questions answered, average score, best score,
  progress bar, next/previous navigation and a jump-to-question selector.
- **Optional per-answer timer** to practise answering within a realistic time.

## How to run

No build step, no server, no dependencies.

1. Download or clone this folder.
2. Open `index.html` in any modern browser (double-click it, or drag it into
   the browser). It works from `file://`.
3. Voice input needs a browser with `SpeechRecognition` support (Chrome works
   best) and microphone permission; typing works everywhere.

## Tech stack

- HTML, CSS and vanilla JavaScript in a single `index.html`
- Web Speech API (`SpeechRecognition`) for voice answers
- No CDN, no external fonts or images, no backend

## Future scope

- Larger question banks by role (data annotation, frontend, backend, QA)
- Spoken feedback and pronunciation practice
- Saved history across sessions (localStorage / account)
- Company-specific question sets and mock-interview mode with follow-ups
- Roman Urdu answer support

## Screenshots

_Screenshots placeholder — add screenshots of the practice screen, feedback
panel and Urdu UI here._

<!-- ![Practice screen](screenshots/practice.png) -->
<!-- ![Feedback panel](screenshots/feedback.png) -->
