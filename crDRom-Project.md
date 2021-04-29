## Download
**[All target builds](https://sourceforge.net/projects/treblerom/files/crDRom)**

## About
**crDRom** is a project which based on [crDroid 6.x](https://github.com/crdroidandroid) with [Andy Yan](https://github.com/AndyCGYan)'s and [phhusson](https://github.com/phhusson)'s Treble GSI patches. Built with some Andy's patches & recommendations, also even without "ALLOW_MISSING_DEPENDENCIES=true" flag. And system can run with SELinux enforced state, as original Phh AOSP GSI. Fully compatible with PHH-Treble patches exclude one low level change: by default exist file /system/phh/secure (for Google Certification PASS), so if you can boot LineageOS GSI, but can't boot crDRom - try to removing that file

## Changes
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