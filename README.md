## Tweet Wall

A minimalist display for tweets you love. Paste tweet links you find inspiring or hilarious into a shared list, and the front‑end cycles through them one at a time on a dedicated screen (like a small monitor on your wall). Each tweet is rendered as a full embed, showing author, time, media, stats, and all the context people expect.

### Why
- **Celebrate inspiration**: Keep the ideas and moments that move you in constant view.
- **Share the good stuff**: Invite teammates/friends to add tweets worth seeing again.
- **Set‑and‑forget**: Once mounted on a screen, it just rotates through the list.

### What it does
- **Embed tweets**: Renders each item as an official tweet embed with full context.
- **Cycle the list**: Shows one tweet at a time, automatically advancing through the queue.
- **Simple curation**: Users submit tweets they like; they’re added to the shared list.
- **Always-on display**: Designed for a small wall monitor, TV, kiosk, or dashboard.

### Who it’s for
- **Individuals** who want a rotating wall of motivation or humor.
- **Teams/offices** that want a lightweight, ambient feed of notable tweets.

### High‑level shape (non‑binding)
- **Front‑end**: A full‑screen carousel that embeds tweets and auto‑advances.
- **Data source**: A list of tweet URLs or IDs (implementation‑agnostic: file, DB, sheet, etc.).
- **Rotation**: Configurable interval and ordering (shuffle/chronological) as needed.

### Non‑goals
- Not a Twitter client, analytics tool, or moderation suite.
- No complicated auth flows beyond what’s required to render public embeds.

### Status
Early concept and description. Implementation details (stack, deployment, contribution guidelines) will be added as the project evolves.
