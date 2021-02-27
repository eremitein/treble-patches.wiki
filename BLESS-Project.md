## Download
**[All target builds](https://sourceforge.net/projects/treblerom/files/BLESS)**

## About
**BLESS** is a project which based on [BlissRoms](https://github.com/BlissRoms) with [Andy Yan](https://github.com/AndyCGYan)'s and [phhusson](https://github.com/phhusson)'s Treble GSI patches. Built with some Andy's patches & recommendations, also even without "ALLOW_MISSING_DEPENDENCIES=true" flag. And system can run with SELinux enforced state, as original Phh AOSP GSI. Fully compatible with PHH-Treble patches exclude one low level change: by default exist file /system/phh/secure (for Google Certification PASS), so if you can boot LineageOS GSI, but can't boot BLESS - try to removing that file (and this is only about Android 10 builds, for Android 11 read changelogs)

## Changes
**BLESS R 2021.02.25 (beta1)**
* beta builds if you want test
* recommend only for users who can boot Roar v300m or LineageOS 18.1 v300m
* actual **BlissROM 14** sources
* latest v300m+ phh treble patches
* Phh Setting moved to bottom of all settings (please don't be scare😄)
* all builds can be mounted as RW by-default (no shared blocks); also un-sparse format, raw ext4 image - you can easy mount it and modify
* **added enhanced dynamic root (Z)** you can enable/disable superuser root without rebooting and with read-only system and even pass SafetyNet (see [video](https://t.me/phhtreble/440744)). so, it should work on all treble devices
* **added new flexible variant of SafetyNet helper** (Phh settings > Misc), you can using it without reboot, with system read-only and even without root ([video here](https://t.me/phhtreble/449085)); use it before login to the Google account; should works for many devices, especially if device had SafetyNet with secure file (btw file with commands for safetynet stored in /sdcard/phh/secure - you can modify it, you can even put Pixel props there. i hope i gave for all users universal solution)
* **added replacement for InitD**, you can put commands in /sdcard/phh/run and enable AutoRun option in Phh Settings
* also added new options in Phh Settings: switch for cgroup freezer, disable logging, autobrightness overlay
* **added camera fix for some vndk28-lite devices** (now camera works on Xiaomi Mi A2 Lite)
* **fixed media sound policy for A-only (thx HamiDo)**
* added patch for PiP mode on lowram devices (coop with AkiraNoSushi)
* fixed bug in launcher, when fullscreen apps with forced landscape mode had gesture pill on the side faces
* patch for fixing renaming file and moving files issue in MTP
* fix for HAL3 vendor prop (cam2api option in Phh Settings)
* selinux adb rule for some MTK devices
* extended mobile network menu
* added screenshot quick delete button
* added initial overlay for Realme C2 'RMX1941' with fixed power profile and improved (auto)brightness
* added option Screenshot with three finger swipe gesture
* in launcher "Clear all" button moved down
* stock AOSP sounds replaced with Q Google sounds
* tuning of the status bar, icons more tightly to each other
* slightly changed visual style, color accent Pixel, fixed some visual design flaws
* added option "Swipe for notifications" for fingerprint scanner
* DPI change setting is now in the "Display" section
* IMEI info is hidden under each available SIM card
* added 0.2x, 0.8x & 1.2x to the animation speed selection menu (default set to the 0.8x)
* for Mi A2 Lite, LTE is set by default
* added display of SELinux status in Settings
* turned off the indicator flashing when the battery level is low
* added an custom options in the Display menu: dark themes, statusbar padding, rounded corners tuning, QS layout, UI speed/powersaving
* in stock camera removed HAL3 green artefacts which exist on Xiaomi devices
* fixed status info of security patches (system and vendor)
* in the launcher added double tap for screen-off gesture option
* on battery saver auto dark mode disabled, you can choise light/dark theme
* OOS style switches (picked from HavocOS)
* added custom Google Cloud restore option (Settings > Accounts)
* tweaks for Xiaomi Redmi 9 'lancelot' and Redmi Note 9 'merlin' (audiojack, brightness, fp touches)
* changed minimal brightness level for Redmi Note 8 Pro
* import OnePlus 8 Pro 'instantnoodlep' overlay
* initial Redmi 9 'galahad' overlay
* disabled suggestions on Settings main screen
* removed ugly divider lines in Settings UI
* added DT2W support for QIN 2
* updated Redmi 6 Pro overlay
* reverted sbin folder for Magisk
* added mark as read in SMS notification
* added call recording in Dialer
* improved screen recorder (stop dot and quality switch)
* slightly improved speed of laucher's animations
* Package installer: show current and new version on apk
* added screenshot sound trigger
* added QS tiles: reboot/recovery, mobile data SIM switcher
* disabled some disputable Google components, for sample is fixed overall WiFi speed in the aggregate with GPS + Bluetooth
* added back 2-button navigation overlay
* enabled screenshot action for 3-button nav too
* allow adjusting screen density to smaller sizes
* reworked offline charger patch, need test (on my device at least screen blanked and no more loops)
* initial overlays for Redmi Note 9S/Pro ('curtana' and 'joyeuse')
* reworked overlay for Redmi 9 'galahad' - added (auto)brightness arrays and other fixes
* tweaks for Xiaomi Redmi 'angelican' and 'dandelion' (brightness, audiojack)
* force HAL1 for predefined package list (vendor.camera.hal1.packagelist prop)
* removed screenshot icon from global actions
* fixed USB options quick dialog
* restored one-click to add/remove tiles
* added fixes for Redmi Note 9 Pro 'joyeuse' (for audio, Netflix and fp touches)
* other improvements for speed, performance, stability and user experience
* **GAPPS changes**
* image sizes around: arm64 2.9Gb, arm 2Gb, a64 1.9Gb
* removed many Google apps, which you can easy get from Play Store
* default launcher is stock one
* **added Go Gapps builds too**

**Update (2020.10.15)**
* latest phh treble patches
* latest BlissROM 12.12 sources
* this release with "secure" file and without su/Superuser (most people [voted](https://t.me/c/1424073104/73033))
* autobrightness disabled by default again, because some devices stuck on bootanimation (for sample Samsung A70/A71)
* Bromite WebView 85.0.4183.110 (newest version have bug when downloading something)

**Update (2020.10.13)**
* latest BlissROM 12.12 sources
* latest phh treble patches (include Galaxy A71 fix)
* added back old AoD settings from 12.10 version
* merged October SPL few missing patches (really, they all from September)
* all builds now have system root 'su' and Superuser, also no "secure" file
* due to those changes no SafetyNet pass by default, you should set it manually
* added custom Google Cloud restore option (Settings > Accounts)
* by default enabled automatic brightness and LiveDisplay
* added DT2W support for QIN 2
* initial Redmi 9 'galahad' overlay
* added few patches from GrapheneOS
* reworked Speed UI overlays
* Bromite WebView 86.0.4240.73

**Update (2020.09.21)**
* BlissROM version 12.12
* September SPL
* fixed boot on Mi 10 (Lite), K30 (Pro)
* removed Updater (useless in GSI)
* fixed AOD settings
* have ARM A-only Go (1.9+Gb)
* fixed Google cast (audio mirroring) and AirAudio
* default AOSP bootanimation (for more generic)
* fixed cropped charging info on lockscreen
* Bromite WebView 85.0.4183.110

**Update (2020.08.28)**
* phh-treble patches v222+
* current BlissROMs 12.11 sources
* Snap camera replaced by AOSP Camera2 (for better GSI compatibility)
* also did a much works for GSI compatibility, 12.11 haven't support ARM32 by default
* **added Gapps variants**: used normal webview (no errors to installing Chrome), stock launcher with Google Feed (and without crappy search bar)
* **size of gappsed version is huge!** arm64 2.7GB+, arm 2.1GB+, a64 2GB+
* few changes to reduce consumed resources - more space, more speed, more battery life
* set generic nodes for QS system info
* Bromite webview updated to v84.0.4147.121

**Update (2020.07.25)**
* Jule SPL
* Treble patches v221+
* Phh Setting moved to bottom of all settings (please don't be scare😄)
* reworked speed UI overlays, test them manually on your device for speed/battery improvements
* disabled some disputable Google components, for sample is fixed overall WiFi speed in the aggregate with GPS + Bluetooth
* Dialer from CAOS: option to set fullscreen contact's photo, small theme fixes, translations
* also small theme fixes for Messages app
* BlissROMs 12.10 base

**Update (2020.06.18)**
* phh-treble patches is v220
* updated current BlissROMs sources
* fixed Dialer for some affected devices (added extra permission)
* (again) adapted data usage informer for notched devices

**Update (2020.06.09)**
* latest changes from v219+
* updates BlissROMs 12.8 (June SPL)
* fixed FOD and BT-calls stuff (regression)

**Update (2020.06.05)**
* treble patches v219+
* latest BlissROMs changes
* added jit-optimisation rule
* French and Russian translations for custom settings
* reworked dark mode support for few apps (Files, Calculator, DeskClock)
* option to set system UI optimization level (use careful, do not set IPS level for OLED)
* fixed opening apps delay for affected devices (removed fm-radio)
* stock launcher without changes
* more smoothness animations
* updated SimpleGallery

**Update (2020.05.09)**
* BlissRoms updates
* added few fixes for UI and notched devices
* adapted data usage informer for notched devices
* reworked stock Launcher: fixed notification dots, removed some stuff (included hardcoded searchbar)
* replaced GalleryGo with SimpleGallery-legacy
* fixed Q Google sounds for gappless setup
* added ExactCalculator from LineageOS
* fixed call-recording in stock Dialer

**Initial release (2020.05.07)**
* version of patches phh-treble v215
* changed the Phh "Main Icon"
* default font changed to GoogleSans
* updated overlay for Redmi 6 Pro
* for Mi A2 Lite LTE is set by default
* deep sleep fix included (based on patch by Hamido)
* tuning of the status bar, icons more tightly to each other
* fixed DeskClock widget (with the GoogleSans font was cropped)
* offline charging mode fixed, works in enforced (not on all devices)
* added option to set statusbar icons spacing (need reboot to properly apply changes)
* certification (after installing gapps) on my device passed without any patches and magisk
* in stock camera removed HAL3 green artefacts which exist on some Xiaomi devices
* additional fixes for Mi A2 lite (now no treble patches after installation)
* on battery saver auto dark mode disabled, you can choose light/dark theme
* fixed the display of the status of security patches (GSI specific)
* turned off the indicator flashing when the battery level is low
* now some pre-installed apps can be disables from Settings
* few fixes for UI and notched devices
* system UI speed up tweak
* added FM-radio (for test)

## Bugs
* excluding fixes, the same as on all Q GSI (in some cases does not work: broadcasting on TV, calls via BT; offline charging does not work normally for many devices; problems with GPS etc etc)