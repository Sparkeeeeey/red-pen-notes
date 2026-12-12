# Red Pen notes

A handwriting notebook for iPad and Apple Pencil that checks math and science notes while you write. Pause for a couple of seconds and Claude reads the page, circles mistakes in red, and explains each one with the corrected step.

It is a single-file web app (`index.html`) built to run as a Claude artifact. The Claude checking uses the artifact runtime's `sample` capability (declared as `{"sample": {"images": true}}`), which runs on the viewer's own Claude account, so there is no API key in the code. Opened as a plain file in a browser, everything except the checking works.

## Features

- **Notebook:** notes library with subjects, continuous pages, grid, lined, dotted or blank paper, saved in the browser (`localStorage`).
- **Ink:** pen and highlighter with colours and sizes, pressure-sensitive Apple Pencil input, adjustable smoothing.
- **Eraser:** stroke eraser. Tap the eraser button for one stroke: it switches back to your previous tool when you lift the pen, finger or mouse (tap it again to cancel). Double-tap the Pencil tip on one spot does the same. The E key keeps the eraser on.
- **Full screen:** the expand button in the title bar (or the F key) hides the library, title bar and feedback panel so only the toolbar and page remain, and asks the browser for real full screen. Leave with the shrink button at the end of the toolbar, F, or Esc.
- **Gestures:** one finger pans, two fingers pinch-zoom (50 to 250%), one-finger double-tap undoes. Palm rejection once a Pencil is detected.
- **Google Docs:** ⋯ menu → Send this note to Google Docs makes a new Doc in your Drive with each page as a picture, what Red Pen read, the open flags and the mistakes you fixed. Uses your own Google Drive connector in Claude.
- **Red Pen:** live or on-demand checking, Careful or Fast mode, numbered flags on the page, a feedback panel with the fix, dismiss, and an erased-mistakes log kept per note.

## Run it

- As a Claude artifact: publish `index.html` and declare the `sample` capability with images, plus `mcp` with the Google Drive connector's `create_file` tool for the Docs export.
- Locally (no checking): open `index.html` in a browser, or serve the folder with `python3 -m http.server`.

## Limits

- Safari does not give web pages the Apple Pencil barrel double-tap or squeeze, so the quick eraser uses a double-tap of the Pencil tip instead.
- Flag positions come from Claude's estimate of where the mistake is, so they can be slightly off.
- The Docs export makes a new Doc each time; it does not update an earlier one.
- Claude can be wrong. Treat flags as a tutor's hint.
