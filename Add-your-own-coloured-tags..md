*You are here:* [[Home]] > [[Clarity]] > **Add your own coloured tags.**

***

**This** is a template for adding coloured tags to your list.
```
.data.tags span a[href*="=TAGNAME"] { background: COLOUR }
```

You can also change studios and licensors in a similar manner. Here are templates for that. Studios:
```
.data.studio span a[href$="/STUDIONUM"] { background: COLOUR }
```
Licensors:
```
.data.licensor span a[href$="/LICENSORNUM"] { background: COLOUR }
```

If you're already acquainted with CSS you should be good to go, but for more info you can keep on reading for some explanations. Most of the blurb relating to tags also applies to studios and licensors. I will specify exceptions where needed.

These templates can be copy-pasted for every tag that you want to colour, with "TAGNAME" replaced by a tag's URL name/format. You set the colour by replacing "COLOUR" with a CSS colour. Directly below is an example of a piece of code that makes tags named "Satirical Comedy" the colour orange.
```
.data.tags span a[href*="=Satirical%20Comedy"] { background: #f2b40c }
```

And here are examples of studios and licensors being modified.
```
/* Kyoto Animation */
.data.studio span a[href$="/2"] { background: #196619 }

/* Fanworks */
.data.studio span a[href$="/866"] { background: black }
```


### Getting the tag in URL format.

When putting the tag in your code, it has to be the URL version of your tag. The easiest way to find the URL version of your tag is by hovering your mouse over your tag. In one of your screen corners (generally bottom left) it should display the URL, including the tag section, and you can copy it into the code as seen there. It will be after the "tag=" text.

![](https://i.imgur.com/XMI239y.png)

Alternatively, assuming you don't have any special characters in your tag names (such as @, &, ^, etcetera etcetera), you can simply convert any spaces in your tags to "%20". So "This is a tag" would become "This%20is%20a%20tag". If something isn't working you can always fallback to the mouse-hover method.

For studios and licensors it's almost the same, except you will need to replace the "STUDIONUM"/"LICENSORNUM" with an ID instead of a name. Hover over the link to the studio/licensor or visit the URL to find the number.

![](https://i.imgur.com/hHsFBA4.png)

### CSS Colours

If you are unacquainted with how to use CSS colours, I would recommend [googling "color picker"](https://www.google.com/search?q=color%20picker). There is one built into Google and many other websites with the same functionality. It should work just fine as long as you have a valid CSS colour. Below is a list of all valid types, using a colour picker that provides any of these or experimenting with these values yourself should be fine.

1. RGB values, i.e rgb(25, 51, 68) or rgba(25, 51, 68, 0.3)
2. Hex values, i.e. #3689ff or #38f
3. HSL values, i.e. hsl(281, 75%, 90%) or hsla(281, 75%, 90%, 0.7)
4. Named colours i.e. "blue" or "red", full list [[here]](https://www.w3schools.com/colors/colors_names.asp)



### Text Colour

You can also add a text color by adding in a little bit more code. Here are the templates.
```
.data.tags span a[href*="=TAGNAME"] { background: BGCOLOUR; color: TEXTCOLOUR !important }
```
```
.data.studio span a[href$="/STUDIONUM"] { background: BGCOLOUR; color: TEXTCOLOUR !important }
```
```
.data.licensor span a[href$="/LICENSORNUM"] { background: BGCOLOUR; color: TEXTCOLOUR !important }
```

The only difference between this and the templates above is the addition of "; color: __ !important". You could also not change the background at all, only changing the text colour, by simply removing the "background: __;" text.
```
.data.tags span a[href*="=TAGNAME"] { color: TEXTCOLOUR !important }
```
```
.data.studio span a[href$="/STUDIONUM"] { color: TEXTCOLOUR !important }
```
```
.data.licensor span a[href$="/LICENSORNUM"] { color: TEXTCOLOUR !important }
```


### Tip: Keeping code organized and readable.

It's always a good idea to keep code as understandable as possible, since you might come back in 6 months and have no clue what any of it does otherwise!

Code can sometimes be self explanatory; For instance, tags have their name in the URL, which makes it reasonably easy. But for studios and licensors all you have is a little number that means nothing without finding it again. This is where comments can be useful! You may have noticed them in other code on this forum post and further up in some of the demonstrations.
```
/* Kyoto Animation */
.data.studio span a[href$="/2"] { background: #196619 }

/* Fanworks */
.data.studio span a[href$="/866"] { background: black }
```

See the names above each code piece? They're the comments, and are defined by preceding a piece of text with "/*" and enclosing with "*/". Anything within those two marks will not affect any other code, so you can write whatever you want there or even put code you don't want enabled at this time. Just make sure you open and close each correctly, /* like this every time */ or you may accidentally comment out large chunks of code which can be annoying. The CSS editor built into MAL has colouring that will grey out comments so it's easy to tell when you haven't closed something correctly.

### Tip: Colouring multiple tags with one colour.

If you have several tags you are colouring the same (maybe you have a bunch of genre tags or something), you can do this a lot easier by using commas. Instead of writing near-identical new lines for each and every tag, you can simply write the colour once. Just put commas in between the tag selectors. Here's an example of how the code would look.
```
.data.tags span a[href*="=TAGNAME"],
.data.tags span a[href*="=TAGNAME"],
.data.tags span a[href*="=TAGNAME"]
{ background: COLOUR }
```

If you use this method, make sure to not have a comma after the last selector. Notice how there are only commas between tag selectors, not after the last one. Same as in normal English, you don't end a list with another comma.

### Troubleshooting: Tags being incorrectly selected?

The basic template I gave above selects tags based on the beginning of their names. It does not select tags based on the entire name. The problem with this is if you have two tags with the same starting text. For instance, if you had a tag "Fav" and "Fav 2018" then they will likely conflict. Here's an example.
```
.data.tags span a[href*="=Fav%202018"] { background: red }

.data.tags span a[href*="=Fav"] { background: blue }
```
In this example, both tags would be coloured blue, even though you want "Fav 2018" to be coloured red. The CSS considers both of these to be the same priority and defaults to the lowest piece of code.

There are two ways you can fix this.
The first is to change the order of your code. In CSS, if two lines of equal priority are conflicting, the furthest down takes priority. So, if you have conflicts of interest, place the more generic use-case above the more specific tags. For instance, "Fav" would go above "Fav 2018" in the code, since "Fav" will have more matches and is, therefore, less specific. Here's the previous example but with the correct order:
```
.data.tags span a[href*="=Fav"] { background: blue }

.data.tags span a[href*="=Fav%202018"] { background: red }
```


The second fix is to use a more detailed selector.
```
.data.tags span a[href$="=TAGNAME"],
.data.tags span a[href*="=TAGNAME&"]
{ background: COLOUR }
```
In this template, you have to insert the same tag name twice. You can see an example of it filled out here:
```
.data.tags span a[href$="=Comedy"],
.data.tags span a[href*="=Comedy&"]
{ background: blue }
```