# QUBY Sticker Kit

මෙම package එක public QUBY preview stickers 30ක්, ඒවාට ගැළපෙන emoji mapping, JSON metadata, source URLs සහ web developer usage examples එකට ලබා දෙයි.

## Package contents

```text
quby-sticker-kit/
├── stickers/
│   ├── quby-2-01.webp
│   ├── quby-2-02.webp
│   └── ... quby-2-30.webp
├── stickers.json
├── ATTRIBUTION.json
└── USAGE.md
```

`stickers.json` එකේ හැම sticker එකකටම `id`, `name`, `emoji`, `mood`, `type`, `format`, `dimensions`, local `file` path එක, public `source` URL එක සහ `catalog` URL එක තියෙනවා.

## JSON example

```json
{
  "id": 1,
  "name": "Soft hello",
  "emoji": "👋",
  "mood": "Greeting",
  "type": "Static",
  "format": "WEBP",
  "dimensions": "256 × 256",
  "file": "stickers/quby-2-01.webp"
}
```

## Plain HTML

Copy the `stickers/` folder into your website's public/static directory and use the JSON `file` value as the image path:

```html
<img
  src="/stickers/quby-2-01.webp"
  alt="Soft hello 👋"
  width="256"
  height="256"
  loading="lazy"
/>
```

The emoji can be displayed next to a sticker picker label:

```html
<button type="button" data-sticker-id="1">
  <span aria-hidden="true">👋</span>
  <span>Soft hello</span>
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

## Search by emoji or mood

```ts
const matches = stickerPack.stickers.filter((sticker) =>
  `${sticker.emoji} ${sticker.name} ${sticker.mood}`
    .toLowerCase()
    .includes(searchText.toLowerCase())
);
```

## Generate a sticker picker

Use the `id` as the stable value in your UI and send that ID to your application when a user selects a sticker:

```ts
function selectSticker(id: number) {
  const sticker = stickerPack.stickers.find((item) => item.id === id);
  if (!sticker) return;

  return {
    id: sticker.id,
    emoji: sticker.emoji,
    src: `/${sticker.file}`,
    alt: `${sticker.name} ${sticker.emoji}`,
  };
}
```

## Accessibility and performance

Keep the supplied `alt` text, width, height, and `loading="lazy"` attributes. Use the emoji as a visible label or an `aria-label`, not as the only description of the image. If you render all 30 assets at once, use a responsive grid and lazy loading; for very large libraries, add pagination or virtualization.

## Attribution and permissions

The exact Telegram pack from the original request was not publicly catalogued. This package therefore contains the public QUBY 2 preview collection listed at [Stickers Cloud](https://stickers.cloud/en/pack/quby-2-9). Every asset's public source URL is preserved in `ATTRIBUTION.json`.

These are public preview assets, not a claim of ownership. Verify the creator's permission before commercial redistribution, keep the attribution file with the assets, and do not remove source information. No Telegram bot token is needed by this package.
