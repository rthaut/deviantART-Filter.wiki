## Browser Extensions
deviantART Filter is officially supported for the following web browsers:

| Web Browser | Installation Page |
| ----------- | ----------------- |
| Google Chrome | https://chrome.google.com/webstore/detail/deviantart-filter/odlmamilbohnpnoomjclomghphbajikp |
| Mozilla Firefox | https://addons.mozilla.org/en-US/firefox/addon/deviantart-filter/ |

Additional browsers may be considered for official support based on community feedback (please [submit an issue](https://github.com/rthaut/deviantART-Filter/issues) *if one does not already exist* for new browser support), assuming those browsers utilize the same [WebExtension](https://developer.mozilla.org/en-US/Add-ons/WebExtensions) standard.

* * * 

## About the Old Userscript ...
deviantART Filter originally started as a userscript, and was actively maintained as such for several years. However, both Mozilla Firefox and Google Chrome now utlize the same [technology/framework]((https://developer.mozilla.org/en-US/Add-ons/WebExtensions)) for their native extensions (a.k.a. add-ons), and those extensions can be created through simple JavaScript+HTML+CSS. As such, deviantART Filter has been migrated to a web extension and added to each browser's respective "store" for downloads.

Fortunately for deviantART Filter, web extensions have access to native browser APIs, which facilitate both performance improvements and completely new functionality over the legacy userscripts. Unfortunately, utilizing those APIs will break the userscript version; in order to continue moving deviantART Filter forward, support for the userscript will need to be dropped.

#### With that in mind, the userscript will soon be discontinued entirely, so all users are encouraged to switch to the extension for their browser(s) of choice as soon as possible. [This process](https://github.com/rthaut/deviantART-Filter/wiki/Userscript#transitioning-from-legacy-userscript) will walk you through how to save your existing filters so you don't have to start over completely.