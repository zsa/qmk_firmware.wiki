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







