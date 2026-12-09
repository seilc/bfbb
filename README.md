# SpongeBob SquarePants: Battle for Bikini Bottom

[![Build Status]][actions] [![GQPE78 Progress]][treemap] [![GQPP78 Progress]][treemap] [![GQPE78_20031001 Progress]][treemap] <!--[![Code Progress]][progress] [![Data Progress]][progress]--> [![Discord Badge]][discord]

[Build Status]: https://github.com/seilc/bfbb/actions/workflows/build.yml/badge.svg
[actions]: https://github.com/seilc/bfbb/actions/workflows/build.yml
[GQPE78 Progress]: https://img.shields.io/endpoint?url=https%3A%2F%2Fseilc.github.io%2Fbfbb%2FGQPE78.json
[GQPP78 Progress]: https://img.shields.io/endpoint?url=https%3A%2F%2Fseilc.github.io%2Fbfbb%2FGQPP78.json
[GQPE78_20031001 Progress]: https://img.shields.io/endpoint?url=https%3A%2F%2Fseilc.github.io%2Fbfbb%2FGQPE78_20031001.json
[treemap]: https://seilc.github.io/bfbb/treemap.png
<!--
decomp.dev progress badges (hidden until the project is registered on decomp.dev)
See https://decomp.dev/api for an API overview.
-->
[Code Progress]: https://decomp.dev/seilc/bfbb.svg?mode=shield&measure=code&label=Code
[Data Progress]: https://decomp.dev/seilc/bfbb.svg?mode=shield&measure=data&label=Data
[progress]: https://decomp.dev/seilc/bfbb
[Discord Badge]: https://img.shields.io/discord/829152115322257436?color=%237289DA&logo=discord&logoColor=%23FFFFFF
[discord]: https://discord.gg/dVbGFdYU6A

A work-in-progress decompilation of *SpongeBob SquarePants: Battle for Bikini Bottom* for the GameCube.

