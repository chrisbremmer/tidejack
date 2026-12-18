# TIDEJACK

Break two wardens and a boss on each of three reefs. Chain returns for a high score.

Steal a gold ring as it reaches your nose. The armor changes lanes. Carry the ring to line up a piercing blast, then hit back to upgrade your guns.

![Title screen](cabinet/screenshots/01.png) ![Gameplay](cabinet/screenshots/02.png) ![Later gameplay](cabinet/screenshots/03.png)

## How to play

- D-pad to fly. Hold A to shoot drones. Dodge red shots.
- Tap B near a gold ring. A missed catch needs time to recharge.
- Move until ON TARGET, then tap B again to break armor.
- Catch farther right for 50% more return points. Two hits repair a heart.
- Start launches, pauses or retries the reef. Select retires while paused.

## Build and test

This Game Boy Color prototype targets the ModRetro Chromatic. Use [GBDK-2020 4.5.0](https://github.com/gbdk-2020/gbdk-2020/releases/tag/4.5.0), Make and Python 3.10 or newer. Set GBDK_HOME to the compiler root containing bin/lcc, or use the ModRetro toolchain on macOS.

Run the following from a fresh checkout. The build verifies the exact ROM digest before placing it under dist/development/. The tests use PyBoy with controller input and no battery files.

    make
    python3 -m venv .venv
    .venv/bin/python -m pip install -r requirements.txt
    make check PYTHON=.venv/bin/python

The source and original gameplay captures live here. Compiled ROMs and saves stay local. To use [The Cabinet](https://github.com/chrisbremmer/the-cabinet), build once and add the project folder to its watched folders. To check the manifest, set CABINET_VALIDATOR to the trusted cabinet-validate executable and run make validate.

[Verification](TESTING.md) · [Development status](STATUS.md) · [Changes](CHANGELOG.md)
