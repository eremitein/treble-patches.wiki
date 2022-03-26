## Download
**[All target builds](https://sourceforge.net/projects/treblerom/files/LiR)**

## About
**LiR** is a project which based on [LineageOS 18.1](https://github.com/LineageOS) with [Andy Yan](https://github.com/AndyCGYan)'s and [phhusson](https://github.com/phhusson)'s Treble GSI patches. Built with all Andy's patches & recommendations, also even without "ALLOW_MISSING_DEPENDENCIES=true" flag. System can run with SELinux enforced state, as an original Phh AOSP GSI. Fully compatible with PHH-Treble patches. Has dynamic root which can be activated/deactivated without reboot - 'su' binary and SuperUser app (can works on all devices even with system read-only). Also has dynamic SafetyNet helper (but it compatible with not all devices), users have four ways to pass SafetyNet: **a**. just enable SafetyNet option (recommended) **b**. disable SafetyNet and enable "Spoof Pixel 5" then reboot **c**. enable both options and reboot **d**. mount system as RW and create empty file /system/phh/secure (legacy method)

## Changes
**LiR 22.03.25**
* March 2022 SPL
* added blockdev calls for RW system, this can be fix read-write mounting for some devices and otherwise can broke boot on some ones (_need test_)
* backported changes from device_phh_treble: Add Samsung way to grab ro.telephony.default_network, Change fingerprint manifest grep, Samsung: keep user's recovery, Fix Play Services crashing on Galaxy S21 Ultra, Fix bluetooth audio Motorola 'liber', Disable fingerprint gestures for Stylo 7 4G variant
* backported from frameworks_av: fixup! Not all sources in route are valid
* backported from system_core: Let system override ro.apex.updatable
* restored SuperUser legacy app
* reworked 'daisy' overlay

**LiR 22.02.23**
* February 2022 SPL
* to the Phh settings > Misc added new options: Restart systemUI and Dump system logs
* backported changes from v402 device_phh_treble: Fix DT2W on Xiaomi Mi 11 Lite 5G, Rename our brand from "Phh" to "google", [Moto One vision] Set eSCO size, Disable ODM display overlay for OnePlus 10 Pro, Remove Mi 11 Lite 5G (renoir) from the audio effects fix
* SuperUser app replaced by updated new one (special thanks for contributors [ponces](https://github.com/ponces) and Amy). if you have problems after dirty update you should first remove app from Apps settings then disable/enable Superuser in Phh settings

**LiR 22.01.28**
* January 2022 SPL
* implemented Huawei IMS patches from [Iceows](https://github.com/Iceows)
* fixes for for some devices (mainly with Oreo vendor, A-only) access for media files from some apps like WhatsApp or Telegram (based on [Iceows's](https://github.com/Iceows) patch)
* backported changes from v400h device_phh_treble: All devices support unprocessed audio source, Fix audio for Umidigi X and Gome U9, Add Netflix ID for Mi 11 lite 5G 
* patch for gsicharger removed, should fix offline charger animation for some devices (_need test_)
* added fix for Samsung J4 j4lteub with telegram and whatsapp camera (thanks •Johann• from tg)
* added support RMX2195: brightness, jackinput, fp
* fix touch issue for Realme 6 Pro RMX2061/2063 devices, based on this [report](https://github.com/phhusson/treble_experimentations/issues/1971)
* volume dialog UI now follows rounded corners
* imported Realme 6 Pro RMX2061 overlay
* opt-out cringe TCP info parsing error (AAAAA....) on legacy kernels ([commit](https://github.com/DerpFest-11/packages_modules_NetworkStack/commit/22fd53a977eeaf4e36be7bf6358ecf2c2737fa5e))
* libprocessgroup: Do not remove uid cgroups directory ([commit](https://github.com/AospExtended/platform_system_core/commit/8d88f047d284fb0dad215542b83ac3f21369a1ee))
* GarbageMonitor tile removed

**LiR 21.12.23**
* December 2021 SPL
* phh patches v313 + some stuff backported from v400 device_phh_treble: fixes for Xiaomi Mi 11 Lite 5G, Motorola One Fusion Plus, Huawei P10, Realme GT ME, Blackview BV9500Plus etc
* trying to fix screen recorder bug on some devices (onemoretime..), thanks [Iceows](https://github.com/Iceows) for the points
* added Phh option for enabling old cutout covering behavior in fullscreen mode
* Umidigi A7 Pro: put notch value from stock framework-res
* added patch for Huawei RIL signal indicator (by [Iceows](https://github.com/phhusson/platform_frameworks_opt_telephony/commit/64fa7c61a0a4b41b9e40a37b673699a45eb88b8c))
* patch for vold timeout (by [Iceows](https://github.com/Iceows/platform_system_vold/commit/d3a5ff46fdff9f0fe115600168e4fd1e9a6df940))
* override system fonts with user-selected overlays (_partially_)

**LiR 21.10.12**
* October 2021 SPL
* latest available phh patches
* trying to fix VoLTE and VoWiFi icon switches in UI tuner (_need test_)
* trying to fix wrong VoLTE and VoWiFi icon color with dark theme (_need test_)
* picked patches from Andy Yan: "always render windows into notch cutouts" and "enable multiple snap targets in landscape mode"
* set system prop "ro.odm.camera=1" for all (_maybe can help with camera on some devices_)
* added fix overlays resetting on every reboot
* few Portuguese Brazilian translation

**LiR 21.09.15**
* September 2021 SPL
* latest available phh patches
* added VoLTE and VoWiFi statusbar icon support
* added VoLTE and VoWiFi icon switches in UI tuner (_need test_)
* trying to fix wrong VoLTE and VoWiFi icons color with dark theme (_need test_)
* reverted native AOSP Miracast screen sharing feature (_already in the LineageOS code_)
* added open source replacement for Qualcomm aptX libraries
* moar UI rounded corners target
* possibility tap outside to dismiss power menu
* fixed UI corner overlays for default icon shape
* fixed SafetyNet CTS for Pixel5 Spoofing option
* new updates for Redmi Note 9S/Pro/ProMax overlays
* added wifi 5GHz hotspot support for "daisy"
* fixed random SystemUI force-close with some of the icons styles (not default/circular/filled/rounded)
* option to switch back to pre-P mobile type icon style
* added UI tuner switch for VPN privacy icon
* fixed location icon margins for statusbar
* disabled WPA2 to WPA3 auto-upgrade
* plus other small improvements

**LiR 21.08.13**
* phh v312 treble patches
* August SPL by LineageOS team
* imported much patches from [@sooti](https://github.com/sooti/) treble project: overlays and tweaks for Xiaomi Note 9 S/Pro/Max, overlays for Doogee Y8 and Umidigi A7 Pro, fix for IR blaster
* included improvements for Xiaomi Note 9 S/Pro/Max overlays from [@Aarqw12](https://github.com/Aarqw12/vendor_hardware_overlay)
* added more Clang optimizations

**LiR 21.07.27**
* phh v310 treble patches
* fixed random SystemUI force-close with some of the icons styles (not default/circular/filled/rounded)
* in Display settings added UI rounded corners options (similar to G-Visual Mod)
* debug.sf.latch_unsignaled disabled for mt6785 and sd450 

**LiR 21.05.25**
* phh v308 treble patches
* reworked Pixel 5 spoofing patch
* fixed in-built screen recorder "low video quality" option
* added debug.sf.latch_unsignaled=1 (_experimental_)
* set LTE by default for 'lavender'
* fixed DT2W for Lenovo Z6
* more optimizations

**LiR 2021.05.09**
* SPL 5 May 2021
* phh treble patches v307
* fixed Dialer crashing, which was wrong prop "ro.kernel.android.checkjni=1" in v306
* reworked in-built screen recorder low video quality option (_need test!_)
* added zero sensitivity for back swipe gesture
* fixed clock ":" colon on the lockscreen
* updated PixelProps to May SPL
* removed patch for user build
* disabled host and target debugging
* fixed Treble App options info
* added more optimizations

**LiR 2021.04.23**
* phh treble patches v306
* April Security patch level
* **reworked dynamic root, now it fully compatible with Termux**
* **folder for scripts moved from /sdcard/phh to the /data/adb/phh**
* reworked SafetyNet helper, now we have four ways to pass SafetyNet: **a**. just enable SafetyNet option (recommended) **b**. disable SafetyNet and enable "Spoof Pixel 5" then reboot **c**. enable both options and reboot **d**. mount system as RW and create empty file /system/phh/secure (legacy method)
* added separated Phh settings option to disabling vendor apps and overlays (you can still using old phh's variant or custom new one)
* added treble app to the allow-in-power-save list (to fix sounds in calls)
* tweaks and overlay changes for 'lavender' Redmi Note 7
* disable extra StrictMode features for userdebug builds
* fixed (again) network traffic for notched devices
* added power off option to the QS Reboot tile
* added fix for Sony Xperia X notifications led
* new offline charger fix, can help for some devices
* increased low video bitrate for screen recorder to the 4Mbps
* renamed autobrightness overlay to match phh style
* added 30 & 32dp rounded corners overlays
* set 0.5x animation scale as default
* set in build.prop 'user' type build
* overall system optimization

**LiR 2021.03.18 (beta2)**
* March SPL
* phh treble patches v302+
* reworked dynamic root to avoid any conflicts with Magisk and other system modding apps
* included Magisk sbin PATH support, no need any external fixes - if Magisk can work on your device then just flash it
* added new option in Phh Settings to the spoof device as Pixel 5 - if SafetyNet option can't help you pass Google certification, then you can try disable it and enable "Spoof Pixel 5"
* reworked overlays and added some UI performance tweaks for 'curtana' & 'joyeuse' 
* included patch to the allow audio for external screen recorders
* in stock Dialer added option to set fullscreen photo
* added option to disable notification headers
* added QS tiles 5x3 overlay
* interface speed up

**First build 2021.02.21 (beta1)**
* actual **LineageOS 18.1** sources
* latest v300m+ phh treble patches
* **changes beside LineageOS by Andy Yan:**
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
* extendent mobile network menu
* added screenshot quick delete button
* network speed indicator with some changes for notched devices
* added initial overlay for Realme C2 'RMX1941' with fixed power profile and improved (auto)brightness
* added option Screenshot with three finger swipe gesture
* in launcher "Clear all" button moved down
* stock AOSP sounds replaced with Q Google sounds
* Gallery2 replaced with SimpleGallery
* tuning of the status bar, icons more tightly to each other
* slightly changed visual style, color accent Pixel, fixed some visual design flaws
* added option "Swipe for notifications" for fingerprint scanner
* DPI change setting is now in the "Display" section
* IMEI info is hidden under each available SIM card
* added 0.2x, 0.8x & 1.2x to the animation speed selection menu (default set to the 0.8x)
* for Mi A2 Lite, LTE is set by default
* added display of SELinux status in Settings
* turned off the indicator flashing when the battery level is low
* added an custom options in the Display menu: statusbar padding, rounded corners tuning, QS layout, UI speed/powersaving
* in stock camera removed HAL3 green artefacts which exist on Xiaomi devices
* fixed status info of security patches (system and vendor)
* in the launcher added double tap for screen-off gesture
* on battery saver auto dark mode disabled, you can choise light/dark theme
* removed annoying build number in QS footer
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
* lock icon disabled
* reverted sbin folder for Magisk
* added mark as read in SMS notification
* added call recording in Dialer
* improved screen recorder (stop dot and quality switch)
* slightly improved speed of laucher's animations
* Package installer: show current and new version on apk
* added screenshot sound trigger
* added QS tiles: reboot/recovery, mobile data SIM switcher
* disabled some disputable Google components, for sample is fixed overall WiFi speed in the aggregate with GPS + Bluetooth
* option to reset battery stats (also to the opening battery stats just tap battery icon)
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
* default launcher is Trebuchet
* **added Go Gapps builds too**

## Bugs
* excluding fixes, the same as on all R GSI (in some cases does not work: broadcasting on TV, calls via BT; offline charging does not work normally for many devices etc etc)