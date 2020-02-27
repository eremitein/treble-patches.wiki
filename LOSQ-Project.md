## Download
[GSI ARM64 A-only vanilla (2020.02.27) v212](https://sourceforge.net/projects/treblerom/files/LOSQ/2020.02.27/lineage171-phh-200227-arm64a-vanilla-zero.img.7z/download) || [GSI ARM64 A/B vanilla (2020.02.27) v212](https://sourceforge.net/projects/treblerom/files/LOSQ/2020.02.27/lineage171-phh-200227-arm64ab-vanilla-zero.img.7z/download)

## About
**LOSQ** is a project which based on [LineageOS](https://github.com/LineageOS) and [Andy Yan](https://github.com/AndyCGYan)'s Treble GSI patches. Built with all Andy's patches & recommendations, also even without "ALLOW_MISSING_DEPENDENCIES=true" flag.
Fully compatible with PHH-Treble patches exclude two low level changes: 
- no root app, no "su" binary in system 
- by default exist file /system/phh/secure (for Google Certification PASS)  

## Changes
Update (2020.02.27)
* fixed offline charger
* small changes for UI overlays (fonts, colors)

Update (2020.02.23)
* version of patches phh-treble v212
* added height controller for Q-gestures
* reverted network speed indicator with some changes for notched devices
* added new overlays for theming: Gray & Pixel accents, few fonts

Update (2020.02.20) //need clean install!
* reverted AudioFX
* replaced Gallery2 with SimpleGallery-legacy
* now some pre-installed Apps can be disables from Settings
* default font changed to GoogleSans and UI style to Pixel look
* Messaging app fixed: now selecting SIM works after set once in system settings
* in Trebuchet launcher added double tap for screen-off gesture
* stock sounds replaced with Q Google sounds

Initial release
* version of patches phh-treble v210
* changed the "Main Icon"
* certification (after installing gapps) on my device passed without any patches and magisk 
* tuning of the status bar, icons more tightly to each other 
* additional fixes for Mi A2 lite (now no treble patches after installation) 
* fixed DT2W option for some Xiaomi devices (works on MiA2Lite)
* added option "Swipe for notifications" for fingerprint scanner
* DPI change setting is now in the "Display" section
* IMEI info is hidden under each available SIM card
* added 0.2x and 0.8x to the animation speed selection menu
* in Settings added SELinux status informer
* fixed DeskClock widget (with the GoogleSans font was cropped)
* turned off the indicator flashing when the battery level is low
* replaced wallpaper (oldschool?;)
* for Mi A2 Lite, LTE is set by default
* fixed status info of security patches (system and vendor)
* in stock camera removed HAL3 green artefacts which exist on some Xiaomi devices
* fixed black USSD window in white theme
* removed AudioFX (broked)
* removed Network Traffic Indicator (broked)

## Bugs
* excluding fixes, the same as on LineageOS 17.1 by Andy Yan (in some cases does not work: broadcasting on TV, calls via BT; offline charging does not work normally - the splash logo is constantly on; problems with GPS etc etc)