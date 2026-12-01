## ![img](https://raw.githubusercontent.com/schomery/popup-blocker/fe2d5bc0a03a69411520ce79c79f57c8195be077/v3/data/icons/32.png) Modern Popup Blocker

**Modern Popup Blocker** is a fork of [schomery/popup-blocker](https://github.com/schomery/popup-blocker) ("Popup Blocker (strict)") featuring an updated UI with dark mode support for the popup, options page, and notification toast.

It is a lightweight browser extension designed to prevent the opening of popup windows on websites. Unlike other popup blockers, this extension doesn't wait to block popups after they appear; instead, it intercepts and blocks them as soon as they are requested. This extension puts a halt to all requests for new windows, requiring your input to either permit or deny each request. Multiple distinct requests are presented in a list, and if a website makes repeated requests to a specific URL, a badge number will display, indicating the total number of requests for that particular web address.

### Preview

[![Preview](https://img.youtube.com/vi/Jp-RaiTHzCQ/0.jpg)](https://www.youtube.com/watch?v=Jp-RaiTHzCQ)

### Features

* Popup blockage triggered by the window.open method
* Popup prevention through the about:blank linking technique
* Previewing popup links via a notification box

### Actions

1. Deny popup request
2. Allow popup request
3. Open popup request in a background tab
4. Redirect current page to popup URL source

### Supported blocking methods:
1. `window.open`
2. `a->target=_blank`
3. Form submission

### Installation

Install the latest version from your browser official store:

| Browser | Address |
|---|---|
| Chromium / Google Chrome | https://chrome.google.com/webstore/detail/popup-blocker-strict/aefkmifgmaafnojlojpnekbpbmjiiogg |
| Microsoft Edge | https://www.microsoft.com/store/p/popup-blocker/9ng26z2368n6 |
| Firefox / Firefox for Android | https://addons.mozilla.org/firefox/addon/popup-blocker/ |
| Opera | https://addons.opera.com/extensions/details/popup-blocker-ultimate/ |

### Links

 * FAQs Page: https://webextension.org/listing/popup-blocker.html
 * Test Page:  https://webbrowsertools.com/popup-blocker/

### Screenshot

![img](https://addons.mozilla.org/user-media/previews/full/179/179585.png)

### Make a Donation

If this project helps you, please consider donating to the original creator at [schomery/popup-blocker](https://github.com/schomery/popup-blocker) :)


### Help with Translation

You can help translate the upstream Popup Blocker (strict) into your language; https://explore.transifex.com/github-7/popup-blocker-strict/

### License

Modern Popup Blocker is an open-source project released under [MPL-2.0](LICENSE) (forked from [schomery/popup-blocker](https://github.com/schomery/popup-blocker/blob/master/LICENSE)).
