# QMK Development Notes

References:

* [Tap-Hold Configuration Options](https://docs.qmk.fm/tap_hold)
* [A guide to home row mods](https://precondition.github.io/home-row-mods)

## Configuring

* Default LED mode?
* Bake user-defined macros into the firmware.
* Write an app to calibrate `TAPPING_TERM`.

```
// config.h

#define TAPPING_TERM 200
#define HOLD_ON_OTHER_KEY_PRESS_PER_KEY
```

```
# rules.mk

DYNAMIC_TAPPING_TERM_ENABLE = yes
```

## Building

Installing tools on Mac was tricky.
It is easier to build in a Docker container.
You will get a `.bin` file as a result.

```
$ docker run --rm -it --privileged -v /dev:/dev -w /qmk_firmware -v /Users/sjun/src/qmk_firmware:/qmk_firmware -e ALT_GET_KEYBOARDS=true ghcr.io/qmk/qmk_cli bash

# /usr/bin/python3 -m pip install -r /qmk_firmware/requirements.txt

# make keychron/q3_max/ansi_encoder:via
```

## Flashing

Use the QMK Toolbox, which can be installed by brew.
Check out the output of the `make` command to find the `.bin` file.

Flashing can be done when the keyboard is in the boot loader mode.
To do so, press and hold `ESC` while plugging the cable into the keyboard.
