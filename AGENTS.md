# AGENTS.md

## Repository context

Personal fork of [qmk/qmk_firmware](https://github.com/qmk/qmk_firmware) focused on NuPhy keyboards.
Only `keyboards/nuphy/` is populated (air75v2, halo75v2, halo96v2, gem80).
Upstream QMK CI workflows and docs are still present but most are not relevant to this fork.

I have a NuPhy Air75 V2 keyboard.

Remotes:

- `origin` — personal fork (seungwjun)
- `nuphy` — upstream NuPhy fork (ryodeushii)
- `keychron` — Keychron fork (for wireless/bluetooth exploration)

Primary branch: `nuphy-keyboards`.

## Building

Native macOS toolchain setup is unreliable.
Build inside the QMK Docker container:

```sh
docker run --rm -it --privileged -v /dev:/dev \
  -w /qmk_firmware \
  -v /Users/sjun/repos/qmk_firmware:/qmk_firmware \
  -e ALT_GET_KEYBOARDS=true ghcr.io/qmk/qmk_cli bash

# Inside container — first time only:
pip install -r requirements.txt

# Build a single target:
make nuphy/air75v2/ansi:via
```

Build syntax is `make <keyboard_path>:<keymap>`.
Output lands in `.build/` as a `.bin` file.

### Release builds

`compile_all.sh` builds all NuPhy targets for a given tag.
Configurable via env vars: `KEYBOARDS`, `LAYOUTS`, `KEYMAPS`.
Defaults: `air75v2 halo75v2 halo96v2 gem80` × `ansi iso` × `default ryodeushii`.
gem80 builds two variants: `USB_MODE` (wired) and `THREE_MODE`.

## Flashing

1. Open QMK Toolbox (`brew install qmk-toolbox`).
2. Select the `.bin` from `.build/`.
3. Plug USB while holding ESC to enter bootloader mode.
4. Press Flash.
5. After flashing, open <https://usevia.app/> to load a layout from `~/Documents`.

## Testing

C unit tests (Google Test):

```sh
qmk test-c             # all tests
qmk test-c -t basic    # single test suite
make test:basic         # alternative
```

Python tests (nose2 + flake8):

```sh
qmk pytest
```

Test suites live under `tests/` and `quantum/*/tests/`.
Test harness is in `tests/test_common/`.

## Formatting and linting

```sh
qmk format-c --core-only   # clang-format on core C code
qmk format-python           # yapf on lib/python/ and util/ci/
qmk format-text             # dos2unix line-ending normalization
qmk lint -kb <keyboard>     # validate keyboard JSON schema + rules
```

CI runs format checks, unit tests, and linting on PRs.
See `.github/workflows/` for trigger paths.

## Code style

- C: clang-format (Google-based), indent 4 spaces, column limit 1000, `SortIncludes: false`, pointer alignment right.
  See `.clang-format`.
- Python: yapf, column limit 256, indent 4 spaces.
  Config in `setup.cfg [yapf]`.
- Makefiles: tabs.
- Headers: use `#pragma once`, not `#ifndef` guards.
- Use QMK abstractions: `wait_ms()` not `_delay_ms()`, `timer_read()` from `timer.h`.
- License: GPL-2.0-or-later with SPDX identifier.

## Key directories

| Path | Purpose |
|------|---------|
| `keyboards/nuphy/` | All keyboard definitions for this fork |
| `quantum/` | Core QMK firmware (features, keycodes, actions) |
| `tmk_core/` | Low-level protocol handling |
| `platforms/` | Platform abstraction (avr, chibios, test) |
| `drivers/` | Hardware drivers |
| `builddefs/` | GNU Make build system (`.mk` files) |
| `lib/python/qmk/` | QMK CLI Python library and subcommands |
| `lib/python/qmk/tests/` | Python test suite |
| `tests/` | C unit test suites |
| `data/schemas/` | JSON schemas for keyboard/keymap validation |

## Build system architecture

The build is layered GNU Make:

1. Top-level `Makefile` parses `keyboard:keymap:target` rules.
2. `builddefs/build_keyboard.mk` resolves keyboard folder hierarchy (up to 5 levels), generates config via `qmk` CLI.
3. `builddefs/common_features.mk` conditionally includes sources based on `*_ENABLE` flags in `rules.mk`.
4. `builddefs/common_rules.mk` handles compilation, linking, and output generation.
5. Feature flags propagate from keyboard `rules.mk` → keymap `rules.mk` → build.

## Keyboard file structure

Each keyboard under `keyboards/nuphy/<model>/<layout>/` typically contains:

- `keyboard.json` or `info.json` — data-driven config (pins, matrix, USB IDs, features)
- `rules.mk` — feature enables and build options
- `config.h` — compile-time defines
- `keymaps/<name>/keymap.c` — keymap definitions
- `keymaps/<name>/rules.mk` — keymap-level feature flags
