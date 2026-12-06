# QUBY Sticker Kit

මෙම Git-only package එක public QUBY preview packs 5කින් stickers 136ක්, emoji mappings, JSON metadata, public source URLs සහ web developer usage examples එකට ලබා දෙයි. Website source code එකක් මෙහි නැහැ.

## Included packs

- QUBY 2: 30 stickers
- QUBY 1: 30 stickers
- QUBY 3: 17 stickers
- QUBY 22: 30 stickers
- QUBY 24: 29 stickers

## Package contents

```text
quby-sticker-kit/
├── stickers/                  # QUBY 2 assets
├── packs/
│   ├── quby-1/                # 30 assets + pack attribution
│   ├── quby-3/                # 17 assets + pack attribution
│   ├── quby-22/               # 30 assets + pack attribution
│   └── quby-24/               # 29 assets + pack attribution
├── stickers.json              # combined 136-item catalog
├── ATTRIBUTION.json           # original QUBY 2 attribution
└── USAGE.md
```

`stickers.json` එකේ හැම sticker එකකටම `id`, `pack`, `packTitle`, `name`, `emoji`, `mood`, `type`, `format`, `dimensions`, local `file` path, public `source` URL සහ `catalog` URL එක තියෙනවා. Emoji mapping එක developer-friendly curated label එකක්; එය original Telegram emoji metadata එකක් ලෙස අදහස් නොකරන්න.

## JSON example

```json
{
  "id": "quby-3-01",
  "pack": "quby-3",
  "packTitle": "QUBY 3",
  "name": "Quby 3 sticker 1",
  "emoji": "👋",
  "mood": "Quby expression",
  "type": "Static",
  "format": "WEBP",
  "dimensions": "256 × 256",
  "file": "packs/quby-3/quby-3-01.webp"
}
```

## Plain HTML

Copy the `stickers/` and `packs/` folders into your website's public/static directory and use the JSON `file` value as the image path:

```html
<img
  src="/packs/quby-3/quby-3-01.webp"
  alt="Quby 3 sticker 1 👋"
  width="256"
  height="256"
  loading="lazy"
/>
```

The emoji can be displayed next to a sticker picker label:

```html
<button type="button" data-sticker-id="quby-3-01">
  <span aria-hidden="true">👋</span>
  <span>Quby 3 sticker 1</span>
</button>
```

## React / TypeScript

```tsx
import stickerPack from "./stickers.json";

type Sticker = (typeof stickerPack.stickers)[number];

export function Sticker({ sticker }: { sticker: Sticker }) {
  return (
    <figure>
      <img
        src={`/${sticker.file}`}
        alt={`${sticker.name} ${sticker.emoji}`}
        width={256}
        height={256}
        loading="lazy"
      />
      <figcaption>
        <span aria-hidden="true">{sticker.emoji}</span> {sticker.name}
      </figcaption>
    </figure>
  );
}

export function StickerGrid() {
  return (
    <div className="sticker-grid">
      {stickerPack.stickers.map((sticker) => (
        <Sticker key={sticker.id} sticker={sticker} />
      ))}
    </div>
  );
}
```

## Filter by pack, emoji, or mood

```ts
const matches = stickerPack.stickers.filter((sticker) =>
  `${sticker.pack} ${sticker.emoji} ${sticker.name} ${sticker.mood}`
    .toLowerCase()
    .includes(searchText.toLowerCase())
);
```

## Generate a sticker picker selection

Use the string `id` as the stable value in your UI:

```ts
function selectSticker(id: string) {
  const sticker = stickerPack.stickers.find((item) => item.id === id);
  if (!sticker) return;

  return {
    id: sticker.id,
    pack: sticker.pack,
    emoji: sticker.emoji,
    src: `/${sticker.file}`,
    alt: `${sticker.name} ${sticker.emoji}`,
  };
}
```

## Accessibility and performance

Keep the supplied `alt` text, width, height, and `loading="lazy"` attributes. Use the emoji as a visible label or an `aria-label`, not as the only description of the image. For 136 assets, use a responsive grid, lazy loading, pagination, or virtualization rather than rendering every large preview at once.

## Attribution and permissions

The exact Telegram pack from the original request was not publicly catalogued. This package therefore uses public preview catalogs from [Stickers Cloud QUBY 2](https://stickers.cloud/en/pack/quby-2-9), [QUBY 1](https://stickers.cloud/en/pack/quby-1-6), [QUBY 3](https://stickers.cloud/en/pack/quby-3-2), [QUBY 22](https://stickers.cloud/en/pack/quby-22), and [QUBY 24](https://stickers.cloud/en/pack/quby-24). Each pack directory includes an attribution file, and every combined catalog entry preserves its source URL.

These are public preview assets, not a claim of ownership. Verify the creator's permission before commercial redistribution, keep attribution files with the assets, and do not remove source information. No Telegram bot token is needed by this package.
