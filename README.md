# NextMove MVP

Extract the ZIP and open index.html in a modern browser. Start here goes directly to the scene selector with an illustrated preview. Select a scene and choose Start scene to play. The NextMove logo returns to the welcome page.

- index.html contains the approved app, with editable HTML, CSS, and JavaScript. It embeds the artwork and needs no server or separate asset downloads.
- assets/ contains individual copies of the full-resolution welcome image, all scene images and sprite sheets, and the navigation icons. These copies are provided for editing and reuse. The playable file reads its own embedded artwork.

The ZIP includes all five scenes and all 15 choices.

## GitHub Pages

1. In this repository, open **Settings → Pages**.
2. Select **Deploy from a branch**, choose **main** and **/(root)**, then select **Save**.
3. When the deployment completes, open the HTTPS address shown under Pages.

Open NextMove in a supported browser and install it from the browser menu. Launch
the installed app online once so it can cache the game for offline play.

When publishing an update, change the cache version in `sw.js` as part of the
same commit. Close any open NextMove tabs and app windows after the browser
downloads the update, then reopen NextMove to load it.
