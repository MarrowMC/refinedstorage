# Refined Storage for Marrow

An unofficial port of [Refined Storage](https://github.com/refinedmods/refinedstorage2) to [Marrow](https://github.com/MarrowMC/marrow), written in Blood, for Minecraft 26.4.1. It is not made or supported by the authors of Refined Storage.

The mod was developed inside Marrow. Its full history from there, 95 commits, is on the branch [`marrow-history`](https://github.com/MarrowMC/refinedstorage/tree/marrow-history).

## Build and test

You need a Marrow checkout next to this one and its `marrow` command on your path.

```sh
marrow test . --sdk ../marrow
MARROW_SDK=../marrow marrow fuse --compile . --mc 26.4.1 -o refinedstorage.clot
```

## License

The original is MIT. See [`LICENSE`](LICENSE), [`ATTRIBUTION.md`](ATTRIBUTION.md), [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
