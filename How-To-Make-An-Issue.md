Go to the [issues page](https://github.com/kheina-com/Blue-Blocker/issues) and click "New Issue" in the top right. Depending on your issue, you may be asked to collect different things to debug it. But, in general, it's a good idea to at least include your [browser information](#browser-information) and [extension version](#extension-version) along with a brief description of the problem.

# How To Collect Debug Info

## Browser Information
Blue Blocker is available on both [Chrome](https://chrome.google.com/webstore/detail/blue-blocker/jgpjphkbfjhlbajmmcoknjjppoamhpmm) and [Firefox](https://addons.mozilla.org/en-US/firefox/addon/blue-blocker/), though it can be used by any chromium based browser. If you're not using Chrome or Firefox, you may need to google how to retrieve your browser version

### Chrome
1. In the top right corner of the browser window click the 3 vertical dots next to your profile icon and click `Settings`
2. On the left side of this page, click `About Chrome` at the bottom of the list
3. Below the Chrome logo it should say "Version xxx.x.xxxx.xxx (Official Build) (something)"

### Firefox
1. In the top right corner of the browser window click the 3 horizontal next to your profile icon and click `Settings`
2. search "version" in the search bar
3. version information should be highlighted that says "Version xxx.x.x (64-bit)"

Include both this version info along with your OS!  
ex: Chrome Version 114.0.5735.198 (Official Build) (arm64) on MacOs  
or: Firefox 114.0.2 64 bit on Windows 11

## Extension Version
In order to know what version of the extension this error is in, or even if it's already been fixed in a newer version, we need to know what extension version you're using.
1. Find the extension logo in your browser toolbar. On most browsers, they will be in the top right of the window, next to the browser's URL bar
    - note: Your extension might be in a list with other extensions. These are usually found by clicking a puzzle piece found at `1.`
2. Just click the extension logo, this will open up a menu that shows the extension version in the top right in the form `vX.X.X`
<img width="409" alt="image" src="https://github.com/kheina-com/Blue-Blocker/assets/29378233/f1e475d6-d959-4710-bfd6-a29b87543d3f">

## Error Logging
Depending on the issue you're experiencing, you may need to include more or fewer logs listed here. In general, at least include [twitter logs](#twitter-logs), depending on your issue someone may ask you to include more info and will link you to the appropriate steps to take to get it!

### Twitter Logs
These are not logs made by twitter, rather extension logs made while on twitter.com or tweetdeck, as opposed to other pages.
1. Go to twitter.com or tweetdeck (where ever the error is occuring for you
2. Open your browser's Developer Tools by pressing F12 (fn+F12 on mac) or Ctrl+Shift+J (Cmd+Option+J on mac)
3. If not already open, find the tab labelled `Console` at the top of the Developer Tools panel
4. Find recent logs and errors labelled `[Blue Blocker]` and add them to your issue
    - older versions of Blue Blocker sometimes output sensitive information in the developer console. be sure to check anything you put in an issue and remove anything with the terms `auth` or `authorization`

### Service Worker Logs
**[Chrome]**
1. Click the puzzle piece in your browser toolbar, to the left of your profile icon and click "Manage Extensions" at the bottom
2. In the top right of the page, make sure "Developer mode" is enabled
3. Find Blue Blocker in the list and click "service worker" next to "Inspect views"
    - this might also say "service worker (Inactive)" and that's totally normal
4. If there is a button labelled "Errors" also take note of everything in there

**[Firefox]**
1. Go to `about:debugging#/runtime/this-firefox` in your browser's url bar
2. Find Blue Blocker in this list and click the "Inspect" button in the top right of the item
