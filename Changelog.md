# 08-26-2019 (PENDING)
* Add an alternative method for keyboard discovery to speed up build (qmk#6073)
* Add support for different encoder pinout for right half of split keyboard #6521
* Remove backslashes from template keymap #6548
* Add ATmega32U2 to mcu_selection.mk #6561
* Add a universal flash command for cli #6224
* Added keycodes for swapping and unswapping the Control and OS keys (#6110)
* Fixup Bootmagic code (#6386)
* AVR GPIO macro defines more readable (#5937)
* Relocate pca9555 driver to core (#6563)
* Align flashing behaviour of dfu-util (#6578)
* Add 'bootloadHID' flash target (#5587)
* Refactor `qmk compile-json` to `qmk compile` (#6592)
* Added OLED Display autoscroll during periods of OLED data inactivity (#6546)
* Fix Typo in :flash target for missing bootloader (#6615)

# 08-14-2019
* Force EEPROM reset on flash (of new versions of firmwarm) (#147)
* Fix EEConfig init timing issue on Planck EZ (#147)
* Fix: Shutdown all LEDs before suspend (#148)
* Set RGB Suspend to default (#149)
* Fix Layer-Tap on some ARM boards

# 08-08-2019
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



# 07-21-2019
* Fix: align planck ez default tapping toggle with ergodox

# 07-18-2019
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
# 07-16-2019
* Chore: align mod-tap and mouse keys times with the ergodox ez
# 07-15-2019
* Display Firmware size percentage (qmk#6307)
* Fixing effects to respect user SAT and VAL levels (qmk#6275)
* Switching rgb_config_t to use HSV struct (qmk#5033)
# 07-14-2019
* Add GPLv3 Headers to AVR I2C files
# 07-09-2019
* Removed doubled lines in eager_pk.c
* Use QUANTUM_LIB_SRC for i2c_master.c inclusion (qmk#5617)
* Fix parentheses in macros, and in general clean up quantum.h (qmk#5021)
* Remove additional copyrighted songs 
* Fix unselect_rows() in quantum/matrix.c
* Fix linux_install.sh script for OpenSuse v 15.1 (qmk#6251)
* Add makefile rules to .editorconfig
* Fix chibios so the dfu-suffix is only applied once. (qmk#6270)
* Add copyright year placeholders to new keyboard script (qmk#6280)
# 06-26-2019
* Fix br abnt2 keymap compilation error
# 06-23-2019
* Properly enable RGB Matrix Sleep functionality
* Planck EZ layout macro Refactor
* Add fix for compilation error when I2C and encoder were both enabled for Split Keyboards
# 06-21-2019
* Fix swedish $ sign definition
# 06-14-2019
* Fixing OLED Driver for 128x64 displays (qmk#6085)
* Add SH1106 OLED screen support (qmk#5787)
* Copy AVR Teensy Loader flashing logic to ARM (qmk#6016)
* Change avr-gcc@7 for MacOS installation script to v8
# 06-05-2019
* Fix Eager Per Key and Eager Per Row debouncing stuck keys
* Add additional pins for Teensy 3.x and LC
* Parameterize STM32 I2C pin modes and timing parameters. (qmk#5671)
* Fix compiler error for ATSAM based keyboards
* Move RGB typedef's into a unified location
* upgrade gcc-arm-none-eabi from the default 5.4.1 to 6.3.1 due to ARM runtine issues
# 06-03-2019
* Overhaul of AutoShift feature (qmk#6067)
# 05-29-2019
* Fix TO() and DF() calling layer_state_set_[kb,user] twice (qmk#6003)
* Fixing matrix_scan so it properly returns changed status
* Add belgian layour for sendstring (qmk#6008)
# 05-26-2019
* Update templates to use proper debounce define
* Add Solus support for Linux install script
# 05-16-2019
* Add RGB Light Effect Range functionality
# 05-06-2019
* More readable fix of Mousekeys issue
* Changes to Split Common and OLED code
# 05-10-2019
* Split Common i2c Backlight fix
# 05-17-2019
* Add configurable delay to Audio Clicky feature
* Make delay for Capslock in Hold-Tap functions configurable
# 05-05-2019
* New keycode macro (XP) for shifted character pairs using UNICODEMAP, and bugfixes/improvements
* Add LINK_TIME_OPTIMIZATION_ENABLE to enable LTO and disable problematic features that cause LTO to fail
* Fix issue with Space Cadet
# 04-24-2019
* fix LIB_SRC and QUANTUM_LIB_SRC for ARM
* Add RGB Split fixes and RGB Names
# 04-22-2019
* Init RGB Matrix EEPROM when EEPROM range is defined
* Make sure NOBITS is set on reset_key
* Improve Mousekey constant speed mode
* Add new reactive modes (wide, cross, nexus) for RGB Matrix
* OLED Driver Features
* Add Split RGB support
# 04-18-2019
* Fix Eager Per Row Debouncing bug
# 04-16-2019
* Fix logic for Combo feature (qmk#5610)
* Fix info.json for Ergodox EZ
* Add support for WS2812 based RGB Matrix
# 04-12-2019
* Add AltGr/RALT support to Send String (qmk#4046)
* Port DIRECT_PINS from split_common/matrix.c to matrix.c (qmk#5091)
* Enhancement for Eager debouncing (and Ergodox EZ host sleep fix) (qmk#5621)







