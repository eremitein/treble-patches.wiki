## Download
**[All target builds](https://sourceforge.net/projects/treblerom/files/LOSQ)**

## About
**LOSQ** is a project which based on [LineageOS](https://github.com/LineageOS) with [Andy Yan](https://github.com/AndyCGYan)'s and [phhusson](https://github.com/phhusson)'s Treble GSI patches. Built with all Andy's patches & recommendations, also even without "ALLOW_MISSING_DEPENDENCIES=true" flag. And system can run with SELinux enforced state, as an original Phh AOSP GSI. Fully compatible with PHH-Treble patches exclude one low level change: by default exist file /system/phh/secure (for Google Certification PASS), so if you can boot LineageOS GSI, but can't boot LOSQ - try to removing that file

## Changes
**Update (2020.10.17)**
* latest phh treble patches
* latest LineageOS 17.1 sources
* this release with "secure" file and without su/Superuser (most people [voted](https://t.me/c/1424073104/73033))
* autobrightness disabled by default again, because some devices stuck on bootanimation (for sample Samsung A70/A71)
* tweaks for Xiaomi Redmi Note 9 'merlin' (audiojack, brightness, fp touches)
* changed minimal brightness level for Redmi Note 8 Pro
* Bromite WebView 85.0.4183.110 (newest version have bug when downloading something)

**Update (2020.10.10)**
* latest LineageOS 17.1 sources (October SPL)
* latest phh treble patches (include Galaxy A71 fix)
* all builds now have system root 'su' and Superuser, also no "secure" file
* due to those changes no SafetyNet pass by default, you should set it manually
* added custom Google Cloud restore option (Settings > Accounts)
* by default enabled automatic brightness
* added DT2W support for QIN 2
* initial Redmi 9 'galahad' overlay
* added few patches from GrapheneOS
* major interface speed improvements
* reworked Speed UI overlays
* added 4x2 QS tiles sheet
* Bromite WebView 86.0.4240.73

**Update (2020.09.17)**
* September SPL
* fixed boot on Mi 10 (Lite), K30 (Pro)
* removed Updater (useless in GSI)
* added option to set statusbar edges padding
* added 3x2 QS tiles sheet
* have ARM A-only Go (1.5+Gb)
* default AOSP bootanimation (for more generic)
* Bromite WebView 85.0.4183.110

**Update (2020.08.13)**
* phh-treble patches v222+
* updated current LineageOS sources
* fixed custom animation values for non English locale
* **added Gapps variants**: used normal webview (no errors to installing Chrome), stock launcher with Google Feed (and without crappy search bar)
* few changes to reduce consumed resources - more space, more speed, more battery life
* Bromite webview updated to v84.0.4147.121

**Update (2020.07.28)**
* phh-treble patches v221+
* updated current LineageOS sources
* Phh Setting moved to bottom of all settings (please don't be scare😄)
* by default set 0.8x animation speed, added 1.2x animation value
* reworked speed UI overlays, test them manually on your device for speed/battery improvements
* disabled some disputable Google components, for sample is fixed overall WiFi speed in the aggregate with GPS + Bluetooth
added header padding tuning - set top-indent for QS and Settings screen, useful for devices with huge display (now is experimental, not all settings menus support this)
* Dialer from CAOS: option to set fullscreen contact's photo, small theme fixes, translations
* Bromite webview updated to v83.0.4103.119
* also small theme fixes for Messages app
* some changes for speed up UI
* lock icon disabled

**Update (2020.06.18)**
* phh-treble patches is v220
* updated current LineageOS sources
* fixed Dialer for some affected devices (added extra permission)

**Update (2020.06.11)**
* latest changes from treble base v219+
* updated current LineageOS sources (June SPL)
* fixed opening apps delay for affected devices (removed fm-radio)
* webview updated to Bromite v83.0.4103.101
* fixed call recording in Dialer

**Update (2020.05.30)**
* treble base v217+
* French and Russian translations for custom settings
* reworked dark mode support for few apps (Files, Calculator, DeskClock)
* adaptive dark theme support for stock apps now is from LineageOS team
* (some customization functions also now natively from LineageOS team)
* removed googlesans & simpleday fonts due to licencies (also i guess with Roboto apps can start quickly)
* in power menu added option to restart SystemUI
* OOS style switches (picked from HavocOS)
* webview updated to Bromite 83.0.4103.76
* more smoothness animations
* added jit-optimisation rule
* updated SimpleGallery

**Update (2020.05.01)**
* updated Lineage sources (still April SPL)
* added initial support for checking and getting GSI updates, now Updater can check new updates and download it on phone (or user can copy link and download it manually), installing also only in manual mode
* added switches for vpn, data saver, mic, location and roaming statusbar icons
* adaptive dark theme support for Dialer, Messages, Contacts and keyboard
* toggle for emergency affordance in power menu
* improving statusbar icon spacing overlays
* can set brightness slider bottom position
* removed annoying build number in qs
* added call recording in Dialer
* webview updated to Bromite 81
* PIN lockscreen quick unlock
* less system size

**Update (2020.04.20)**
* version of patches phh-treble v215
* fixed bug caused some devices to boot
* tried to fix broken Samsung A30 overlay
* fixed error when uninstalling some programs
* option to set statusbar icons spacing (need reboot to properly apply changes)
* possibility to hide pill in full gestural navigation mode
* option to change QS panel layout (3x3, 4x3, 3x4 and 5x5)
* option to change QS panel transparency (5 levels)
* deep sleep fix included (based on Hamido patch)
* added four additional dark themes
* added a lot of fonts overlays
* much UI theme improvements
* system UI speed up tweak

**Update (2020.03.15)**
* version of patches phh-treble v214
* QS panel reworked (now it's 4x4 tiles)
* added three-fingers-swipe to screenshot gesture
* removed annoying suggestions in Settings top
* reworked offline charger realization for MTK
* system speed up with forced AOT optimization
* slightly reworked Trebuchet for speed up
* separated toggle for screenshot sound
* removed ugly divider lines in Settings UI (not all of them)
* disabled "Customize your Pixel device" suggestion (probably from v210)
* on battery saver auto dark mode disabled, you can choise light/dark theme
* reworked Xiaomi DT2W, used new treble implementation (thanks again, phhusson!)
* updated Redmi 6 Pro overlay

**Update (2020.02.27)**
* fixed offline charger
* small changes for UI overlays (fonts, colors)

**Update (2020.02.23)**
* version of patches phh-treble v212
* added height controller for Q-gestures
* reverted network speed indicator with some changes for notched devices
* added new overlays for theming: Gray & Pixel accents, few fonts

**Update (2020.02.20)** //need clean install!
* reverted AudioFX
* replaced Gallery2 with SimpleGallery-legacy
* now some pre-installed Apps can be disables from Settings
* default font changed to GoogleSans and UI style to Pixel look
* Messaging app fixed: now selecting SIM works after set once in system settings
* in Trebuchet launcher added double tap for screen-off gesture
* stock sounds replaced with Q Google sounds

**Initial release**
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
* excluding fixes, the same as on LineageOS 17.1 by Andy Yan (in some cases does not work: broadcasting on TV, calls via BT; offline charging does not work normally; problems with GPS etc etc)