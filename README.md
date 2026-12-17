<p align="center"><img src="icon.png" width="128" alt="Proofreel icon"></p>

# Proofreel - AI Video Detector & AI Image Checker for Chrome

Proofreel answers "is this video AI?" by reading what a video or picture says about itself: the AI label the platform adds, the hidden marks many AI tools write into their files, and a one-click second opinion from Google's SynthID Detector. In plain words, with no account.

<p align="center">
<a href="https://chromewebstore.google.com/detail/eilndodmgenilebmilocnbgnldoklpbo?utm_source=github&utm_medium=readme&utm_campaign=proofreel"><b>Get it on the Chrome Web Store</b></a> |
<a href="https://www.addonschrome.com/extensions/proofreel-ai-video-image-detector.html?utm_source=github&utm_medium=readme&utm_campaign=proofreel">Full guide and FAQ</a> |
<a href="https://www.youtube.com/watch?v=uz73u0FG_8E">Video demo</a>
</p>

![Proofreel: AI video detector and AI image checker](cover.jpg)

This repository is the public home for Proofreel's documentation, release notes and issue tracker. The extension itself is distributed through the Chrome Web Store.

## Three honest answers

- **Marked as AI-made.** The platform labels it as AI, or the file's own record says it was made or edited with AI. Proofreel shows the exact words it found.
- **No AI marks found.** Nothing in the label or the file says AI. That is not proof it is real: editing, trimming and re-uploading can remove marks.
- **Could not read.** The file could not be opened or the video plays in small pieces. Proofreel says why and what to try next.

## What it reads

- **Platform AI labels** on Instagram, YouTube and other big sites, in many languages, with an "AI" badge on the toolbar button. It never reads comments.
- **Content Credentials (C2PA)**: the record many AI tools and cameras sign into their files.
- **Hidden file details** that say a trained AI model made the file, often naming the tool.
- **Posts on X**: when the post text says AI made it (for example "Made with Grok Imagine"), shown as a hint, clearly labelled as the uploader's words.

## SynthID second opinion

Point at a video or large picture, press the small Proofreel button and choose "Check with SynthID". Google's SynthID Detector opens in a new tab with the picture, a video frame or a short recording already in it; press Send there. Proofreel asks once before the first time, and only this button sends anything to Google. Streaming videos are recorded for about 8 seconds, with sound.

## How to check a video

1. Add Proofreel to Chrome and pin the icon.
2. Browse as usual; if the page shows an AI label, the toolbar badge says "AI".
3. Drop a file, paste with Ctrl+V, paste a link, or right-click and choose "Check with Proofreel".
4. Read the verdict, and press SynthID for a second opinion if you want one.

## Limits

- Platforms often strip hidden marks on re-upload, trimming or screen recording, so an empty result never proves a video is real.
- Videos that play in small pieces cannot be read as files; there the platform label is the signal.
- SynthID is read by Google's detector, not by Proofreel, and finds Google's watermark only. Proofreel reads Content Credentials but does not verify digital signatures.

## Privacy

Files are checked on your computer. No account, no tracking. The last 200 checks stay on your computer; nothing is sent anywhere unless you press the SynthID button.

## Screenshots

![Spot AI videos in one click](screenshot-1.jpg)
![Check it with SynthID](screenshot-2.jpg)
![Scan any page for AI marks](screenshot-3.jpg)
![Check any file or link](screenshot-4.jpg)
![You decide what is sent](screenshot-5.jpg)

## Support

Found a bug or have a question? [Open an issue](../../issues).

## Disclaimer

Proofreel is an independent extension. It is not affiliated with, endorsed by or sponsored by Google, Meta, Instagram, YouTube or X. Product names and trademarks belong to their owners and appear here only to describe what the extension works with.

Built and maintained by [Addons Chrome](https://www.addonschrome.com?utm_source=github&utm_medium=readme&utm_campaign=proofreel).
