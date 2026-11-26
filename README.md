# nes.cr

<img src="https://cloud.githubusercontent.com/assets/1090631/11979320/2cd2f75c-a971-11e5-8170-1b2f0fad207c.png" width="250">

A Nintendo Entertainment System (NES) emulator written in [Crystal](https://crystal-lang.org/), using SFML for graphics and input.

## Requirements

- [Crystal](https://crystal-lang.org/install/)
- Shard dependencies (see `shard.yml`): [crsfml](https://github.com/oprypin/crsfml) 2.4.5

## Compile

```bash
shards install
make
```

This builds the `nes` binary (release build of `main_sfml.cr`).

## Run

```
./nes rom_file.nes
```

## Controls:

* Arrows: arrows
* Z: A
* X: B
* O: Start
* P: Select

## TODO

* Audio (implement Nes APU)
* More mappers (currently NROM and UNROM are supported)

## Issues

Some graphical issues (vblank handling in PPU?)

## License

Apache License 2.0 — see [LICENSE](LICENSE).

Fork of [romeroadrian/nes.cr](https://github.com/romeroadrian/nes.cr).

---
