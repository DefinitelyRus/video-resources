# Asset Collection Guide

One of the first steps to take when editing videos is to collect the assets you'll be using in it.
This section explains how to obtain these assets, how to process them (if necessary), and how to organize them so that when it comes time to editing,
you won't have to constantly switch tasks to collect, edit, or search for a specific asset&mdash;at least, as few times as possible.

> [!IMPORTANT]
> This document may be updated as the project progresses.
> You'll usually be informed anyway when this gets updated, but it's a good idea to check occasionally.

## Downloading media

A good chunk of the visuals in any given video will likely be downloaded from the internet,
which means it could come in all kinds of shapes and sizes.

### Stock media

By design, stock media are the generic-est of all the types of visuals.
They're best used when the subject is, itself, generic in nature.

For instance, if the subject is an unspecified **CEO**, a stock image of a CEO will suffice. Otherwise, if the subject is **Steve Jobs**, you should opt for an actual image of him instead.

Here is a bad example of stock media:

![Crab](/Media/Images/12019-crab-1990198_640.jpg)

*Source: <https://pixabay.com/photos/crab-beach-sand-crawling-eyes-1990198/>*

I usually get them from [**Pixabay**](https://pixabay.com/photos/) and [**Pexels**](https://www.pexels.com/).

Some images require attribution (i.e., you must credit the creator), especially when used commercially.
In these cases, just put their name, the name of the platform, and the link to the image, in the `attribution.md` file found in your project folder.

### Icons & Logos

**Icons** often appear when talking about something generic, but presented in an infographic-like manner where a stock image would be too large.
Using these solo can be great for adding variety, especially when the visuals before and/or after are already full-size stock footage.

Icons are also preferred for tutorial-style videos, in place of actual footage. One example would be when showing which button on a controller to press&mdash;you can either show a video of someone pressing the left should button, or you can show its icon instead. Use whichever one as you see fit.

**Logos**, on the other hand, are often used when the subject&mdash;usually a product or organization&mdash;is discussed in a fleeting manner.

For example, if a video talks about fast food restaurants, a McDonald's logo should be used when it's the current subject for a given segment.
However, if the entire video is about McDonald's, it may be better to show various stock footage *of* McDonald's-related things instead, like their staff, menu, or buildings.
Though, using their logo occasionally doesn't hurt either.

---

In both cases, the image must have a transparency layer (like a PNG or WEBP).

They should also be at least 250px on the shortest axis.
If this requirement cannot be fulfilled, the the highest-quality version or an alternative (e.g. banner, non-transparent image) will suffice.

You can get them for free from these sites:

- [Flaticon](https://www.flaticon.com/) (Preferred)
- [Icons8](https://icons8.com/icons/)
- [Vecteezy](https://www.vecteezy.com/)

More niche logos or icons might not be available here. In such cases, the organization/product's official website or their Wikipedia page usually has one. Failing that, you can just download one off Google Images.

Similar to stock images, some sources require attribution (i.e., you must credit the creator), especially when used commercially.
Just put their name, the name of the platform, and the link to the image, in the `attribution.md` file found in your project folder.

### Sound Effects

*(To write...)*

## Screen Capture

### Screenshots

Screenshots (or image screen captures) are most often used for showing the viewer exactly what you're talking about, if that subject exists digitally only.

These include screenshots of games, articles, user interfaces, etc.

They're captured pre-cropped by default. In other words, you only capture what needs to be seen in the frame and nothing else. It's a good idea to leave a little bit of buffer space at the edges.

Example:

![Image](/Media/Images/reddit_boycott_example_2.png)

If taking photos of an article or an entire webpage, prefer to use the browser's built-in capture tool, and capture a full-screen picture of the page.

If only a specific part of the webpage is needed, like the example above, you may opt to use viewport screenshots or a normal cropped screenshot using the screen capture software of your choice.

If you're unsure, you can just take a normal full-screen capture, either with your screen capture software or the browser's webpage capture tool;
we can always crop it later.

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

*(To write...)*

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

*(To write...)*

### Naming

Name all non-music files descriptively. It doesn't have to be long, but it should make sufficiently describe the asset.

If two file names would otherwise be the same, try distinguishing the two. (e.g., [miku_disgust.jpg](/Media/Images/miku_disgust.jpg) and [miku_dismay.jpg](/Media/Images/miku_dismay.jpg))

Examples:

- [hot_singles.jpg](/Media/Images/hot_singles.jpg)
- [adobe_flash_broken.png](/Media/Images/adobe_flash_broken.png)
- [webring.jpg](/Media/Images/webring.jpg)

### Organizing

Place files in accordance to where they belong in the script.

For example, if the first section talks about a sword, `sword.jpg` should belong in `/media/1_swords/`.

If you are primarily in charge of collecting assets, you should reorganize the files you see not in the right places when you got some time, unless asked otherwise.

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
