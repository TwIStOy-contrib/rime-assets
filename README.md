# rime-assets

Immutable mirror of RIME language model (`.gram`) assets.

## Why

Upstream [`amzxyz/RIME-LMDG`](https://github.com/amzxyz/RIME-LMDG) publishes `.gram`
files on its `LTS` GitHub release. That release is **mutable**
(`isImmutable: false`): the assets get re-uploaded / overwritten periodically,
which changes the content hash and breaks reproducible `fetchurl` in Nix.

This repo re-hosts specific snapshots under immutable versioned releases
(`v1`, `v2`, ...) so downstream Nix configs can pin a stable hash.

## Assets

### v1

| File | Source | sha256 |
|------|--------|--------|
| `wanxiang-lts-zh-hans.gram` | `amzxyz/RIME-LMDG` LTS asset, uploaded 2026-07-18 | `sha256-5+DhVkiYe1Bx3AohNc9BeQycvCe7tqYqjeD+Ljqivzo=` |

## License

The underlying models are produced by `amzxyz/RIME-LMDG`. See the upstream
repo for licensing terms.
