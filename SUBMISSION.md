# Threadback

**Instead of remembering a page number, recover the question that made you pause.**

Track: Accessible Education

## Why this problem
An interruption in the middle of a reading often costs more than the time away. A bookmark shows where the page ended but cannot tell a student why a sentence mattered. Threadback parks a sentence with a question the student writes, hides the source and invites recall the next time the file opens.

## What it does
Select a sentence with a click or arrow key. Increase type size or contrast, park a thought, reload the page and answer the question before revealing the original. Compare the overlapping words, then return to the selected sentence or erase the local copy.

## How it works
The reader splits at sentence punctuation and line breaks. Every sentence is a native button. The parked state is one localStorage record: passage segments, selected index and question. If storage is unavailable the session still works, with an explicit notice. Recall feedback compares distinct lower-case terms; Han characters are tokenized separately.

## Challenge and result
The source text itself would leak the answer if it remained in the editor. Parking therefore hides both copies, not just the reading pane. A retrieval prompt can also punish paraphrase, so the overlap display deliberately avoids a numerical grade.

## Limits and next test
The example includes a confounder in a street-temperature observation. A student can lose the thread, return and compare a memory with the exact claim. Nothing is uploaded, but local storage is not encryption; clear it on shared devices. Abbreviations and other languages need better segmentation. Next: test time-to-resume and comprehension against a plain bookmark in a consented crossover study.

## Tools and attribution
The prototype runs in a browser with plain HTML, CSS and JavaScript. Its examples are synthetic. An OpenAI Dot AI agent drafted the design, application code, examples, tests, presentation materials and entry text. Playwright and Chromium exercised the local build; the silent walkthrough uses captured app states with edited timing, captions and a pointer added using Pillow and FFmpeg. No hosted AI inference, private user data or external application libraries are required at runtime.
