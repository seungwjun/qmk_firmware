# QMK Development Notes

```
❯ git remote -v
keychron        git@github.com:Keychron/qmk_firmware.git (fetch)
keychron        git@github.com:Keychron/qmk_firmware.git (push)
nuphy   git@github.com:ryodeushii/qmk-firmware.git (fetch)
nuphy   git@github.com:ryodeushii/qmk-firmware.git (push)
origin  git@github.com:seungwjun/qmk_firmware.git (fetch)
origin  git@github.com:seungwjun/qmk_firmware.git (push)
```

References:

* [Tap-Hold Configuration Options](https://docs.qmk.fm/tap_hold)
* [A guide to home row mods](https://precondition.github.io/home-row-mods)
* [Timerless Home Row Mods](https://github.com/urob/zmk-config#timeless-homerow-mods)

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
$ docker run --rm -it --privileged -v /dev:/dev -w /qmk_firmware -v /Users/sjun/repos/qmk_firmware:/qmk_firmware -e ALT_GET_KEYBOARDS=true ghcr.io/qmk/qmk_cli bash

# /usr/bin/python3 -m pip install -r /qmk_firmware/requirements.txt

# make nuphy/air75v2/ansi:via
```

## Flashing

1. Launch the QMK Toolbox.
   You can install it using `brew`.
2. Open `/Users/sjun/src/qmk_firmware/.build/nuphy_air75v2_ansi_via.bin`.
   You can figure out the path from the output of `make`.
3. Put the keyboard in the boot loader mode.
   You can do it by plugging the USB cable to the keyboard while holding down the ESC key.
4. Press `Flash` in the QMK Toolbox app.

## Post-Flashing

1. Open https://usevia.app/ in a browser.
2. Load a layout.
   You can find the latest layout saved in `~/Documents`.
3. Go to `LIGHTING` and adjust light settings.
