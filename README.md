# BroGearUp

BroGearUp is a personal study companion for students preparing for NEET (UG). It brings practice, revision, and mistake review into one place across phone, tablet, and laptop.

The idea is simple: pick a topic, practise it, understand what went wrong, and come back to it later.

## What we’re building

- **Topic-based practice and mock tests.** Build quizzes and timed papers by subject, chapter, topic, or subtopic. Choose the question sources and set how much time to spend per question.
- **A previous-year question library.** Browse NEET and AIPMT papers by year and exam sitting. Where matching subject papers are available, attempt them together as one paper.
- **A personal study shelf.** Save attempts, uploaded papers, and notes so you can resume a session or revisit a mistake.
- **Ask Buddy.** Open an optional AI conversation from a question, paper, or saved attempt. Ask for a worked explanation or for help understanding where your reasoning went wrong.
- **Short revision games.** Use Quick Recall, Memory Recall, Match Pairs, Beat Your Best, and Formula Sprint for focused practice between longer study sessions.

## How we handle questions and answers

Questions carry a source label so students can distinguish previous-year questions, their own uploads, original practice, and AI-generated practice. Where available, a past question keeps its exam year, booklet code, and question number.

Uploaded papers can be entered manually or processed with optional AI assistance to create question drafts. Drafts need review before use. When Buddy checks an answer, it first attempts the question without seeing the supplied key. Ambiguous or disputed answers stay out of scoring until reviewed.

The public question bank is still in preparation. Third-party papers and copied questions require a documented basis for redistribution before they can be included in a public release.

## Project status

The prototype is built with **React, TypeScript, Vite, and Node.js**. Study progress is stored on the device with **IndexedDB**. Optional **Supabase** sign-in and sync are implemented locally and still need hosted setup and verification.

This repository starts with the project overview. Next steps include preparing a public demo with original practice questions, validating Buddy with known-answer examples, and testing progress sync across devices. An Android build is planned.
