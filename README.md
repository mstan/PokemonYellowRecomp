# Pokemon Yellow

Select your original English Pokemon Yellow cartridge in the shared launcher and choose Play. The original cartridge stays unchanged.

The optional Gen 2 Pokemon mod adds the 100 Johto species using native data hooks. Select an original English v1.1 Pokemon Crystal cartridge with Browse in Mods; the application prepares the required data automatically. Battles use Gen 1 moves and types. Expanded encounters can add these Pokemon to rare wild slots.

The addon uses separate in-game progress. Switching it off returns to the original game's save. Previous Stock and Extended saves can be copied automatically without modifying their originals. Older Extended-only moves are replaced with compatible moves from the Pokemon's current-level learnset.

The shared engine owns the launcher, Mods, controls, widescreen, saves, builds and packaging. Save states belong to their build; native in-game saves remain supported.

## Source build

Initialize the pinned engine with `git submodule update --init --recursive`. Install its documented build dependencies, then prepare an optimized review application:

```sh
python gbcllr/tools/package_game.py --manifest games.json --rom yellow=/owned/yellow.gbc --build-dir build --review --output dist --jobs 8
```

Windows applications include their local data reader and do not require a Python installation. Linux packaging has not been newly qualified by this migration.

Pokemon artwork belongs to Nintendo, Creatures and GAME FREAK.

## License

For this project's code covered by the [PolyForm Noncommercial License](LICENSE),
[PERMISSIONS.md](PERMISSIONS.md) grants standing permission for voluntary
donations, sponsorships, and advertising revenue, including support for broader
development initiatives. Payment must not buy access to the software, games
built with it, or their updates, features, or game content, including early access.

Matthew Stanley has authority from the relevant copyright holders to grant
these permissions for the project's PolyForm-covered code. Third-party
components and code explicitly licensed under other terms retain those terms.