The game runs on [EvilEngine](https://heavyironmodding.org/wiki/EvilEngine), Heavy Iron Studios' (unofficially named)
game engine for the PlayStation 2, GameCube, and Xbox. It shares the engine with these games, and some of its code comes
from their decompilations:

- [Ratatouille prototype](https://github.com/seilc/rat)
- [Rise of the Underminer](https://github.com/seilc/rotu)
- [The Incredibles](https://github.com/seilc/incredibles)
- [The SpongeBob SquarePants Movie](https://github.com/seilc/tssm)

EvilEngine itself is also being decompiled, in [evilengine](https://github.com/seilc/evilengine).

This repository started from the community decompilation [bfbbdecomp/bfbb](https://github.com/bfbbdecomp/bfbb) at
commit [`d8e8eac3`](https://github.com/bfbbdecomp/bfbb/commit/d8e8eac3), and it keeps that history. Changes made there
after that commit aren't merged here.

![Progress treemap][treemap]

This repository does **not** contain any game assets or assembly whatsoever. An existing copy of the game is required.

The code from bfbbdecomp/bfbb was written by its contributors. Work here after `d8e8eac3` is done with the help of an
LLM, then reviewed and checked against the original binaries. Matching code is byte-for-byte identical to the
original. Names, types, and the layout of the source may still be guesses where the binaries and the PS2 version's
debug info don't show them.

## Versions

| Version | What it is |
| --- | --- |
| `GQPE78` | Retail, USA |
| `GQPP78` | Retail, Europe |
| `GQPE78_20031001` | Prototype, USA (Oct 1, 2003) |

## Dependencies

### Windows

On Windows, it's **highly recommended** to use native tooling. WSL or msys2 are **not** required.  
When running under WSL, [objdiff](#diffing) is unable to get filesystem notifications for automatic rebuilds.

- Install [Python](https://www.python.org/downloads/) and add it to `%PATH%`.
  - Also available from the [Windows Store](https://apps.microsoft.com/store/detail/python-311/9NRWMJP3717K).
- Download [ninja](https://github.com/ninja-build/ninja/releases) and add it to `%PATH%`.
  - Quick install via pip: `pip install ninja`

### macOS

- Install [ninja](https://github.com/ninja-build/ninja/wiki/Pre-built-Ninja-packages):

  ```sh
  brew install ninja
  ```

- Install [wine-crossover](https://github.com/Gcenx/homebrew-wine):

  ```sh
  brew install --cask --no-quarantine gcenx/wine/wine-crossover
  ```

After OS upgrades, if macOS complains about `Wine Crossover.app` being unverified, you can unquarantine it using:

```sh
sudo xattr -rd com.apple.quarantine '/Applications/Wine Crossover.app'
```

### Linux

- Install [ninja](https://github.com/ninja-build/ninja/wiki/Pre-built-Ninja-packages).
- For non-x86(_64) platforms: Install wine from your package manager.
  - For x86(_64), [wibo](https://github.com/decompals/wibo), a minimal 32-bit Windows binary wrapper, will be automatically downloaded and used.

## Building

- Clone the repository:

  ```sh
  git clone https://github.com/seilc/bfbb.git
  ```

- Using [Dolphin Emulator](https://dolphin-emu.org/), extract your game to `orig/<VERSION>`, such as `orig/GQPE78`.
![](assets/dolphin-extract.png)
  - To save space, the only necessary file is `sys/main.dol`. Any others can be deleted.
- Configure:

  ```sh
  python configure.py                       # USA
  python configure.py -v GQPP78             # Europe
  python configure.py -v GQPE78_20031001    # Oct 1, 2003 prototype
  ```

- Build:

  ```sh
  ninja
  ```

  The game's executable is written to `build/<VERSION>/main.dol`.

### Compiler

The game code builds with `GC/2.0p3`, our model of the CodeWarrior version the game needs. It's built from
[our fork](https://github.com/seilc/mweppc) of [doldecomp/mweppc](https://github.com/doldecomp/mweppc), a
decompilation of the compiler. The build downloads it with the other tools.

To use your own compilers folder, pass it to `configure.py`:

```sh
python configure.py --compilers DIR
```

The download is then skipped, so `DIR` must hold `GC/2.0p3`. decomp.me has no `GC/2.0p3`, so code tested there may
not match the build.

## Running

To run a build, copy its executable over `sys/main.dol` in a full extracted copy of the disc, then open that file in
Dolphin.

## Diffing

Once the initial build succeeds, an `objdiff.json` should exist in the project root.

Download the latest release from [encounter/objdiff](https://github.com/encounter/objdiff). Under project settings, set `Project directory`. The configuration should be loaded automatically.

Select an object from the left sidebar to begin diffing. Changes to the project will rebuild automatically: changes to source files, headers, `configure.py`, `splits.txt` or `symbols.txt`.

![](assets/objdiff.png)

## Credits

**[bfbbdecomp/bfbb](https://github.com/bfbbdecomp/bfbb)** -
The community decompilation this repository started from (at `d8e8eac3`), and
[its contributors](https://github.com/bfbbdecomp/bfbb/graphs/contributors).

**[doldecomp/mweppc](https://github.com/doldecomp/mweppc)** -
The decompiled CodeWarrior compiler our `GC/2.0p3` is built from.

**[zcanann/bfbb](https://github.com/zcanann/bfbb)** -
A test set for our `GC/2.0p3`. None of its code is used here.

**[joeyballentine/bfbb](https://github.com/joeyballentine/bfbb/tree/duplotron)** (duplotron) -
Its notes on the compiler's register allocation and switch code. None of its code is used here.

**[@encounter](https://github.com/encounter)** -
Creating [decomp-toolkit](https://github.com/encounter/decomp-toolkit),
[dtk-template](https://github.com/encounter/dtk-template), and [objdiff](https://github.com/encounter/objdiff).

Code from the Ratatouille, Rise of the Underminer, Incredibles, and SpongeBob Movie decompilations is credited in those
repositories.
