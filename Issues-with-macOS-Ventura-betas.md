This is a list of known bugs and fixes with the underlying changes on macOS Ventura:

# Cannot install screen saver by double clicking it

~~Temporary workaround : You can copy your screensaver manually in `~/Library/Screen Savers/`~~ 

(reported as FB10336169)

*This bug is fixed as of macOS Ventura beta 3!*

# Closing a screen saver control sheet crashes Settings extension

~~`/System/Library/ExtensionKit/Extensions/Screen Saver.appex` is the one crashing.~~

~~Happens with all 3rd party screen savers tested so far (including Fliqlo and Electric Sheep)~~

(reported as FB10339801) 

*This bug is fixed as of macOS Ventura beta 3!*

# Screen saver Preview is restarting every few seconds, can't click the Options button

~~Still investigating, may only happen with HDR. As a workaround, click "Preview", exit the preview, and you should be able to click now.~~
This is a HDR issue. Aerial 3.1.0beta3 disables the preview now if your settings are HDR, to workaround the issue.

(reported as FB11238967)

# isPreview bug may be finally fixed ?

99% confident this bug is finally fixed (init always returning true for isPreview, whether running in fullscreen mode or not)!

