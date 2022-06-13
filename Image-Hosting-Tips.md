*You are here:* [[Home]] > Image Hosting Tips

***
When using an image in CSS, it must be the **direct** link to an image. It cannot be a link to a webpage.
***

What this means, in practice, is that if you visit the URL it should display only the image. No navigation bar, no ads, no nothing. Just the image.  

You can often tell just by looking at an image if it is a direct link. While not an absolute rule. it will generally end in a file extension: png, jpg, gif, etc. For instance: https://i.imgur.com/abc1234.png.

If you're having trouble finding the direct link, you can often find it by right clicking the image and selecting "Copy Image Link", "Copy Image Address", or even "Open Image in New Tab" and then copying the URL from the address bar.

> These right-click options may be worded slightly different depending on your OS and browser.

![Chrome right-click menu](https://i.imgur.com/gD7P8XY.png) ![Firefox right-click menu](https://i.imgur.com/pGaxnXQ.png)

Hopefully that helps. On a final note, even if you find the direct link to an image on some random website, I recommend rehosting these files to a host you trust. This is because links from unknown sources can often change, break, or simply not work at all. It's not worth the hassle!

Oh, and files from your local computer **must** be rehosted onto an image hosting service. Your computer is not a file host! If your URL begins with `file:///` then it won't work.