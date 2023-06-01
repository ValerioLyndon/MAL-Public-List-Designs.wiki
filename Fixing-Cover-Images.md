[size=125]This guide is meant to assist you in getting high resolution cover images fixed and working on your anime or manga list in cases of breakage and low-resolution, blurry images. So if your images look like this...

[img]https://i.imgur.com/QVxtM7C.png[/img]

... but are meant to look like this...

[img]https://i.imgur.com/tlY1EYL.png[/img]

... you're in the right place. Let's go over some of the causes and how to correct them.[/size]

[size=150][b]Causes of Issues & How to Fix Them[/b][/size]
[size=110][list][*] If only one or two covers are affected, you may simply have to wait 24 hours for the generator to catch up.
[*] You may have a private list. Set it to public in your [url=https://myanimelist.net/editprofile.php?go=listpreferences]list settings[/url], or see the "Fix for Any Issue" below.
[*] The Brave browser's adblocker can cause issues. Try enabling third-party cookies for MAL or lowering your "shield" entirely. You may also try the "Fix for Certain Extensions or Browsers" below.
[*] The Safari browser may disable the automatic detection of your username/list type. Try the "Fix for Certain Extensions or Browsers".
[*] Many themes using the Modern preset require you to have images enabled in your [url=https://myanimelist.net/editprofile.php?go=listpreferences]settings[/url]. Try enabling them.
[*] If the problem began after you modified the theme, you may have accidentally broken the code. Try a fresh install of the theme from wherever you acquired it.
[*] If you're using a privacy or adblocking extension, these may be causing issue. Try temporarily disabling extensions to see if it helps. If this fixes your issue, there is usually a way to re-enable the extension while disabling its functionality on MyAnimeList.[/list][/size]
[size=150][b]Fix for Certain Extensions or Browsers[/b][/size]

[size=110][list=1][*] Split your anime/mangalist over two [url=https://myanimelist.net/ownlist/style]themes/styles[/url]; You can use identical code except for the separate anime/mangalist links provided here. This is to prevent loading CSS data we won't need, thereby speeding up load times. You may skip this step [b]unless[/b] you are using the "more" generator preset.
[color=transparent]-[/color]
[*] Add the link(s) you require to the top of your CSS:
[b]Anime:[/b]
[code]@\import "https://malscraper.azurewebsites.net/covers/anime/<USERNAME>/presets/<PRESET>";[/code][b]Manga:[/b]
[code]@\import "https://malscraper.azurewebsites.net/covers/manga/<USERNAME>/presets/<PRESET>";[/code]
[*] Replace the <USERNAME> text, including the <> marks, with your [i]exact[/i] MAL username.
[color=transparent]-[/color]
[*] Replace the <PRESET> text with the correct preset for your list. Valid presets are: more, animetitle, animetitlebefore, animetileafter, datatitle, datatitlebefore, datatitleafter, dataimage, dataimagebefore, dataimageafter. If you already have a cover image import, you can probably find what preset to use by reading the URL.
[quote][size=91][color=#888]@\import "https[i][/i]://malscraper.azurewebsites[i][/i].net/covers/auto/presets/[/color][b]dataimagelink[/b][color=#888]";[/color][/size][/quote]If you can't tell, simply cycle through each preset until one works.
[color=transparent]-[/color]
[*] Once the username and preset are replaced, your imports should look something like this:
[code]@\import "https://malscraper.azurewebsites.net/covers/anime/Valerio_Lyndon/presets/dataimagelink";[/code]
[*] Finally, I highly recommend deleting any cover imports that were previously in your code (but not the new ones!). This can be skipped, but completing this will help prevent further issues and improve performance.

Before you begin, copy-paste your code into a text editor so you have a copy if anything goes wrong. Then, you may start deleting. Make sure you aren't deleting theme or font imports. You can often tell what it is by the domain or URL. Here's some examples of both. Cover image imports (delete):
[code]@\import "https://malscraper.azurewebsites.net/covers/auto/presets/dataimagelink";
@import url(https://malcat-gen.appspot.com/series?preset=dataimagelinkbefore);
@import "https://malgen.tk/auto/";[/code]
Theme and font imports (don't delete):
[code]@\import "https://valeriolyndon.github.io/MAL-Public-List-Designs/Clarity%20Theme/Theme%20-%20Compressed.css";
@\import "https://dl.dropboxusercontent.com/u/118667597/ShelterCSS/NewListTestShelterNier.css";
@\import "https://fonts.googleapis.com/css?family=Oswald";[/code][/list]If you're still having an issue, try using the "Fix for Any Issue" below.[/size]

[size=150][b]Fix for Any Issue[/b][/size]

[size=110]This solution [i]should[/i] fix any issue you're having, apart from completely broken code. That said, it's inferior to the regular generator as this is a manually-maintained list of all covers in the database. This means a couple of things. One: some images will occasionally be missing or out-of-date, and two: the files range from 2MB (animelist) to 7MB (manga), slowing down page load times. If you do come across any problematic images, I invite you to let me know via the comments.

[list=1][*] Split your anime/mangalist over two [url=https://myanimelist.net/ownlist/style]themes/styles[/url]; You can use identical code except for the separate anime/mangalist links provided here. This is to prevent loading CSS data we won't need, thereby speeding up load times. You may skip this step [b]unless[/b] you are using the "more" generator preset.
[color=transparent]-[/color]
[*] If you already have a cover image import on your list, try to check what preset it's using. You can generally tell by reading the URL.
[quote][size=91][color=#888]@\import "https[i][/i]://malscraper.azurewebsites[i][/i].net/covers/auto/presets/[/color][b]dataimagelink[/b][color=#888]";[/color][/size][/quote]If you can't tell, simply cycle through each preset in the next step until one works.
[color=transparent]-[/color]
[*] With the knowledge of your preset from the previous step, find the links you need from this list and add the anime and/or manga imports to the top of your CSS.

Please [b]do not add multiple anime or multiple manga links[/b] at the same time. Use one anime import and one manga import, no more. These files are already large on their own.
[spoiler="Modern List Presets"][spoiler="dataimagelink"]Anime:
[code]@\import "https://dl.dropboxusercontent.com/s/ywsr2ctgmxgxt3v/animelist_dataimagelink.css";[/code]Manga:
[code]@\import "https://dl.dropboxusercontent.com/s/xkier4ibskg0lny/mangalist_dataimagelink.css";[/code][/spoiler][spoiler="dataimagelinkbefore"]Anime:
[code]@\import "https://dl.dropboxusercontent.com/s/71mrsl1iz0z11p2/animelist_dataimagelinkbefore.css";[/code]Manga:
[code]@\import "https://dl.dropboxusercontent.com/s/dpqglnr3slmgp7t/mangalist_dataimagelinkbefore.css";[/code][/spoiler][spoiler="dataimagelinkafter"]Anime:
[code]@\import "https://dl.dropboxusercontent.com/s/uv45ufe75iahzws/animelist_dataimagelinkafter.css";[/code]Manga:
[code]@\import "https://dl.dropboxusercontent.com/s/t9cut10v3z7673z/mangalist_dataimagelinkafter.css";[/code][/spoiler][spoiler="datatitlelink"]Anime:
[code]@\import "https://dl.dropboxusercontent.com/s/wx90l3c4c7xvdic/animelist_datatitlelink.css";[/code]Manga:
[code]@\import "https://dl.dropboxusercontent.com/s/3g2ls6iqth16hjy/mangalist_datatitlelink.css";[/code][/spoiler][spoiler="datatitlelinkbefore"]Anime:
[code]@\import "https://dl.dropboxusercontent.com/s/9k93t0llaxs2tnm/animelist_datatitlelinkbefore.css";[/code]Manga:
[code]@\import "https://dl.dropboxusercontent.com/s/s1ajchws0j4bk4p/mangalist_datatitlelinkbefore.css";[/code][/spoiler][spoiler="datatitlelinkafter"]Anime:
[code]@\import "https://dl.dropboxusercontent.com/s/mx1jlsk4ahgtw8m/animelist_datatitlelinkafter.css";[/code]Manga:
[code]@\import "https://dl.dropboxusercontent.com/s/w8t0gy76zg2v1c7/mangalist_datatitlelinkafter.css";[/code][/spoiler][/spoiler]
[spoiler="Classic List Presets"][spoiler="animetitle"]Anime:
[code]@\import "https://dl.dropboxusercontent.com/s/jo61vzszw1cv36z/animelist_animetitle.css";[/code]Manga:
[code]@\import "https://dl.dropboxusercontent.com/s/vdktlwfau0uzfl4/mangalist_animetitle.css";[/code][/spoiler][spoiler="animetitlebefore"]Anime:
[code]@\import "https://dl.dropboxusercontent.com/s/phxo1mdj9pn0mmu/animelist_animetitlebefore.css";[/code]Manga:
[code]@\import "https://dl.dropboxusercontent.com/s/xv8fhxxnfle5k2k/mangalist_animetitlebefore.css";[/code][/spoiler][spoiler="animetitleafter"]Anime:
[code]@\import "https://dl.dropboxusercontent.com/s/x0y4s1d4jy44js5/animelist_animetitleafter.css";[/code]Manga:
[code]@\import "https://dl.dropboxusercontent.com/s/938kgta66p8p2zg/mangalist_animetitleafter.css";[/code][/spoiler][spoiler="more"][b]DO NOT use both of these on the same list.[/b] Due to the format of this preset, they will conflict. You [b]must[/b] split your CSS into separate anime and manga styles.

Anime:
[code]@\import "https://dl.dropboxusercontent.com/s/r89y41zqmt8waaz/animelist_more.css";[/code]Manga:
[code]@\import "https://dl.dropboxusercontent.com/s/b86evgmqh9h6b1p/mangalist_more.css";[/code][/spoiler][/spoiler]
[*] Finally, I highly recommend deleting any cover imports that were previously in your code (but not the new ones!). This can be skipped, but completing this will help prevent further issues and improve performance.

Before you begin, copy-paste your code into a text editor so you have a copy if anything goes wrong. Then, you may start deleting. Make sure you aren't deleting theme or font imports. You can often tell what it is by the domain or URL. Here's some examples of both. Cover image imports, usually hosted on random websites, often with "gen" or "preset" in the link. Delete:
[code]@\import "https://malscraper.azurewebsites.net/covers/auto/presets/dataimagelink";
@import url(https://malcat-gen.appspot.com/series?preset=dataimagelinkbefore);
@import "https://malgen.tk/auto/";[/code]
Theme and font imports, usually from a file hosting service such as Dropbox, Github, or Google. Don't delete:
[code]@\import "https://valeriolyndon.github.io/MAL-Public-List-Designs/Clarity%20Theme/Theme%20-%20Compressed.css";
@\import "https://dl.dropboxusercontent.com/u/118667597/ShelterCSS/NewListTestShelterNier.css";
@\import "https://fonts.googleapis.com/css?family=Oswald";[/code][/list][/size]

[center][size=175]If you're still having an issue after this, feel free to contact me.[/size][/center]