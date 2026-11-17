# *Threadbare* Brand Guidelines

> [!NOTE]
> **Status: early draft, November 2026.** These guidelines are being shaped by Creative Direction. Anything marked *proposed* may still change. Confirmed decisions are marked as such.

The *Threadbare* brand is how the project looks, sounds and feels everywhere it appears: in the game, on the Steam page, in a trailer, on a sticker, a social post or a slide. It already exists in the game's art and world. These guidelines name it, so that every contributor, artist and partner can pull on the same threads.

This page covers the brand as a whole. For the detail of making game assets, see the [Visual Style Guide](Visual-Style-Guide), [Audio Style Guide](Audio-Style-Guide) and [Narrative Style Guide](Narrative-Style-Guide). For what content is allowed, see the [Content Guidelines](Content-Guidelines). For names, see [Naming Conventions](Naming-Conventions).

## Contents

1. [Brand essence](#brand-essence)
2. [The five brand themes](#the-five-brand-themes)
3. [Logo](#logo)
4. [Colour](#colour)
5. [Character and creature colours](#character-and-creature-colours)
6. [Typography](#typography)
7. [Image styles](#image-styles)
8. [Voice](#voice)
9. [*Threadbare* and Endless Access](#threadbare-and-endless-access)

## Brand essence

**Mended by stories** *(proposed)*. The world is worn thin, and every story, made or remembered, puts a stitch back in.

## The five brand themes

Any asset, post or screen should show at least two of these at a glance.

| Theme | What it means | You see it when... | Avoid |
| --- | --- | --- | --- |
| **Well-loved, not brand-new** | Worn edges, fuzz, loose ends and visible repairs are beautiful. Threadbare means loved, not broken. | Fuzzy outlines, darns and patches, a loose thread trailing off a shape | Glossy, slick, perfectly clean surfaces |
| **Everything is fabric** | Land, water, trees, creatures and UI are made of cloth, yarn and haberdashery. | Knitted grounds, patchwork trees, cloth-swatch buttons, stitched seams | Materials with no fabric twist (chrome, glass, bare stone) |
| **The thread connects** | One continuous thread ties things together, as in the logo's wordmark. | A single line that leads the eye, joins panels or spells words | Scattered layouts with nothing linking them |
| **Cosy light against the nothing** | Warm, busy, handmade places hold back the cold, empty Void. Hope is the point. | Warm colours in front, starry Void gaps with stitched edges at the frame | Horror, gore, or the Void shown as a monster with intent |
| **Made by many hands** | *Threadbare* is built in the open with its community, like a quilt with many makers. | Contributor credits, learner StoryQuests, "add your stitch" invitations | Presenting the game as a finished, closed product |

## Logo

The logo is a worn spool of thread pierced by a needle, with the word *threadbare* written in one continuous thread. Use the files in [`assets/first_party/logo`](https://github.com/endlessm/threadbare/tree/main/assets/first_party/logo). Never redraw, recolour or retype them.

| Version | File | Use it for |
| --- | --- | --- |
| Full logo | `threadbare-logo.png` | Key art, title screens, store capsules, posters |
| Logo beside text | `thread-beside-text.png` | Wide, short spaces: web headers, banners, slide footers |
| Spool and needle | `thread-512-needle.png`, `thread-256-needle.png` | Icons, the web loader, avatars, stickers, watermarks |
| Spool with TB | `thread-256-tb.png` | Small square spaces |
| Animated logo | `threadbare-logo-animation.png` (source `.aseprite`) | The title screen only. This is the logo in motion, not a second logo |

![Threadbare logo](https://github.com/endlessm/threadbare/raw/main/assets/first_party/logo/threadbare-logo.png)

**Rules**

- **Clear space:** keep at least the height of one spool flange clear on every side.
- **Minimum size:** full logo 240 px wide on screen (40 mm in print). Below that, use the spool and needle alone, at no less than 32 px.
- **Backgrounds:** light cream, knitted yellow or a dark grey all work, because the logo carries its own outline. Do not place it straight onto a busy game scene; put it on a knitted panel instead.
- **Pixel edges:** scale by whole numbers (2x, 3x) with nearest-neighbour scaling, so the pixels stay crisp.
- **Do not** stretch, rotate, recolour the thread, add shadows or glows, swap the wordmark for a font, or separate the needle from the spool.

## Colour

### Primary colour (confirmed)

| Name | Hex | RGB | Use |
| --- | --- | --- | --- |
| **Spool Teal** | `#217D94` | 33, 125, 148 | The *Threadbare* brand colour: the mid teal of the spool flanges in the logo. Headers, buttons, key shapes. White text on Spool Teal is readable at body size (4.7:1). |

![Spool Teal brand card: the primary colour shown in the logo, with the teal family from dark to light](https://github.com/user-attachments/assets/25b45f46-0587-4bd9-b78f-c673f6155f1a)

### Core palette (from the logo)

| Name | Hex | Use |
| --- | --- | --- |
| Deep Ink | `#161C2E` | Outlines (the line colour on every sprite, see the [Visual Style Guide](Visual-Style-Guide)), dark backgrounds, text on light |
| Line Light | `#364356` | Outlines on near-black fills (from the Visual Style Guide) |
| Needle Teal | `#6EBBBD` | Highlights, links on dark backgrounds |
| Thread Cream | `#E0D3BD` | Light backgrounds and panels |
| Linen | `#CBB398` | Cards and cloth-swatch buttons |
| Worn Taupe | `#A38F87` | Borders and muted text on cream |
| Loose End | `#FDF8D2` | Brightest highlight |

### The Core Threads

Each Core Thread has its own colour. Use these only when you mean that thread, never as decoration. When all three appear together, show them as equal threads in the order Imagination, Memory, Spirit.

| Core Thread | FirstSpun | Colour in the game today | Status |
| --- | --- | --- | --- |
| Imagination | If | Yellow, about `#FFC714` | Canon colour is canary yellow. Final hex to be agreed |
| Memory | Once | Green, about `#AFFC19` | Canon colour is bright moss green. Final hex to be agreed |
| Spirit | Ever | Red, about `#FF1414` | Canon colour is raspberry red. Final hex to be agreed |

![Core Threads brand card: the Imagination, Memory and Spirit collectibles and their colours](https://github.com/user-attachments/assets/9663a46d-6096-462f-bdea-52d3daab3a76)

### Loom Colourways *(proposed)*

Recolourable assets in the game share the same five colour pairs. The StoryWeaver's shield and the five versions of the Eternal Loom use them exactly (compare the StoryWeaver card under [Character and creature colours](#character-and-creature-colours)). New recolourable assets should use them too.

| Colourway | Main | Shade |
| --- | --- | --- |
| Blue | `#4697AC` | `#485884` |
| Green | `#43B566` | `#3F7F73` |
| Purple | `#846EC1` | `#4F5483` |
| Red | `#E76161` | `#924159` |
| Yellow | `#E5D550` | `#A5895D` |

![Eternal Loom brand card: the five Loom Colourways](https://github.com/user-attachments/assets/6fd18a2b-d6b9-4bd7-b383-2a430faaafe5)

### The Void

The Void is Deep Ink `#161C2E` with small light stars, always with a stitched or frayed edge. Use it sparingly at the edges of a frame, never as a flood that covers the hero.

![The Void brand card: Void tile colours](https://github.com/user-attachments/assets/7d1963a4-9297-4ba6-8926-41e8065f1103)

## Character and creature colours

These cards record the colours of every character, enemy and creature in the LoreQuests, measured from the sprite sheets in the repo (main branch, 17 November 2026). Each card shows every colour variant of an asset, its five main colours and their share of the sprite, and the colours all its variants share. Use them when you recolour an asset, make a new variant, or draw a character outside the game.

Three rules hold across all of them:

- **Deep Ink outlines.** Every sprite is outlined in Deep Ink `#161C2E`. It is left out of the percentages so it does not swamp them.
- **Three-colour cel shading.** Each shape has a main colour, a light and a shade (see the [Visual Style Guide](Visual-Style-Guide)).
- **Bright heroes, muted enemies.** The StoryWeaver, allies and wildlife use bright, soft colours. Enemies use dusty, muted mid-tones. Keep this contrast so players can read a scene at a glance.

Townsfolk are not shown. Their bodies and heads are drawn in placeholder colours and recoloured in the engine.

### The StoryWeaver

![The StoryWeaver brand card: five colourways](https://github.com/user-attachments/assets/8fb54ac4-dd7e-4778-a9b8-eb71722b3d26)

### Allies and characters

#### KnitWitches

![KnitWitches brand card: five colourways](https://github.com/user-attachments/assets/8b4d3acd-5460-4e66-bafe-c4c1fdd568fd)

#### Frays End Elders

![Frays End Elders brand card](https://github.com/user-attachments/assets/71fc163c-ef86-46a9-8b73-3dcf0cc1b0dd)

#### The Juggling Elder

![The Juggling Elder brand card: seven robe colourways](https://github.com/user-attachments/assets/78c453a2-ff7b-4637-8c8d-0ea7a2ff774d)

#### Moss MothBane

![Moss MothBane brand card](https://github.com/user-attachments/assets/4945ebe5-aae9-4ba3-80b2-52b9e3c1f6c1)

#### The Musician

![The Musician brand card](https://github.com/user-attachments/assets/2d6a0e1f-5ecf-44d5-890a-1089dda7fd93)

#### Girl with a button

![Girl with a button brand card](https://github.com/user-attachments/assets/70a3ab8e-9a09-4926-b412-ce05fbd86be2)

#### The Frays End cat

![The Frays End cat brand card](https://github.com/user-attachments/assets/4c44f344-2578-4f4c-bd3c-5a6b97ae8494)

### Enemies

#### StoryVores

![StoryVores brand card: five colourways](https://github.com/user-attachments/assets/16a3503c-8454-4bfe-9954-c25d0ee15b3b)

#### StoryVores, lantern-carrying

![Lantern-carrying StoryVores brand card: five colourways](https://github.com/user-attachments/assets/8c2d8bba-d71d-4979-80e7-839533b4b25a)

#### InkDrinkers

![InkDrinkers brand card: five colourways](https://github.com/user-attachments/assets/b4ca1de0-db8f-4548-8495-08c9f7e4a323)

#### MemoryMoths

![MemoryMoths brand card](https://github.com/user-attachments/assets/6fcb4453-f147-4a22-9e48-3a7364b3b4be)

### Wildlife

#### SpindleHops

![SpindleHops brand card: five colourways](https://github.com/user-attachments/assets/6d6b337b-8416-401d-b144-daf1391abb37)

#### WonderWings

![WonderWings brand card: five colourways](https://github.com/user-attachments/assets/7798e7af-9a68-4900-b495-c5710d1ba890)

#### CapyCorn

![CapyCorn brand card: five colourways](https://github.com/user-attachments/assets/92919a27-6e3e-4e8c-8b87-1abd951127f8)

#### BobbleBleats

![BobbleBleats brand card](https://github.com/user-attachments/assets/d521383a-85f4-4d90-ac3f-65e897aeeec8)

## Typography

| Role | Typeface | Use |
| --- | --- | --- |
| Logo wordmark | Hand-drawn thread lettering | The logo only. Never set in a font |
| In-game and game-style display | Jersey (in the repo) | Menus, buttons, the loader, short headlines on key art and social cards |
| Headlines outside the game | Figtree | Decks, web pages, documents |
| Body text | Inter | Long text, captions, guides |

Figtree and Inter are the Endless Access brand typefaces, which keeps *Threadbare* part of the Endless family.

## Image styles

Pick one style per piece and do not mix them in the same frame.

| Style | What it looks like | Use it for |
| --- | --- | --- |
| **Game pixel art** | Deep Ink outlines, three-colour cel shading, knitted ground, patchwork trees (see the [Visual Style Guide](Visual-Style-Guide)) | Screenshots, trailers, store pages |
| **Embroidered patches** | Emblems stitched like badges, on clean white | Characters, factions, regions, Core Threads, merchandise, quote cards |
| **Painted key art** *(to commission)* | Illustrated scenes in the game's colours and line weight, with visible weave | Posters, store capsules, banners |

**Textures and patterns:** knit (the title screen's stitch), running stitch or cross stitch for dividers and borders, cloth swatches for buttons and labels, patchwork for anything about community, and the single loose thread from the logo to link parts of a layout.

## Voice

*Threadbare* sounds like a warm, slightly mischievous storyteller by the fire: cosy, curious and brave, with a craft pun never far away.

| We are | We are not |
| --- | --- |
| Cosy and kind | Twee or babyish |
| Playful with words (stitches, threads, yarns) | Pun-heavy to the point of noise |
| Hopeful, even about the Void | Grim, scary or violent |
| Inviting ("add your stitch") | Instructional or salesy |
| Clear enough for someone reading in a second language | Dense, full of jargon, or ironic |

**Writing rules**

- UK spelling throughout (colour, cosy, unravelling).
- No em-dashes. Use a comma, a single dash or a full stop.
- Write *Threadbare* in italics in running text. Not in logos or display type.
- Keep canon names exactly as the wiki spells them (Frays End, StoryWeaver, KnitWitches, MemoryMoths, Core Threads). See [Naming Conventions](Naming-Conventions).
- Follow the [Content Guidelines](Content-Guidelines): no death language (use unwoven, unravelled or taken by the Void), no gore, no harm to animals, no alcohol or drug references.

## *Threadbare* and Endless Access

*Threadbare* is made by Endless Access. Use the *Threadbare* look for anything players see, and the Endless Access look for anything about the organisation, its mission or its partners.

| Context | Look | Endless Access presence |
| --- | --- | --- |
| In the game, store pages, trailers, social posts, merchandise | *Threadbare* colours, Jersey, knit and pixel art | The stitched Endless intro in the game. A small "An Endless Access game" line in credits and store pages |
| Wiki, newsletters, lore updates | *Threadbare* logo and textures on a clean page, Figtree and Inter | Light |
| Learning, partner and funder materials | Endless Access layout, typefaces and colours | Endless Access logo leads. *Threadbare* appears as the product |

Endless Orange (`#FF6B00`) is not used inside *Threadbare* artwork, so it stays a clear signal of Endless Access.

---

← [Community and Governance](Community-and-Governance) | Back to: [Home](Home) →
