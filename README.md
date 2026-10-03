# One Bit Changes Everything

Interactive HTML presentation for OWASP Kathmandu Meetup 0x09.

Talk: **One Bit Changes Everything: AES at 25, Visualized**  
Speaker: **Om Prakash Sharma**

## Present

Open `index.html` in a modern browser. For the most reliable Web Crypto demo, serve this folder locally:

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765`.

## Controls

- Left and right arrows, Page Up, Page Down, or Space: navigate
- Home and End: first or last slide
- F: fullscreen
- Swipe left or right on touch screens
- Click an official-source screenshot to enlarge it
- On the full-screen CrypTool slide, **Play next step** runs 0.5 seconds of animation and pauses automatically; click it again while moving to pause immediately
- Use **Back** to return one step
- Use **Continue deck** to leave the CrypTool animation and advance to the next slide

The deck contains a paced AES-128 round animation, an interactive key schedule, and live visualizations of SubBytes, ShiftRows, MixColumns, and AddRoundKey. It also includes the original CrypTool AES animation as a locally packaged, attributed slide, an avalanche demonstration, mode comparison, misuse examples, and an AES-GCM encryption and tamper-detection demo.

## Continuing with Codex

Read `AGENTS.md` and `.codex/context.md` before editing. They document the iframe messaging protocol, upstream CrypTool source, verification checklist, and packaging workflow.
