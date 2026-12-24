# Asset Collection Guide

One of the first steps to take when editing videos is to collect the assets you'll be using in it.
This section explains how to obtain these assets, how to process them (if necessary), and how to organize them so that when it comes time to editing,
you won't have to constantly switch tasks to collect, edit, or search for a specific asset&mdash;at least, as few times as possible.

> [!IMPORTANT]
> This document may be updated as the project progresses.
> You'll usually be informed anyway when this gets updated, but it's a good idea to check occasionally.

## Visual Markers & Checklists

Visual cues in `Script.md` are written inside HTML comments (`<!-- ... -->`) so they sit right next to the lines they support without cluttering the spoken script.
Using a consistent marker structure upfront makes it easy to tell what needs to be downloaded, captured on screen, or filmed manually&mdash;and lets a script generate `assets-to-collect.md` automatically instead of keeping two files in sync by hand.

```md
<!-- SCR-IMG: 01_scr-img_guardian_digg_dead.jpg | https://www.theguardian.com/... | crop: headline and traffic chart -->
<!-- SCR-VID: 02_scr-vid_html5games_browse.mkv | https://html5games.com/All-Games | scroll through game grid -->
<!-- YT: 03_yt_reboot_tearing.mkv | https://youtu.be/inKdUICLmXY | 5:52-6:02 -->
<!-- LOGO: 04_logo_matrix.png | Matrix -->
<!-- STK-IMG: 05_stk-img_school_computer.jpg | Kid using a school computer -->
<!-- CAM: Place the AirPods and Pixel on the table, in sequence -->
```

Including the classification tag (`SCR-IMG`, `SCR-VID`, `YT`, `LOGO`, `ICON`, `MEME`, `DL-IMG`, `STK-IMG`, `STK-VID`, `CAM`) separates manual work (`CAM`, personal gameplay, or subscriber-only pages) from collectable web assets right away.
Choosing the target filename when writing or finalizing the cue also prevents extension mismatches and duplicate renames later on.

When linking web sources in markers, strip tracking parameters, bot-challenge queries (like `?solution=...&js_challenge=...`), and temporary text-highlight fragments (`#:~:text=...`) once you've noted which part of the page to crop.

If you maintain `assets-to-collect.md` as a checklist, generate or sync it from `Script.md` after script revisions and use short status tags on unchecked items so the next pass knows what happened:

- `(BLOCKED: reason)` &mdash; Tried once and hit a CAPTCHA, anti-bot gate, or dead host. Note an alternative source (such as a syndicated reprint) if one exists.
- `(REPLACE: reason)` &mdash; A file exists on disk, along with a short note explaining *why* it needs redoing (e.g., `low res`, `cookie banner over headline`, `paywall modal`, `static PNG instead of animated GIF`).
- `(MANUAL)` &mdash; Requires your own camera, personal gameplay, or a logged-in subscription to capture.

> [!NOTE]
> \*This section was written by Antigravity.

## Downloading media

A good chunk of the visuals in any given video will likely be downloaded from the internet,
which means it could come in all kinds of shapes and sizes.

### Stock media

By design, **stock media** are the generic-est of all the types of visuals.
They're best used when the subject is, itself, generic in nature.

For instance, if the subject is an unspecified **CEO**, a stock image of a CEO will suffice.
Otherwise, if the subject is **Steve Jobs**, you should opt for an actual image of him instead.

These are identified as `STOCK` in in-script visual markers, with added distinction for image-only `STK-IMG`, video-only `STK-VID`, and any `STK-ANY`.
`STOCK` is equivalent to `STK-ANY` by default, and is therefore up to interpretation.

Here is an example of stock media:

![Crab](/Media/Images/12019-crab-1990198_640.jpg)\
*Source: <https://pixabay.com/photos/crab-beach-sand-crawling-eyes-1990198/>*

Sources:

| Source | Link | Comments |
| --- | --- | --- |
| Pixabay | <https://pixabay.com/> | Rus's preferred source. |
| Pexels | <https://pexels.com> | *N/A* |
| Wikimedia Commons | <https://commons.wikimedia.org/> | *N/A* |
| Pond5 | <https://www.pond5.com/public-domain> | Public Domain |
| Library of Congress | <https://www.loc.gov/free-to-use/> | Public Domain |
| Flickr Creative Commons | <https://www.flickr.com/creativecommons/> | Creative Commons |
| Creative Commons Search Portal | <https://search.creativecommons.org/> | A public domain search engine, not a media source itself. |

