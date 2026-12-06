# QUBY Sticker Kit

A Git-only collection of 136 public QUBY preview stickers with curated emoji mappings, pack-aware JSON metadata, source URLs, and developer integration examples. It contains no website source code.

## Packs

| Pack | Assets |
|---|---:|
| QUBY 2 | 30 |
| QUBY 1 | 30 |
| QUBY 3 | 17 |
| QUBY 22 | 30 |
| QUBY 24 | 29 |
| **Total** | **136** |

The combined catalog is [`stickers.json`](stickers.json). The detailed usage guide is [`USAGE.md`](USAGE.md). Every additional pack directory includes its own public-source attribution metadata.

```tsx
import stickerPack from "./stickers.json";

const sticker = stickerPack.stickers.find((item) => item.id === "quby-3-01");
const imageUrl = sticker ? `/${sticker.file}` : undefined;
```

```html
<img src="/packs/quby-3/quby-3-01.webp" alt="Quby 3 sticker 1 👋" width="256" height="256" loading="lazy" />
```

The emoji mapping is a curated developer label, not a claim that it came from original Telegram metadata. These are public preview assets; verify creator permission before commercial redistribution and retain the attribution files.
