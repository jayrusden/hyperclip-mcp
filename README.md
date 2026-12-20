# Hyperclip plugin for Claude

Bundles the Hyperclip remote connector with six skills and one command that teach Claude how to cut good clips with it.

- `.mcp.json` points at the remote Hyperclip MCP server (`https://mcp.hyperclip.io/mcp`, streamable HTTP, OAuth).
  The first tool call starts the Hyperclip sign-in (Supabase OAuth) in the browser. Hyperclip only reads and edits the signed-in user's own library and sends clip data to that server; nothing else is fetched or run.
- `commands/upload-video.md`: `/upload-video` adds a recording to your Hyperclip library so you can clip it.
- `skills/` (each is `SKILL.md`, with longer material in `references/`):
  - `create-clip`: the end-to-end task (brief, draft, live studio, iterate, QA, render, batches, failures). It is also the `/create-clip [source or brief]` entry in the slash menu; there is no separate command, so the menu shows it once.
  - `clip-selection`: map-first scouting, hooks, exact cut points, padding, multi-part joins, length, titles.
  - `clip-craft`: pacing scenarios, punches, two-speaker footage layouts, and what is not in the beta (no graphics or overlays besides captions).
  - `captions-and-style`: captions on by default, placement and safe zones, looking after changes, fixing wrong words.
  - `framing-and-platforms`: canvas presets and lengths, fill versus letterbox, manual reframing, canvas-change checklist.
  - `clip-qa`: the pre-render checklist and the rules for resolving clashes honestly.

Local trial: `claude --plugin-dir .`, or add the connector URL above as a custom connector in Claude.ai (Settings > Connectors) and upload the skill folders.
Sign in with any Hyperclip account; you can create one free at https://hyperclip.io/signup.

## What the connector's tools can do

The Hyperclip server (`https://mcp.hyperclip.io/mcp`) acts only on the signed-in user's own Hyperclip account. Most tools read or edit your library (list videos and clips, read transcripts, draft and edit clips, captions, framing and layouts, view frames). The tools below are the ones with real-world effect, in plain words:

- **Export clips (`render_clips`)**: renders up to 10 clips to MP4 files stored in your Hyperclip library and returns download links. The links are signed and expire after 24 hours; anyone holding a link can download that file until it expires. Claude is instructed to export only when you say the clip is final.
- **Delete clips (`delete_clips`)**: removes up to 40 clips from your library (they are archived and no longer shown). It refuses to run unless confirmed, and Claude is instructed to list the clips and get your explicit OK first. It never deletes source videos.
- **Add a video (`upload_video`, `get_upload_link`, `wait_upload`)**: show an upload card or link so you can upload a recording into your library. Nothing is uploaded unless you pick the file yourself.
- **Create and copy clips (`draft_clip`, `duplicate_clip`)**: add new draft clips to your library.

The connector does **not** send email or messages, publish or post to any social network or site, take payments or spend money, or change who can access your account or content. There are no share, invite or permission tools. Exporting a clip produces a file and a download link for you; posting it anywhere is up to you.

## Privacy, terms and support

- Privacy policy: https://hyperclip.io/privacy
- Terms of service: https://hyperclip.io/terms
- Support: team@hyperclip.io
