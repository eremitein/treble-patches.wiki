## Download
**[All target builds](https://sourceforge.net/projects/treblerom/files/CAOS)**

## About
**CAOS** (**C**ustom **A**OSP **OS**) is a project which based on [phhusson](https://github.com/phhusson)'s Treble AOSP GSI.
I began it because original project have not only pros (stability, speed, support) but also some issues and limitations - pure AOSP code have some bugs / haven't much useful things and it's a hard way pulling it. So i did this fork. System can run with SELinux enforced state, as an original Phh AOSP GSI. Fully compatible with PHH-Treble patches exclude few low level changes: no root app, no "su" binary in system; by default exist file /system/phh/secure (for Google Certification PASS), so if you can boot AOSP GSI, but can't boot CAOS - try to removing that file (and this is only about Android 10 builds, for Android 11 read changelogs)

## Changes
**CAOS R 2021.04.03 (beta13)**
* still March SPL
* latest v303 phh patches
* added treble app to the allow-in-power-save list (to fix sounds in calls)
* tweaks and overlay changes for 'lavender' Redmi Note 7
* fixed led bug when battery is lower 15%
* set 0.5x animation scale as default
* new system optimizations

**CAOS R 2021.03.25 (beta12)**
* phh v302+ patches
* added new option in Phh Settings to the spoof device as Pixel 5. now we have three ways to pass SafetyNet:
**a.** just enable SafetyNet option (recommended)
**b.** disable SafetyNet and enable "Spoof Pixel 5" then reboot
**c.** enable both options and remove first four lines in /sdcard/phh/secure then reboot
* added new option to the Phh settings: disabling vendor overlays from /{vendor,odm}/{overlay,app} folders (on my device this helps to blocking qcom spy application)
* added treble app to the hidden-api-whitelist (trying to stop unloading treble app and fix calls voices)
* reworked overlays and added some UI performance tweaks for 'curtana' & 'joyeuse'
* fixed abnormal wake up caused by WifiConnectivityManager
* increased low video bitrate for screen recorder to the 4Mbps
* new offline charger fix, can help for some devices
* added fix for Sony Xperia X notifications led
* added power off option to the QS Reboot tile
* overall system optimization

**CAOS R 2021.03.09 (beta11)**
* March SPL
* phh v302 patches
* included Magisk sbin PATH support
* reworked dynamic root to avoid any conflicts with Magisk and other system modding apps
* included patch to the allow audio for external screen recorders
* added options to the control DT2S on lockscreen and statusbar
* in stock Dialer added option to set fullscreen photo
* added option to disable notification headers
* added QS tiles 5x3 overlay
* interface speed up

**CAOS R 2021.02.19 (beta10)**
* updated phh treble base
* updated TrebleApp
* reverted back apps network restriction option
* fixed media sound policy for A-only (thx HamiDo)
* added patch for PiP mode on lowram devices (coop with AkiraNoSushi)
* for 'daisy' default mobile network mode changed from 21 to 9
* added Go Gapps builds
* and in Gappsed builds added Gboard

**CAOS R 2021.02.09 (beta9)**
* February SPL
* v300m phh patches
* added camera fix for some vndk28-lite devices (now camera works on Xiaomi Mi A2 Lite)
* real fix for HAL3 vendor prop (cam2api option in Phh Settings)
* ContactsProvider from LOS
* extendent mobile network menu
* added screenshot quick delete button
* added options in TrebleApp for autobrightness overlay and disabling logs
* selinux adb rule for some MTK devices
* added torch power button gesture
* QS tile for reboot/recovery
* removed some experimental patches
* reworked system images size
* fix for some banking apps

**CAOS R 2021.01.17 (beta8)**
* implemented new workaround for SafetyNet passing, should help for many devices (used solution by **kdrag0n**)
* set dynamic root services disabled by default, maybe can help for Magisk modules which using /system/xbin folder as mount point
* added replacement for InitD, you can put commands in /sdcard/phh/run and enable AutoRun option in Phh Settings
* fixed bug in launcher, when fullscreen apps with forced landscape mode had gesture pill on the side faces
* added one more patch for the fixing screen recorder on some devices
* allow snoozing SD card notification unconditionally
* patch for fixing renaming file and moving files issue in MTP
* added initial overlay for Realme C2 'RMX1941' with fixed power profile and improved (auto)brightness
* few other improvements for stability and security (upstream AOSP bugfixes)

**CAOS R 2021.01.10 (beta7)**
* January 2021 SPL and latest v300l treble patches
* added new flexible variant of SafetyNet helper (Phh settings > Misc), you can using it without reboot, with system read-only and even without root ([video here](https://t.me/phhtreble/449085)); use it before login to the Google account; this is beta option so send reports me if you have issues with it - but should works for many devices, especially if device had SafetyNet with secure file
(btw file with commands for safetynet stored in /sdcard/phh/secure - you can modify it, you can even put Pixel props there. i hope i gave for all users universal solution)
* all builds now in un-sparse format, raw ext4 image - you can easy mount it and modify
* added option Screenshot with three finger swipe gesture
* in launcher "Clear all" button moved down
* fixed Cam2API switcher for some devices
* updated Chromium WebView to 87.0.4280.101 (from LineageOS 18.1)

**CAOS R 2020.12.25 (beta6)**
* fixed SuperUser root (was race condition, now works stable)
* fixed custom options in Display menu, no more resets after reboot
* restored one-click to add/remove tiles
* added Styles & Wallpapers
* in vanilla added FOSS Browser
* removed touch improvement patches, seems some devices have regression
* FUSE storage layer enabled by default (AOSP behavior, disable it in Phh Settings if you have storage low speed)
* added fixes for Redmi Note 9 Pro 'joyeuse' (for audio, Netflix and fp touches)
* updates from LineageOS apps

**CAOS R 2020.12.21 (beta5)**
* latest Treble base v300j+
* **added enhanced dynamic root (Z)** you can enable/disable superuser root without rebooting and with read-only system and even pass SafetyNet (see [video](https://t.me/phhtreble/440744)). so, it should work on all treble devices
* **removed "secure" file /!\\** if you need passing SafetyNet do that (better if you do it before logging to the Google account and tuning phone): in Phh Settings enable SuperUser and then hit "Add secure file" (allow root access for that), disable SuperUser, reboot device to recovery and wipe or format data. possible two problematic cases: (a) if phone doesn't boot then your phone not able using that method (weird treble base?), flash GSI again and try to find another way to passing SafetyNet (b) phone booted but still not pass SafetyNet - well, maybe your system not writable or treble base not compatible with CTS passing
* also added new options in Phh Settings: switch to enable cgroup freezer, and switch to use FUSE storage layer (try it if you have any problem with SD-card, e.g. low speed)
* force HAL1 for predefined package list (vendor.camera.hal1.packagelist prop)
* removed screenshot icon from global actions
* added QS tile mobile data switcher
* fixed USB quick dialog
* touch response optimizations
* reworked NFC tile (again lol)
* many other improvements for speed, performance, stability, security and user experience

**CAOS R 2020.12.13 (beta4)**
* latest Treble base v300j
* included post-v300j patches, so should be fixed hotspot for MTK/Exynos devices; disabled console debug notification; included Realme C2/C3 fixes for audiojack and brightness
* **specific changes beside AOSP Roar:**
* all builds can be mounted as RW by-default
* added patches for HUAWEI USSD and call muting
* initial overlays for Redmi Note 9S/Pro ('curtana' and 'joyeuse')
* reworked overlay for Redmi 9 'galahad' - added (auto)brightness arrays and other fixes
* tweaks for Xiaomi Redmi 'angelican' and 'dandelion' (brightness, audiojack)
* imported overlays for Nokia 5.1 and Umidigi A3S from master branch
* reworked offline charger patch, need test (on my device at least screen blanked and no more loops)
* DeskClock replaced to Lineage 18.1 variant (AOSP have weird bug when sounds triggered with alarm notification)
* in Treble app added option to set debug.sf.latch_unsignaled, which can help to fix UI animation lags
* reworked NFC tile patches, need test
* in custom settings added rounded corners tuning
* option for gestures to set back swipe height
* reworked QS tiles overlays for Android 11
* **GAPPS changes**
* image sizes around: arm64 2.8Gb, arm 1.9Gb, a64 1.8Gb
* removed many Google apps, which you can easy get from Play Store
* default launcher is Trebuchet

**CAOS R 2020.11.27 (beta3)**
* added capability to allow tethering to use VPN upstreams
* added QS tiles: Volume panel, USB-tethering, HeadsUp, Ambient trigger
* added options to disable network access for selected apps (wifi, mobile, VPN or total)
* disabled some disputable Google components, for sample is fixed overall WiFi speed in the aggregate with GPS + Bluetooth
* option to reset battery stats (also to the opening battery stats just tap battery icon)
* relax AVC level requirement to fix screenrecording on old devices
* removed DUN requirement for tethering
* added back 2-button navigation overlay
* enabled screenshot action for 3-button nav too
* allow adjusting screen density to smaller sizes
* many other improvements for speed, performance, stability, security and user experience

**CAOS R 2020.11.17 (beta2)**
* latest v300i patches
* reverted sbin folder for magisk
* added mark as read in SMS notification
* added call recording in Dialer
* updated SimpleGallery to 6.17.3+
* option to customize handle in full gestural navigation mode (change width or total hide)
* improved screen recorder (stop dot and quality switch)
* slightly improved speed of laucher's animations
* Package installer: show current and new version on apk
* speed up storage by disabling FUSE
* removed black bottom area for old apps
* added screenshot sound trigger
* many other improvements for speed, performance, stability and user experience

**CAOS R 2020.11.13 (beta1)**
* beta builds if you want test
* recommend only for users who can boot Roar v300i
* **changes beside AOSP Roar:**
* no 'su' root, no superuser
* added /system/phh/secure
* stock AOSP sounds replaced with Q Google sounds
* replaced apps: Camera, Dialer, Messaging, Contacts, Calendar, launcher, keyboard & calculator (from LineageOS 18); Gallery (Simple Gallery)
* tuning of the status bar, icons more tightly to each other
* Phh Setting moved to bottom of all settings (please don't be scare😄)
* slightly changed visual style, color accent Pixel, fixed some visual design flaws
* added option "Swipe for notifications" for fingerprint scanner
* DPI change setting is now in the "Display" section
* IMEI info is hidden under each available SIM card
* added 0.2x, 0.8x & 1.2x to the animation speed selection menu (default set to the 0.8x)
* added the Recovery option to the reboot menu
* appends app name to the screenshot filename
* for Mi A2 Lite, LTE is set by default
* added display of SELinux status in Settings
* turned off the indicator flashing when the battery level is low
* added an custom options in the Display menu to choise color of accent (added much), font (also added much fonts), icons style/shape, dark theme colors, statusbar padding, QS alpha, QS layout, UI speed/powersaving
* in stock camera removed HAL3 green artefacts which exist on Xiaomi devices
* fixed status info of security patches (system and vendor)
* in launcher added double tap for screen-off gesture
* on battery saver auto dark mode disabled, you can choise light/dark theme
* removed annoying build number in QS footer
* added doubletap-to-sleep on lockscreen
* OOS style switches (picked from HavocOS)
* added custom Google Cloud restore option (Settings > Accounts)
* fixed error when uninstalling some programs (which used SD-card)
* added option to invert navbar buttons order (in Phh settings > Misc)
* tweaks for Xiaomi Redmi 9 'lancelot' and Redmi Note 9 'merlin' (audiojack, brightness, fp touches)
* changed minimal brightness level for Redmi Note 8 Pro
* import OnePlus 8 Pro 'instantnoodlep' overlay
* initial Redmi 9 'galahad' overlay
* added System UI Tuner (Display menu)
* disabled suggestions on Settings main screen
* removed ugly divider lines in Settings UI
* added additional CLI utils: 7z, ntfs-3g
* added DT2W support for QIN 2
* updated Redmi 6 Pro overlay
* lock icon disabled
* and other bug-fixes and improvements

**Update (2020.10.29)**
* slightly speed up launcher
* added System UI Tuner (Display menu)
* fixed navbar inversion behavior

**Update (2020.10.27)**
* latest phh treble patches
* up to October SPL (really, all mandatory patches came in September)
* this release with "secure" file and without su/Superuser (most people voted)
* tweaks for Xiaomi Redmi 9 'lancelot' and Redmi Note 9 'merlin' (audiojack, brightness, fp touches)
* changed minimal brightness level for Redmi Note 8 Pro
* import OnePlus 8 Pro 'instantnoodlep' overlay
* initial Redmi 9 'galahad' overlay
* added DT2W support for QIN 2
* another navbar inversion option (Phh settings > Misc)
* added custom Google Cloud restore option (Settings > Accounts)
* Bromite WebView 85.0.4183.110 (newest version have bug when downloading something)

**Update (2020.09.25)**
* major interface speed improvements
* reworked navbar inversion code (still not ideal, but better then before)
* reworked Speed UI overlays

**Update (2020.09.24)**
* September SPL
* added option to set statusbar edges padding
* added 3x2 QS tiles sheet
* replaced Launcher3 with Trebuchet
* added option to invert navbar buttons order
* few changes to reduce consumed resources - more space, more speed, more battery life
* few security changes from GrapheneOS (switched to Cloudflare DNS, increase default max password length to 64 etc)
* reworked Gappsed variants: used stock launcher & webview, no setup wizard
* default AOSP bootanimation (for more generic)
* Bromite WebView 85.0.4183.110

**Update (2020.08.08)**
* August SPL
* v222+ phh-treble base
* fixed custom animation values for non English locale
* new bootanimation (thanks tg user @Syria_droid001)
* Bromite webview updated to v84.0.4147.121

**Update (2020.07.25)**
* added QS tiles: volume panel, USB-tethering
* (again) fixed error when uninstalling some programs (when plugged SD-card with vFAT FS)
* reworked speed UI overlays, test them manually on your device for speed/battery improvements
* disabled some disputable Google components, for sample is fixed overall WiFi speed in the aggregate with GPS + Bluetooth
* added header padding tuning - set top-indent for QS and Settings screen, useful for devices with huge display (now is experimental, not all settings menus support this)
* in Dialer added option to set fullscreen contact's photo
* also small fixes for Dialer: dark theme, translations

**Update (2020.07.08)**
* Jule SPL
* treble base v221+
* Phh Setting moved to bottom of all settings (please don't be scare😄)
* Calendar replaced to Etar, dark mode supported (from LineageOS)
* decreased ARM A-only size: vanilla 1136 Mb, gapps-go 1305 Mb
* added 1.2x animation value
* Dialer, Messages, Contacts updated
* Bromite webview updated to v83.0.4103.119
* by default set 0.8x animation speed
* some changes for speed up UI
* lock icon disabled

go build
* also removed NavGo, MapsGo and GoogleTTS
* image size is 1305 Mb

**Update (2020.05.27)**
* treble base v217+
* removed googlesans & simpleday fonts due to licencies (also i guess with Roboto apps can start quickly)
* more smoothness animations
* fixed dark mode for Contacts
* updated SimpleGallery

gapps builds
* removed FilesGoogle & Chrome
* to the launcher added double tap to sleep gesture
* added Velvet to make "Hey, Google" works
* image size is 2.2Gb

go build
* removed FilesGoogle, GalleryGo & Chrome
* image size is 1.3Gb

**Update (2020.05.22)**
* v216+ relevant treble patches
* updated TrebleApp with some new features
* (for sample, support DT2W for 'begonia')
* added jit-optimisation rule
* speed up tweak (pre-deox) reworked
* webview updated to Bromite 83.0.4103.76
* updated Google Sans and slightly reworked fonts
* emergency icon removed from global actions
* OOS style switches (picked from HavocOS)
* custom bootanimation
* enable NFC tile

**Update (2020.05.13)**
* v216 phh-treble base
* May SPL updates
* added HeadsUp tile icon
* new color accent overlays (from LineageOS)
* fixed error when uninstalling some programs
* French and Russian translations for custom settings
* adaptive dark theme support for Dialer, Messages, Contacts and keyboard
* reworked dark mode support for few stock apps (Files, Calculator, DeskClock)
* option to set system UI optimization level (use careful, do not set IPS level for OLED)
* added autobrightness icon to the QS brightness slider
* removed annoying build number in QS footer
* improving statusbar icon spacing overlays
* added call recording in Dialer
* webview updated to Bromite 81

**Update (2020.04.14)**
* v215 phh-treble base
* April Google update
* added doubletap-to-sleep on lockscreen
* option to change QS panel transparency (5 levels)
* option to change QS panel layout (3x3, 4x3, 3x4 and 5x5)
* option to set statusbar icon spacing (need reboot to properly apply changes)
* possibility to hide pill in full gestural navigation mode
* added four additional dark themes
* much UI theme improvements
* added a lot of fonts overlays
* speed up tweak

**Update (2020.03.15)**
* version of patches phh-treble v214
* fixed QS editor (now four columns)
* webview updated to 80.0

**Update (2020.03.13)**
* fixed dark theme trigger in settings and QS tiles
* QS panel reworked (now it's 4x4 tiles)
* added three-fingers-swipe to screenshot gesture
* removed annoying suggestions in Settings top
* reworked offline charger realization for MTK 
* system speed up with forced AOT optimization
* slightly reworked Launcher3 for speed up
* separated toggle for screenshot sound 
* added patches from Phhusson until 2020.03.08

**Update (2020.03.05)**
* version of patches phh-treble v213
* removed ugly divider lines in Settings UI
* disabled "Customize your Pixel device" suggestion (probably from v210)
* on battery saver auto dark mode disabled, you can choise light/dark theme
* reworked Xiaomi DT2W, used new treble implementation (thanks again, phhusson!)
* reworked offline charger (now maybe help for none Qualcomm devices)
* disabled advance anti-falsing classifier on the lockscreen
* updated Redmi 6 Pro overlay
* BUGS: The trigger for turning on a dark theme does not work in the settings. You can enable by tapping along the line itself or from QS tiles

**Update (2020.02.27)**
* built with signature spoofing patch
* small changes for UI overlays (fonts, colors)
* fixed offline charger

**Update (2020.02.23)**
* version of patches phh-treble v212
* added height controller for Q-gestures
* in default launcher added double tap for screen-off gesture
* now some pre-installed Apps can be disables from Settings
* added new overlays for theming: Gray accent, few fonts
* stock keyboard replaced with LineageOS variant
* added Calculator from LineageOS 
* small tweaks for QS panel

**Update (2020.02.09)** //need clean install!
* stock AOSP sounds replaced with Q Google sounds
* fixed issue leads to enter deep doze and disable GPS when driving
* added additional CLI utils: 7z, ntfs-3g & vim

**Update (2020.02.07)**
* in stock camera removed HAL3 green artefacts which exist on Xiaomi devices 
* to Messaging added some patches: show return key while typing SMS, allow to mark SMS as read from notification
* in Theming menu added selector to changing icons style (statusbar, QS)
* fixed black USSD window in white theme

**Update (2020.02.04)**
* version of patches phh-treble v210
* fixed status info of security patches (system and vendor)
* Messaging returned from AOSP with patches, notifications works, selecting SIM works after set once in system settings
* DeckClock also returned patched - the alarm mode works
* added a choice of color accent design, font, icons in the Display menu (native legacy Android 10 feature)

**Update (2020.01.10)**
* version of patches phh-treble v209
* replaced Gallery2 with SimpleGallery-legacy
* added display of SELinux status in Settings
* fixed DeskClock widget (with the GoogleSans font was cropped)
* turned off the indicator flashing when the battery level is low
* replaced wallpaper (not boring ?;)
* fixed some visual design flaws
* for Mi A2 Lite, LTE is set by default

**Update (2019.12.17)**
* based on patches phh v208
* fixed doze pulse notifications (wake-up screen, ambient mode)
* changed visual style, color accent Pixel
* added option "Swipe for notifications" for fingerprint scanner
* DPI change setting is now in the "Display" section
* IMEI info is hidden under each available SIM card
* added 0.2x and 0.8x to the animation speed selection menu
* added the Recovery option to the reboot menu

**Update (2019.12.15)**
* fixed DT2W option for goodix touch panels on Xiaomi devices (works on MiA2Lite)
* fixed a small visual bug (on the lockscreen the battery icon was shifted to the right)
* added patches from v207
* changed the "Main Icon"

**Initial release**
* no root 
* no problems with the alarm clock and SMS notifications
* certification (after installing gapps) on my device passed without any patches and magisk 
* tuning of the status bar, icons more tightly to each other 
* removed the search bar on the launcher main screen 
* on Xiaomi devices (with some touch panels) the DT2W option will be available 
* additional fixes for Mi A2 lite (now no need treble patches after installation) 
* and more minor edits

## Bugs
* excluding fixes, the same as on AOSP Quack 
(in some cases doesn't work: broadcasting on TV, calls via BT; offline charging does not work normally; problems with GPS etc etc)