# Repository guidance

## Project goal

Maintain a highly visual, interactive HTML presentation about AES for OWASP Kathmandu. Preserve the presenter-controlled flow and keep the deck usable without an internet connection.

## Primary files

- Edit `index.html` for the presentation.
- Keep browser-ready dependencies inside this repository.
- Treat `aes-at-25-interactive-presentation.zip` as a generated deliverable. Rebuild it after changing presentation files.
- Read `.codex/context.md` before modifying the CrypTool integration.

## Required behavior

- Slide 7 embeds `cryptool-aes/frame.html` edge to edge.
- The CrypTool stage uses manual pacing. **Play next step** plays for 0.5 seconds and pauses.
- Parent and iframe controls communicate with `window.postMessage`. Do not replace this with direct `contentDocument` access because direct access fails when the deck is opened with `file://`.
- Keep CrypTool attribution on the final Sources slide, not over the animation.
- Preserve the locally packaged third-party licenses and notice files.

## Verification

Test both access modes after changing the presentation:

1. Open `index.html` directly.
2. Serve this directory through a local HTTP server.
3. On slide 7, verify that **Play next step** changes to **Pause**, runs briefly, then returns to **Play next step**.
4. Verify **Back**, fullscreen, and **Continue deck**.
5. Rebuild the ZIP:

```bash
zip -r -FS aes-at-25-interactive-presentation.zip index.html README.md assets cryptool-aes
```

Do not commit temporary screenshots, cloned upstream repositories, package caches, or `node_modules`.

