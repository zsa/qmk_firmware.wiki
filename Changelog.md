# Firmware 21

## Important Changes 
* Convert Planck EZ and Moonlander to dac additive driver
* New feature: DYNAMIC_TAPPING_TERM_ENABLE (qmk#11036) …
* Add Retro Shift (Auto Shift for Tap Hold via Retro Tapping) and Custom
* CI: Create GitHub Actions unit test workflow (qmk#15223) …
* Add support for deferred executors. (qmk#14859) …
* Rework and expand Pointing Device support (qmk#14343) …
* Fix issues with Oneshot disabling (qmk#14934)
* Fix type of Tap Dance max index variable (qmk#14887)
* Purge uGFX. (qmk#14720) …
* [Keyboard] Move Moonlander off 'Proton C' board (qmk#14478)
* [Keyboard] Move Planck EZ off 'Proton C' board (qmk#14479)
* Add Support for USB programmable buttons (qmk#12950)
* eeprom_stm32: implement high density wear leveling (qmk#12567) …
* Fix Mouse Shared EP functionality (qmk#14136) …
* Support using a timer for wait_us() on ChibiOS-based boards (qmk#12211) …
* [Bug] Fix RGB/LED Matrix Suspend code (qmk#14084)
* Rgb matrix/enable modes explicitly (qmk#13758) …
* Add HOLD_ON_OTHER_KEY_PRESS option for dual-role keys (qmk#9404) …
* Trigger a wakeup after USB Reset on ChibiOS. (qmk#12831) …
* Update LUFA Submodule (2021-07-30) (qmk#13819)
* [Feature] Key Overrides (qmk#11422)
* Use single memcmp to determine if matrix changed. (qmk#13064) …
* Avoid 8-bit timer overflows in debounce algorithms (qmk#12240) …
* Make Swap Hands use PROGMEM (qmk#12284) …
* Fix how USB queue overflow is handled in chibios. (qmk#12576) …
* eeprom_stm32: implement high density wear leveling (qmk#12567) …
* Audio system overhaul (qmk#11820)
* Massive folder re-organization of core files

## 2021-12-17

* Fix DEBUG_MATRIX_SCAN_RATE on chibiOS when console is enabled (qmk#11776)
* Improve Pointing Device report sending (qmk#11064)
* Manually run formatting job (qmk#11797)
* Serial refactor (qmk#11521)
* Remove MIDI_ENABLE_STRICT from user keymaps (qmk#11750)
* Add STM32G431 and STM32G474 board definitions. (qmk#11793)
* [CI] Auto Formatting - Swap from direct commit to PR (qmk#11229)
* Manual formatting fix for serial_uart.c (qmk#11806)
* Remove legacy print backward compatiblitly (qmk#11805)
* Migrate mousekey to quantum (qmk#11804)
* [Bug] Fix media key missing upstroke event (qmk#11162)
* Allow flash/compile to accept relative json paths (qmk#11767)
* Migrate some tmk_core files to quantum (qmk#11791)
* remove deprecated qmk json-keymap (qmk#11823)
* ws2812: Fix number of nops for AVR at 8 MHz (qmk#9559)
* Remove FAUXCLICKY feature (deprecated) (qmk#11829)
* Disable VIA protocol's EEPROM reset and bootloader jump commands
* Split gpio and atomic to platform (qmk#11792)
* LED Matrix: add led_matrix_types.h and implement g_led_config (qmk#11741)
* Refactor platform logic within print.h (qmk#11863)
* Add support for analog USBPD on STM32G4xx. (qmk#11824)
* Audio system overhaul (qmk#11820)
* LED Matrix: rename LED_DRIVER_LED_COUNT to DRIVER_LED_TOTAL
* ChibiOS conf migrations... take 14 (qmk#11927)
* Split transport mirror (qmk#11046)
* RGBLight: Allow configurable default settings (qmk#11912)
* Fix submodule check for qmk setup (qmk#11379)
* Add tap_code_delay(code, delay) (qmk#11913)
* Output selection: Remove "USB and BT" option (qmk#11940)
* tmk_core/common/action.c: refactor for code size; merge multiple `cas… …
* make LAYOUT parsing more robust
* V-USB suspend refactor (qmk#11891)
* [BUG] Massdrop develop rgb fix (qmk#12022) …
* [2021 February 27 Breaking Changes](https://docs.qmk.fm/#/ChangeLog/20210227)
* Overhaul bootmagic logic to have single entrypoint (qmk#8532)
* ARM - Refactor SLEEP_LED to support more platforms (qmk#8403)
* Refactor of USB code within split_common (qmk#11890)
* Modified tmk_core/rules.mk to avoid linking errors (qmk#10728)
* Extract sendstring into its own compilation unit (qmk#12060)
* Fix generated file output while target exists (qmk#12062)
* Migrate make_dfu_header to CLI (qmk#12061)
* Add ability to toggle One Shot functionality (qmk#4198)
* Set default for USB_SUSPEND_WAKEUP_DELAY to 0/disabled (qmk#12081)
* Split RGB Matrix (qmk#11055)
* Add support for complementary outputs to the WS2812 PWM driver
* Disable Unicode and Swap Hands on ErgoDox EZ (#331)
* Remove ifdefs for Swap Hands keycodes (qmk#12095)
* qmk generate-rules-mk: add --escape switch for makefile logic (qm… …
* add OLED_DRIVER_ENABLE into show_options.mk (qmk#12121)
* Set default OLED Update Interval for Split Keyboards (qmk#12107) …
* Remove a few more ifdefs from quantum_keycodes (qmk#12129)
* Remove ifdefs for UC and X/XP too (qmk#12131)
* Enforce minimum versions for jsonschema and MILC (qmk#12141)
* fix CI job: api-data->api_data
* Require BOOTLOADER = qmk-dfu for :bootloader target (qmk#12136)
* Begin the process of deprecating bin/qmk in favor of the global cli (q… …
* LED Matrix: decouple from Backlight (qmk#12054)
* Remove FUNC() (qmk#12161)
* Move gpio wait logic to wait.h (qmk#12067)
* Remove hex_to_keycode and move tap_random_base64 to send_string.c (qm… …
* LED Matrix: Clean up includes (qmk#12197)
* core: add support for MK66F18 (Teensy 3.6) micro controller (qmk#12258) …
* Increase mouse wheel key delay (#333) …
* Adds caps lock led status on Moonlander/Ergodox (#332) …
* qmk doctor: Don't run udev checks under WSL (qmk#12231)
* ARM WS2812 SPI config (baudrate and circular buffer) (qmk#12216) …
* LED Matrix: Additional common_features.mk tweaks (qmk#12187)
* use layout aliases when processing info.json (qmk#12333)
* LED Matrix: Fix up eeconfig code (qmk#12327)
* Add support for qmk_configurator style aliases (qmk#11954) …
* Workaround for recent changes to mouse keycodes (qmk#12367)
* Move API_SYSEX_MAX_SIZE out of config_common.h (qmk#12302)
* Adding keyboard level weak function for slave matrix scan (qmk#12317)
* Fix handling multiples of the same MIDI note (fixes bug brought up in… …
* fix permissive hold when both PERMISSIVE_HOLD_PER_KEY and TAPPING_TER… …
* Fix issues when manually shifting characters and Auto Shift (qmk#12083) …
* Fix connection issue in split keyboards when slave and OLED display a… …
* add utf-8 encoding to the open() call (qmk#12388)
* LED Matrix: Config functions (qmk#12361)
* qmk doctor: Display macOS and Windows versions, and add WSL warning f… …
* qmk doctor: Fix WSL /mnt check (qmk#12466)
* Big quantum_keycodes cleanup (qmk#12249)
* 3 new LED effect animations (qmk#9827) 
* Add WSL specific logic for avrdude device detection (qmk#12392)
* Add support for producing UF2-format binaries. (qmk#12435)
* LED Matrix: Implement CIE1931 curve (qmk#12417)
* qmk chibios-confmigrate: Make -i and -r required (qmk#12515)
* ChibiOS USB driver: prevent deadlock with CONSOLE_ENABLE = yes (qmk#1… …
* LED Matrix: Task system (qmk#12580)
* Fix F303 audio output on A4 with the dac_basic driver (qmk#12480) …
* Add Per Key functionality for AutoShift (qmk#11536) …
* LED Matrix: Reactive effect buffers & advanced indicators (qmk#12588)
* Fix for gcc10 teensy_lc eeprom build warning (qmk#12587)
* feat: infinite timeout for leader key (qmk#6580)
* Update ADC driver for STM32F1xx, STM32F3xx, STM32F4xx (qmk#12403) …
* Fix how USB queue overflow is handled in chibios. (qmk#12576) …
* Do not leak weak mods from tap dance to the interrupting keypress (qm… …
* eeprom driver: Refactor where eeprom driver initialisation (and EEPRO… …
* Add support for MCU = STM32F446 (qmk#12619) …
* Add STM32L433 and L443 support (qmk#12063) …
* Change RGB/LED Matrix to use a simple define for USB suspend (qmk#12697)
* Allow <keyboard>.h to be optional when going data driven (qmk#12706) …
* Added OLED fade out support (qmk#12086)
* haptic: correct size of reserved field in the haptic structure.
* New command: qmk console (qmk#12828) …
* Allow MAKE environment override for 'qmk clean' (qmk#12473)
* Add script to perform parallel builds. (qmk#12497) …
* Remove pointless SERIAL_LINK_ENABLE rules (qmk#12846)
* Make Swap Hands use PROGMEM (qmk#12284) …
* Improve EEPROM defaults for Dynamic Keymaps (qmk#12853)
* Fix syntax error when compiling for ARM (qmk#12866)
* Add setup, clone, and env to the list of commands we allow even with … …
* Rename point_t -> led_point_t (qmk#12864)
* Add missing LED Matrix suspend code to suspend.c (qmk#12878) …
* Allow for overriding clocks on F4xx. (qmk#12886)
* Deprecate send_unicode_hex_string() (qmk#12602)
* Fixup housekeeping from being invoked twice per loop. (qmk#12933)
* Align our subprocess usage with current best practices. (qmk#12940) …
* matrix: wait for row signal to go HIGH for every row (qmk#12945) …
* Add support for up to 4 IS31FL3733 drivers (qmk#12342) …
* Convert Encoder callbacks to be boolean functions (qmk#12805) …
* Do not hard set config in CPTC files (qmk#11864)
* Add Full-duplex serial driver for ARM boards (qmk#9842)
* Backlight: add defines for default level and breathing state (qmk#12560)
* backlight.c: include eeprom.h (qmk#13024)
* [2021 May 29 Breaking Changes Update (qmk#13034)](https://docs.qmk.fm/#/ChangeLog/20210529)
* Fix up WS2812 SPI driver on F072. (qmk#13022)
* Fix includes for pmw3360 driver (qmk#13108)
* core: bump USB spec version in device descriptor to 2.0 (qmk#13078) …
* [Core] ChibiOS fix O3 and LTO breakage of extra keys and joystick (qm… …
* Add readPort() and some API to 'tmk_core/common/*/gpio.h' (qmk#12754) …
* Set BOOTLOADER = stm32-dfu for all applicable STM32 boards (qmk#12956) …
* Fix Bug with (RGB|LED)_DISABLE_WHEN_USB_SUSPENDED define (qmk#13060)
* Use single memcmp to determine if matrix changed. (qmk#13064) …
* Avoid 8-bit timer overflows in debounce algorithms (qmk#12240) …
* Fix RGB/LED Suspend defines (qmk#13146)
* Add ST7565 LCD driver (qmk#13089) …
* Migrate keyboards using uGFX to LED_MATRIX (qmk#9657)
* Ensure that safe_commands always run (qmk#13199) …
* Add asym_eager_defer_pk debounce type (qmk#12689)
* Make atmel-dfu and chibios-dfu flashing behave more like caterina fla… …
* Top level heading for common config (RGB Matrix) (qmk#13120) …
* Fix overrun in oled_write_raw when not at (0, 0) (qmk#13204)
* OLED driver tweaks (qmk#13215)
* Add CRC8 calculation subsystem to quantum (qmk#12641) …
* ChibiOS SVN mirror script. (qmk#13070)
* Extensible split data sync (qmk#11930) …
* Add oled_invert (qmk#13172) …
* RGB Matrix eeprom write limiting (qmk#13238)
* Add Per Key exclusions for Haptic Feedback (qmk#12386) …
* OLED font easter egg (qmk#13269)
* Remove dfu-util arguments from mcu_selection (qmk#13150)
* Move optical sensor code to drivers folder (qmk#13044)
* Skip EEPROM writes once done. (qmk#13293)
* Move LED/RGB Matrix code into their own directories (qmk#13257)
* Remove rgblight stubs (qmk#13302)
* Fix linker error when rgblight and RGB Matrix are both enabled (qmk#1… …
* Fix zero condition of reactive runners that will suspend RGB animation ( …
* Allow configuration of USB_VBUS_PIN on chibios (qmk#13342)
* Move RGBLight code into its own folder (qmk#13312)
* Relocate RGB/HSV color defs to a more fitting place (qmk#13377)
* Adds support for STM32L412xB, STM32L422xB. (qmk#13383) …
* Remove API_SYSEX_ENABLEs from rules.mk (qmk#13389)
* Convert Dip Switch callbacks to boolean functions (qmk#13399)
* Add rgblight to RGB Matrix VPATH (qmk#13371)
* Switch split_common to CRC subsystem (qmk#13418)
* Improve layer mask handling (qmk#13065)
* Add support for NO_PIN to all matrix types (qmk#12238) …
* mousekey: expose current report to users (qmk#13069)
* Allow invert of SPLIT_HAND_PIN logic (qmk#13433) …
* core: chibios: bootloader: use integer pointers as volatile (qmk#13450) …
* Fix USB Descriptor issue with Endpoints (#340)
* Matrix consistency check (qmk#13470) …
* Unify matrix for split common and regular matrix (qmk#13330)
* Fix two out of bounds accesses from qmk#13330. (qmk#13525) …
* Enable g_is31_leds PROGMEM for RGB Matrix IS31FL3737 driver (qmk#13480)
* Change the prototype of matrix_output_unselect_delay() (qmk#13045) …
* [Feature] Key Overrides (qmk#11422)
* Dual RGB Matrix IS31FL3737 driver support to address qmk#13442 (qmk#1… …
* Use string literals for SERIAL_NUMBER (qmk#13403)
* Fix LED Hit Counter for LED/RGB Matrix (qmk#12674)
* Move SENDSTRING_BELL code to send_string.h (qmk#13566)
* Fix errors with matrix_output_unselect_delay function calls (qmk#13645)
* Refactor some platform dependent logic (qmk#13675)
* Haptic: driver-> feature (qmk#13713)
* [Bug] Include gpio.h in solenoid driver for GPIO Control functions (q… …
* Remove legacy BACKLIGHT_CUSTOM_DRIVER option (qmk#13731)
* Update LUFA Submodule (2021-07-30) (qmk#13819)
* [BUG] Fix Key Override includes (qmk#13831) …
* Unconditionally call led_init_ports (qmk#12116) …
* Trigger a wakeup after USB Reset on ChibiOS. (qmk#12831) …
* Fix overflows in WPM calculations (qmk#13128) …
* Bump gtest (qmk#13885) …
* Arm ps2 mouse interrupt (qmk#6490) …
* [Feature] Swap buttons on PS2 Mouse/Trackball (qmk#9205) …
* Process combos earlier & overlapping combos (qmk#8591) …
* Avoid name conflicts with usb_hid Arduino code (qmk#13870) …
* Add HOLD_ON_OTHER_KEY_PRESS option for dual-role keys (qmk#9404) …
* Remove Full Bootmagic (qmk#13846) …
* Add support for STM32F407x MCUs. (qmk#13718) …
*  Remove ONEHAND_ENABLE (qmk#13920)
* Remove backwards compatibility of debounce names (qmk#13877) …
* Fix pmw3360 code to only output debug info if mouse debugging is enab… …
* Enable sync of OLED/ST7565 display on/off state on Splits (qmk#13542) …
* Fix ifdefs for OLED split sync code (qmk#14017)
* Fixup Audio startup and add to documents (qmk#13606) …
* Move all the flash logic from tmk_core (qmk#13927)
* Unify behaviour of wait on AVR (qmk#14025)
* Rgb matrix/enable modes explicitly (qmk#13758) …
* Add alternate ldscript for STM32duino (F103xB) (qmk#12914) …
* Digitizer HID interface : absolute coordinates for mouse cursor (qmk#… …
* Relocate platform specific drivers (qmk#13894) …
* Add a toggle key for GUI On/Off in Magic feature (qmk#13830)
* Move chibios board files to allow tmk_core platform migration (qmk#13777 …
* Begin to carve out platform/protocol API - Single main loop (qmk#13843) …
* Migrate platform independent code from tmk_core -> quantum (qmk#13673) …
* Various fixes from reorg of files (qmk#14051)
* Move USB Host Shield and Arduino core to lib/ (qmk#13973)
* Fix AT90USB64/128 bootloaders (qmk#14064)
* Added right vs left specific pin assignments for dip switch (qmk#13074) …
* [Core] Speed up pimoroni trackball driver (qmk#13823)
* Support using a timer for wait_us() on ChibiOS-based boards (qmk#12211) …
* [Bug] Fix RGB/LED Matrix Suspend code (qmk#14084)
* Fix issues with VIA EEPROM init and bring in line with eeconfig functial
* Improve pmw3360 sensor and make it more hardware agnostic (qmk#14097)
* [Core] Fix copypasta issue with pmw3360 sensor config (qmk#14106)
* Add fix for brew upgrade (qmk#12921) …
* eeprom_stm32: implement high density wear leveling (qmk#12567) …
* Fix Mouse Shared EP functionality (qmk#14136) …
* Tidy up quantum.c now some of tmk_core has been merged (qmk#14083)
* add wait_cpuclock() macro for AVR and CPU_CLOCK macro (qmk#12755)
* remove qmk console, which is now part of the global cli (qmk#14206)
* Remove bin/qmk (qmk#14231) …
* Move feature suspend logic out of platform specific code (qmk#14210)
* Update ws2812_spi.c (qmk#14237)
* [Core] Add is_oled_scrolling (qmk#14305)
* Remove empty override functions (qmk#14312) …
* [Bug] Fix compile issues for boards with custom matrix (qmk#14323)
* Remove Arduino-style analogRead() (qmk#14348)
* OLED TIMEOUT 0 and OLED_DISABLE_TIMEOUT should behave the same (q… …
* Backport F_CPU/F_USB hack from system76 (qmk#14286) …
* Remove BLUETOOTH_ENABLE from defaultish keymaps (qmk#14375)
* Remove BLUETOOTH_ENABLE from keyboard-level rules.mk (qmk#14379)
* Align ChibiOS I2C defs with other drivers (qmk#14399) …
* Update ChibiOS-Contrib (qmk#14419)
* Apply TAP_CODE_DELAY to Tap Dance key sequences (qmk#14412) …
* Refactor use of STM32_SYSCLK (qmk#14430) …
* Refactor use of _STM32_ defines (qmk#14439)
* Migrate STM32_EEPROM_ENABLE to use EEPROM_DRIVER (qmk#14433)
* Implement F4 eeprom (qmk#14195)
* Add Support for USB programmable buttons (qmk#12950)
* [Bug] Fix IS31fl3741 driver to accept 1 or 2 addresses (qmk#14451) …
* Make ChibiOS PAL interactions less STM32 specific - Round 2 (qmk#14456)
* Add i2c defaults for Convert to Proton C (qmk#14470) …
* Use opendrain pin with external pullup again (qmk#14474)
* [Keyboard] Move Moonlander off 'Proton C' board (qmk#14478)
* [Keyboard] Move Planck EZ off 'Proton C' board (qmk#14479)
* Add RGBW support to PWM and SPI drivers for ChibiOS (qmk#14327) …
* compiledb: query include paths from gcc directly. (qmk#14462) …
* Relocate Adafruit BLE code (qmk#14530)
* Remove GCC version check from song list inclusion (qmk#14600)
* [Core] Fix "6kro enable" and clarify naming (qmk#14563) …
* [Bug] Fix command feature if mousekey is enabled and using 3-speed se… …
* Move Audio drivers from quantum to platform drivers folder (qmk#14308) …
* Remove sysex API (qmk#14723)
* i2c_master: Add support for reading/writing to 16-bit registers (qmk#… …
* Purge uGFX. (qmk#14720) …
* Reuse of EEPROM debounce logic (qmk#14699) …
* Remove SERIAL_LINK feature (qmk#14727) …
* Move converter specific tmk_core protocols (qmk#14743)
* Put back eeconfig_update_ functions (qmk#14751)
* Improve Adafruit BLE configuration defines (qmk#14749) …
* Remove QWIIC_DRIVERS (qmk#14174)
* Allow AVR Bootloader size to be configurable (qmk#14783) …
* Update LUFA Submodule
* remove Bracket Pair Colorizer recommendation (qmk#14816) …
* Further tidy up of STM32 eeprom emulation (qmk#14591)
* Add HT32 support to core (qmk#14388) …
* Infer more when building features (qmk#13890)
* Fix type of Tap Dance max index variable (qmk#14887)
* Align PS/2 GPIO defines (qmk#14745) …
* Initial USB2422 driver (qmk#14835)
* Check usb transmit status in send_extra() (qmk#14643)
* Remove legacy handling for ErgoDox Infinity handedness (qmk#14919)
* Tidy up ADNS9800 and PMW3360 firmware blobs (qmk#14936)
*  Migrate makefile utilities to sub-directory (qmk#14917)
* More platform/protocol alignment (qmk#14976)
* Enable configuration of PWM frequency for IS31FL3733B (qmk#14983) …
* Fix issues with Oneshot disabling (qmk#14934)
* Add Fractal RGB matrix effects (qmk#12670) …
* [Core] Change OLED task function to be boolean (qmk#14864) …
* Enable de-ghosting for RGB/LED matrix on all ISSI LED drivers (qmk#14508 …
* Add Pixel Rain RGB Matrix effect (qmk#14155) …
* haptic: Feature to disable it when usb port is not configured or susp… …
* Update to ChibiOS 20.3.4, support builds against trunk (qmk#14208) …
* Basic keycode overhaul (qmk#14726)
* gcc10 LTO - Only specify adhlns assembler options at link time (qmk#1… …
* Update UART driver API (qmk#14839) …
* Rework and expand Pointing Device support (qmk#14343) …
* Add needed include to pointing_device.c (qmk#15167)
* Add support for deferred executors. (qmk#14859) …
* Reimplements WPM feature to be smaller & precise (qmk#13902) …
* Require explicit enabling of RGB Matrix modes (qmk#15018)
* Made AVR backlight pwm resolution configurable (qmk#7521) …
* Move tmk_core/common/<plat> (qmk#13918)
* CI: Create GitHub Actions unit test workflow (qmk#15223) …
* [Core] RISC-V toolchain and picolibc fixes (qmk#15109) …
* Add uint to char functions (qmk#15244) …
* [Tests] Increase QMK test coverage take 2 (qmk#15269) …
* Remove use of __flash due to LTO issues (qmk#15268)
* Add Retro Shift (Auto Shift for Tap Hold via Retro Tapping) and Custo… …
* New feature: DYNAMIC_TAPPING_TERM_ENABLE (qmk#11036) …
* Westberrytech pr (qmk#14422) …
* Fix HOLD_ON_OTHER_KEY_PRESS after qmk#11059 (qmk#15307) …
* Fix bit loss in cie_lightness() when doing division to resolve qmk#15331 …
* Add missing virtser_init() to ChibiOS code (qmk#15356)
* [Core] Add configuration of PMW3360 lift off distance (qmk#15424) …
* Convert Planck EZ and Moonlander to dac additive driver





# Firmware 20 

## Important changes
* 2020 November 28 Breaking Changes Update (#11053)
  * Reconnect the USB if users wake up a computer from the keyboard to restore the USB state (#10088)
  * Initialise EEPROM drivers at startup, instead of upon first execution (#10438)
  * Split RGB_MATRIX_ENABLE into _ENABLE and _DRIVER (#10231)
* Various Improvements to QMK CLI utility
* [Core] IS31FL3731/36/37 bug fix (#10612)
* Add support for 4 IS31FL3731 devices (#10860)
* hotfix: fix double mouse report sending on shared EP #325
* Fix int wrapping for timer_expired macros and use MAX defines for consistency and clarity (#10996)
* add definition WS2812_BYTE_ORDER to fix RGB LED issues (#10184)
* Fix Issue #9533 - Delayed shift state handling (#11220)
* [Bug] Fix RGB Matrix Indicators (#11308)
* Fix Tap-Hold Configs (#11127)
* [Keyboard] Fix printf calls in Moonlander matrix (#11511)
* Stop sounds when suspended (#11553)
* Address wake from sleep instability (#11450)


## 2020-11-23

* Add STM32F401/F411 to mcu_selection.mk (#10278)
* Add STM32F401/F411 to ARM_PROCESSORS (#10362)
* Add OLED driver function to determine if the screen is currently on (#10382)
* Allow the use of a single IS31FL3731 LED driver
* Fix issues with unused variables and functions preventing a clean com
* Fix Belgian sendstring file (#10443)
* Fix Belgian sendstring properly (#10444)
* `setrgb()`: Use arrow operator (#10451)
* MSYS2: Switch to arm-none-eabi-gcc package (#10421)
* Fix SPLIT_KEYBOARD compilation for ATMega*U2, which doesn't have VBUS/OTG control (#10460)
* IS31FL3741 driver fixup (#10519)
* OLED driver fixes (#10377)
* Fix for MIDI sustain effect issue (#10361)
* Improve LAYOUT macro searching (#9530)
* CLI: update subcommands to use return instead of exit() (#10323)
* [CLI] Add c2json (#8817)
* CLI: Fix MCU lists for `qmk info` (#10574)
* CLI: Fix stripping of `ANY` from Configurator exports (#10585)
* Fix STM32duino bootloader (#10648)
* [CLI] Remove check for Input Club boards (#10636)
* MSYS and WSL installation improvements (#10593)
* 50-qmk.rules: Move udev rules from documentation into a file (#10664)
* Fix CLI warning for Massdrop udev rule (#10691)
* Added EEPROM emulation for STM32F042x6 series processors (#10685)
* c2json: Fix TypeError on MSYS2 (#10709)
* Fix RGB matrix for ATmegaxxU2 (#10723)
* Update shell.nix (#10712)
* [Core] IS31FL3731/36/37 bug fix (#10612)
* Allow modified keycodes in Unicode input (#10658)
* Fix KEYBOARD_SHARED_EP incompatibility with VIA (#9930)
* Add brightness level API to OLED driver (#10772)
* qmk info`: Add `--ascii` flag (#10793)
* CLI: Add `qmk clean` (#10785)
* Add support for 4 IS31FL3731 devices (#10860)
* New command: qmk lint (#10761)
* Indicator LEDs as config (#10816)
* CLI: Udev related fixes and improvements (#10736)
* Fix typo causing `redefined error` in keymap_french_osx (#10962)
* hotfix: fix double mouse report sending on shared EP #325
* Added mac variant of portuguese keymap (#326)

## 2021-01-12

* Recommend use of LED Indicator config (#10895)
* Add references for is_keyboard_left() (#10850)
* Remove references to ch-bootloader-jump.patch (#10998)
* ST7565 tidyup (#10907)
* Refactor qmk_install.sh (#10681)
* 2020 November 28 Breaking Changes Update (#11053)
* Fix int wrapping for timer_expired macros and use MAX defines for consistency and clarity (#10996)
* nix-shell: add milc dependency (#11086)
* Add default early-init bootloader to F042/F072. (#11120)
* Fix missing define to map rgb_matrix function set to rgblight. (#11084)
* Omit serial number if not defined (#11104)
* Fix error handling in SPI master. (#11122)
* Added OLED Initialized checks (#11129)
* Add definitions for RGB off/black. (#11132)
* add definition WS2812_BYTE_ORDER to fix RGB LED issues (#10184)
* Update is31fl3731-simple (#7610)
* Add missing hardware availability for Plank EZ (#11069)
* Fixup config template to match <> instead of "" for includes. (#11166)
* Fix warning logic when running 'qmk format -a' (#11177)
* Normalise include statements in core code (#11153)
* Fixed french quotes on canadian multilingual (#11183)
* Fix incorrect search order for `rgblight_breathe_table.h` that `rgblight.c` includes. (#11192)
* Add i2c 24LC64 eeprom (#11200)
* CLI-ify rgblight_breathing_table_calc.c (#11174)
* Normalise include statements in keyboard code (#11185)
* Run cformat and dos2unix manually (#11235)
* Various compilation fixes for avr-gcc 10 (#9269)
* Add the ability to exclude keyboards from travis builds (#11178)
* simplify qmk doctor to make room for #11208 (#11242)
* Change keyboard json format to bring it inline with the current api
* Follow symlinks when listing keyboards. (#11250)
* Doctor: add check for .git folder (#11208)
* Fix small typo in V-USB configuration descriptor (#11253)
* Split of the doctor codebase (#11255)
* Fix Issue #9533 - Delayed shift state handling (#11220)
* Partial fix for Issue #9405 - Caps Lock not working with Unicode Map's XP on Linux 
* V-USB: Fix initial dropped keypress (#11263)
* chibios: honor PLATFORMASM in chibios build (#11219)
* qmk fileformat`: only print complaints, and fix some of them (#11278)
* Change include guards in quantum/ to pragma once (#11239)
* Change include guards in tmk_core/ and drivers/ to pragma once (#11240)
* Ensure single newline at EOF for core files (#11310)
* remove some old and unused code from Makefile (#11336)
* Remove MATRIX_IS_ON macro (#11330)
* [Bug] Fix RGB Matrix Indicators (#11308)
* Add missing Debian/Ubuntu dependency to the install script (#11348)
* Add libusb-devel dependency for fedora (#11287)
* Remove useless wait in AVR suspend code (#11352)
* Missed a couple more `#pragma once`s (#11351)
* Add target 'check-md5' to `build_keyboard.mk` (#11338)
* speed up list_keyboards.sh
* Return the make exit code for qmk compile and flash (#11402)
* Fix broken Lighting Layers when RGBLIGHT_MAX_LAYERS > 16 (#11406)
* Align ChibiOS spi_master behaviour with AVR (#11404)
* arm_atsam: Use PROGRAM_CMD for :flash target if set (#11424)
* Homebrew install: ignore pinned formulae in `brew upgrade` (#11423)
* Fix Tap-Hold Configs (#11127)
* Add build debug option to tmk_core/rules.mk (#11324)
* Fix macOS build
* [Keyboard] Fix printf calls in Moonlander matrix (#11511)

2021-02-01
* Stop sounds when suspended (#11553)
* Address wake from sleep instability (#11450)
* keymap_fr_ch: undef `CH_H` (#11537)
* Lighting Layers should be disabled when suspended (#11442)
* Add support for shared EP on V-USB boards (#11103)
* arm_atsam: temporarily lower raw HID endpoint/report size (#11554)
* Adafruit BLE cleanups (#11556)
* allow customizing decrease delay of rgb heatmap (#11322)
* Add BGR byte order for WS2812 drivers (#11562)
* Improve the compile and flash subcommands (#11334)
* Generate version.h when compiling json files (#11581)
* Add syscall fallbacks to ChibiOS builds (#11573)
* Fixup declaration for _kill, add other missing syscalls, populate errno. (#11608)
* Fix wrong key when "Music Map" is used with MAJOR_MODE. (#11234)
* Add stm32-dfu and apm32-dfu to bootloader.mk (#11019)
* Fix QMK_BUILDDATE (#11641)
* add get_matrix_scan_rate() to tmk_core/common/keyboard.c (#11489)
* Add rgblight_reload_from_eeprom() (#11411)
* quantum.c send char cleanups (#11743)
* CLI: Fix json flashing (#11765)


# Firmware 19

## 2020-10-28
* Ad Estonian Keymap (qmk#8527)

## 2020-09-30
* Add Kiibohd bootloader type to bootloader.mk (#9908)
* MSYS2: install packages for dfu-programmer, dfu-util, teensy-loader-cli (#10007)
* Issue 9942: Add LSA, RSA, RCS, LSA_T, RSA_T, and RCS_T (#9943)
* MSYS2: install packages for AVR toolchain (#10078)
* Compiler warning when using WS2812 (#9955)
* Add noeeprom speed function for RGBLIGHT (#9706)
* Fix ChibiOS backlight not turning off on suspend (#10114)
* Remove iWRAP protocol (#9284)
* Initial work for consolidation of ChibiOS platform files (#8327)
* Various tidyups for USB descriptor code (#9005)
* Convert `CONSUMER2BLUEFRUIT()` and `CONSUMER2RN42()` macros to static inline functions (#9055)
* Additional cleanups for V-USB code (#9310)
* Remove inclusion of adafruit_ble.h from ssd1306.c (#9355)
* Don't compile outputselect.c if Bluetooth is disabled (#9356)
* Change analogRead calls to analogReadPin (#9023)
* Add support for DMAMUX-capable MCU configuration with WS2812 PWM driver. (#9471)
* F303/Proton-C migration. (#9315)
* Fix the mousekey scrolling (#9174) 
* Add dual-bank STM32 bootloader support, given GPIO toggle on BOOT0 to charge RC circuit. (#8778)
* Bigger combo index (#9318)
* Re-fix the STM32 dual-bank bootloader stuff. (#9738)
* Disable NKRO on V-USB controllers (#9054)
* Update features to use Custom Tapping Term when appropriate (#6259)
* Hid joystick interface (#4226)
* Tweak the Christmas animation effect to be less harsh on the eyes (#7648)
* Initialize Layer State on startup (#8318)
* Add support for hsv->rgb conversion without using CIE curve. (#9856)
* Noeeprom functions for rgb_matrix (#9487)
* Fix joystick compile issues (#9949)
* Fix Czech keycodes (#9987)
* Add `st-flash` flash target (#9964)
* Add ability to dump all makefile variables for the specified target. (#8256)
* #define AUTO_SHIFT_SETUP (#8441)
* ARM backlight - timer implementation (#8291)
* Remove f072 backlight warning (#10040)
* Remove unused CORTEX_VTOR_INIT (#10053)
* Update vusb to match 3rd endpoint. (#9020)
* More Bluetooth refactoring (#9905)
* Better handle LTO_ENABLE (#9832)
* Add a method to read the OLED display buffer from user space (#8777)
* Kiibohd bootloader, take 2 (#10129)
* Define STM32_DMA_REQUIRED when using DMA-based WS2812 driver on STM32. (#10127)
* Fix DMA stream ID calculation in ws2812_pwm (#10008)
* Remove support for Adafruit EZ-Key (#10103)
* K-Type refactor (#9864)
* Allow joysticks to be used without analog pins (#10169)
* format code according to conventions [skip ci]
* Fixed Spanish keymap extra ES_DIAE symbol (#10211)
* Update ISSI3741 (#9912)
* quantum/debounce: rename debouncing algorithms (#9564)
* Use the force when flashing with dfu-programmer (#10070)
* [fix] dfu-programmer <0.7 doesn't support --force flag (#10292)
* [Core] DYNAMIC_KEYMAP_EEPROM_MAX_ADDR check (#10315)
* Output an error message if LINK_TIME_OPTIMIZATION_ENABLE is set but LTO_ENABLE is not (#10217)
* Convert ErgoDox EZ to Matrix Lite (qmk#10189)
* [Keyboard] Update to ZSA Boards (qmk#10119)


## 2020-10-13
* Fix issues with suspend code for ZSA split boards (qmk#10640)
  * aka fix issues with keyboard sleep (#316)

## Hotfixes
* Added mac variant of portuguese keymap (#326) 
* feat: adds portuguese OSX contributions
* feat: adds NO_AUTO_SHIFT_TAB define (#327)
* [Keyboard] Disable Console on Planck EZ and Moonlander 


# Firmware 18

## 02-14-2020
* Run clang-format manually to fix recently changed files (#7934)
* Add VIA support for QMK backlight, QMK RGBLight #7911
* Align VUSB HID descriptors with LUFA/ChibiOS (#7675)
* Align ATSAM HID descriptors with LUFA/ChibiOS (#7651)
* Remove entries for Minidox eep files from gitignore (#8077)
* CLI: add support for list_keymaps (#6978)
* Convert f072 backlight build error to message (#8177)
* Fix os detection in OSX python 3.8 (#8187)
* Use pathlib everywhere we can (#7872)
* dynamic keymap sanity check (#8181)
* Made windows driver installation accept y as All to allow CI (#8189)
* Allow 30us matrix delay to be keyboard/user overridable (#8216)
* Add Arm Teensys to mcu_selection.mk (#8026)
* uart.c fix from TMK (#7628)
* Fix QWIIC OLED for AVR (#7769) 
* Update main.c (#8198)
* New functionality for cformat (qmk#7893)
* Improvements to extrakey HID descriptors (qmk#8156)
* Split - Avoid race condition during matrix_init_quantum (qmk#8235)
* New feature: PERMISSIVE_HOLD_PER_KEY (qmk#7994)
* Unconditionally enable ChibiOS syscalls (qmk#8268) 
* Feb 2020 Breaking Changes (qmk#8064)

## 05-22-2020
* Use nano specs (#8270)
* Allow for ChibiOS 20.x (master), as well as enabling ChibiOS-Contrib HAL (qmk#8272)
* Track master branches for lib/chibios, lib/chibios-contrib, lib/ugfx. (qmk#8273)
* PWM DMA based RGB Underglow for STM32 (#7928)
* Clean up includes for glcdfont headers (#7745)
* Remove duplicate BRTG case (#8277)
* Fix recent clang-format breaking quantum.c (#8282)
* Short term fix for conflicting types for 'tfp_printf' (#8157)
* Prune out pure software pwm && custom driver && remove wrapping BACKLIGHT_PIN (#8041)
* Add f401 and f411 blackpill examples (#7930)
* Refactor more backlight to a common location (#8292)
* Fix typo in uart.c backport and add 32A "support" (#8219)
* Fix up Arm builds with nix-shell. (#8312)
* Buffer based OLED panning, write byte to buffer at arbitrary index (#8055)
* Remove unused LED_BREATHING_TABLE (#8332)
* Backlight - Carve out a better location for private driver functionality (#8329)
* Add gcc version detection to qmk doctor (#8338)
* Refactor rgblight_reconfig.h (#7773)
* Fix layer debug calls (#8370)
* Feature: RGBLight layers (#7768)
* Rename qmk json-keymap to qmk json2c (#8372)
* Add ADC support for STM32F3 and STM32F0 devices (#7681)
* Add support for STM32L0/L1 onboard EEPROM. (#8002)
* use qmk.path.normpath to locate the output file. (#8401)
* Decouple mouse cursor and mouse wheel in accelerated mode (#6685)
* Fix pressing two keys with the same keycode but different modifiers (#2710)
* Add decorators for determining keyboard and keymap based on current directory (#8191)
* Remove pro_micro.h (#8374)
* Adding OLED scroll setup functions (#8386)
* msys2_install.sh: wrap requirements.txt in quotes (#8424)
* Remove unnecessary import of rgblight.h in tmk_core/protocol/*/*.c (#8432)
* ARM - ADC cleanup (#8385)
* Remove qmk archive generation (#8462)
* CLI: Hide json-keymap subcommand, as it's been deprecated.
* Remove ACT_COMMAND (#8487)
* Tidy up report.h (#8486)
* Fix formatting for report.h (#8512)
* Add support for Bootmagic lite when using SPLIT_HAND_PIN (#8347)
* Remove BOOTLOADER_SIZE stuff from template (#8516)
* Align some ChibiOS build logic (#8461)
* Add Word Per Minute calculation feature (#8054)
* Variable combo (#8120)
* Add Post Processing to process_record (#4892)
* Add RawHID support to ATSAM (Massdrop boards) (#8530)
* V-USB: Use manufacturer and product strings from config.h (#7797)
* Enable SLEEP_LED on ATmega32A (#8531)
* V-USB: Use structs for USB descriptors (#8572)
* fixed problem with implicit declaration in quantum/rgblight.c (#8406)
* CLI: More MSYS2 fixes (#8577)
* add hid_raw feature to VUSB (#8380)
* Added USSR anthem. (#8588)
* Rename UC_OSX (and related constants) to UC_MAC (#8589)
* Migrate :program logic to :flash (#8631)
* Miscellaneous cleanups (#8639)
* Updated V-USB template to allow usbFunctionWriteOut (#8634)
* Strip out features to allow minimum firmware sizes (#8645)
* Fix `pgm_read_ptr()` define for ARM (#8658)
* Fix AVR ws2812 when ADDRESS_BASE is non zero (#8646)
* Initial support for ATtiny85 (#8632)
* Fixes #8541 by getting version from -dumpversion then --version as fallback
* Use version_arg in ESSENTIAL_BINARIES dict
* Fix saving output from avrdude and dfu-programmer
* minor tweaks
* V-USB remote wakeup (#7627)
* Doctor: Add avrdude/dfu-util/dfu-programmer version printing (#8678)
* V-USB: Remove some stuff from usbconfig.h that should not be configur…
* Correctly handle json keymaps with ANY()
* spi_master for AVR (#8299)
* Use milc for config check, requirements fixes
* Fix compile issues related to NO_ACTION_MACRO/FUNCTION and LTO_ENABLE (#8663)
* Add PS2_MOUSE_ROTATE to compensate for device orientation (#8650)
* Various fixes to how timer differences are calculated (#8585)
* quantum/debounce: Added sym_pk debounce algorithm (#8587)
* Upgrade gcc version/tweak package installs in Gentoo installation (#8757)
* Fix bug with layer caching in get_event_keycode (#8693)
* Add *OPT aliases for *ALT keycodes and macros (#8714)
* Bugfix for quantum/dip_switch.c (#8731)
* Add support for hardware and board initialisation overrides. (#8330)
* Fix AVR SPI parameter configuration, remove timeouts due to sync protocol. (#8775)
* CLI: Invoke gmake on FreeBSD when using `qmk compile`.
* CLI: Use `shutil.which` to detect gmake, instead of OS check.
* Miscellaneous stuff: remove clang-complete and autocomplete.sh, fix some rules.mk comments (#8784)
* MILC: Fix setting config values for store_true and store_false (#8813)
* Remove old setup scripts (#8811)
* Remove Atmel FLIP from install scripts and documentation (#8822)
* Load keymap-level rules.mk when compiling keymap.json (#8841)
* Move everything to Python 3.6 (#8835)
* kle2json: fix invocation error
* kle2info: trim down x and y output
* Allow some usbconfig.h overrides at the keyboard level (#8647)
* Add SPI master for ChibiOS/ARM. (#8779)
* Convert clipping variables in rgblight.c to a structure (#7720)
* add 'togglePin' convenience function (#8734)
* QMK-ify some GPIO macros (#8315)
* Provide a mechanism for split keyboards to process key press on both halves (#9001)
* Add some usages needed for ChromeOS hosts (#8996)
* Initial vusb console support (#8559)
* Remove Bluefruit protocol (#9008)
* Fix bug in UC_RMOD, add shift and audio support for UC_MOD/UC_RMOD(#8674
* Add ability to blink lighting layer for a specified duration (#8760)
* New RGB Lighting effect: Twinkle (#8887)
* Improve security of avrdude by eliminating the use of well-known names
* Fix off by one error with oled_write_raw_P (#9045)
* Optimization for scanning less layers. (#8311)
* Allow expanding from 8 to 32 RGB Lighting Layers (#8941)
* One shot support for swap hands (#8590)
* V-USB Interface reorder (#9090)
* avoid 'Entering|Leaving directory' messages (#9061)
* CLI: Tune doctor's udev rule checking to match #8750
* Adding unit tests for list-keymaps command (#7711)
* Add query functions for RGB Light and RGB Matrix (#8960)
* Add SPI 25xx EEPROM support. (#8780)
* Reorder logic within common_features.mk (#8517)
* Streamline the macos install process
* Disable Mousekey Command interface when Constant speed is enabled (#7017)
* MSYS2 install: bodge out avrdude package installation for USBaspLoader
* CLI: Improve experience when running `qmk setup` on FreeBSD. (#8798)
* Fix ChibiOS FPU build logic (#9132)
* Fix submodule check (#9155)
* Allow for overriding RAW endpoint usage page and ID. (#8834)
* Use LUFA funcs for split_util (#8594)
* Slight speed increases for matrix scanning (#9150)
* ARM split - Add uart half duplex transport support (#7987)
* Initial arm serial partially based on old lets split code (#7072)
* Remove broken example from Makefile (#9159)
* CLI: Rework submodule checking (#9162)
* Fix build. (#9163)


## 08-08-2020
* Fix capitalisation of "GitHub" (#9184)
* CLI: fix `json2c` subcommand and add/fix tests (#9206)
* [CLI] Add a subcommand for getting information about a keyboard (#8666)
* Fix compiling json files (#9210)
* Fix the path for generated keymaps (#9213)
* ISSI driver compile error fix (#9169)
* Fix running qmk info without any arguments (#9218)
* 2020 May 30 Breaking Changes Update (#9215)
* Fix build when using IGNORE_MOD_TAP_INTERRUPT_PER_KEY. (#9258)
* Option to allow lighting layers when RGB Lighting is off (#9051)
* Fix layer mask size for RGBLIGHT_LAYER_BLINK (#9260)
* Void Linux: Switch to cross-arm-none-eabi toolchain (#9228)
* Move dip switch init to back of the init process (#9233)
* Move encoder_read to common location (#9003)
* BE_J should map to KC_J (#9243)
* adds support for the atmega328 (#9043)
* Fix one shot swaphands compiler error when NO_ACTION_ONESHOT is defined (#9296)
* CLI: Add ATmega328 and ATtiny85 to supported CPUs (#9371)
* Standardize how unicode is processed (fixes #8768) (#8770)
* Fix for One Shot Layer not being cleaned up after some actions (#8832)
* Parse version better in `qmk doctor` GCC version checks (#9324)
* STM32 WS2812 Open Drain Configuration (#9414)
* Fix incorrect delay when setting WS2812 (and similar) leds (#9302)
* Support IS31FL3741 and IS31FL3741A. (#9201)
* update shell.nix (#8910)
* Change `led` variable in rgb_matrix_drivers to avoid conflicts (#9412)
* qmk cformat` (#9500)
* Fixing MIDI for ARM without NKRO enabled (#9466)
* Improve keycode handling for RGB (#7677)
* Send_String: Add Hebrew keymap aliases (#9383)
* Send_String: feat: add dvorak-fr as extra keymap (#9512)
* Fix sharing of mouse button state from mousekeys to ps2_mouse (#9124)
* Make sendstring respect `TAP_CODE_DELAY` (#9623)
* Add movement hook to ps2_mouse (#8805)
* Add missing dependency for Void Linux to util/linux-install.sh (#9637)
* add SPLIT_HAND_MATRIX_GRID support (#8685)
* add DIP_SWITCH_MATRIX_GRID support (#8772)
* Fix typo in freebsd_install.sh (#9655)
* [Driver] bugfix reset the scaling register flag to FALSE (#9507)
* Allow for building layouts from keymap.json files.
* Add TAP_CODE_DELAY to Mod-Tap (#9422)
* Allowing Pressing the Start Buttons Again to Stop Dynamic Macro Recording (#9446)
* shell.nix improvements, and fix problems on Darwin (#9551)
* Refactor ARM backlight (#7959)
* Fix RGB Matrix using RGBW WS2812 LEDs (#9705)
* Update new keyboard templates (#9636)
* OLED driver function to set pixels (#9713)
* Fixed CA_DOTA key code (#9722)
* Allow for user song list (#9281)
* Redefine IS_LAYER_ON/OFF() as aliases for existing layer functions (#6352)
* MSYS2: Switch to bootloadHID package and bring back avrdude package (#9736)
* Enable OLED support for Teensy 3.2/LC (#7591)
* Fix RGB_DISABLE_TIMEOUT overflow warning (#9866) (#9874)
* Add Indicator flag for RGB Matrix (#9933)
* [Bug] Fix Swap Hands bug introduced by OSH (#9968)

## 08-12-2020
* Set defaults for Mousekey Wheel movement (#303)


# Send String
* Send String Improvements
  * Add Turkish keymap aliases and sendstring LUT (qmk#7676)
  * Add Danish keymap and sendstring LUT (qmk#8218)
  * Add mouse support to SEND_STRING (qmk#8223)
  * A proper `send_string()` for the Unicode feature (qmk#8155)
  * `send_unicode_string()`: Add support for code points > 0xFFFF (qmk#8236)
  * Add support for delays in send_string. (qmk#8244)
  * Reduce PROGMEM usage for sendstring LUT (qmk#8109)
  * Update Hungarian keymap and add sendstring LUT (qmk#8220)
  * Update Norwegian keymap and add sendstring LUT (qmk#8300)
  * Update Dvorak, Colemak and Workman keycode aliases (qmk#8217)
  * Update Spanish keymap and sendstring LUT (qmk#8364)
  * Update Swedish keymap and add sendstring LUT (qmk#8365)
  * Add Portuguese keymap and sendstring lookup tables (qmk#8390)
  * Update Plover keymap (qmk#8405)
  * Update Norman keymap and sendstring LUT (qmk#8404)
  * Update Slovenian keymap and add sendstring LUT (qmk#8350)
  * Update Belgian keymap and sendstring LUT (qmk#8349)
  * Update Brazilian keymap and add sendstring LUT (qmk#8435)
  * Update French keymap and sendstring LUT (qmk#8436)
  * Update German keymap and sendstring LUT (qmk#8437)
  * Update Italian keymap and add sendstring LUT (qmk#8438)
  * Update UK keymap and sendstring LUT (qmk#8458)
  * Update Programmer Dvorak keymap and add sendstring LUT (qmk#8456)
  * Fix missing deprecated keycodes for keymap_swedish (qmk#848)
  * Update JIS keymap and sendstring LUT (#8457)
  * Add Finnish keymap and sendstring LUT (qmk#8495)
  * Add Icelandic keymap and sendstring LUT (qmk#8494)
  * Add US International keymap (qmk#8493)
  * Add Czech keymap (qmk#8526)
  * Add Irish keymap (qmk#8528)
  * Add Croatian keymap (#8525)
  * Add Estonian keymap (#8527)
  * Fix IT_APOS backward compatibility define in keymap_italian.h (#8565)
  * Add Latvian keymap and sendstring LUT (#8563)
Add Lithuanian keymap and sendstring LUT (#8562)
Add Serbian keymaps and sendstring LUT (#8560)
Add Slovak keymap and sendstring LUT (#8561)
Add Russian keymap
Add Korean keymap (#8635)
Add Polish keymap (#8637)
Add Greek keymap (#8636)
Update Italian macOS keymaps and add sendstring LUTs
Small corrections to Belgian, Serbian and Slovenian keymaps
Update BÉPO keymap and sendstring LUT
Added Workman ZXCVM variation (#8686)
Update Swiss French/German keymaps and add sendstring LUTs (#8689)
Update French and German macOS keymaps and add sendstring LUTs (#8700)
Add dvorak's spanish variant to quantum/keymap_extras (#8732)
Add Romanian keymap and sendstring LUT (#8852)


# Firmware 17 

## 02-04-2020
* Matrix Lite
  * Move some common matrix code to a common location (#7699) 
  * Migrate more custom matrix 'lite' code to core (#7863)
  * Fix CUSTOM_MATRIX lite matrix_scan return code (#7908)

## 02-11-2020
* RGB matrix effect - left-right gradient (#7742)
* Per Key Implementation
  * Add per-key IGNORE_MOD_TAP_INTERRUPT feature (#7838)
  * Cleanup check for PERMISSIVE_HOLD (qmk#7861)
  * Implement and document TAPPING_FORCE_HOLD_PER_KEY (qmk#7859)
* CLI Improvements
  * CLI: Rework ModemManager check and add udev check 
  * MILC: Fix/complete attribute heritance
  * Fix commandline arg merging, small improvements
  * Fix attribute heritance for long commands. 
  * Align cformat rules with current CI implementation (#7936)
  * Beef up how `qmk doctor` works. (#7375)
  * Qmk doctor os check to support newer msys2/w10 installations (#8031) 
  * Improve the functionality of qmk.questions (#8020)
  * Add QMK Compile Context Sensitivity (#6884)
  * CI: Add workflow for CLI testing (#7357)
  * Update the flash cli command to use the user config (#8125)
  * use replace() over rename() to have cross-platform overwriting (#8148)
* Fixes to ChibiOS endpoint code
  * Fix KEYBOARD_SHARED_EP on ChibiOS (#7860)
  * Fix lock LEDs for ChibiOS when using shared endpoints (#7877)
  * Fix printf buffer overflow when cols>16 (#7998)
  * Fix unaligned access with LTO (#7801)
  * format code according to conventions [skip ci]
* Relocate common backlight functionally (#7273)
* chibios/usb_main: re-check USB status in send_keyboard after sleeping the thread (#7784)
* Add ws2812 driver type define (#7888)
* Remove `KEYMAP_SECTION_ENABLE` (#7882)
* Configuration values for starting HSV and speed (#7740)
* Move rgblight and backlight task to common location (#7733)
* Enforce definition of `DIODE_DIRECTION` for non-custom matrix boards (#7915)
* Un-clang-format usb_descriptor.h (#7216)
* Add central location for ChibiOS defines (#7542)
* Remove tmk_core gitignore and gitmodules (#7939)
* VIA Configurator Refactor (#7268) 
* Fix edge case with Steno and Virtual Serial (#7921)
* Add additional fixes to EEPROM driver selection (#7274)
* Ensure setPinInput actually sets input high-Z (#6237)
* Fix boards which were overriding backlight without setting custom (#7970)
* Create central board for bluepill
* Split Code Changes
  * Update split serial code to use driver pattern (qmk#7990)
  * Remove compilation of i2c for arm split
* Ensure setPinInput actually sets input high-Z (#6237) 
* Update linux installation script (#7897)
* Improve VIRTSER performance (#7528)
* Fix misunderstanding of CPPFLAGS and CXXFLAGS
* Add thread safety around i2c_master for ChibiOS/ARM
* Fix timer_elapsed() overflow issue  ChibiOS boards (#7595)
* Update dirty submodule make message (#8065)
* Dedupe extrakey report struct and send functions in V-USB & LUFA (#7993)
* Relocate grave keycode processing (#8082)
* Reduce SPLIT_USB_TIMEOUT by 500ms (#7637)
* Use function for KEYCODE2xxx routines instead of macro (#8101)
* Remove PJRC USB stack
* Compile error if ONESHOT_TIMEOUT defined but oneshot disabled (#8100)

# Firmware 16

## 11-04-2019
* Preliminary Split ARM Stuff (qmk 6543, 6545, 6424, 7053)
  * Disable usb on slave half to resolve random 'lockup' (#7649)
* ARM - Initial backlight support (qmk#6487)
* rgblight_task logic fixes (qmk#7214)
* Correct ARM STM32 I2C frequency. (qmk#7080)
* Template Updates (qmk#7221)
* Adds raw write function to the OLED driver (qmk#7237)
  * Add backwards compatibility for oled_write_raw_P on ARM

## 11-17-2019
* [Core] Add short form LTO_ENABLE (qmk#7259)
* Fixes #7256: USB descriptor to identify correctly as MIDI device. (qmk#7258)
* [Core] Convert Dynamic Macro to a Core Feature (qmk#5948)
* Set `git submodule update` depth to 50 (qmk#7269)
* New and improved lock LED callbacks (qmk#7215)
* ARM RGB
  * ARM - ws2812 bitbang (qmk#7173)
  * Support RGBLIGHT_SLEEP when ChibiOS boards suspend (qmk#7280)
  * Remove force of debug on within rgblight - causes lockups waiting for hid_listen (qmk#7330)
  * Unify RGB and RGBW commands (qmk#7297)
  * Move Ergodox EZ RGB Light code to custom driver (qmk#7309)
  * SPI DMA based RGB Underglow for STM32 (#7674)
* Fix LAYER_STATE_8BIT compile issues (qmk#7304)
* Fix chibios when mouse and nkro disabled (qmk#7312)
* Add support for newer versions of clang-format, if installed (qmk#7346)
* QMK CLI Improvements
  * When checking program returncodes treat both 0 and 1 as installed
  * Add cli convert subcommand, from raw KLE to JSON (qmk#6898)
  * Improve a number of things about how MILC operates (#7344)
  * Add flake8 to our test suite and fix all errors (#7379)
  * MILC: Add support for hidden subcommands (#7034)
  * Add pep8-naming to our python linting (#7459)
* Update Installation Scripts
  * Update ARM GCC on macOS to 8.3 (qmk#7318)
  * Improve and streamline MSYS2 installation (#7232)
  * Install bootloadHid as part of qmk_install (qmk#7463)
  * Fix install for Linux Ubuntu (#7520)
* Fix shell.nix by pinning nixpkgs (qmk#6213)
* VUSB Fixes
  * Add support for configurable polling interval and power usage o… (qmk#7336)
  * Set device version from config.h for V-USB boards (#7316)
* [Core] Cleanup rules.mk for F303 keyboards (qmk#7306)
* Fix the RGB_MATRIX_RAINBOW_PINWHEELS animation (qmk#7365)
* Improvements to Solenoid feature (#7369)

## 12-09-2019

* SEND_STRING Improvements
  * Add 4-character aliases for sendstring keycodes (#7409)
  * Send string keycode tweaks (#7471)
* Remove CR when computing BOOTLOADER_SIZE. (#7453)
* IS31FL3733 Dirty page fix (#7079)
* Keycode Cleanup
  * clean up quantum.c (#7485)
  * Compile out some keycode processing when features are disabled (#7506)
  * Add shift-to-invert to remaining directional RGB_* keycode pairs (#7484)
  * Relocate magic keycode processing (qmk#7512)
  * Fix breathing toggle when rgb is disabled (#7550)
  * Add short aliases for Magic keycodes (#7541)
  * Fix FORCE_NKRO handling (#7601)

## 01/02/2020
* Use `clock_prescale_set()` from avr-libc (#7540)
* Remove mbed files (#7605)
* fixed I2C driver support for stm32f4 (#7526)
* core: Fix build config in protocol.mk (#7620)
* Fix ChibiOS USB config for chips which support OTGv1 (#7564)
* remove SERIAL_SOFT_DEBUG macro (#7625)
* core: Fix variable init and header include (#7626)
* [Core] Optimize matrix processing (#7621)
* Add rules.mk defaults for f103,f072,f042 (#7704)


# Firmware v15

## 12-06-2019
* WebUSB support (zsa#222)

## 11-04-2019
* Refactor ps2avrgb i2c ws2812 to core (qmk#7183)
* Reduce duplication for ARM/AVR ws2812 RGB Matrix Driver (qmk#7180)
* Fix held key getting stuck when NKRO is toggled (qmk#6750)
* Add python-pip as package dependency for archlinux (qmk#7041)
* Move tmk_core/common/backlight to quantum/backlight (qmk#6710)
* Fix bug in `do_code16()` (qmk#6935)
* Fix small hiccup in snake animation (qmk#6858)

## 11-03-2019
* Added uart config for using rn42 with at90usb1286 (qmk#6582)
* Add binary support to tinyprintf (qmk#7024)
* Port DEBUG_MATRIX_SCAN_RATE to core (qmk#7029)
* fix CONVERT_TO_PROTON_C_RXLED pins (qmk#7007)
* Reorder Raw HID interface to match what the USB spec expects (qmk#6801)
* Warp util.h functions in `extern "C"` (qmk#6762)
* Fix quantum keymapsextra italian (qmk#6779)
* Port drivers.txt changes from the Toolbox (qmk#6786)
* add python3 to shell.nix (qmk#6774)
* Correct casing for DS_Store in .gitignore (qmk#6787)
* Add support for Void Linux systems to the qmk_install.sh script (qmk#5526)
* Add support for 328P hardware backlight on B1/B2 (qmk#6776)
* MILC: Use dashes instead of underscores for subcommands
* Fix detection of ModemManager (qmk#7076)
* [CLI] Add `qmk list_keyboards` (qmk#6927)
* Use `keymap` instead of `username` variable for `qmk new_keymap` (qmk#6885)
* Fix qmk doctor `bytes-like object is required` on linux
* Configuration system for CLI (qmk#6708)
* Generalize Tap Dance Layer functions (qmk#6629)
* Fixing wrapping math logic for timer_expired functions (qmk#6746)
* Add list-keymaps make target (qmk#5563)
* DRV2605L Continuous Haptic Feedback Support (qmk#6461)
* Updated split encoders so indexes are based on left hand encoders first (qmk#6382)
* Smoother Linear Light Table (qmk#6764)

# Released
## 09-30-2019
* Increase Ergodox EZ Debounce to 30
* Update Bootloader.mk (qmk#6698)
* Created new_keymap.py, python version of new_keymap.sh (qmk#6066)
* Actually use correct bootloader not found message (qmk#6695)
* Move Bootloader not found message to global variable (qmk#6688)
* Add 328P to mcu_selection.mk (qmk#6682)
* Adafruit BLE: set SPI2X bit only when F_CTU is 8MHz (qmk#6671)
* Banish some more magic number (qmk#6662)
* Update docker_build.sh: indentation fix, error echo function (qmk#6659)
* Make USB polling rate configurable with a define (qmk#6668)
* Add 16U2, 16U2, and USB646 to mcu_selection.mk (qmk#6566)
* Fix battery level code in adafruit_ble.cpp (qmk#6648)
* Add Dip Switch as a core feature (qmk#6140)
* Add `dfu-grogrammer` to `pacman -S` (qmk#6619)
* Fix msys2 not installing any packages because it can't find clang (qmk#6655)
* readability enhancements
* Add support for passing files at the command line
* CLI command to format C code
* Remove prescaler define from avr i2c as it was impossible to use (qmk#6617)
* Fix Redefinition of OLED_TIMEOUT (qmk#6628)
* Update submodule check to include LUFA (qmk#6661)
* Fix the LUFA lib to use a submodule instead of just files (qmk#6245)
* Enforce clang-format (qmk#6292)
* LUFA USB Descriptor Cleanup (qmk#4871)

## 08-26-2019
* Add an alternative method for keyboard discovery to speed up build (qmk#6073)
* Add support for different encoder pinout for right half of split keyboard (qmk#6521)
* Remove backslashes from template keymap (qmk#6548)
* Add ATmega32U2 to mcu_selection.mk (qmk#6561)
* Add a universal flash command for cli (qmk#6224)
* Added keycodes for swapping and unswapping the Control and OS keys (qmk#6110)
* Fixup Bootmagic code (qmk#6386)
* AVR GPIO macro defines more readable (qmk#5937)
* Relocate pca9555 driver to core (qmk#6563)
* Align flashing behaviour of dfu-util (qmk#6578)
* Add 'bootloadHID' flash target (qmk#5587)
* Refactor `qmk compile-json` to `qmk compile` (qmk#6592)
* Added OLED Display autoscroll during periods of OLED data inactivity (qmk#6546)
* Fix Typo in :flash target for missing bootloader (qmk#6615)

## 08-14-2019
* Force EEPROM reset on flash (of new versions of firmwarm) (#147)
* Fix EEConfig init timing issue on Planck EZ (#147)
* Fix: Shutdown all LEDs before suspend (#148)
* Set RGB Suspend to default (#149)
* Fix Layer-Tap on some ARM boards (qmk#6143)

## 08-08-2019
* Fix RGB Matrix Cycle Left-Right Animation (qmk#6421)
* Fix MATRIX_X_PINS_RIGHT ARM compilation (qmk#6395)
* Add support for TAP_CODE_DELAY to Hold-Tap keys (#5400)
* Small fix to allow board to override split keyboard master check
* Change xprintf() calls in rgblight.c to dprintf() (#6363)
* (OLED) Added support for CR (qmk#6399) 
* Removed print call to resolve #6364 (qmk#6413)
* [Split] Add config option for DIRECT_PINS_RIGHT (qmk#6479)
* Fix qmk_install.sh on Windows dropping to command prompt (qmk#6488)
* MIDI: Fix basic noteon: send correct velocity (qmk#6476)
* Use the older `universal_newlines` name instead of `text` (qmk#6506)
* Improve backlight PWM pin support (qmk#6202) 
* Use the older name instead of (qmk#6506)
* Rename QK_TMK(_MAX) to QK_BASIC (qmk#6509)
* Extend allowed range of tappable keycodes to include modifiers (qmk#5809)
* Add some defaults for ATmega32A to mcu_selection.mk (qmk#6253) 
* Mask off TD() parameter properly (#6143)

## 07-21-2019
* Fix: align planck ez default tapping toggle with ergodox

## 07-18-2019
* Update Docker Util Script and Travis to use new base container
* QMK CLI and JSON Keymap support (qmk#6176)
* Fix compiling json files (qmk#6340)
* USBaspLoader bootloader option addition (qmk#6304)
* add `objs-size` target to tmk_core/avr.mk (qmk#5490)
* Add user-overridable callback for cancelling UCIS input (qmk#5564)
* Remove Lock LED Example from quantum.c (qmk#5636)
* Sendstring LUT improvements (qmk#5727)
* Skip unsupported firmware check message in silent mode (qmk#5765)
* Add sendstring LUTs for French keymaps (qmk#5830)
* Add out of bound check for Leader Key Sequence array (qmk#5840)
* shell.nex: downgrade gcc-arm-embedded (qmk#5913)
* Adding rgb matrix speed into eeprom storage (qmk#5965)
* Storing Backlight breathing state in EEPROM (qmk#6105)
* Configure Vagrant to use qmk_base_container (qmk#6194)
* Make Caps Lock delay more reasonable (qmk#6199)
* Expand bootloader target to support most AVR boards (qmk#6255)
* Add ARM I2Cv1 support to i2c_master (qmk#6262)
* Align ARM i2c_readReg with AVR (qmk#6314)
* Allow Combo feature to be enabled/disabled live (qmk#6318)
* Remove the need to specify `NUM_OF_ENCODERS` for the encoder feature (qmk#6328)
## 07-16-2019
* Chore: align mod-tap and mouse keys times with the ergodox ez
## 07-15-2019
* Display Firmware size percentage (qmk#6307)
* Fixing effects to respect user SAT and VAL levels (qmk#6275)
* Switching rgb_config_t to use HSV struct (qmk#5033)
## 07-14-2019
* Add GPLv3 Headers to AVR I2C files
## 07-09-2019
* Removed doubled lines in eager_pk.c
* Use QUANTUM_LIB_SRC for i2c_master.c inclusion (qmk#5617)
* Fix parentheses in macros, and in general clean up quantum.h (qmk#5021)
* Remove additional copyrighted songs 
* Fix unselect_rows() in quantum/matrix.c
* Fix linux_install.sh script for OpenSuse v 15.1 (qmk#6251)
* Add makefile rules to .editorconfig
* Fix chibios so the dfu-suffix is only applied once. (qmk#6270)
* Add copyright year placeholders to new keyboard script (qmk#6280)
## 06-26-2019
* Fix br abnt2 keymap compilation error
## 06-23-2019
* Properly enable RGB Matrix Sleep functionality
* Planck EZ layout macro Refactor
* Add fix for compilation error when I2C and encoder were both enabled for Split Keyboards
## 06-21-2019
* Fix swedish $ sign definition
## 06-14-2019
* Fixing OLED Driver for 128x64 displays (qmk#6085)
* Add SH1106 OLED screen support (qmk#5787)
* Copy AVR Teensy Loader flashing logic to ARM (qmk#6016)
* Change avr-gcc@7 for MacOS installation script to v8
## 06-05-2019
* Fix Eager Per Key and Eager Per Row debouncing stuck keys
* Add additional pins for Teensy 3.x and LC
* Parameterize STM32 I2C pin modes and timing parameters. (qmk#5671)
* Fix compiler error for ATSAM based keyboards
* Move RGB typedef's into a unified location
* upgrade gcc-arm-none-eabi from the default 5.4.1 to 6.3.1 due to ARM runtine issues
## 06-03-2019
* Overhaul of AutoShift feature (qmk#6067)
## 05-29-2019
* Fix TO() and DF() calling layer_state_set_[kb,user] twice (qmk#6003)
* Fixing matrix_scan so it properly returns changed status
* Add belgian layour for sendstring (qmk#6008)
## 05-26-2019
* Update templates to use proper debounce define
* Add Solus support for Linux install script
## 05-16-2019
* Add RGB Light Effect Range functionality
## 05-06-2019
* More readable fix of Mousekeys issue
* Changes to Split Common and OLED code
## 05-10-2019
* Split Common i2c Backlight fix
## 05-17-2019
* Add configurable delay to Audio Clicky feature
* Make delay for Capslock in Hold-Tap functions configurable
## 05-05-2019
* New keycode macro (XP) for shifted character pairs using UNICODEMAP, and bugfixes/improvements
* Add LINK_TIME_OPTIMIZATION_ENABLE to enable LTO and disable problematic features that cause LTO to fail
* Fix issue with Space Cadet
## 04-24-2019
* fix LIB_SRC and QUANTUM_LIB_SRC for ARM
* Add RGB Split fixes and RGB Names
## 04-22-2019
* Init RGB Matrix EEPROM when EEPROM range is defined
* Make sure NOBITS is set on reset_key
* Improve Mousekey constant speed mode
* Add new reactive modes (wide, cross, nexus) for RGB Matrix
* OLED Driver Features
* Add Split RGB support
## 04-18-2019
* Fix Eager Per Row Debouncing bug
## 04-16-2019
* Fix logic for Combo feature (qmk#5610)
* Fix info.json for Ergodox EZ
* Add support for WS2812 based RGB Matrix
## 04-12-2019
* Add AltGr/RALT support to Send String (qmk#4046)
* Port DIRECT_PINS from split_common/matrix.c to matrix.c (qmk#5091)
* Enhancement for Eager debouncing (and Ergodox EZ host sleep fix) (qmk#5621)







