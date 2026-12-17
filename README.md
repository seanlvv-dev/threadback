# Threadback

Instead of remembering a page number, recover the question that made you pause.

## Run locally
Extract this folder first. Double-click **index.html** in a current Chrome or Edge browser. No installation, keys or server are required. To publish the demo separately, serve only index.html as a static page on an approved host. For a local HTTP preview, run the following in this folder, then open http://127.0.0.1:8000/ :

```sh
python -m http.server 8000 --bind 127.0.0.1
```

## Reproduce the example

Select a sentence with a click or arrow key. Increase type size or contrast, park a thought, reload the page and answer the question before revealing the original. Compare the overlapping words, then return to the selected sentence or erase the local copy.

## Implementation

The reader splits at sentence punctuation and line breaks. Every sentence is a native button. The parked state is one localStorage record: passage segments, selected index and question. If storage is unavailable the session still works, with an explicit notice. Recall feedback compares distinct lower-case terms; Han characters are tokenized separately.

All program source is in index.html. Open checks.html via the same local HTTP origin to run the logic checks. The tests use fixed expressions and an isolated frame; the main application does not execute user-supplied code. VERIFICATION.txt lists observations, assertions and demo actions. The preview is a screenshot of the application. demo.mp4 (60 seconds) is a silent, captioned walkthrough edited from real interactions in the local prototype.

## Boundaries

The example includes a confounder in a street-temperature observation. A student can lose the thread, return and compare a memory with the exact claim. Nothing is uploaded, but local storage is not encryption; clear it on shared devices. Abbreviations and other languages need better segmentation. Next: test time-to-resume and comprehension against a plain bookmark in a consented crossover study.

This build and its supporting materials were drafted by an OpenAI Dot AI agent. Human review is required. No public deployment, registration, validation by an organizer or real-world outcome is claimed.
