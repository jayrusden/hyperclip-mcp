# Hyperclip plugin for Claude

Hyperclip turns long recordings into short, captioned clips inside Claude. This plugin connects Claude to your Hyperclip account and adds six guides and one command that teach Claude how to cut good clips.

## How it works

- The plugin connects Claude to the Hyperclip server at https://mcp.hyperclip.io/mcp.
- The first time Claude uses it, you are asked to sign in to your Hyperclip account in the browser. Any Hyperclip account works, and you can create one free at https://hyperclip.io/signup.
- Hyperclip only reads and edits the signed-in user's own library. Nothing else is fetched or run.

## What is included

- The command `/upload-video` adds a recording to your Hyperclip library so you can clip it.
- The guide `create-clip` covers the whole task from brief to export. It is also the `/create-clip` entry in the slash menu.
- The guide `clip-selection` covers finding moments, hooks, exact cut points, padding, joins, length and titles.
- The guide `clip-craft` covers pacing, punches and two-speaker footage layouts. The beta has captions only, with no other graphics or overlays.
- The guide `captions-and-style` covers captions, placement, safe zones and fixing wrong words.
- The guide `framing-and-platforms` covers canvas sizes, lengths per platform, fill versus letterbox and reframing.
- The guide `clip-qa` is the checklist before exporting.

## What the tools can do

Hyperclip acts only on the signed-in user's own account. Most tools read or edit your library: listing videos and clips, reading transcripts, drafting and editing clips, captions, framing and layouts, and viewing frames. The tools below have real-world effect:

- **Export clips** renders up to 10 clips to MP4 files stored in your Hyperclip library and returns download links. The links are signed and expire after 24 hours, and anyone holding a link can download that file until it expires. Claude is instructed to export only when you say the clip is final.
- **Delete clips** removes up to 40 clips from your library (they are archived and no longer shown). It refuses to run without confirmation, and Claude is instructed to list the clips and get your explicit OK first. It never deletes source videos.
- **Add a video** shows an upload card or link so you can upload a recording into your library. Nothing is uploaded unless you pick the file yourself.
- **Create and copy clips** adds new draft clips to your library.

Hyperclip may email you, at your own account address, when an export or an upload finishes and when you connect it to Claude. It does not email or message anyone else, does not publish or post to any social network or website, does not take payments or spend money, and does not change who can access your account or content. There are no share, invite or permission tools. Exporting a clip gives you a file and a download link; posting it anywhere is up to you.

## People in your recordings

Hyperclip does not record anyone. It works only on recordings you upload yourself. To crop a clip to the person talking, it finds where faces and speakers are in the picture and in the transcript. It does not identify who anyone is, does not match faces to names, accounts or other videos, and does not watch or follow people outside the recording you give it. The Hyperclip terms require you to have the consent of the people who appear in what you upload, so telling them is up to you as the uploader. Hyperclip does not tell them on your behalf.

## Privacy, terms and support

- Privacy policy: https://hyperclip.io/privacy
- Terms of service: https://hyperclip.io/terms
- Support: team@hyperclip.io
