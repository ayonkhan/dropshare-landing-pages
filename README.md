# Dropshare Landing Pages

[![License](https://img.shields.io/github/license/ayonkhan/dropshare-landing-pages)](LICENSE)

Landing page templates for [Dropshare](https://dropshare.app/), with light and dark themes and previews for image, video, code and text files.

Each template is one HTML file. You paste it into Dropshare, and every file you share gets a page with a preview and a Download button.

## Contents

- [Features](#features)
- [Templates](#templates)
- [Requirements](#requirements)
- [Install](#install)
- [Settings](#settings)
- [How It Works](#how-it-works)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)
- [License](#license)

## Features

- **Light and dark:** follows the device by default, with a System, Light and Dark switch that the browser remembers.
- **A preview for any file:** an image, video or audio file shows in the page, and a code or text file opens in a viewer with line numbers and syntax colours. Any other file shows an icon with its type.
- **Video on any device:** a shared video plays inside the page, also on iPhone. It never starts on its own and loads only its first frame until someone presses play.
- **Mobile-first:** every template works on a phone, with buttons that are easy to tap.
- **One file:** no build step and no frameworks. The only outside script is the highlighter, and it loads only for code.
- **Safe for shared code:** code and text are shown as plain text, so a shared HTML file never runs on your page.
- **Private by default:** pages tell search engines not to index them.
- **Your details:** your name, a Gravatar photo, an accent colour and a footer line, all set at the top of the file.

## Templates

All templates share the same features and settings. Only the layout differs.

### Card

One centred card with the preview on top and the details below. It widens for code. File: [`card/index.html`](card/index.html)

<p>
    <img src="https://raw.githubusercontent.com/ayonkhan/dropshare-landing-pages/main/.github/assets/card.png" alt="The card template in light and dark, side by side, showing a shared screenshot and a shared code file" width="768">
</p>

### Split

A top bar, with the preview on the left and the details on the right. On a phone, the details move below the preview. File: [`split/index.html`](split/index.html)

<p>
    <img src="https://raw.githubusercontent.com/ayonkhan/dropshare-landing-pages/main/.github/assets/split.png" alt="The split template in light and dark, side by side, showing a shared screenshot and a shared code file" width="768">
</p>

### Focus

A large preview in the middle, with a bar for the details below it. On a phone, the bar stays at the bottom of the screen. File: [`focus/index.html`](focus/index.html)

<p>
    <img src="https://raw.githubusercontent.com/ayonkhan/dropshare-landing-pages/main/.github/assets/focus.png" alt="The focus template in light and dark, side by side, showing a shared screenshot and a shared code file" width="768">
</p>

## Requirements

- [Dropshare](https://dropshare.app/) for macOS
- A connection that supports landing pages. Dropshare's [landing page guide](https://kb.dropshare.app/how-to/how-to-set-up-landing-pages-for-uploads.html) lists them.

## Install

### 1. Copy the Template

Open the template you want, [`card/index.html`](card/index.html), [`split/index.html`](split/index.html) or [`focus/index.html`](focus/index.html), and copy all of it.

### 2. Add Your Settings

Change the settings at the top of the file. They are explained in [Settings](#settings).

### 3. Paste It into Dropshare

1. Open Dropshare's **Settings** and go to **Landing Page**.
2. Tick **Create landing page for uploaded files**.
3. Choose **Custom**, click **Open Editor** next to a custom design, paste the template and save.

You can leave **Embed formatted previews for Code files** off. The templates load and colour code and text files themselves.

### 4. Try It

Upload an image, a video and a code file, then open each link.

## Settings

The settings sit at the top of the file:

```js
var SETTINGS = {
  name: 'Your Name',
  gravatarHash: '',
  accent: 'azure',
  footer: ''
};
```

| Setting | What it does |
| --- | --- |
| `name` | Shown as "Your Name shared a file", with your initials as the avatar. Leave it empty to show only "Shared a file". |
| `gravatarHash` | The SHA-256 hash of your Gravatar email, to show your photo. Leave it empty to show your initials. |
| `accent` | The colour of the Download button and the avatar: `azure`, `indigo`, `coral`, `ocean`, `plum`, `graphite` or `green`. `graphite` also turns the page grey. |
| `footer` | The line at the bottom of the page. Leave it empty to show the page's own address. |

To make the Gravatar hash on macOS, use your own email:

```bash
printf '%s' 'you@example.com' | tr '[:upper:]' '[:lower:]' | shasum -a 256 | cut -d ' ' -f 1
```

Copy the hash it prints. The hash is public in the page, but your email is not.

## How It Works

Dropshare fills in these placeholders when you upload a file:

| Placeholder | Used for |
| --- | --- |
| `__FILENAME__` | The title and the heading |
| `__FILESIZE__` | The size tag |
| `__PATH__` | The Download and Open original links |
| `__PREVIEW__` | The image, video or audio preview |
| `__PREVIEWURL__` | Link previews in apps like Slack, and loading code and text files |
| `__LANDINGPAGEURL__` | Link previews |
| `__FILETYPE__` | Telling code and text files apart from other files |
| `__SHAREDATE__` | The date, with `__UNIXSHAREDATE__` as a backup |

For code and text, the page loads the file and shows it with line numbers. Long files scroll inside their own box, and syntax colours come from [highlight.js](https://highlightjs.org/). If a link has a SHA-256 checksum after the `#`, the page shows it under **Verify file integrity**.

## Troubleshooting

**Code shows without colours.** The highlighter loads from cdnjs. An ad blocker or a strict network can block it. The code still shows, just without colours.

**An HTML file shows a script I didn't write.** Some ad blockers, such as AdGuard, add their own script to HTML files they download. Open the link on another device to see the real file.

**A video doesn't play.** The browser has to support the video's format. MP4 plays everywhere, but some MOV files play only in Safari.

**A new upload replaced an old one.** Two files with the same name use the same address. In Dropshare, edit the connection's filename and choose **Filename with random**.

## Credits

Syntax colours by [highlight.js](https://highlightjs.org/), under the BSD 3-Clause License. Photos by [Gravatar](https://gravatar.com/). Made for [Dropshare](https://dropshare.app/), which is not part of this project.

## License

[MIT](LICENSE)
