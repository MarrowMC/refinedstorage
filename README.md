# Refined Storage for Marrow

An unofficial port of [Refined Storage](https://github.com/refinedmods/refinedstorage2) to [Marrow](https://github.com/MarrowMC/marrow), written in Blood, for Minecraft 26.4.1. It is not made or supported by the authors of Refined Storage.

The mod was developed inside Marrow. Its full history from there, 95 commits, is on the branch [`marrow-history`](https://github.com/MarrowMC/refinedstorage/tree/marrow-history).

## Build and test

You need a Marrow checkout (or SDK) next to this one and its `marrow` command on your path.

Run the tests directly from a clean checkout:

```sh
marrow test . --sdk ../marrow
```

### Stage upstream assets and data before fusing

This repository only checks in Marrow-specific overrides under `assets/` and `data/` (see [`import.bcfg`](import.bcfg)). The full upstream models, textures, blockstates, language files, recipes, and tags are published separately as `refinedstorage-assets-*.zip` on [GitHub Releases](https://github.com/MarrowMC/refinedstorage/releases/latest). Fusing a bare checkout succeeds, but Minecraft logs missing block model warnings (for example `refinedstorage:block/crafting_grid/cyan`).

Before running `marrow fuse`, download the published asset archive and extract both `assets/` and `data/` without overwriting checked-in files (`unzip -n`). Do not commit the extracted files:

```sh
gh release download --repo MarrowMC/refinedstorage --pattern 'refinedstorage-assets-*.zip' --dir ../refinedstorage-assets
unzip -q -n ../refinedstorage-assets/refinedstorage-assets-*.zip 'assets/*' 'data/*' -d .
MARROW_SDK=../marrow marrow fuse --compile . --mc 26.4.1 -o refinedstorage.clot
```

When fusing multiple mods from a shared `mods/` directory, stage each mod's `assets/` and `data/` the same way before running `marrow fuse --compile mods`.

To import from the upstream `refinedstorage-neoforge-2.0.9.jar` instead of using the release archive, run `marrow import-assets` with [`import.bcfg`](import.bcfg) and pass the result with `--merge-clot`:

```sh
marrow import-assets . path/to/refinedstorage-neoforge-2.0.9.jar -o ../refinedstorage-assets.clot
MARROW_SDK=../marrow marrow fuse --compile . --merge-clot ../refinedstorage-assets.clot --mc 26.4.1 -o refinedstorage.clot
```

## License

The original is MIT. See [`LICENSE`](LICENSE), [`ATTRIBUTION.md`](ATTRIBUTION.md), [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
