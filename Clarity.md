## Contents / Jump To

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Further Modification](#further-modification)
4. [Tips & Tricks](#tips--tricks)

***

# Introduction

The default list design didn't resonate with my aesthetics and I wished for a bit more flair than that small image banner provided. So, I started messing around and after a couple of months this is what became of the idea, albeit less refined than now. I've since improved the code to accomodate as much customization as possible. Without a doubt, this is the theme I have put the most work into. I hope you have fun with it!

### Theme Specifications & Highlights:
- Works on modern anime and manga lists.
- Supports all list columns.
- Light and dark themes.
- Customisable cover image, character image, profile picture, and name text.
- Modifications for anyone's needs: horizontal tags, section headers, colours, tag descriptions, and more. See ["Further Modification"](#further-modification) section.

![Awards](https://i.imgur.com/M5Xu7OV.png) ![Awards](https://i.imgur.com/FAkrx0C.png)

# Installation

### Step 1.

First up, [list columns](https://myanimelist.net/editprofile.php?go=listpreferences). Most items work, but "Notes" are disabled by default and there are some situations that can look strange. Here's what to be careful of.

**Groupings (items that should be enabled together):**
* "Chapters" + "Volumes"
* "Start/End Dates" + "Total Days Watched"

**Recommendations (for best display, not required):**
* Enable "Type".
* If using "Numbers", enable "Image".

### Step 2.

Go to your [theme editing page](https://myanimelist.net/ownlist/style/theme/1) and find the custom CSS box underneath the "Add Custom CSS" header. Make sure it is empty, then copy-paste the code from this link into the box.

**[CODE](https://raw.githubusercontent.com/ValerioLyndon/MAL-Public-List-Designs/master/Clarity%20Theme/Theme%20-%20Compressed.css)**

### Step 3.

Append this section below the previous code block.
```
body { --avatar: url(URLHERE); }
```
Next, find your MyAnimeList avatar URL **OR** use a custom image URL. Then, paste the URL between the brackets of the `url()` text, overwriting where it says `URLHERE`.

> See [how to find your myanimelist avatar](#how-to-find-your-myanimelist-avatar-url) to easily use your MAL image, or [[image hosting tips|Image-Hosting-Tips]] for help hosting a custom image.

### Step 4. (optional)

This step adds the name text to the top banner and if desired can be skipped without causing issues.

You will need to append this code to what you already have (just like you did with the last step) but change the text in between the quotes to your own desired name.
```
body { --name: "Yui\a   Hirasawa"; }
```

While personalizing, please take note of the following:
- The spaces are important, as they make the name appear nicely positioned. If the spacing looks really bad try adding or removing spaces and see how it looks.
- The "\a" is important. Without it the name will be a single line instead of two!


So, for someone named John Doe, they may want this:
```
body { --name: "John\a    Doe"; }
```

### Step 5. (optional)

To change your list to dark mode, append the entire code block from the link below to your current CSS.

**[CODE](https://raw.githubusercontent.com/ValerioLyndon/MAL-Public-List-Designs/master/Clarity%20Theme/Mod%20-%20Dark%20Mode%20Compressed.css)**

# Further Modification

> **Unless otherwise instructed, add all extra code to the end of your CSS, below everything else.**

- [[Change theme images and colours.|Change-theme-images-and-colours.]]
- [[Add large covers.|Add-large-covers.]]
- [[Favourite hearts (tag display).|Favourite-hearts-(tag-display).]]
- [[Horizontal tags.|Horizontal-tags.]]
- [[Convert tags to review/notes.|Convert-tags-to-review-notes.]]
- [[Add character renders.|Add-character-renders.]]
- [[Add your own coloured tags.|Add-your-own-coloured-tags.]]
- [[Add tag descriptions on hover.|Add-tag-descriptions-on-hover.]]
- [[Install Section Category Headers|Install-Section-Category-Headers]]
- [[Popular/requested user changes.|Popular-requrested-user-changes.]]

# Tips & Tricks

## How to find your MyAnimeList avatar URL.

1. Go to your profile.

2. Right click your profile image and select "copy image address" (or similar, it may be worded differently in your browser!). The dialogue looks like this (left image: Chrome, right image: Firefox).

![](https://i.imgur.com/gD7P8XY.png) ![](https://i.imgur.com/pGaxnXQ.png)

3. That's it! The image URL should now be copied to your clipboard ready for pasting into the code. The URL should look very similar to this but with a different number string: 
```
https://cdn.myanimelist.net/images/userimages/5889451.jpg
```