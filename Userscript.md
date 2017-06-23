## Legacy Userscript (Deprecated)
#### The userscript version of deviantART Filter is being [deprecated](https://en.wikipedia.org/wiki/Deprecation) in favor of the [browser extension](https://github.com/rthaut/deviantART-Filter#installation) versions. It is *strongly* recommended that you transition to a true browser extension (see the [transition instructions](#transitioning-from-legacy-userscript) below) as soon as possible.

* * *

### Transitioning from Legacy Userscript
:exclamation: **NOTE:** These steps assume you already have the userscript version installed and have been using it already.
1. Open [deviantART](https://www.deviantart.com/), then click the "Manage Filters" link in the top right corner of the page (next to your username)
1. Click the Settings tab, then click the Export Filters button
1. Copy the **entire** block of text that appears below the button and paste it into a text editor for later use
    - You can click anywhere in the textbox, then press `CTRL`+`A` (or `CMD`+`A`) on your keyboard to select all of the text
    - You may want to save the file in your text editor, just in case, but this is not necessary
1. *Disable* the deviantART Filter userscript in Greasemonkey/Tampermonkey
    - If you don't disable the userscript now, you will end up with 2 "Manage Filters" links on deviantART...
1. Install the deviantART filter web extension for Chrome/Firefox (see the [installation links](https://github.com/rthaut/deviantART-Filter#installation) on the README)
1. Visit [deviantART](https://www.deviantart.com/) again and open the Settings tab again
1. Paste the block of text from step 4 into the textbox below the Export Filters button
1. Click the Import Filters button
1. A dialog will appear confirming the import results
1. *Uninstall* the deviantART Filter userscript from Greasemonkey/Tampermonkey (if you didn't do so already)

* * *

### Installation Instructions
**Final Warning:** The only reason for you to be installing the usercript version of deviantART filter is if your primary/favorite web browser is not [officially supported](https://github.com/rthaut/deviantART-Filter/wiki#browser-extensions). That said, you are better off submitting a request for support for that browser, as the userscript is not long for this world...

#### For Mozilla Firefox
1. Install the [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey) Add-on
1. Restart your browser after installation
1. Visit the [script installation URL](https://github.com/rthaut/deviantART-Filter/raw/master/dist/userscript/deviantart_filter.user.js) and follow the prompts from Greasemonkey to complete the installation
    - See [this wiki article](https://wiki.greasespot.net/Greasemonkey_Manual:Installing_Scripts) for help with installing userscripts in Greasemonkey

#### For Google Chrome
1. Install [Tampermonkey Beta](https://chrome.google.com/webstore/detail/tampermonkey-beta/gcalenpjmijncebpfijmoaglllgpjagf) Extension
1. Restart your browser after installation
1. Visit the [script installation URL](https://github.com/rthaut/deviantART-Filter/raw/master/dist/userscript/deviantart_filter.user.js) and follow the prompts from Tampermonkey to complete the installation
    - See [this FAQ entry](http://tampermonkey.net/faq.php#Q102) for help with installing userscripts in Tampermonkey