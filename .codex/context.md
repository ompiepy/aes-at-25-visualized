# Codex handoff context

## Presentation

This repository contains a standalone 16-slide HTML presentation for the OWASP Kathmandu Meetup 0x09 proposal “One Bit Changes Everything: AES at 25, Visualized.” It includes an AES-128 round laboratory, visual explanations of all four AES transformations, an avalanche demonstration, current-use screenshots, misuse demonstrations, and an AES-GCM browser demo.

The main source is `index.html`. CSS and JavaScript are intentionally embedded so the deck remains portable.

## CrypTool integration

The original visualization came from:

- Source repository: `https://github.com/cryptool-org/cto.git`
- Upstream commit used: `e5dcd3c086f8b6c965f52402c1a46dac0522509f`
- Upstream application: `_ctoApps/aes-animation`
- Original Flash animation: Enrique Zabala
- Web implementation: Elias Schmittel and CrypTool contributors

The bundled build lives in `cryptool-aes/`. Its Apache 2.0 license, notice, package metadata, and bundled vendor license are included there.

Local integration changes:

- Locale defaults to English.
- Parent-frame resizing hooks were removed so the visualization can run standalone.
- The native autoplay button is hidden.
- Slide 7 supplies presenter controls over the iframe.
- The iframe listens for `window.postMessage` commands with `source: "aes-deck"`.
- Supported commands are `play`, `pause`, `forward`, and `back`.
- The parent plays for 500 milliseconds and then sends `pause`, producing a controlled animation segment.

The message channel is important. Browsers may assign separate origins to local `file://` documents, so direct access to `iframe.contentDocument` causes the presentation to report that the animation is still loading. Cross-frame messaging works in both direct-file and localhost modes.

## Sources and attribution

The final slide contains standards, product-documentation links, OWASP guidance, and the complete CrypTool credit. Do not reintroduce an attribution overlay on slide 7 unless the presenter explicitly requests it.

## Generated bundle

After any change, rebuild `aes-at-25-interactive-presentation.zip`. It should contain only `index.html`, `README.md`, `assets/`, and `cryptool-aes/`.

