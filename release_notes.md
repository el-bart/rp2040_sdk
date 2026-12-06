# release notes

## dev
* SDK bumped to 2.3.1
* SDK OS bumped to Debian:13
* added python lib for calculating GATT files for BTLE profiles
* added `RP2040_SDK_VERBOSE_BUILD` to force ferbose output from building docker image

## v2.0
* SDK updated to 2.1.1
* added `picotool` to the image
* `rp2040_openocd` can now auto-detect RasPi to use its native SWD interface
* added `rp2040_load` that can disable watchdog and a load given elf file to RAM (useful for unblocking programs that are stuck on watchdog reset loop!)
* added `rp2040_disable_watchdog` helper

## v1.3
* fixed OpenOCD building, after commit change
* added `example/` dir with end-to-end build flow example
* all helper scripts in SDK are now following `rp2040_*` naming convention

## v1.2
* `rp2040_flash` helper added, to make flashing less typing

## v1.1
* when image exists, output from build is quiet (minimizes noise on the screen)
* bugfix: absence of programmer does not prevent builds

## v1.0
* docker-based SDK
* GDB integration
* SWD picoprobe programmer integration
* helper script for running SDK env
* helper script for exporting SDK to a different project
* automated SDK building
* using stable versions of software
* instructions of SDK usage
* doc on simple way of programming
* SDK running as regular user
