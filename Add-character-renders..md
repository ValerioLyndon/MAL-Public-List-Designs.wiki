*You are here:* [[Home]] > [[Clarity]] > **Add character renders.**

***

This mod adds two optional character renders on the left and right of the list. Do note that the renders will not be properly visible at low resolutions. I recommend having at least a 1600x900 monitor to add renders, as they purposefully do not intersect the center list area.

![Preview](https://i.imgur.com/rqQ2FN9.png)

## Installation (two renders)

1. Place the code from this link at the bottom of your CSS.

[CODE](https://valeriolyndon.github.io/MAL-Public-List-Designs/Clarity%20Theme/Mod%20-%20Character%20Renders.css)

2. Replace either of the "URLHERE" sections with the direct link to the image you want. If you do not want one of the renders then you can leave the URL text untouched.

> [[Help with image hosting|Image-Hosting-Tips]]

3. OPTIONAL. You can also change the `background-position`s to [something else](https://www.w3schools.com/cssref/pr_background-position.asp#midcontentadcontainer) or add a [background-size](https://www.w3schools.com/cssref/css3_pr_background-size.asp#midcontentadcontainer) if you find your render is positioned incorrectly.

## Installation (two renders per category)

1. Place the code from this link at the bottom of your CSS.

[CODE](https://valeriolyndon.github.io/MAL-Public-List-Designs/Clarity%20Theme/Mod%20-%20Character%20Renders%20Per-Category.css)

2. Find the two `none` texts for each category within the newly pasted code. Each category and render is clearly labelled with the render codes right after the category:
```
/* completed */
--render-left: none right bottom / contain;
--render-right: none left bottom / contain;
```
3. Change the `left` and/or `right` variables as desired. These variables represent a normal [CSS background property](https://developer.mozilla.org/en-US/docs/Web/CSS/background#values).
- The "none" text can be changed to a [CSS url](https://developer.mozilla.org/en-US/docs/Web/CSS/url): `url(https://example.com/image.png)`
- The `left bottom`/`right bottom` are the [position](https://www.w3schools.com/cssref/pr_background-position.asp) of the image relative to the render container.
- The `contain` is the [size](https://www.w3schools.com/cssref/css3_pr_background-size.asp).