# Firefox is not currently supported by beardedspice.

There is however a "media control feature" available in Firefox version 81 and above [[1]](https://support.mozilla.org/kb/control-audio-or-video-playback-your-keyboard). If it is disabled, you can enable it in the preferences: `Preferences -> General -> Control media via keyboard, headset, or virtual interface`

For older versions of Firefox, you can enable it via `about:config` by setting `media.hardwaremediakeys.enabled`, as shown below.

## How to activate the feature in Firefox versions before 81

1. navigate to `about:config` in the address bar.
![accessing about:config in the URL bar](https://i.imgur.com/Y11mm66.png)
2. Read and accept the warning and make sure you understand the consequences of changing advanced settings.
![Proceed with caution warning](https://i.imgur.com/KKj0OW1.png)
3. Use the search bar to search for `media.hardwaremediakeys.enabled`.
![Search for media.hardwaremediakeys.enabled](https://i.imgur.com/cSVHxnP.png)
4. Toggle it from false to true. You can use the button on the right or double click.
![Toggle the setting to true.](https://i.imgur.com/XWQxvb5.png)