### Icons & Logos

**Icons** often appear when talking about something generic, but presented in an infographic-like manner where a stock image would be too large.
Using these solo can be great for adding variety, especially when the visuals before and/or after are already full-size stock footage.

Icons are also preferred for tutorial-style videos, in place of actual footage. One example would be when showing which button on a controller to press&mdash;you can either show a video of someone pressing the left should button, or you can show its icon instead. Use whichever one as you see fit.

These are identified as `ICON` in in-script visual markers.

**Logos**, on the other hand, are often used when the subject&mdash;usually a product or organization&mdash;is discussed in a fleeting manner.

For example, if a video talks about fast food restaurants, a McDonald's logo should be used when it's the current subject for a given segment.
However, if the entire video is about McDonald's, it may be better to show various stock footage *of* McDonald's-related things instead, like their staff, menu, or buildings.
Though, using their logo occasionally doesn't hurt either.

These are identified as `LOGO` in in-script visual markers.

As a distinction, **icons** usually follow the video/channel's theme, which means all icons (where applicable) should have the same style as one another&mdash;same line thickness, same fonts, same/similar sizes & aspect ratios, same colors, etc. **Logos**, on the other hand, follows whichever the source's original design is, regardless of the style the video/channel enforces.

Collected icons and logos must be static images only.

---

Guidelines:

- Should be transparent.
- Should be 250px on its shortest axis.

If any these guidelines cannot be met, alternatives may be allowed in the following order:

1. A transparent lower-resolution version of the same icon or logo.
2. A banner that fulfills the guidelines. (Logos only)
3. An opaque version of the same icon or logo that fulfills the guidelines.

You can get them for free from these sites:

