<!--
    When adding new changelog entries, use [Issue #0] to link to issues and
    [PR #0] to link to pull requests. Then run:

        ./gradlew changelogUpdateLinks

    to update the actual links at the bottom of the file.
-->

### Unreleased

### Version 2.9

* Make error details dialog content scrollable ([PR #142])
* Update dependencies ([PR #143])

### Version 2.8

* Update dependencies for 17 QPR2 ([PR #140])

### Version 2.7

* Update Simplified Chinese translations ([PR #137])
* Update dependencies ([PR #138])

### Version 2.6

* Fix SELinux denials on certain devices when MediaProvider uses FUSE passthrough ([PR #130])
* Switch from clap to winnow-args for command line argument parsing ([PR #134])
  * Reduces `msd-tool` executable size by 14% to 18%.
* Update dependencies ([PR #135])

### Version 2.5

* Add support for building the app on non-Linux systems ([PR #119])
* Enable MTE on supported devices ([PR #123])
* Improve compatibility with KernelSU metamodules that previously could lead to boot loops ([Issue #118], [PR #125])
* Update dependencies ([PR #120], [PR #124], [PR #126])

### Version 2.4

* Make the switch in the split switch preferences focusable with a keyboard or remote ([PR #112])
* Update dynamic background color to match AOSP Settings ([PR #114])
* Update dependencies ([PR #115])

### Version 2.3

* Add sysconfig file with `<allowed-system-preload>` option for compatibility with OneUI 8.5 ([Issue #110], [PR #111])

### Version 2.2

* Update target API version to API 37 (Android 17) ([PR #109])

### Version 2.1

* Minor fixes for new Compose UI ([PR #105], [PR #106])
* Remove sdcardfs check since some non-sdcardfs setups require the `media_rw` supplemental group ([Issue #107], [PR #108])

### Version 2.0

* Port UI to Jetpack Compose and adopt Material 3 Expressive styling ([PR #102])
* Fix titles of switch preferences being truncated when they don't fit ([PR #99])
* Update dependencies ([PR #103])

### Version 1.22

* msd-tool: Log libsepol's warning messages when loading or saving the SELinux policy fails ([PR #91])
* msd-tool: Fix app crash in some setups due to missing userfaultfd type transition rule ([PR #95])
* Update dependencies ([PR #96])
* Remove usage of deprecated `bundleOf()` function ([PR #97])

### Version 1.21

* Update AGP to 9.0.0 ([PR #78])
* Cleanup unused UI definition ([PR #80])
* Make the separator bar for split preferences more prominent ([PR #81])
* Reenable default proguard optimizations ([PR #82], [PR #83])
  * For folks who want to decode stack traces from log files, the mapping files are now included with the official releases in `mappings.tar.zst`

### Version 1.20

* Add armeabi-v7a build of msd-tool ([Issue #71], [PR #72])

### Version 1.19

* Fix hardcoded English string in error details dialog ([PR #68])
* Add support for Android 16 QPR2's new SELinux binary policy format ([PR #70])

### Version 1.18

* Add support for sdcardfs devices where files are owned by the `media_rw` group ([Issue #66], [PR #67])

### Version 1.17

* Add support for devices that use the legacy sdcardfs ([Issue #58], [PR #59])
* Add workaround for Samsung (and other Qualcomm) devices ([Issue #58], [Issue #62], [PR #63])
* Add support for files on FAT32 and exFAT SD cards ([PR #64])
* Update dependencies ([PR #65])

### Version 1.16

* Remove dependency info block from APK ([PR #56])
* Update dependencies ([PR #57])

### Version 1.15

* Update Persian translations ([PR #54])
* Update dependencies ([PR #55])

### Version 1.14

* Update dependencies and target API 36 ([PR #51])

### Version 1.13

* Add Persian translations ([PR #49])
* Update all dependencies ([PR #50])

### Version 1.12

* Add support for resizing writable disk images ([Issue #42], [PR #43])
  * Note that this only resizes the raw image. It is still necessary to manually repartition or resize the filesystems inside the image.
* Update all dependencies ([PR #44])

### Version 1.11

* Reduce minimum supported OS version from Android 13 to Android 11 ([Issue #39], [PR #40])
* Update all dependencies ([PR #41])

### Version 1.10

* Unconditionally chown the USB gadget configfs directory for better device compatibility ([Issue #36], [PR #37])

### Version 1.9

* Fix incorrect scale factor in icon and rebase off latest material security key icon ([PR #30], [PR #31])
* Show local filesystem path instead of the URI in the device list ([Issue #28], [PR #34])
* Update all dependencies ([PR #35])

### Version 1.8

* Let Magisk/KernelSU handle mounting `/system/etc/selinux/plat_seapp_contexts` ([Issue #17], [Issue #21], [PR #25], [PR #26])
* Update all dependencies ([PR #27])

### Version 1.7

* Capture configfs permission and mount point information in debug logs ([PR #22])
* Improve logic for detecting when configfs permissions need to be changed ([Issue #21], [PR #23])
* Enable predictive back gestures ([PR #24])

### Version 1.6

* Fix compatibility with KernelSU ([Issue #17], [PR #18])
* Add support for devices without the gadget HAL ([Issue #19], [PR #20])

### Version 1.5

* Add additional logging to boot scripts to make troubleshooting easier ([Issue #12], [PR #15])
* Relax process search criteria to find Pixel 6 series' USB gadget HAL after recent OS updates ([Issue #12], [PR #16])

### Version 1.4

* Make the UI more intuitive and better reflect the current state of the USB controller ([PR #14])

### Version 1.3

* Target API 35 ([PR #8], [PR #9])
* Fix compatibility when installed alongside other modules that modify `plat_seapp_contexts` with upcoming versions of Magisk ([PR #13])

### Version 1.2

* msd-tool: Prevent updating the modification timestamp of `/sys/fs/selinux/load` ([Issue #2], [PR #6])
  * Please note there are no plans to implement further ways of evading detection by apps. This workaround just happened to be easy enough to implement.

### Version 1.1

* Update checksum for `tensorflow-lite-metadata-0.1.0-rc2.pom` dependency ([PR #1])
* Fix incorrect gradle inputs causing Rust source code to not be rebuilt ([PR #3])
* Remove unnecessary `mlstrustedobject` attribute from the `msd_daemon` SELinux type ([PR #4])
* Allow disabling individual images so that not all of them need to be active at the same time ([PR #5])

### Version 1.0

* Initial release

<!-- Do not manually edit the lines below. Use `./gradlew changelogUpdateLinks` to regenerate. -->
[Issue #2]: https://github.com/chenxiaolong/MSD/issues/2
[Issue #12]: https://github.com/chenxiaolong/MSD/issues/12
[Issue #17]: https://github.com/chenxiaolong/MSD/issues/17
[Issue #19]: https://github.com/chenxiaolong/MSD/issues/19
[Issue #21]: https://github.com/chenxiaolong/MSD/issues/21
[Issue #28]: https://github.com/chenxiaolong/MSD/issues/28
[Issue #36]: https://github.com/chenxiaolong/MSD/issues/36
[Issue #39]: https://github.com/chenxiaolong/MSD/issues/39
[Issue #42]: https://github.com/chenxiaolong/MSD/issues/42
[Issue #58]: https://github.com/chenxiaolong/MSD/issues/58
[Issue #62]: https://github.com/chenxiaolong/MSD/issues/62
[Issue #66]: https://github.com/chenxiaolong/MSD/issues/66
[Issue #71]: https://github.com/chenxiaolong/MSD/issues/71
[Issue #107]: https://github.com/chenxiaolong/MSD/issues/107
[Issue #110]: https://github.com/chenxiaolong/MSD/issues/110
[Issue #118]: https://github.com/chenxiaolong/MSD/issues/118
[PR #1]: https://github.com/chenxiaolong/MSD/pull/1
[PR #3]: https://github.com/chenxiaolong/MSD/pull/3
[PR #4]: https://github.com/chenxiaolong/MSD/pull/4
[PR #5]: https://github.com/chenxiaolong/MSD/pull/5
[PR #6]: https://github.com/chenxiaolong/MSD/pull/6
[PR #8]: https://github.com/chenxiaolong/MSD/pull/8
[PR #9]: https://github.com/chenxiaolong/MSD/pull/9
[PR #13]: https://github.com/chenxiaolong/MSD/pull/13
[PR #14]: https://github.com/chenxiaolong/MSD/pull/14
[PR #15]: https://github.com/chenxiaolong/MSD/pull/15
[PR #16]: https://github.com/chenxiaolong/MSD/pull/16
[PR #18]: https://github.com/chenxiaolong/MSD/pull/18
[PR #20]: https://github.com/chenxiaolong/MSD/pull/20
[PR #22]: https://github.com/chenxiaolong/MSD/pull/22
[PR #23]: https://github.com/chenxiaolong/MSD/pull/23
[PR #24]: https://github.com/chenxiaolong/MSD/pull/24
[PR #25]: https://github.com/chenxiaolong/MSD/pull/25
[PR #26]: https://github.com/chenxiaolong/MSD/pull/26
[PR #27]: https://github.com/chenxiaolong/MSD/pull/27
[PR #30]: https://github.com/chenxiaolong/MSD/pull/30
[PR #31]: https://github.com/chenxiaolong/MSD/pull/31
[PR #34]: https://github.com/chenxiaolong/MSD/pull/34
[PR #35]: https://github.com/chenxiaolong/MSD/pull/35
[PR #37]: https://github.com/chenxiaolong/MSD/pull/37
[PR #40]: https://github.com/chenxiaolong/MSD/pull/40
[PR #41]: https://github.com/chenxiaolong/MSD/pull/41
[PR #43]: https://github.com/chenxiaolong/MSD/pull/43
[PR #44]: https://github.com/chenxiaolong/MSD/pull/44
[PR #49]: https://github.com/chenxiaolong/MSD/pull/49
[PR #50]: https://github.com/chenxiaolong/MSD/pull/50
[PR #51]: https://github.com/chenxiaolong/MSD/pull/51
[PR #54]: https://github.com/chenxiaolong/MSD/pull/54
[PR #55]: https://github.com/chenxiaolong/MSD/pull/55
[PR #56]: https://github.com/chenxiaolong/MSD/pull/56
[PR #57]: https://github.com/chenxiaolong/MSD/pull/57
[PR #59]: https://github.com/chenxiaolong/MSD/pull/59
[PR #63]: https://github.com/chenxiaolong/MSD/pull/63
[PR #64]: https://github.com/chenxiaolong/MSD/pull/64
[PR #65]: https://github.com/chenxiaolong/MSD/pull/65
[PR #67]: https://github.com/chenxiaolong/MSD/pull/67
[PR #68]: https://github.com/chenxiaolong/MSD/pull/68
[PR #70]: https://github.com/chenxiaolong/MSD/pull/70
[PR #72]: https://github.com/chenxiaolong/MSD/pull/72
[PR #78]: https://github.com/chenxiaolong/MSD/pull/78
[PR #80]: https://github.com/chenxiaolong/MSD/pull/80
[PR #81]: https://github.com/chenxiaolong/MSD/pull/81
[PR #82]: https://github.com/chenxiaolong/MSD/pull/82
[PR #83]: https://github.com/chenxiaolong/MSD/pull/83
[PR #91]: https://github.com/chenxiaolong/MSD/pull/91
[PR #95]: https://github.com/chenxiaolong/MSD/pull/95
[PR #96]: https://github.com/chenxiaolong/MSD/pull/96
[PR #97]: https://github.com/chenxiaolong/MSD/pull/97
[PR #99]: https://github.com/chenxiaolong/MSD/pull/99
[PR #102]: https://github.com/chenxiaolong/MSD/pull/102
[PR #103]: https://github.com/chenxiaolong/MSD/pull/103
[PR #105]: https://github.com/chenxiaolong/MSD/pull/105
[PR #106]: https://github.com/chenxiaolong/MSD/pull/106
[PR #108]: https://github.com/chenxiaolong/MSD/pull/108
[PR #109]: https://github.com/chenxiaolong/MSD/pull/109
[PR #111]: https://github.com/chenxiaolong/MSD/pull/111
[PR #112]: https://github.com/chenxiaolong/MSD/pull/112
[PR #114]: https://github.com/chenxiaolong/MSD/pull/114
[PR #115]: https://github.com/chenxiaolong/MSD/pull/115
[PR #119]: https://github.com/chenxiaolong/MSD/pull/119
[PR #120]: https://github.com/chenxiaolong/MSD/pull/120
[PR #123]: https://github.com/chenxiaolong/MSD/pull/123
[PR #124]: https://github.com/chenxiaolong/MSD/pull/124
[PR #125]: https://github.com/chenxiaolong/MSD/pull/125
[PR #126]: https://github.com/chenxiaolong/MSD/pull/126
[PR #130]: https://github.com/chenxiaolong/MSD/pull/130
[PR #134]: https://github.com/chenxiaolong/MSD/pull/134
[PR #135]: https://github.com/chenxiaolong/MSD/pull/135
[PR #137]: https://github.com/chenxiaolong/MSD/pull/137
[PR #138]: https://github.com/chenxiaolong/MSD/pull/138
[PR #140]: https://github.com/chenxiaolong/MSD/pull/140
[PR #142]: https://github.com/chenxiaolong/MSD/pull/142
[PR #143]: https://github.com/chenxiaolong/MSD/pull/143
