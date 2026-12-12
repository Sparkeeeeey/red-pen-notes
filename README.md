# Red Pen notes

A handwriting notebook for iPad and Apple Pencil that checks math and science notes while you write. Pause for a couple of seconds and Claude reads the page, circles mistakes in red, and explains each one with the corrected step.

It is a single-file web app (`index.html`) built to run as a Claude artifact. The Claude checking uses the artifact runtime's `sample` capability (declared as `{"sample": {"images": true}}`), which runs on the viewer's own Claude account, so there is no API key in the code. Opened as a plain file in a browser, everything except the checking works.

## Features

- **Notebook:** notes library with subjects, continuous pages, grid, lined, dotted or blank paper, saved in the browser (`localStorage`).
- **Ink:** pen and highlighter with colours and sizes, pressure-sensitive Apple Pencil input, adjustable smoothing.
- **Eraser:** stroke eraser. Double-tap the Pencil tip on one spot for a quick eraser that switches back when you lift the Pencil.
- **Gestures:** one finger pans, two fingers pinch-zoom (50 to 250%), one-finger double-tap undoes. Palm rejection once a Pencil is detected.
- **Red Pen:** live or on-demand checking, Careful or Fast mode, numbered flags on the page, a feedback panel with the fix, dismiss, and an erased-mistakes log kept per note.

## Run it

- As a Claude artifact: publish `index.html` and declare the `sample` capability with images.
- Locally (no checking): open `index.html` in a browser, or serve the folder with `python3 -m http.server`.

## Limits

- Safari does not give web pages the Apple Pencil barrel double-tap or squeeze, so the quick eraser uses a double-tap of the Pencil tip instead.
- Flag positions come from Claude's estimate of where the mistake is, so they can be slightly off.
- Claude can be wrong. Treat flags as a tutor's hint.
