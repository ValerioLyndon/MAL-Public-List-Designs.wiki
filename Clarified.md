## Contents / Jump To

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Further Modification](#further-modification)

***

![Preview](https://files.catbox.moe/daqh7g.webp)

# Introduction

This design is the culmination of all my experience from creating my other themes, and is meant to fully replace the default list theme with no compromises. What this means is all list columns should work as flawlessly as CSS allows, and features have only been added, not removed. If I had continued changing the design of Clarity, this would be what it became.

### Theme Specifications & Highlights:
- Works on modern anime and manga lists.
- Supports all list columns.
- Light and dark themes.
- Extreme attention to detail on every millimetre of the design.
- Completely customisable images with modifications to add even more.

# Installation

### Step 1.

Copy the theme code from either of these links:

**[Compressed Code - Recommended!](https://raw.githubusercontent.com/ValerioLyndon/MAL-Public-List-Designs/master/Clarified%20Theme/Clarified.min.css)** | **[Uncompressed Code - Use if you want to tinker with the code](https://raw.githubusercontent.com/ValerioLyndon/MAL-Public-List-Designs/master/Clarified%20Theme/Clarified.css)**

> **Tip:** Use CTRL+A to select all of the CSS at once.

*[Show this step as an image](https://files.catbox.moe/ufg28b.gif)*

### Step 2.

Go to your [style page](https://myanimelist.net/ownlist/style/theme/1) and add the code you copied from that link to your "Add Custom CSS" box.

*[Show this step as an image](https://files.catbox.moe/edjnn0.gif)*

# Further Modification

> **Unless otherwise instructed, add all extra code to the end of your CSS, below everything else.**

- [Add Avatar](#add-avatar)
- [Add Character to Banner](#add-character-to-banner)
- [Add Character Renders](#add-character-renders)
- Highlight Favourites (todo)
- Review-style Tags (todo)
- Category-coloured Header Buttons (todo)
- Category-coloured List Accents (todo)
- Change Header Height (todo)
- Change List Width (todo)
- [DIY Coloured Tags](https://github.com/ValerioLyndon/MAL-Public-List-Designs/wiki/Add-your-own-coloured-tags.)

***

## Add Avatar

![](https://i.imgur.com/b5WAFey.png)

Adds a banner to the category bar, similar to Clarity.

### Installation:

1. Append this code: [[Code]](https://raw.githubusercontent.com/ValerioLyndon/MAL-Public-List-Designs/master/Clarified%20Theme/Modifications/Add%20Avatar.css)
2. Find the `url(https://i.imgur.com/0IaceDs.gif)` text within the newly pasted code. Change the URL inside of the parentheses to your desired image. Be sure to not delete the `url()` text.

> [[Image Hosting Tips]]

## Add Character to Banner

![](https://i.imgur.com/ErgFVsZ.png)

Adds a character to the banner for some extra life.

### Installation:

1. Append this code: [[Code]](https://raw.githubusercontent.com/ValerioLyndon/MAL-Public-List-Designs/master/Clarified%20Theme/Modifications/Banner%20Character.css)
2. Find the `url(https://i.imgur.com/JmxfBcB.png)` text within the newly pasted code. Change the URL inside of the parentheses to your desired image. Be sure to not delete the `url()` text.

> [[Image Hosting Tips]]

## Add Character Renders

![](https://i.imgur.com/AmZkI3s.png)

Add a character on one or both sides of your list.

### Installation:

1. Append this code: [[Code]](https://raw.githubusercontent.com/ValerioLyndon/MAL-Public-List-Designs/master/Clarified%20Theme/Modifications/Renders.css)
2. Find the two `url(URLHERE)` texts within the newly pasted code. One will be below a "Left Render" label, the other below a "Right Render". Change one or both of the URL inside of the parentheses to your desired image(s). Be sure to not delete the `url()` text.

> [[Image Hosting Tips]]

If you wish to tweak the sizing or positioning of the renders, change the `background-position` and `background-size` values nearby each URL text. The position is a simple X and Y alignment or position, and the size is either a "px" pixel size or "%" percent size. More info on both of these CSS properties can be found online: [background-position](https://www.w3schools.com/cssref/pr_background-position.asp) / [background-size](https://www.w3schools.com/cssref/css3_pr_background-size.asp).

