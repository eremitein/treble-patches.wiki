## Download
**[All target builds](https://sourceforge.net/projects/treblerom/files/crDRom)**

## About
**crDRom** is a project which based on [crDroid](https://github.com/crdroidandroid) with [Andy Yan](https://github.com/AndyCGYan)'s and [phhusson](https://github.com/phhusson)'s Treble GSI patches. Built with some Andy's patches & recommendations, also even without "ALLOW_MISSING_DEPENDENCIES=true" flag. And system can run with SELinux enforced state, as original Phh AOSP GSI. Fully compatible with PHH-Treble patches exclude one low level change: by default exist file /system/phh/secure (for Google Certification PASS), so if you can boot LineageOS GSI, but can't boot crDRom - try to removing that file (and this is only about Android 10 builds, for Android 11 read changelogs)

## Changes
**crDRom R 21.03.15 (beta2)**
* phh v302+ treble patches
* March SPL, latest crDroid 7.4 source
* dirty update not allowed, use clean install method
* reworked dynamic root to avoid any conflicts with Magisk and other system modding apps
* included Magisk sbin PATH support, no need any external fixes - if Magisk can work on your device then just flash it
* added new option in Phh Settings to the spoof device as Pixel 5 - if SafetyNet option can't help you pass Google certification, then you can try disable it and enable "Spoof Pixel 5"
* fixed "Ok Google" assistant, which was broken with [this](https://github.com/crdroidandroid/android_frameworks_base/commit/5eb8ec3d6edfd2719c449c1b3244419b3d740579) and [that](https://github.com/crdroidandroid/android_frameworks_base/commit/07e1652b4775c16ce22d6e0ffb864ad8703c4490)
* added custom options in the Display menu: dark themes, statusbar padding, rounded corners tuning
* included patch to the allow audio for external screen recorders 
* in stock Dialer added option to set fullscreen photo
* normalized ugly recent actions button of launcher
* added option to disable notification headers

**crDRom R 2021.02.28 (beta1)**
* beta builds if you want test
* recommend only for users who can boot Roar v300m or LineageOS 18.1 v300m
* actual **crDroid 7.3** sources
* latest v300m+ phh treble patches
* Phh Setting moved to bottom of all settings (please don't be scare😄)
* all builds can be mounted as RW by-default (no shared blocks); also un-sparse format, raw ext4 image - you can easy mount it and modify
* **added enhanced dynamic root (Z)** you can enable/disable superuser root without rebooting and with read-only system and even pass SafetyNet (see [video](https://t.me/phhtreble/440744)). so, it should work on all treble devices
* **added new flexible variant of SafetyNet helper** (Phh settings > Misc), you can using it without reboot, with system read-only and even without root ([video here](https://t.me/phhtreble/449085)); use it before login to the Google account; should works for many devices, especially if device had SafetyNet with secure file (btw file with commands for safetynet stored in /sdcard/phh/secure - you can modify it, you can even put Pixel props there. i hope i gave for all users universal solution)
* **added replacement for InitD**, you can put commands in /sdcard/phh/run and enable AutoRun option in Phh Settings
* also added new options in Phh Settings: switch for cgroup freezer, disable logging, autobrightness overlay
* **added camera fix for some vndk28-lite devices** (now camera works on Xiaomi Mi A2 Lite)
* **fixed media sound policy for A-only (thx HamiDo)**
* patch for fixing renaming file and moving files issue in MTP
* fix for HAL3 vendor prop (cam2api option in Phh Settings)
* selinux adb rule for some MTK devices
* extended mobile network menu
* added initial overlay for Realme C2 'RMX1941' with fixed power profile and improved (auto)brightness
* stock AOSP sounds replaced with Q Google sounds
* tuning of the status bar, icons more tightly to each other
* added option "Swipe for notifications" for fingerprint scanner
* DPI change setting is now in the "Display" section
* IMEI info is hidden under each available SIM card
* for Mi A2 Lite, LTE is set by default
* turned off the indicator flashing when the battery level is low
* added an custom options in the Display menu: statusbar icon spacing, UI speed/powersaving
* in stock camera removed HAL3 green artefacts which exist on Xiaomi devices
* fixed status info of security patches (system and vendor)
* on battery saver auto dark mode disabled, you can choise light/dark theme
* added custom Google Cloud restore option (Settings > Accounts)
* tweaks for Xiaomi Redmi 9 'lancelot' and Redmi Note 9 'merlin' (audiojack, brightness, fp touches)
* changed minimal brightness level for Redmi Note 8 Pro
* import OnePlus 8 Pro 'instantnoodlep' overlay
* initial Redmi 9 'galahad' overlay
* removed ugly divider lines in Settings UI
* added DT2W support for QIN 2
* updated Redmi 6 Pro overlay
* reverted sbin folder for Magisk
* added call recording in Dialer
* stock Gallery2 replaced with SimpleGallery
* slightly improved speed of laucher's animations
* Package installer: show current and new version on apk
* disabled some disputable Google components, for sample is fixed overall WiFi speed in the aggregate with GPS + Bluetooth
* reworked offline charger patch, need test (on my device at least screen blanked and no more loops)
* initial overlays for Redmi Note 9S/Pro ('curtana' and 'joyeuse')
* reworked overlay for Redmi 9 'galahad' - added (auto)brightness arrays and other fixes
* tweaks for Xiaomi Redmi 'angelican' and 'dandelion' (brightness, audiojack)
* force HAL1 for predefined package list (vendor.camera.hal1.packagelist prop)
* removed screenshot icon from global actions
* fixed USB options quick dialog
* added fixes for Redmi Note 9 Pro 'joyeuse' (for audio, Netflix and fp touches)
* other improvements for speed, performance, stability and user experience
* **GAPPS changes**
* image sizes around: arm64 3Gb, arm 2Gb, a64 1.9Gb
* removed many Google apps, which you can easy get from Play Store
* default launcher is stock one
* **added Go Gapps builds too**

**Update (2020.10.19)**
* latest phh treble patches
* latest crDroid 6.11 sources
* this release with "secure" file and without su/Superuser (most people [voted](https://t.me/c/1424073104/73033))
* tweaks for Xiaomi Redmi Note 9 'merlin' (audiojack, brightness, fp touches)
* changed minimal brightness level for Redmi Note 8 Pro
* initial Redmi 9 'galahad' overlay
* added DT2W support for QIN 2
* by default enabled LiveDisplay
* added custom Google Cloud restore option (Settings > Accounts)
* added few patches from GrapheneOS
* Bromite WebView 85.0.4183.110 (newest version have bug when downloading something)

**Update (2020.09.30)**
* crDroid 6.10
* September SPL
* removed Updater (useless in GSI)
* fixed boot on Mi 10 (Lite), K30 (Pro)
* major interface speed improvements
* reworked Speed UI overlays
* have ARM A-only Go (1.5+Gb)
* default AOSP bootanimation (for more generic)
* Bromite WebView 85.0.4183.110

**Update (2020.08.16)**
* phh patches v222+
* current crDroid 6.9 base
* now mobile networks on MTK should work
* fix lags on some devices, which in previous build
* Phh Setting moved to bottom of all settings (please don't be scare😄)
* reworked speed UI overlays, test them manually on your device for speed/battery improvements
* disabled some disputable Google components, for sample is fixed overall WiFi speed in the aggregate with GPS + Bluetooth
* **added Gapps variants:** used normal webview (no errors to installing Chrome), stock launcher with Google Feed (and without crappy search bar)
* fixed QS tiles editor (don't followed columns number) and reworked QS tiles h-padding
* few changes to reduce consumed resources - more space, more speed, more battery life
* Dialer from CAOS: option to set fullscreen contact's photo, small theme fixes, translations
* also small theme fixes for Messages app
* Bromite webview updated to v84.0.4147.121
* by default set 0.8x animation speed
(dirty flashing not allowed)

**Update (2020.04.23)**
* crDroid updates
* fixed boot issue for some devices
* fixed hotspot issue for some devices
* included reworked deep sleep fix
* tried fix lags for some devices (no success)
* fixed SystemUI issues for some devices
* normal Samsung A30 overlay
* less system size

**Update (2020.04.16) v2**
* fixed hotspot issue, which affected some devices

BUGS: for some devices impossible install GApps

**Update (2020.04.16)**
* phh patches v215
* base is crDroid 6.5 now
* fixed error when uninstalling some programs
* added option to set statusbar icons spacing (need reboot to properly apply changes)
* leaved traffic informer with my fix for QS header (crDroid team removed it)
* fixed telephony (by default it didn’t work, as on Havoc 3.3 once)
* Dialer with full photo support and worked recording
* deep sleep fix included (partially based on Hamido patch)
* system UI speed up tweak

BUGS: during the test, on some devices found bugs (but in 6.4 they is not exist): bootloop after splash screen; hotspot not works

**Update (2020.04.03) v2**
* deep sleep fix included (partially based on patch by Hamido)
* Dialer with full photo support (only for arm64 targets)

**Update (2020.04.03)**
* recent patches from phh-treble
* recent changes from the project itself, corrections, additional translation
* screen recorder (since 2nd build) now available in Buttons > Power menu
* fixed call-recording in stock Dialer
* another FM-radio (for test again)

**Update (2020.04.01)**
* recent changes from the project itself, corrections, additional translation
* screen recorder removed by the developer (hmm, nice fix)
* updated GoogleSans stock fonts, now there are no problems with symbols
* in the launcher the adaptive display of icons has been fixed
* added FM-radio (for test)
* several small fixes

BUGS: during the test, two bugs were found from the first release: the record in the stock dialer does not work, some user applications cannot be deleted through the interface (only can with "pm uninstall")

**Initial release (2020.03.30)**
* version of patches phh-treble v214+
* changed the Phh "Main Icon"
* certification (after installing Gapps) on my device passed without any patches and Magisk
* tuning status bar, icons more tightly to each other
* additional fixes for Mi A2 lite (now no treble patches after installation)
* included DT2W option for some Xiaomi devices (works on MiA2Lite)
* added option "Swipe for notifications" for fingerprint scanner
* DPI change setting is now in the "Display" section
* fixed DeskClock widget (with the GoogleSans font was cropped)
* turned off the indicator flashing when the battery level is low
* fixed status info of security patches (system and vendor)
* in stock camera removed HAL3 green artefacts which exist on some Xiaomi devices
* now some pre-installed Apps can be disables from Settings
* default font changed to GoogleSans and UI style to Pixel look
* Messaging app fixed: now selecting SIM works after set once in System settings
* replaced Gallery2 with SimpleGallery-legacy
* stock sounds replaced with Q Google sounds
* updated Redmi 6 Pro overlay
* for Mi A2 Lite LTE is set by default
* fixed data usage informer logic (very weird by-default, hum)
* fixed offline charger for some devices (mostly Qualcomm, few MTK)
* removed annoying suggestions in Settings top
* slightly reworked stock Launcher for speed up
* system speed up with forced AOT optimization
* on battery saver auto dark mode disabled, you can choose light/dark theme
* removed ugly divider lines in Settings UI (not all of them)
* and few fixes for UI and notched devices

## Bugs
* excluding fixes, the same as on all Q GSI (in some cases does not work: broadcasting on TV, calls via BT; offline charging does not work normally for many devices; problems with GPS etc etc)