- [Flaticon](https://www.flaticon.com/) (Preferred)
- [Icons8](https://icons8.com/icons/)
- [Vecteezy](https://www.vecteezy.com/)
- [Wikipedia Commons](https://commons.wikimedia.org/wiki/Main_Page)

More niche logos or icons might not be available here. In such cases, the organization/product's official website or their Wikipedia page usually has one. Failing that, you can just download one off Google Images.

For alternative #3, the image must be edited to remove the background.

The downloaded file may come in any format, but they must be re-encoded to PNG before importing to the project.

When rasterizing vector `.svg` logos or icons (for example via GIMP's CLI when FFmpeg lacks an SVG decoder), scale the shortest axis to at least `250px` (`512px` preferred) before exporting, and verify that the resulting `.png` kept its transparency channel.*

### Memes & General Downloads

**Memes** (`MEME`) and other one-off **downloaded media** (`DL-IMG`, `DL-GIF`, `DL-VID`) cover reaction images, specific cultural references, product photos, and historical artifacts that aren't generic stock footage.*

For common reaction templates and animated memes, checking established databases like [Know Your Meme](https://knowyourmeme.com/), [Imgflip](https://imgflip.com/memetemplates) (blank templates), [Tenor](https://tenor.com/), or [GIPHY](https://giphy.com/) usually saves time over general image search and avoids low-resolution thumbnail caches.*

Always inspect downloaded memes and GIFs by eye before checking them off, as automated or tag-based searches occasionally return an unrelated file or a static contact sheet in place of an animation. Keep `.gif` strictly for multi-frame animations; re-encode static images with transparency to `.png`, and opaque static images to `.jpg`.*

### Sound Effects

*(To write...)*

## Screen Capture

**Screen captures** are, literally, captured image or video of what's displayed on screen.
They are most often used for showing the viewer exactly what is being discussed,
if that subject only exists digitally (e.g., graphical user interfaces), or is best displayed in a digital form (e.g., documents as PDF screenshots).

These include gameplay, web articles, user interfaces, among others.

**Screenshots** are identified as `SCR-IMG` in in-script visual markers.\
**Screen recordings** are identified as `SCR-VID`.\
**Screen captures** (general) are ambiguous, and can be identified as `SCR` or `SCR-ANY`.

### Screenshots

**Screenshots** should be pre-cropped on capture.
In other words, only the relevant part(s) should be visible in the fram and nothing else.
It's a good idea to leave a little bit of padding at the edges&mdash;most UIs already have this, so just include that (unless it's too big).

Example:

![Image](/Media/Images/reddit_boycott_example_2.png)

If taking photos of an article or an entire webpage, prefer to use the browser's built-in capture tool, and capture a full-screen picture of the page.

If only a specific part of the webpage is needed, like the example above, you may opt to use viewport screenshots or a normal cropped screenshot using the screen capture software of your choice.

If you're unsure, you can just take a normal full-screen capture, either with your screen capture software or the browser's webpage capture tool;
we can always crop it later.

Screenshots generally come pre-formatted to JPG, so no need to change anything there.
However, if that is not the case, they must be re-encoded to JPG before importing.

When capturing full webpages, lock the browser viewport to `1920px` wide and clip the horizontal capture width to `1920px` so wide responsive layouts don't shrink the page content into the top-left corner. Note the intended crop target in the visual marker (such as the headline, a chart, or a highlighted comment) whenever you plan to pair a full-page capture with a `1920x1080` cropped copy.*

Before taking the shot, dismiss cookie consent popups, newsletter modals, and floating banners so they don't cover the text, and strip the Wayback Machine navigation toolbar on archived pages. Pairing live article links with a Wayback snapshot URL is also helpful in case the live page later redesigns or goes offline.*

If you're using automated tools to capture webpages, add natural delays between requests and only attempt each URL once. When a site blocks access with a CAPTCHA, anti-bot challenge, or subscription paywall, skip it rather than saving a screenshot of the block screen&mdash;flag the item `(BLOCKED)` on the checklist, look for a syndicated copy, or capture it manually in a logged-in browser if you hold a subscription.*

#### Screenshotting Software

Windows offers a built-in screenshot tool called Snipping Tool, but it doesn't automatically save the image into a folder; it only copies it to your clipboard, so you still have to paste it in an image editing software before you can export it as an image file.

I prefer to use [Flameshot](https://flameshot.org) as a replacement for Snipping Tool because it provides extended functionality like saving on capture, without the extra stuff that [ShareX](https://getsharex.com/) offers.

For the purposes of video editing, it's up to you to decide which one you prefer to use.

In case `PrtScn` doesn't activate your custom screenshot tool, you'll have to disable the shortcut in Windows settings first, then configure it on your screenshot tool of choice.

Here are the steps for Flameshot:

1. Open Windows Settings (`Win + I`)
2. Disable "Use the PrtScn button to open screen snipping" option.
3. Launch Flameshot.
4. Go to your system tray (the icons beside your taskbar clock), find the Flameshot icon.
5. Right-click on it and select "Configuration".
6. Go to the Shortcuts tab.
7. Scroll down until you find "Capture screen" and set it to `PrtScn`.
   *(It is possible that this is already pre-configured.)*

While you're already here, you might as well change the other settings, like the **save path**, **preferred save file extension**, **launch at startup**, and disabling **show welcome message on launch**.

Screenshots imported into projects should be renamed anyway, so changing the file name format is optional. Here's mine if you want to copy: `Flameshot %y%m%d %H%M%S`

### Screen Recordings & YouTube Videos

**Screen recordings** are always 16:9 1920x1080, 2160x1440, or 3840x2160, whichever highest is available.

Hide the OS taskbar, browser UI, and mouse cursor (unless cursor movement is part of the demonstration) before recording. Visual cues that ask to "scroll through" a webpage should be recorded as smooth `SCR-VID` clips rather than static screenshots.*

#### YouTube Videos

**YouTube Videos** must be recorded, never downloaded due to Terms of Use policies.

Only record the video segment the visual marker specifies, plus an additional 3 seconds before **and** after, as buffer.

If the visual marker does not specify a segment in the video, or if the specified segment is too ambiguous or cannot be found,
identify the appropriate segment yourself using the corresponding line(s) in the script.
Since it's unspecified, only record a 10-second segment unless the length itself is specified.

In either case, play the video 5 seconds in advance **before** recording to avoid capturing the player UI.
If the video start is less than 5 seconds from the target segment, skip to 5 seconds before the video ends, enable looping, play, then record after the 5-second delay.

Ensure the video is playing at maximum volume, and that there are no other audio playing in the background.
It's a good idea to enable the OS's do-not-disturb function during this time, but don't forget to disable it after.

These are identified as `YT` in in-script visual markers.

Include an explicit timestamp range (such as `5:52-6:02`) in the `YT` visual marker whenever a specific moment is needed, and spot-check frames near the start, middle, and end of each recording afterward to confirm the player HUD stayed hidden for the full clip.*

#### OBS Studio

*(To write...)*

## Camera Footage

*(To write...)*

### A-roll

*(To write...)*

### B-roll

*(To write...)*

## Voiceovers

*(To write...)*

## Music

*(To write...)*

## Managing Assets

Keeping file names, folder locations, checklist statuses, and attributions updated as you collect each asset prevents tedious cleanup passes right before editing.*

### Naming

Name all non-music media descriptively.
It doesn't have to be long, but it should make sufficiently describe the asset.

If two file names would otherwise be the same, try distinguishing the two.
(e.g., [miku_disgust](/Media/Images/miku_disgust.jpg) and [miku_dismay](/Media/Images/miku_dismay.jpg))

Naming should follow this format:

```plain
##_CLASS-TYPE_name-of-media.extension
```

- `##`: Its sequence of appearance in the script for the section it belongs in.\
  This isn't a strict rule, as some assets may appear at the same time, or appear again later.
  Its purpose is to find it easier in the video editing software's media pool.\
  Example: `01`, `04`, `39`, `99`
- `CLASS`: The classification of the media as identified here on this document.\
  It's identical to its in-script visual markers (e.g. `CAM`, `MEME`).
- `TYPE`: The type of media. (Optional)\
  If specified, it will always be between `IMG`, `GIF`, and `VID`.
  `ANY` is redundant and should be skipped.
- `name-of-media`

Examples:

- [01_meme_hot_singles.jpg](/Media/Images/01_MEME_hot_singles.jpg)
- [02_scr-img_adobe_flash_broken.png](/Media/Images/02_SCR-IMG_adobe_flash_broken.png)
- [03_dl-img_webring.jpg](/Media/Images/03_DL-IMG_webring.jpg)

Record the final filename (including its post-conversion extension) in both `Script.md` and `assets-to-collect.md` as soon as the asset is saved so script markers never drift from the files on disk.*

### Organizing

Place files in accordance to where they belong in the script.

For example, if the first section talks about a sword, `01_dl-img_sword.jpg` should belong in `/media/1_swords/`.

If you are primarily in charge of collecting assets, you should reorganize the files you see not in the right places when you got some time, unless asked otherwise.

Keep temporary test captures, uncropped scratch files, and conversion intermediates outside `/media/`, and ignore OS metadata files like `desktop.ini` or `.DS_Store` when auditing asset counts.*

### Attribution

All sourced media must be attributed in the project's `attribution.md` file in the following format:

```md
Source: (Webpage Title)\
Provider: (User, individual, or organization's name)\
URL: (Link to where the image was found, not to the image itself)

---
```

Example

> Source: Hatsune Miku - Wikipedia\
> Provider: Wikipedia\
> URL: <https://en.wikipedia.org/wiki/Hatsune_Miku>
> 
> ---

This rule must be followed unless the source is registered in the public domain, widely used as an internet meme, if its origin cannot be traced, or if it was provided directly by the creator without explicit requirement for attribution (includes ourselves).

Log each asset's entry in `attribution.md` as soon as you download or record it&mdash;pulling exact video titles and channel names via oEmbed or page metadata&mdash;rather than reconstructing sources from browser history or logs at the end of the project.*

Strip tracking queries, bot-challenge tokens, and text-highlight fragments from URLs before saving them to `attribution.md`, and remove or replace stale attribution blocks whenever a `(REPLACE)` asset is swapped out.*

## Acceptance Checklist

Before handing a project's `/media/` folder over to editing, run through these checks to make sure nothing needs rework mid-edit:

| Asset Type | Definition of Done |
| --- | --- |
| **Screenshots** (`SCR-IMG`) | `1920px` capture width (plus a `1920x1080` cropped copy where applicable), free of cookie overlays, paywall modals, Wayback toolbars, or error/CAPTCHA screens; visually checked against the script line. |
| **Screen Recordings & YouTube** (`SCR-VID`, `YT`) | `16:9` (`1920x1080` or higher), taskbar and player UI hidden for the entire usable duration, target timestamp range and buffer captured cleanly. |
| **Icons & Logos** (`ICON`, `LOGO`) | Static transparent `.png` (`RGBA`) with shortest axis &ge; `250px` (or an approved fallback with its background removed). |
| **Stock, Memes & Downloads** (`STOCK`, `MEME`, `DL`) | Visually verified to match the cue; opaque static images encoded as `.jpg`, transparent static images as `.png`, and `.gif` used only for multi-frame animations. |
| **Project Sync** | Every file in `/media/` exists on disk with its final extension, is referenced in `Script.md` and `assets-to-collect.md` with zero missing or orphaned files, and has a clean, deduplicated entry in `attribution.md` (unless exempt). |

> [!NOTE]
> \*This section was written by Antigravity.
