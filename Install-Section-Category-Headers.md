*You are here:* [[Home]] > [[Clarity]] > **Install Section/Category Headers**

***

To add section/category headers to your all anime/manga pages, you can use these userscripts. To install, these will require a browser extension that can run userscripts, such as [Tampermonkey](https://www.tampermonkey.net/?ext=dhdg&browser=chrome). Visitors to your list won't need this extension.

These headers come in two flavours, basic and rounded. You may find previews here: [Basic Preview](https://i.imgur.com/aMLiViC.png) - [Rounded Preview](https://i.imgur.com/BaP4ZZo.png)

## Installation - Basic Style

Visit this link to install the script: [Link](https://github.com/ValerioLyndon/MAL-Public-List-Designs/raw/master/Clarity%20Theme/Scripts/Category%20Headers%20Updater%20(Basic).user.js)

> If you have a userscript browser extension, as previously mentioned, then visiting this link will prompt you to install the script.

Then, add the code from this link to the bottom of your MyAnimeList CSS: [Code](https://github.com/ValerioLyndon/MAL-Public-List-Designs/raw/master/Clarity%20Theme/Scripts/Category%20Headers%20Updater%20(Basic).user.js)

## Installation - Rounded Style

Visit this link to install the script: [Link](https://github.com/ValerioLyndon/MAL-Public-List-Designs/raw/master/Clarity%20Theme/Scripts/Category%20Headers%20Updater%20(Round).user.js)

> If you have a userscript browser extension, as previously mentioned, then visiting this link will prompt you to install the script.

Then, add the code from this link to the bottom of your MyAnimeList CSS: [Code](https://valeriolyndon.github.io/MAL-Public-List-Designs/Clarity%20Theme/Mod%20-%20Category%20Headers%20Round%20Compressed.css)

## You should know

1. These headers will only display on the basic, unsorted all anime page. If you are sorting by a different order, searching by tag, or searching titles, the headers will be hidden.

2. **Do not** change or restyle the `/*MALFOX START*/` and `/*MALFOX END*/` markers, nor should you place any new code within these two markers. Anything between these two markers gets wiped every time the script runs, and if you make these markers unidentifiable (changing whitespace, comment marker placement, etc) then the tool won't be able to delete the code it's looking for. Best case it could break the header code, worst case it could delete some of your other code if you really messed up the markers and ran the script multiple times afterwards.
