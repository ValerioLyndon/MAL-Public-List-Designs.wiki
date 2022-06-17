# Brink

## Introduction

After a complete lack of creativity for the entirety of 2018, I'm quite happy to finally share my first original cover-style theme! I made this for myself over several dozen hours, but there's lots of built-in customization options so others can enjoy it too. I highly encourage you to check the options! I hope you have fun with the theme. :)

### Theme Specifications & Highlights:
- Easily changeable banner and background. Just use the built-in theme settings!
- Dynamic list columns. Pick and choose from any available.
- Several easily changeable user options at the top of the CSS.
- Items rated 8, 9, or 10 are highlighted so people can see what you like at a glance.
- Tag-focused design. Tags take up the right column on each list item, all individually separated.
- Streamlined "more info" UI, stripped down to comments only (just look for "Notes" on any entry).

## Installation

### Step 1.

Copy the theme code from either of these links:

**[Compressed Code - Recommended!](https://raw.githubusercontent.com/ValerioLyndon/MAL-Public-List-Designs/master/Clarity%20Theme/Theme%20-%20Compressed.css)** | **[Uncompressed Code - Use if you want to tinker with the code](https://raw.githubusercontent.com/ValerioLyndon/MAL-Public-List-Designs/master/Clarity%20Theme/Theme%20-%20Compressed.css)**

> **Tip:** Use CTRL+A to select all of the CSS at once.

*[Show this step as an image](https://files.catbox.moe/ufg28b.gif)*

### Step 2.

Go to your [style page](https://myanimelist.net/ownlist/style/theme/1) and add the code you copied from that link to your "Add Custom CSS" box.

*[Show this step as an image](https://files.catbox.moe/edjnn0.gif)*

### Step 3. (optional)

If you want higher resolution images, add one or both of these lines, depending on which you need. Copy/paste the line(s) to the [u]top[/u] of your CSS.

For your animelist:
```
@\import "https://malscraper.azurewebsites.net/covers/anime/USERNAME/presets/dataimagelink";
```
For your mangalist:
```
@\import "https://malscraper.azurewebsites.net/covers/manga/USERNAME/presets/dataimagelink";
```
Then, replace the "USERNAME" text in the lines with your [i]exact[/i] MAL username. For instance, a link for my list would look like this:
```
@\import "https://malscraper.azurewebsites.net/covers/anime/Valerio_Lyndon/presets/dataimagelink";
```

*[Show this step as an image](https://files.catbox.moe/7itwx7.gif)*

## Customisation

Any [list columns](https://myanimelist.net/editprofile.php?go=listpreferences) will work, however `Image`s are required and you must choose between `Chapters` or `Volumes` — not both. The minimum items I recommend are: Image, Score, Episodes/Chapters or Volumes, and Tags. *Do not enable too many list columns at once or they will overlap other elements.*

To add a banner or background, enable the respective section ("Cover Image" or "Background Image") and upload your image of choice. I recommend a ratio of 10:3 (i.e. 1920x576) for the banner image, but any size will work. You can change the background position using MAL's built-in tools (default is center-center), but attachment and repeat functions will not have any effect. More in-depth modification will require changing the CSS.

For more in-depth control such as **theme colours**, image **brightness**, and various **setting toggles**, see the "Variables" section near the top of the code.