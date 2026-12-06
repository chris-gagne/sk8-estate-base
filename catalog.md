# Sk8-Estate — Sample Product Catalogue

Demo data for the Sk8-Estate online skate shop. All, products, prices and reviews are made up. Prices are in Canadian dollars (CAD).

## At a glance

- **Products:** 77
- **Variants (sizes, widths, colours):** 202
- **Images:** 77 (1254 px square PNG, white background)
- **Categories:** 12
- **Brands:** 1
- **Units in stock:** 3442
- **On sale:** 10 · **Featured:** 22

## How the archive fits together

```
sk8-estate-shop/
├── catalog.md          ← this file
├── images/             ← one primary image per product (file name = product slug + .png)
└── data/
    ├── catalog.json    ← everything in one document
    ├── catalog.sql     ← CREATE TABLE + INSERT statements
    ├── products.csv    ← one row per product
    ├── variants.csv    ← one row per size/width/colour, keyed by product_id
    ├── images.csv      ← image index: product_id → images/<file>, with size and SHA-256
    ├── categories.csv
    └── brands.csv
```

**Join keys:** `products.product_id` → `variants.product_id` and `images.product_id`. `products.image_path` and `images.path` are relative to the archive root (for example `images/deck-koi-wave.png`). `products.slug` always equals the image file name without `.png`. `specs` is a JSON object.

## Categories

| Code | Category | Products | Price range (CAD) |
|---|---|---|---|
| DECK | Decks | 12 | $64.99 – $89.99 |
| COMP | Complete Skateboards | 8 | $129.99 – $229.99 |
| TRCK | Trucks | 6 | $64.99 – $89.99 |
| WHL | Wheels | 12 | $44.99 – $54.99 |
| GRIP | Grip Tape | 4 | $11.99 – $16.99 |
| BRG | Bearings | 3 | $19.99 – $79.99 |
| TOOL | Tools & Hardware | 5 | $5.99 – $21.99 |
| SAFE | Safety Gear | 8 | $29.99 – $69.99 |
| APP | Apparel | 8 | $34.99 – $89.99 |
| HEAD | Headwear | 3 | $24.99 – $32.99 |
| FOOT | Footwear & Socks | 3 | $19.99 – $99.99 |
| ACC | Accessories | 5 | $6.99 – $149.99 |

## Brands

| Code | Brand | About |
|---|---|---|
| SK8 | Sk8-Estate | Sk8-Estate house brand: decks, completes, components, protection, apparel and shop goods. |

## Full product index

| ID | SKU | Product | Category | Price | Sale from | Stock | Image |
|---|---|---|---|---|---|---|---|
| 1 | SK8-DECK-001 | Cosmic Kraken Deck | Decks | $84.99 |  | 29 | `images/deck-cosmic-octopus.png` |
| 2 | SK8-DECK-002 | Koi Current Deck | Decks | $79.99 |  | 56 | `images/deck-koi-wave.png` |
| 3 | SK8-DECK-003 | Neon Horizon Deck | Decks | $79.99 |  | 46 | `images/deck-synthwave-sunset.png` |
| 4 | SK8-DECK-004 | Mesa Howl Deck | Decks | $74.99 |  | 83 | `images/deck-desert-coyote.png` |
| 5 | SK8-DECK-005 | Maple Fall Deck | Decks | $74.99 | $84.99 | 40 | `images/deck-maple-leaf-fall.png` |
| 6 | SK8-DECK-006 | Pixel Dragon Deck | Decks | $79.99 |  | 41 | `images/deck-pixel-dragon.png` |
| 7 | SK8-DECK-007 | Timberline Engraved Deck | Decks | $89.99 |  | 73 | `images/deck-natural-mountain-engraved.png` |
| 8 | SK8-DECK-008 | Splatter Bomb Deck | Decks | $69.99 |  | 60 | `images/deck-paint-splatter.png` |
| 9 | SK8-DECK-009 | Jungle Stalker Deck | Decks | $84.99 |  | 29 | `images/deck-jungle-tiger.png` |
| 10 | SK8-DECK-010 | Glitch Check Deck | Decks | $74.99 |  | 60 | `images/deck-glitch-checker.png` |
| 11 | SK8-DECK-011 | Aurora Wolf Deck | Decks | $84.99 |  | 43 | `images/deck-aurora-wolf.png` |
| 12 | SK8-DECK-012 | Snack Attack Sharks Deck | Decks | $64.99 |  | 46 | `images/deck-pastel-sharks.png` |
| 13 | SK8-COMP-001 | Neon Horizon Complete | Complete Skateboards | $189.99 |  | 25 | `images/complete-sunset-cruiser.png` |
| 14 | SK8-COMP-002 | Koi Current Street Pro Complete | Complete Skateboards | $219.99 |  | 52 | `images/complete-street-pro-koi.png` |
| 15 | SK8-COMP-003 | Snack Attack Youth Complete | Complete Skateboards | $129.99 | $149.99 | 28 | `images/complete-beginner-pastel-sharks.png` |
| 16 | SK8-COMP-004 | Galaxy Night Complete | Complete Skateboards | $229.99 |  | 11 | `images/complete-galaxy-night.png` |
| 17 | SK8-COMP-005 | Jungle Gold Complete | Complete Skateboards | $209.99 |  | 59 | `images/complete-tiger-gold.png` |
| 18 | SK8-COMP-006 | Pixel Dragon Complete | Complete Skateboards | $199.99 |  | 12 | `images/complete-pixel-dragon.png` |
| 19 | SK8-COMP-007 | Aurora Wolf Complete | Complete Skateboards | $209.99 |  | 53 | `images/complete-aurora-wolf.png` |
| 20 | SK8-COMP-008 | Glitch Check Complete | Complete Skateboards | $199.99 | $219.99 | 39 | `images/complete-glitch-checker.png` |
| 21 | SK8-TRCK-001 | Sk8-Estate Standard Trucks: Raw | Trucks | $64.99 |  | 42 | `images/trucks-raw-silver.png` |
| 22 | SK8-TRCK-002 | Sk8-Estate Standard Trucks: Matte Black | Trucks | $69.99 |  | 72 | `images/trucks-matte-black.png` |
| 23 | SK8-TRCK-003 | Sk8-Estate Standard Trucks: Gold | Trucks | $74.99 |  | 43 | `images/trucks-gold.png` |
| 24 | SK8-TRCK-004 | Sk8-Estate Standard Trucks: Candy Red | Trucks | $69.99 |  | 58 | `images/trucks-candy-red.png` |
| 25 | SK8-TRCK-005 | Sk8-Estate Standard Trucks: Teal | Trucks | $69.99 | $79.99 | 30 | `images/trucks-teal-blue.png` |
| 26 | SK8-TRCK-006 | Sk8-Estate Spectrum Trucks: Oil Slick | Trucks | $89.99 |  | 75 | `images/trucks-oil-slick.png` |
| 27 | SK8-WHL-001 | Sk8-Estate Classics 54mm 99A | Wheels | $44.99 |  | 8 | `images/wheels-classic-white.png` |
| 28 | SK8-WHL-002 | Sk8-Estate Glide Cruiser 60mm 78A | Wheels | $54.99 |  | 51 | `images/wheels-translucent-orange-cruiser.png` |
| 29 | SK8-WHL-003 | Sk8-Estate Cotton Candy Swirl 52mm 90A | Wheels | $49.99 |  | 25 | `images/wheels-cotton-candy-swirl.png` |
| 30 | SK8-WHL-004 | Sk8-Estate Afterglow 54mm 99A | Wheels | $54.99 |  | 15 | `images/wheels-glow-green.png` |
| 31 | SK8-WHL-005 | Sk8-Estate Watermelon 53mm 99A | Wheels | $49.99 |  | 37 | `images/wheels-watermelon.png` |
| 32 | SK8-WHL-006 | Sk8-Estate Galaxy 54mm 99A | Wheels | $54.99 |  | 54 | `images/wheels-galaxy-speckle.png` |
| 33 | SK8-WHL-007 | Sk8-Estate Split Pour 53mm 101A | Wheels | $52.99 |  | 56 | `images/wheels-yin-yang.png` |
| 34 | SK8-WHL-008 | Sk8-Estate Bloodshot 54mm 99A | Wheels | $49.99 |  | 48 | `images/wheels-eyeball.png` |
| 35 | SK8-WHL-009 | Sk8-Estate Amber Gum 56mm 97A | Wheels | $49.99 |  | 40 | `images/wheels-gum-amber.png` |
| 36 | SK8-WHL-010 | Sk8-Estate Conical Neon 52mm 101A | Wheels | $52.99 |  | 31 | `images/wheels-neon-yellow-conical.png` |
| 37 | SK8-WHL-011 | Sk8-Estate Camo Pour 54mm 99A | Wheels | $49.99 | $59.99 | 57 | `images/wheels-camo-pour.png` |
| 38 | SK8-WHL-012 | Sk8-Estate Pizza Party 53mm 99A | Wheels | $49.99 |  | 46 | `images/wheels-pizza.png` |
| 39 | SK8-GRIP-001 | Sk8-Estate Classic Black Sheet | Grip Tape | $11.99 |  | 15 | `images/griptape-black-sheet.png` |
| 40 | SK8-GRIP-002 | Sk8-Estate Clear Sheet | Grip Tape | $16.99 |  | 27 | `images/griptape-clear.png` |
| 41 | SK8-GRIP-003 | Sk8-Estate Blue Camo Sheet | Grip Tape | $14.99 |  | 44 | `images/griptape-blue-camo.png` |
| 42 | SK8-GRIP-004 | Sk8-Estate Perforated Red Sheet | Grip Tape | $13.99 |  | 54 | `images/griptape-perforated-red.png` |
| 43 | SK8-BRG-001 | Sk8-Estate ABEC-7 Bearings | Bearings | $24.99 |  | 56 | `images/bearings-abec7-red-shields.png` |
| 44 | SK8-BRG-002 | Sk8-Estate Ceramic Pro Bearings | Bearings | $79.99 | $99.99 | 16 | `images/bearings-ceramic-tin.png` |
| 45 | SK8-BRG-003 | Sk8-Estate Bearing Cleaning Kit | Bearings | $19.99 |  | 18 | `images/bearings-cleaning-kit.png` |
| 46 | SK8-TOOL-001 | Shop T-Tool | Tools & Hardware | $17.99 |  | 35 | `images/tool-skate-t-tool.png` |
| 47 | SK8-TOOL-002 | Shop Y-Tool | Tools & Hardware | $21.99 |  | 56 | `images/tool-y-multitool.png` |
| 48 | SK8-TOOL-003 | Mounting Hardware 1" Phillips | Tools & Hardware | $5.99 |  | 47 | `images/hardware-mounting-bolts.png` |
| 49 | SK8-TOOL-004 | 1/8" Rubber Riser Pads | Tools & Hardware | $7.99 |  | 36 | `images/riser-pads.png` |
| 50 | SK8-TOOL-005 | Purple Bushing Kit 90A | Tools & Hardware | $14.99 |  | 18 | `images/bushings-set.png` |
| 51 | SK8-SAFE-001 | Sk8-Estate Classic Helmet: Matte Black | Safety Gear | $69.99 |  | 17 | `images/helmet-matte-black.png` |
| 52 | SK8-SAFE-002 | Sk8-Estate Classic Helmet: Gloss Mint | Safety Gear | $69.99 |  | 56 | `images/helmet-gloss-mint.png` |
| 53 | SK8-SAFE-003 | Sk8-Estate Kids Helmet: Hot Rod Flames | Safety Gear | $49.99 | $59.99 | 38 | `images/helmet-kids-flames.png` |
| 54 | SK8-SAFE-004 | Sk8-Estate Pro Knee Pads | Safety Gear | $64.99 |  | 78 | `images/pads-knee-pro.png` |
| 55 | SK8-SAFE-005 | Sk8-Estate Elbow Pads | Safety Gear | $34.99 |  | 55 | `images/pads-elbow.png` |
| 56 | SK8-SAFE-006 | Sk8-Estate Wrist Guards | Safety Gear | $29.99 |  | 3 | `images/pads-wrist-guards.png` |
| 57 | SK8-SAFE-007 | Sk8-Estate Youth 3-Pack | Safety Gear | $44.99 | $54.99 | 11 | `images/pads-3pack-youth.png` |
| 58 | SK8-SAFE-008 | Sk8-Estate Slide Gloves | Safety Gear | $54.99 |  | 55 | `images/gloves-slide.png` |
| 59 | SK8-APP-001 | Board Icon Heavyweight Tee | Apparel | $34.99 |  | 91 | `images/tee-black-classic.png` |
| 60 | SK8-APP-002 | Koi Current Tee | Apparel | $39.99 |  | 91 | `images/tee-white-koi.png` |
| 61 | SK8-APP-003 | Spiral Tie-Dye Tee | Apparel | $36.99 |  | 82 | `images/tee-tie-dye.png` |
| 62 | SK8-APP-004 | Treeline Pullover Hoodie | Apparel | $79.99 |  | 88 | `images/hoodie-forest-green.png` |
| 63 | SK8-APP-005 | Checkmate Zip Hoodie | Apparel | $84.99 | $94.99 | 76 | `images/hoodie-checker-sleeves.png` |
| 64 | SK8-APP-006 | Fade Out Crewneck | Apparel | $69.99 |  | 52 | `images/crewneck-sunset.png` |
| 65 | SK8-APP-007 | Loose Cargo Skate Pants | Apparel | $89.99 |  | 39 | `images/pants-cargo-skate.png` |
| 66 | SK8-APP-008 | Baggy Denim Skate Shorts | Apparel | $59.99 |  | 80 | `images/shorts-denim.png` |
| 67 | SK8-HEAD-001 | Safety Orange Cuffed Beanie | Headwear | $24.99 |  | 16 | `images/beanie-orange.png` |
| 68 | SK8-HEAD-002 | Camp 5-Panel Cap | Headwear | $32.99 |  | 37 | `images/cap-5panel-navy.png` |
| 69 | SK8-HEAD-003 | Woodland Bucket Hat | Headwear | $29.99 |  | 9 | `images/bucket-hat-camo.png` |
| 70 | SK8-FOOT-001 | Crew Sock 3-Pack | Footwear & Socks | $19.99 |  | 36 | `images/socks-3pack.png` |
| 71 | SK8-FOOT-002 | Sk8-Estate Vulc Low: Grey Suede | Footwear & Socks | $99.99 |  | 88 | `images/shoes-suede-low.png` |
| 72 | SK8-FOOT-003 | Sk8-Estate Vulc Hi: Black Canvas | Footwear & Socks | $89.99 |  | 104 | `images/shoes-canvas-high.png` |
| 73 | SK8-ACC-001 | Curb Wax: Teal Swirl | Accessories | $8.99 |  | 55 | `images/skate-wax-bar.png` |
| 74 | SK8-ACC-002 | Roll-Top Skate Pack | Accessories | $119.99 |  | 26 | `images/backpack-skate.png` |
| 75 | SK8-ACC-003 | Oak Deck Wall Rack | Accessories | $39.99 |  | 29 | `images/deck-wall-rack.png` |
| 76 | SK8-ACC-004 | Shop Sticker Pack | Accessories | $6.99 |  | 24 | `images/sticker-pack.png` |
| 77 | SK8-ACC-005 | Backyard Rail & Cone Kit | Accessories | $149.99 | $179.99 | 11 | `images/rail-cones-kit.png` |

## Product details

### Decks

#### Cosmic Kraken Deck

![Cosmic Kraken Deck](images/deck-cosmic-octopus.png)

- **SKU:** SK8-DECK-001 · **Brand:** Sk8-Estate · **Colour:** Purple
- **Price:** $84.99 CAD · ⭐ Featured
- **Rating:** 4.1 / 5 (381 reviews) · **Stock:** 29 units
- **Summary:** A deep-space octopus wraps the galaxy on this pro-shape popsicle.

Our best-selling artist series graphic. A violet kraken drifts through ringed planets and star fields, heat-transferred in full colour onto 7-ply Canadian maple with a medium concave that locks in flip tricks.

**Specs:** construction: 7-ply Canadian hard rock maple; concave: Medium; shape: Popsicle; length in: 31.75-32.5; wheelbase in: 14.0-14.5

**Width options:** 7.75 (3), 8.0 (6), 8.25 (12), 8.5 (8)

**Tags:** artist-series,space,purple,bestseller

#### Koi Current Deck

![Koi Current Deck](images/deck-koi-wave.png)

- **SKU:** SK8-DECK-002 · **Brand:** Sk8-Estate · **Colour:** Indigo
- **Price:** $79.99 CAD
- **Rating:** 3.9 / 5 (51 reviews) · **Stock:** 56 units
- **Summary:** Woodblock-style koi leaping through indigo surf.

Inspired by classic Japanese woodblock prints, this koi graphic pops against crashing indigo waves. Steady medium concave and a mellow kick make it an all-terrain street and park board.

**Specs:** construction: 7-ply Canadian hard rock maple; concave: Medium; shape: Popsicle; length in: 31.75-32.5; wheelbase in: 14.0-14.5

**Width options:** 7.75 (3), 8.0 (30), 8.25 (3), 8.5 (20)

**Tags:** japanese,koi,waves,artist-series

#### Neon Horizon Deck

![Neon Horizon Deck](images/deck-synthwave-sunset.png)

- **SKU:** SK8-DECK-003 · **Brand:** Sk8-Estate · **Colour:** Pink/Cyan
- **Price:** $79.99 CAD · ⭐ Featured
- **Rating:** 4.5 / 5 (370 reviews) · **Stock:** 46 units
- **Summary:** Retro synthwave sunset over a glowing grid.

A love letter to 1980s arcade nights: striped neon sun, silhouetted palms and an endless cyan grid. Responsive pop and a slightly steeper tail for quick ollies.

**Specs:** construction: 7-ply Canadian hard rock maple; concave: Medium; shape: Popsicle; length in: 31.75-32.5; wheelbase in: 14.0-14.5

**Width options:** 7.75 (8), 8.0 (8), 8.25 (30), 8.5 (0)

**Tags:** retro,synthwave,neon,80s

#### Mesa Howl Deck

![Mesa Howl Deck](images/deck-desert-coyote.png)

- **SKU:** SK8-DECK-004 · **Brand:** Sk8-Estate · **Colour:** Terracotta
- **Price:** $74.99 CAD
- **Rating:** 4.5 / 5 (418 reviews) · **Stock:** 83 units
- **Summary:** A lone coyote calls out over the desert at dusk.

Warm terracotta and violet tones capture the last light over a saguaro-dotted mesa. Flat-illustration style that looks better the more it gets scratched up.

**Specs:** construction: 7-ply Canadian hard rock maple; concave: Medium; shape: Popsicle; length in: 31.75-32.5; wheelbase in: 14.0-14.5

**Width options:** 7.75 (30), 8.0 (20), 8.25 (8), 8.5 (25)

**Tags:** desert,coyote,southwest

#### Maple Fall Deck

![Maple Fall Deck](images/deck-maple-leaf-fall.png)

- **SKU:** SK8-DECK-005 · **Brand:** Sk8-Estate · **Colour:** Red/Gold
- **Price:** $74.99 CAD (was $84.99)
- **Rating:** 4.2 / 5 (114 reviews) · **Stock:** 40 units
- **Summary:** A blaze of red and gold maple leaves. Proudly Canadian.

A dense autumn pattern of red, orange and gold maple leaves over deep brown. Pressed from Canadian hard rock maple, naturally.

**Specs:** construction: 7-ply Canadian hard rock maple; concave: Medium; shape: Popsicle; length in: 31.75-32.5; wheelbase in: 14.0-14.5

**Width options:** 7.75 (0), 8.0 (5), 8.25 (20), 8.5 (15)

**Tags:** canada,maple,autumn,pattern

#### Pixel Dragon Deck

![Pixel Dragon Deck](images/deck-pixel-dragon.png)

- **SKU:** SK8-DECK-006 · **Brand:** Sk8-Estate · **Colour:** Blue/Green
- **Price:** $79.99 CAD
- **Rating:** 4.0 / 5 (180 reviews) · **Stock:** 41 units
- **Summary:** 8-bit dragon torching a pixel castle.

Press start. A green 8-bit dragon breathes pixel fire over a castle on a cliff, printed in bright retro arcade colours. A favourite with younger riders and gamers.

**Specs:** construction: 7-ply Canadian hard rock maple; concave: Medium; shape: Popsicle; length in: 31.75-32.5; wheelbase in: 14.0-14.5

**Width options:** 7.75 (15), 8.0 (3), 8.25 (3), 8.5 (20)

**Tags:** pixel-art,gaming,dragon,retro

#### Timberline Engraved Deck

![Timberline Engraved Deck](images/deck-natural-mountain-engraved.png)

- **SKU:** SK8-DECK-007 · **Brand:** Sk8-Estate · **Colour:** Natural
- **Price:** $89.99 CAD · ⭐ Featured
- **Rating:** 4.0 / 5 (197 reviews) · **Stock:** 73 units
- **Summary:** Laser-engraved mountains on bare maple.

Minimal and premium: a fine laser-engraved mountain range and pine treeline on natural, clear-coated maple. Every board shows its own wood grain.

**Specs:** construction: 7-ply Canadian hard rock maple; concave: Medium; shape: Popsicle; length in: 31.75-32.5; wheelbase in: 14.0-14.5

**Width options:** 7.75 (12), 8.0 (6), 8.25 (25), 8.5 (30)

**Tags:** minimal,engraved,natural,mountains,premium

#### Splatter Bomb Deck

![Splatter Bomb Deck](images/deck-paint-splatter.png)

- **SKU:** SK8-DECK-008 · **Brand:** Sk8-Estate · **Colour:** Black/Multi
- **Price:** $69.99 CAD
- **Rating:** 4.5 / 5 (364 reviews) · **Stock:** 60 units
- **Summary:** Electric drips and splatters on matte black.

Electric blue, hot pink, lime and yellow paint drips across a matte black bottom. Loud, fun and built for daily abuse.

**Specs:** construction: 7-ply Canadian hard rock maple; concave: Medium; shape: Popsicle; length in: 31.75-32.5; wheelbase in: 14.0-14.5

**Width options:** 7.75 (3), 8.0 (30), 8.25 (12), 8.5 (15)

**Tags:** graffiti,paint,neon,abstract

#### Jungle Stalker Deck

![Jungle Stalker Deck](images/deck-jungle-tiger.png)

- **SKU:** SK8-DECK-009 · **Brand:** Sk8-Estate · **Colour:** Green/Orange
- **Price:** $84.99 CAD
- **Rating:** 5.0 / 5 (123 reviews) · **Stock:** 29 units
- **Summary:** A Bengal tiger watches from the jungle.

A richly painted Bengal tiger peers through tropical leaves. A heavier-duty layup for riders who like rails and stairs.

**Specs:** construction: 7-ply Canadian hard rock maple; concave: Medium; shape: Popsicle; length in: 31.75-32.5; wheelbase in: 14.0-14.5

**Width options:** 7.75 (3), 8.0 (6), 8.25 (8), 8.5 (12)

**Tags:** tiger,jungle,animal,artist-series

#### Glitch Check Deck

![Glitch Check Deck](images/deck-glitch-checker.png)

- **SKU:** SK8-DECK-010 · **Brand:** Sk8-Estate · **Colour:** Black/White
- **Price:** $74.99 CAD
- **Rating:** 4.6 / 5 (190 reviews) · **Stock:** 60 units
- **Summary:** Classic checkerboard with a digital glitch.

The checkerboard you know, broken up by RGB glitch shifts. Classic popsicle with a medium concave.

**Specs:** construction: 7-ply Canadian hard rock maple; concave: Medium; shape: Popsicle; length in: 31.75-32.5; wheelbase in: 14.0-14.5

**Width options:** 7.75 (3), 8.0 (20), 8.25 (12), 8.5 (25)

**Tags:** checkerboard,glitch,black-and-white

#### Aurora Wolf Deck

![Aurora Wolf Deck](images/deck-aurora-wolf.png)

- **SKU:** SK8-DECK-011 · **Brand:** Sk8-Estate · **Colour:** Green/Violet
- **Price:** $84.99 CAD · ⭐ Featured
- **Rating:** 4.6 / 5 (363 reviews) · **Stock:** 43 units
- **Summary:** A grey wolf howls under the northern lights.

Swirling green and violet aurora over a snowy ridge and a howling grey wolf. Inspired by northern Canadian winters.

**Specs:** construction: 7-ply Canadian hard rock maple; concave: Medium; shape: Popsicle; length in: 31.75-32.5; wheelbase in: 14.0-14.5

**Width options:** 7.75 (5), 8.0 (15), 8.25 (15), 8.5 (8)

**Tags:** wolf,aurora,canada,winter

#### Snack Attack Sharks Deck

![Snack Attack Sharks Deck](images/deck-pastel-sharks.png)

- **SKU:** SK8-DECK-012 · **Brand:** Sk8-Estate · **Colour:** Pastel
- **Price:** $64.99 CAD
- **Rating:** 4.1 / 5 (198 reviews) · **Stock:** 46 units
- **Summary:** Cute pastel sharks in a repeating pattern.

Friendly pink, mint and baby blue cartoon sharks. Offered in youth and narrow sizes, perfect for first boards.

**Specs:** construction: 7-ply Canadian hard rock maple; concave: Medium; shape: Popsicle; length in: 31.75-32.5; wheelbase in: 14.0-14.5

**Width options:** 7.0 (3), 7.5 (5), 7.75 (30), 8.0 (8)

**Tags:** kids,sharks,pastel,youth

### Complete Skateboards

#### Neon Horizon Complete

![Neon Horizon Complete](images/complete-sunset-cruiser.png)

- **SKU:** SK8-COMP-001 · **Brand:** Sk8-Estate · **Colour:** Pink/Cyan
- **Price:** $189.99 CAD · ⭐ Featured
- **Rating:** 5.0 / 5 (331 reviews) · **Stock:** 25 units
- **Summary:** Synthwave deck, raw trucks and soft orange cruiser wheels.

A smooth-rolling street setup on our Neon Horizon deck with raw silver trucks and 60mm 78A translucent orange wheels. Ready to ride out of the box.

**Specs:** deck width in: 8.25; trucks: Sk8-Estate 149 Raw Silver; wheels: Sk8-Estate 60mm 78A Translucent Orange; bearings: Sk8-Estate ABEC-7; grip: Sk8-Estate Classic Black

**Tags:** complete,street,synthwave,soft-wheels

#### Koi Current Street Pro Complete

![Koi Current Street Pro Complete](images/complete-street-pro-koi.png)

- **SKU:** SK8-COMP-002 · **Brand:** Sk8-Estate · **Colour:** Indigo
- **Price:** $219.99 CAD · ⭐ Featured
- **Rating:** 4.5 / 5 (354 reviews) · **Stock:** 52 units
- **Summary:** Pro-spec street setup on the Koi Current deck.

Pro components throughout: matte black trucks, 54mm 99A off-white street wheels and ceramic bearings. Built for ledges, stairs and everything in between.

**Specs:** deck width in: 8.0; trucks: Sk8-Estate 139 Matte Black; wheels: Sk8-Estate 54mm 99A Classic White; bearings: Sk8-Estate Ceramic; grip: Sk8-Estate Classic Black

**Tags:** complete,street,pro,koi

#### Snack Attack Youth Complete

![Snack Attack Youth Complete](images/complete-beginner-pastel-sharks.png)

- **SKU:** SK8-COMP-003 · **Brand:** Sk8-Estate · **Colour:** Pastel
- **Price:** $129.99 CAD (was $149.99)
- **Rating:** 4.8 / 5 (401 reviews) · **Stock:** 28 units
- **Summary:** Beginner-friendly complete with soft swirl wheels.

A narrower 7.5" board that's easy to control, with teal trucks and soft 52mm 90A swirl wheels for a forgiving ride. A great first board for ages 6 to 10.

**Specs:** deck width in: 7.5; trucks: Sk8-Estate 129 Teal Blue; wheels: Sk8-Estate 52mm 90A Cotton Candy Swirl; bearings: Sk8-Estate ABEC-5; grip: Sk8-Estate Classic Black

**Tags:** complete,kids,beginner,youth

#### Galaxy Night Complete

![Galaxy Night Complete](images/complete-galaxy-night.png)

- **SKU:** SK8-COMP-004 · **Brand:** Sk8-Estate · **Colour:** Purple
- **Price:** $229.99 CAD · ⭐ Featured
- **Rating:** 4.2 / 5 (20 reviews) · **Stock:** 11 units
- **Summary:** Kraken deck, oil-slick trucks and galaxy wheels.

Our flashiest setup: Cosmic Kraken deck, iridescent oil-slick trucks and galaxy speckle wheels. Turns heads at every session.

**Specs:** deck width in: 8.25; trucks: Sk8-Estate 149 Oil Slick; wheels: Sk8-Estate 54mm 99A Galaxy; bearings: Sk8-Estate Ceramic; grip: Sk8-Estate Classic Black

**Tags:** complete,space,limited

#### Jungle Gold Complete

![Jungle Gold Complete](images/complete-tiger-gold.png)

- **SKU:** SK8-COMP-005 · **Brand:** Sk8-Estate · **Colour:** Green/Gold
- **Price:** $209.99 CAD
- **Rating:** 4.2 / 5 (141 reviews) · **Stock:** 59 units
- **Summary:** Tiger deck with gold trucks and amber gum wheels.

Jungle Stalker deck matched with gold trucks and translucent amber wheels. A bold park setup.

**Specs:** deck width in: 8.5; trucks: Sk8-Estate 149 Gold; wheels: Sk8-Estate 56mm 97A Amber Gum; bearings: Sk8-Estate ABEC-7; grip: Sk8-Estate Classic Black

**Tags:** complete,tiger,gold,park

#### Pixel Dragon Complete

![Pixel Dragon Complete](images/complete-pixel-dragon.png)

- **SKU:** SK8-COMP-006 · **Brand:** Sk8-Estate · **Colour:** Blue/Red
- **Price:** $199.99 CAD · ⭐ Featured
- **Rating:** 4.1 / 5 (294 reviews) · **Stock:** 12 units
- **Summary:** 8-bit dragon deck, candy red trucks and glow wheels.

A fun, modern street complete on the Pixel Dragon deck with candy red trucks and glow-in-the-dark Afterglow wheels. Bright, playful and ready to ride.

**Specs:** deck width in: 8.0; trucks: Sk8-Estate 139 Candy Red; wheels: Sk8-Estate 54mm 99A Afterglow; bearings: Sk8-Estate ABEC-7; grip: Sk8-Estate Classic Black

**Tags:** complete,street,pixel-art,gaming

#### Aurora Wolf Complete

![Aurora Wolf Complete](images/complete-aurora-wolf.png)

- **SKU:** SK8-COMP-007 · **Brand:** Sk8-Estate · **Colour:** Green/Violet
- **Price:** $209.99 CAD
- **Rating:** 4.2 / 5 (339 reviews) · **Stock:** 53 units
- **Summary:** Northern lights deck with teal trucks and classic white wheels.

The Aurora Wolf deck set up with satin teal trucks and fast 54mm 99A white street wheels. A modern all-terrain setup for street and park.

**Specs:** deck width in: 8.25; trucks: Sk8-Estate 149 Teal Blue; wheels: Sk8-Estate 54mm 99A Classic White; bearings: Sk8-Estate ABEC-7; grip: Sk8-Estate Classic Black

**Tags:** complete,street,wolf,canada

#### Glitch Check Complete

![Glitch Check Complete](images/complete-glitch-checker.png)

- **SKU:** SK8-COMP-008 · **Brand:** Sk8-Estate · **Colour:** Black/White
- **Price:** $199.99 CAD (was $219.99)
- **Rating:** 4.3 / 5 (333 reviews) · **Stock:** 39 units
- **Summary:** Glitched checkerboard deck, raw trucks and split-pour wheels.

Our Glitch Check deck with raw silver trucks and black-and-white split-pour wheels. Clean, classic and built for daily street sessions.

**Specs:** deck width in: 8.0; trucks: Sk8-Estate 139 Raw Silver; wheels: Sk8-Estate 53mm 101A Split Pour; bearings: Sk8-Estate ABEC-7; grip: Sk8-Estate Classic Black

**Tags:** complete,street,checkerboard

### Trucks

#### Sk8-Estate Standard Trucks: Raw

![Sk8-Estate Standard Trucks: Raw](images/trucks-raw-silver.png)

- **SKU:** SK8-TRCK-001 · **Brand:** Sk8-Estate · **Colour:** Raw Silver
- **Price:** $64.99 CAD
- **Rating:** 4.1 / 5 (385 reviews) · **Stock:** 42 units
- **Summary:** Raw Silver trucks, sold as a pair.

The classic. Raw polished aluminum with white bushings, a stable turn and a hollow-free forged kingpin.

**Specs:** material: Cast aluminum hanger and baseplate; kingpin: Forged steel; axle: Chromoly 8mm; bushings: Medium 92A

**Size options:** 129 (7.5-8.0") (25), 139 (8.0-8.25") (5), 149 (8.25-8.75") (12)

**Tags:** trucks,raw-silver

#### Sk8-Estate Standard Trucks: Matte Black

![Sk8-Estate Standard Trucks: Matte Black](images/trucks-matte-black.png)

- **SKU:** SK8-TRCK-002 · **Brand:** Sk8-Estate · **Colour:** Matte Black
- **Price:** $69.99 CAD · ⭐ Featured
- **Rating:** 4.7 / 5 (223 reviews) · **Stock:** 72 units
- **Summary:** Matte Black trucks, sold as a pair.

Matte black powder coat for a stealth look. Black 92A bushings tuned for responsive turning.

**Specs:** material: Cast aluminum hanger and baseplate; kingpin: Forged steel; axle: Chromoly 8mm; bushings: Medium 92A

**Size options:** 129 (7.5-8.0") (30), 139 (8.0-8.25") (30), 149 (8.25-8.75") (12)

**Tags:** trucks,matte-black

#### Sk8-Estate Standard Trucks: Gold

![Sk8-Estate Standard Trucks: Gold](images/trucks-gold.png)

- **SKU:** SK8-TRCK-003 · **Brand:** Sk8-Estate · **Colour:** Gold
- **Price:** $74.99 CAD
- **Rating:** 5.0 / 5 (74 reviews) · **Stock:** 43 units
- **Summary:** Gold trucks, sold as a pair.

Anodized gold hangers and baseplates with yellow bushings. Flashy and tough.

**Specs:** material: Cast aluminum hanger and baseplate; kingpin: Forged steel; axle: Chromoly 8mm; bushings: Medium 92A

**Size options:** 129 (7.5-8.0") (20), 139 (8.0-8.25") (15), 149 (8.25-8.75") (8)

**Tags:** trucks,gold

#### Sk8-Estate Standard Trucks: Candy Red

![Sk8-Estate Standard Trucks: Candy Red](images/trucks-candy-red.png)

- **SKU:** SK8-TRCK-004 · **Brand:** Sk8-Estate · **Colour:** Candy Red
- **Price:** $69.99 CAD
- **Rating:** 4.7 / 5 (60 reviews) · **Stock:** 58 units
- **Summary:** Candy Red trucks, sold as a pair.

Glossy candy-apple red powder coat with matching red bushings.

**Specs:** material: Cast aluminum hanger and baseplate; kingpin: Forged steel; axle: Chromoly 8mm; bushings: Medium 92A

**Size options:** 129 (7.5-8.0") (30), 139 (8.0-8.25") (25), 149 (8.25-8.75") (3)

**Tags:** trucks,candy-red

#### Sk8-Estate Standard Trucks: Teal

![Sk8-Estate Standard Trucks: Teal](images/trucks-teal-blue.png)

- **SKU:** SK8-TRCK-005 · **Brand:** Sk8-Estate · **Colour:** Teal Blue
- **Price:** $69.99 CAD (was $79.99)
- **Rating:** 4.6 / 5 (201 reviews) · **Stock:** 30 units
- **Summary:** Teal Blue trucks, sold as a pair.

Satin teal powder coat with blue bushings. Pairs well with pastel wheels.

**Specs:** material: Cast aluminum hanger and baseplate; kingpin: Forged steel; axle: Chromoly 8mm; bushings: Medium 92A

**Size options:** 129 (7.5-8.0") (5), 139 (8.0-8.25") (5), 149 (8.25-8.75") (20)

**Tags:** trucks,teal-blue

#### Sk8-Estate Spectrum Trucks: Oil Slick

![Sk8-Estate Spectrum Trucks: Oil Slick](images/trucks-oil-slick.png)

- **SKU:** SK8-TRCK-006 · **Brand:** Sk8-Estate · **Colour:** Oil Slick
- **Price:** $89.99 CAD · ⭐ Featured
- **Rating:** 4.2 / 5 (287 reviews) · **Stock:** 75 units
- **Summary:** Oil Slick trucks, sold as a pair.

Limited-run iridescent anodized finish that shifts purple, blue, green and gold in the light.

**Specs:** material: Cast aluminum hanger and baseplate; kingpin: Forged steel; axle: Chromoly 8mm; bushings: Medium 92A

**Size options:** 129 (7.5-8.0") (20), 139 (8.0-8.25") (25), 149 (8.25-8.75") (30)

**Tags:** trucks,oil-slick

### Wheels

#### Sk8-Estate Classics 54mm 99A

![Sk8-Estate Classics 54mm 99A](images/wheels-classic-white.png)

- **SKU:** SK8-WHL-001 · **Brand:** Sk8-Estate · **Colour:** Off-White
- **Price:** $44.99 CAD
- **Rating:** 4.6 / 5 (62 reviews) · **Stock:** 8 units
- **Summary:** Plain off-white street wheels.

No graphic, no gimmick. Fast, flat-spot resistant urethane for skatepark and street.

**Specs:** diameter mm: 54; durometer: 99A; shape: Classic; pack: Set of 4; core: Solid

**Tags:** wheels,street,classic,white

#### Sk8-Estate Glide Cruiser 60mm 78A

![Sk8-Estate Glide Cruiser 60mm 78A](images/wheels-translucent-orange-cruiser.png)

- **SKU:** SK8-WHL-002 · **Brand:** Sk8-Estate · **Colour:** Translucent Orange
- **Price:** $54.99 CAD · ⭐ Featured
- **Rating:** 4.9 / 5 (388 reviews) · **Stock:** 51 units
- **Summary:** Soft translucent cruiser wheels.

Soft, grippy 78A urethane that eats cracks and pebbles. Ideal for cruisers and commuting.

**Specs:** diameter mm: 60; durometer: 78A; shape: Wide; pack: Set of 4; core: Solid

**Tags:** wheels,cruiser,soft,translucent

#### Sk8-Estate Cotton Candy Swirl 52mm 90A

![Sk8-Estate Cotton Candy Swirl 52mm 90A](images/wheels-cotton-candy-swirl.png)

- **SKU:** SK8-WHL-003 · **Brand:** Sk8-Estate · **Colour:** Pink/Blue
- **Price:** $49.99 CAD
- **Rating:** 4.7 / 5 (178 reviews) · **Stock:** 25 units
- **Summary:** Pink and blue marbled swirl wheels.

Hand-poured swirls make every set one of a kind. 90A is a sweet spot for rough ground and smooth parks.

**Specs:** diameter mm: 52; durometer: 90A; shape: Classic; pack: Set of 4; core: Solid

**Tags:** wheels,swirl,pastel,hybrid

#### Sk8-Estate Afterglow 54mm 99A

![Sk8-Estate Afterglow 54mm 99A](images/wheels-glow-green.png)

- **SKU:** SK8-WHL-004 · **Brand:** Sk8-Estate · **Colour:** Lime Green
- **Price:** $54.99 CAD · ⭐ Featured
- **Rating:** 4.2 / 5 (84 reviews) · **Stock:** 15 units
- **Summary:** Glow-in-the-dark lime urethane.

Charge them in the sun and roll into the night. Phosphorescent urethane with a sunburst face graphic.

**Specs:** diameter mm: 54; durometer: 99A; shape: Classic; pack: Set of 4; core: Solid

**Tags:** wheels,glow,night,neon

#### Sk8-Estate Watermelon 53mm 99A

![Sk8-Estate Watermelon 53mm 99A](images/wheels-watermelon.png)

- **SKU:** SK8-WHL-005 · **Brand:** Sk8-Estate · **Colour:** Green/Red
- **Price:** $49.99 CAD
- **Rating:** 3.9 / 5 (373 reviews) · **Stock:** 37 units
- **Summary:** Juicy watermelon design, seeds included.

Green rind, red core, black seeds. Summer's favourite set.

**Specs:** diameter mm: 53; durometer: 99A; shape: Classic; pack: Set of 4; core: Solid

**Tags:** wheels,fruit,fun,summer

#### Sk8-Estate Galaxy 54mm 99A

![Sk8-Estate Galaxy 54mm 99A](images/wheels-galaxy-speckle.png)

- **SKU:** SK8-WHL-006 · **Brand:** Sk8-Estate · **Colour:** Navy/Purple
- **Price:** $54.99 CAD
- **Rating:** 4.2 / 5 (260 reviews) · **Stock:** 54 units
- **Summary:** Navy urethane with stars and nebula swirls.

Deep navy with white star flecks and purple nebula pours. Matches the Cosmic Kraken deck.

**Specs:** diameter mm: 54; durometer: 99A; shape: Classic; pack: Set of 4; core: Solid

**Tags:** wheels,space,galaxy,speckle

#### Sk8-Estate Split Pour 53mm 101A

![Sk8-Estate Split Pour 53mm 101A](images/wheels-yin-yang.png)

- **SKU:** SK8-WHL-007 · **Brand:** Sk8-Estate · **Colour:** Black/White
- **Price:** $52.99 CAD
- **Rating:** 4.1 / 5 (58 reviews) · **Stock:** 56 units
- **Summary:** Half black, half white split pour.

Two urethanes poured side by side for a crisp split. Extra-hard 101A for slides on smooth concrete.

**Specs:** diameter mm: 53; durometer: 101A; shape: Classic; pack: Set of 4; core: Solid

**Tags:** wheels,split,black-and-white,hard

#### Sk8-Estate Bloodshot 54mm 99A

![Sk8-Estate Bloodshot 54mm 99A](images/wheels-eyeball.png)

- **SKU:** SK8-WHL-008 · **Brand:** Sk8-Estate · **Colour:** White
- **Price:** $49.99 CAD
- **Rating:** 4.2 / 5 (331 reviews) · **Stock:** 48 units
- **Summary:** Printed eyeball graphics. They're watching.

Bloodshot eyeballs with blue irises on bright white urethane.

**Specs:** diameter mm: 54; durometer: 99A; shape: Classic; pack: Set of 4; core: Solid

**Tags:** wheels,eyeball,graphic,spooky

#### Sk8-Estate Amber Gum 56mm 97A

![Sk8-Estate Amber Gum 56mm 97A](images/wheels-gum-amber.png)

- **SKU:** SK8-WHL-009 · **Brand:** Sk8-Estate · **Colour:** Amber
- **Price:** $49.99 CAD
- **Rating:** 4.6 / 5 (82 reviews) · **Stock:** 40 units
- **Summary:** Translucent amber gum urethane.

A retro amber gum tone with a slightly softer 97A for transition and bowls.

**Specs:** diameter mm: 56; durometer: 97A; shape: Wide; pack: Set of 4; core: Solid

**Tags:** wheels,gum,amber,transition

#### Sk8-Estate Conical Neon 52mm 101A

![Sk8-Estate Conical Neon 52mm 101A](images/wheels-neon-yellow-conical.png)

- **SKU:** SK8-WHL-010 · **Brand:** Sk8-Estate · **Colour:** Neon Yellow
- **Price:** $52.99 CAD
- **Rating:** 4.7 / 5 (280 reviews) · **Stock:** 31 units
- **Summary:** Conical shape for locking into grinds.

Tapered conical lip locks into feeble and smith grinds. Loud neon yellow.

**Specs:** diameter mm: 52; durometer: 101A; shape: Conical; pack: Set of 4; core: Solid

**Tags:** wheels,conical,street,neon

#### Sk8-Estate Camo Pour 54mm 99A

![Sk8-Estate Camo Pour 54mm 99A](images/wheels-camo-pour.png)

- **SKU:** SK8-WHL-011 · **Brand:** Sk8-Estate · **Colour:** Olive/Tan
- **Price:** $49.99 CAD (was $59.99)
- **Rating:** 4.9 / 5 (4 reviews) · **Stock:** 57 units
- **Summary:** Olive, tan and brown camo blotches.

Multi-colour pour in camouflage blotches. No two sets alike.

**Specs:** diameter mm: 54; durometer: 99A; shape: Classic; pack: Set of 4; core: Solid

**Tags:** wheels,camo,pour

#### Sk8-Estate Pizza Party 53mm 99A

![Sk8-Estate Pizza Party 53mm 99A](images/wheels-pizza.png)

- **SKU:** SK8-WHL-012 · **Brand:** Sk8-Estate · **Colour:** White
- **Price:** $49.99 CAD
- **Rating:** 4.3 / 5 (13 reviews) · **Stock:** 46 units
- **Summary:** Pepperoni slices on every face.

Cartoon pepperoni pizza on bright white urethane. Extra cheese not included.

**Specs:** diameter mm: 53; durometer: 99A; shape: Classic; pack: Set of 4; core: Solid

**Tags:** wheels,pizza,food,graphic

### Grip Tape

#### Sk8-Estate Classic Black Sheet

![Sk8-Estate Classic Black Sheet](images/griptape-black-sheet.png)

- **SKU:** SK8-GRIP-001 · **Brand:** Sk8-Estate · **Colour:** Black
- **Price:** $11.99 CAD · ⭐ Featured
- **Rating:** 4.9 / 5 (417 reviews) · **Stock:** 15 units
- **Summary:** Standard black grip, 9" x 33".

Coarse, long-lasting silicon carbide grit with air-release bubble-free backing.

**Specs:** size in: 9 x 33; grit: Coarse

**Tags:** grip,black,classic

#### Sk8-Estate Clear Sheet

![Sk8-Estate Clear Sheet](images/griptape-clear.png)

- **SKU:** SK8-GRIP-002 · **Brand:** Sk8-Estate · **Colour:** Clear
- **Price:** $16.99 CAD
- **Rating:** 4.2 / 5 (127 reviews) · **Stock:** 27 units
- **Summary:** Transparent grip that shows off your top ply.

Clear grit so wood grain or a top graphic shows through. Medium grit.

**Specs:** size in: 9 x 33; grit: Medium

**Tags:** grip,clear

#### Sk8-Estate Blue Camo Sheet

![Sk8-Estate Blue Camo Sheet](images/griptape-blue-camo.png)

- **SKU:** SK8-GRIP-003 · **Brand:** Sk8-Estate · **Colour:** Blue Camo
- **Price:** $14.99 CAD
- **Rating:** 4.9 / 5 (47 reviews) · **Stock:** 44 units
- **Summary:** Blue and grey camo print grip.

Printed camouflage grip with the same coarse bite as our classic.

**Specs:** size in: 9 x 33; grit: Coarse

**Tags:** grip,camo,printed

#### Sk8-Estate Perforated Red Sheet

![Sk8-Estate Perforated Red Sheet](images/griptape-perforated-red.png)

- **SKU:** SK8-GRIP-004 · **Brand:** Sk8-Estate · **Colour:** Red
- **Price:** $13.99 CAD
- **Rating:** 4.4 / 5 (39 reviews) · **Stock:** 54 units
- **Summary:** Bright red grip with air-release perforations.

Perforated for easy, bubble-free application. Stands out at the park.

**Specs:** size in: 9 x 33; grit: Coarse

**Tags:** grip,red,perforated

### Bearings

#### Sk8-Estate ABEC-7 Bearings

![Sk8-Estate ABEC-7 Bearings](images/bearings-abec7-red-shields.png)

- **SKU:** SK8-BRG-001 · **Brand:** Sk8-Estate · **Colour:** Red
- **Price:** $24.99 CAD · ⭐ Featured
- **Rating:** 4.5 / 5 (68 reviews) · **Stock:** 56 units
- **Summary:** Set of 8 with red shields and spacers.

Steel race bearings with removable red rubber shields. Includes 4 spacers.

**Specs:** rating: ABEC-7; pack: 8 bearings + 4 spacers; size: 608 (8mm bore)

**Tags:** bearings,abec-7

#### Sk8-Estate Ceramic Pro Bearings

![Sk8-Estate Ceramic Pro Bearings](images/bearings-ceramic-tin.png)

- **SKU:** SK8-BRG-002 · **Brand:** Sk8-Estate · **Colour:** Black
- **Price:** $79.99 CAD (was $99.99) · ⭐ Featured
- **Rating:** 4.6 / 5 (285 reviews) · **Stock:** 16 units
- **Summary:** Ceramic balls for maximum speed, in a travel tin.

Ceramic balls stay cooler and faster than steel and resist rust. Packed in a reusable tin.

**Specs:** balls: Ceramic; pack: 8 bearings; size: 608 (8mm bore)

**Tags:** bearings,ceramic,premium

#### Sk8-Estate Bearing Cleaning Kit

![Sk8-Estate Bearing Cleaning Kit](images/bearings-cleaning-kit.png)

- **SKU:** SK8-BRG-003 · **Brand:** Sk8-Estate · **Colour:** Clear
- **Price:** $19.99 CAD
- **Rating:** 4.2 / 5 (314 reviews) · **Stock:** 18 units
- **Summary:** Cleaning canister plus speed lube.

Shake-clean up to 8 bearings at once, then re-lube with the included speed oil. Bearings shown not included.

**Specs:** includes: Cleaning canister, 10ml lubricant

**Tags:** maintenance,cleaning

### Tools & Hardware

#### Shop T-Tool

![Shop T-Tool](images/tool-skate-t-tool.png)

- **SKU:** SK8-TOOL-001 · **Brand:** Sk8-Estate · **Colour:** Black
- **Price:** $17.99 CAD
- **Rating:** 5.0 / 5 (280 reviews) · **Stock:** 35 units
- **Summary:** The classic all-in-one skate tool.

3/8", 1/2" and 9/16" sockets plus a built-in hex key and Phillips driver.

**Specs:** sockets: 3/8, 1/2, 9/16 in; drivers: Phillips, hex

**Tags:** tool,essential

#### Shop Y-Tool

![Shop Y-Tool](images/tool-y-multitool.png)

- **SKU:** SK8-TOOL-002 · **Brand:** Sk8-Estate · **Colour:** Silver/Orange
- **Price:** $21.99 CAD
- **Rating:** 4.7 / 5 (106 reviews) · **Stock:** 56 units
- **Summary:** Y-shaped tool with fold-out bits.

Three sockets with a comfortable orange grip and fold-out Phillips and hex bits.

**Specs:** sockets: 3/8, 1/2, 9/16 in; drivers: Phillips, hex (fold-out)

**Tags:** tool,multitool

#### Mounting Hardware 1" Phillips

![Mounting Hardware 1" Phillips](images/hardware-mounting-bolts.png)

- **SKU:** SK8-TOOL-003 · **Brand:** Sk8-Estate · **Colour:** Black/Green
- **Price:** $5.99 CAD
- **Rating:** 4.4 / 5 (268 reviews) · **Stock:** 47 units
- **Summary:** 8 bolts and nylock nuts, plus one green locator bolt.

Black Phillips hardware with one neon green bolt so you always know your nose.

**Specs:** length in: 1; pack: 8 bolts + 8 nuts

**Length options:** 7/8" (12), 1" (20), 1-1/4" (15)

**Tags:** hardware,bolts

#### 1/8" Rubber Riser Pads

![1/8" Rubber Riser Pads](images/riser-pads.png)

- **SKU:** SK8-TOOL-004 · **Brand:** Sk8-Estate · **Colour:** Black
- **Price:** $7.99 CAD
- **Rating:** 4.0 / 5 (119 reviews) · **Stock:** 36 units
- **Summary:** Shock absorbing riser pads, pair.

Reduce vibration and add clearance for bigger wheels. Needs 1-1/8" hardware.

**Specs:** thickness in: 1/8; pack: 2

**Tags:** risers

#### Purple Bushing Kit 90A

![Purple Bushing Kit 90A](images/bushings-set.png)

- **SKU:** SK8-TOOL-005 · **Brand:** Sk8-Estate · **Colour:** Purple
- **Price:** $14.99 CAD
- **Rating:** 4.5 / 5 (121 reviews) · **Stock:** 18 units
- **Summary:** Barrel and cone bushings with cup washers.

Swap your stock bushings to tune your turn. Set for two trucks.

**Specs:** durometer: 90A; pack: 4 bushings + 4 washers

**Durometer options:** 87A Soft (3), 90A Medium (15), 94A Hard (0)

**Tags:** bushings,tuning

### Safety Gear

#### Sk8-Estate Classic Helmet: Matte Black

![Sk8-Estate Classic Helmet: Matte Black](images/helmet-matte-black.png)

- **SKU:** SK8-SAFE-001 · **Brand:** Sk8-Estate · **Colour:** Matte Black
- **Price:** $69.99 CAD · ⭐ Featured
- **Rating:** 4.2 / 5 (20 reviews) · **Stock:** 17 units
- **Summary:** Certified dual-standard skate helmet.

ABS shell with EPS foam liner, 11 vents and an adjustable fit pad kit. CPSC and ASTM F1492 certified.

**Specs:** certification: CPSC, ASTM F1492; shell: ABS; liner: EPS

**Size options:** S (8), M (6), L (3), XL (0)

**Tags:** helmet,certified

#### Sk8-Estate Classic Helmet: Gloss Mint

![Sk8-Estate Classic Helmet: Gloss Mint](images/helmet-gloss-mint.png)

- **SKU:** SK8-SAFE-002 · **Brand:** Sk8-Estate · **Colour:** Mint
- **Price:** $69.99 CAD
- **Rating:** 4.2 / 5 (252 reviews) · **Stock:** 56 units
- **Summary:** Glossy mint shell, white strap.

Same certified protection as our matte classic in a fresh mint gloss.

**Specs:** certification: CPSC, ASTM F1492; shell: ABS; liner: EPS

**Size options:** S (15), M (3), L (30), XL (8)

**Tags:** helmet,certified,mint

#### Sk8-Estate Kids Helmet: Hot Rod Flames

![Sk8-Estate Kids Helmet: Hot Rod Flames](images/helmet-kids-flames.png)

- **SKU:** SK8-SAFE-003 · **Brand:** Sk8-Estate · **Colour:** Red
- **Price:** $49.99 CAD (was $59.99)
- **Rating:** 4.0 / 5 (296 reviews) · **Stock:** 38 units
- **Summary:** Kids helmet with a flame graphic.

Lightweight youth helmet with a dial-free strap system and hot rod flames.

**Specs:** certification: CPSC; age: 5-12

**Size options:** Youth S (8), Youth M (30)

**Tags:** helmet,kids,youth

#### Sk8-Estate Pro Knee Pads

![Sk8-Estate Pro Knee Pads](images/pads-knee-pro.png)

- **SKU:** SK8-SAFE-004 · **Brand:** Sk8-Estate · **Colour:** Black/Red
- **Price:** $64.99 CAD · ⭐ Featured
- **Rating:** 4.1 / 5 (53 reviews) · **Stock:** 78 units
- **Summary:** Heavy-duty caps for vert and bowl.

Replaceable hard caps over thick foam, with neoprene sleeves and wide velcro straps.

**Specs:** cap: Replaceable PE; sleeve: Neoprene

**Size options:** S (25), M (8), L (25), XL (20)

**Tags:** pads,knee,pro

#### Sk8-Estate Elbow Pads

![Sk8-Estate Elbow Pads](images/pads-elbow.png)

- **SKU:** SK8-SAFE-005 · **Brand:** Sk8-Estate · **Colour:** Black
- **Price:** $34.99 CAD
- **Rating:** 4.4 / 5 (377 reviews) · **Stock:** 55 units
- **Summary:** Low-profile hard cap elbow pads.

Slim enough to wear under a hoodie, tough enough for hard slams.

**Specs:** cap: PE

**Size options:** S (20), M (15), L (20)

**Tags:** pads,elbow

#### Sk8-Estate Wrist Guards

![Sk8-Estate Wrist Guards](images/pads-wrist-guards.png)

- **SKU:** SK8-SAFE-006 · **Brand:** Sk8-Estate · **Colour:** Black
- **Price:** $29.99 CAD
- **Rating:** 4.3 / 5 (177 reviews) · **Stock:** 3 units
- **Summary:** Splinted wrist guards.

Dual palm and back splints to protect against the most common skate injury.

**Specs:** splints: Palm + back

**Size options:** S (0), M (3), L (0)

**Tags:** wrist,guards

#### Sk8-Estate Youth 3-Pack

![Sk8-Estate Youth 3-Pack](images/pads-3pack-youth.png)

- **SKU:** SK8-SAFE-007 · **Brand:** Sk8-Estate · **Colour:** Blue
- **Price:** $44.99 CAD (was $54.99) · ⭐ Featured
- **Rating:** 4.1 / 5 (278 reviews) · **Stock:** 11 units
- **Summary:** Knee, elbow and wrist protection for kids.

Everything a new rider needs in one box. Bright blue so parents can spot them across the park.

**Specs:** includes: Knee pads, elbow pads, wrist guards; age: 5-12

**Size options:** Youth S (3), Youth M (8)

**Tags:** pads,kids,bundle,youth

#### Sk8-Estate Slide Gloves

![Sk8-Estate Slide Gloves](images/gloves-slide.png)

- **SKU:** SK8-SAFE-008 · **Brand:** Sk8-Estate · **Colour:** Black
- **Price:** $54.99 CAD
- **Rating:** 4.2 / 5 (131 reviews) · **Stock:** 55 units
- **Summary:** Downhill gloves with hard slide pucks.

Leather-reinforced gloves with a replaceable palm puck and fingertip pucks for hands-down slides.

**Specs:** pucks: Replaceable palm + fingertips

**Size options:** S (25), M (5), L (20), XL (5)

**Tags:** gloves,downhill,longboard

### Apparel

#### Board Icon Heavyweight Tee

![Board Icon Heavyweight Tee](images/tee-black-classic.png)

- **SKU:** SK8-APP-001 · **Brand:** Sk8-Estate · **Colour:** Black
- **Price:** $34.99 CAD
- **Rating:** 4.8 / 5 (51 reviews) · **Stock:** 91 units
- **Summary:** Black heavyweight tee with a tiny board icon.

6.5 oz cotton, boxy fit and a small white skateboard icon on the chest. The tee you'll wear every day.

**Specs:** material: 100% cotton, 6.5 oz; fit: Boxy

**Size options:** XS (3), S (25), M (30), L (3), XL (0), XXL (30)

**Tags:** tee,basics

#### Koi Current Tee

![Koi Current Tee](images/tee-white-koi.png)

- **SKU:** SK8-APP-002 · **Brand:** Sk8-Estate · **Colour:** White
- **Price:** $39.99 CAD · ⭐ Featured
- **Rating:** 4.9 / 5 (34 reviews) · **Stock:** 91 units
- **Summary:** Front print of the Koi Current deck graphic.

Our koi graphic, big and bold on a white heavyweight tee.

**Specs:** material: 100% cotton, 6.5 oz; fit: Regular

**Size options:** XS (8), S (5), M (20), L (25), XL (25), XXL (8)

**Tags:** tee,koi,graphic

#### Spiral Tie-Dye Tee

![Spiral Tie-Dye Tee](images/tee-tie-dye.png)

- **SKU:** SK8-APP-003 · **Brand:** Sk8-Estate · **Colour:** Multi
- **Price:** $36.99 CAD
- **Rating:** 4.2 / 5 (360 reviews) · **Stock:** 82 units
- **Summary:** Hand-dyed purple, teal and pink spiral.

Each tee is hand-dyed, so no two spirals are the same.

**Specs:** material: 100% cotton; fit: Regular

**Size options:** XS (5), S (20), M (0), L (20), XL (12), XXL (25)

**Tags:** tee,tie-dye

#### Treeline Pullover Hoodie

![Treeline Pullover Hoodie](images/hoodie-forest-green.png)

- **SKU:** SK8-APP-004 · **Brand:** Sk8-Estate · **Colour:** Forest Green
- **Price:** $79.99 CAD · ⭐ Featured
- **Rating:** 5.0 / 5 (300 reviews) · **Stock:** 88 units
- **Summary:** Heavyweight hoodie with embroidered pine.

13 oz brushed fleece, kangaroo pocket and a small embroidered pine tree.

**Specs:** material: 80/20 cotton-poly, 13 oz; fit: Relaxed

**Size options:** XS (30), S (25), M (5), L (8), XL (12), XXL (8)

**Tags:** hoodie,fleece

#### Checkmate Zip Hoodie

![Checkmate Zip Hoodie](images/hoodie-checker-sleeves.png)

- **SKU:** SK8-APP-005 · **Brand:** Sk8-Estate · **Colour:** Black/White
- **Price:** $84.99 CAD (was $94.99)
- **Rating:** 4.5 / 5 (275 reviews) · **Stock:** 76 units
- **Summary:** Black zip hoodie with checker sleeves.

Full-zip black hoodie with black and white checkerboard sleeves.

**Specs:** material: 80/20 cotton-poly; fit: Regular

**Size options:** XS (30), S (6), M (15), L (0), XL (0), XXL (25)

**Tags:** hoodie,zip,checkerboard

#### Fade Out Crewneck

![Fade Out Crewneck](images/crewneck-sunset.png)

- **SKU:** SK8-APP-006 · **Brand:** Sk8-Estate · **Colour:** Cream
- **Price:** $69.99 CAD
- **Rating:** 4.6 / 5 (349 reviews) · **Stock:** 52 units
- **Summary:** Cream crewneck with retro sunset stripes.

Vintage-washed cream crew with a faded 70s sunset stripe across the chest.

**Specs:** material: Cotton fleece; fit: Relaxed

**Size options:** XS (5), S (6), M (30), L (3), XL (5), XXL (3)

**Tags:** crewneck,retro

#### Loose Cargo Skate Pants

![Loose Cargo Skate Pants](images/pants-cargo-skate.png)

- **SKU:** SK8-APP-007 · **Brand:** Sk8-Estate · **Colour:** Khaki
- **Price:** $89.99 CAD
- **Rating:** 4.6 / 5 (218 reviews) · **Stock:** 39 units
- **Summary:** Loose-fit twill cargos with reinforced knees.

Durable cotton twill with gusseted crotch and double knees for kneeslides.

**Specs:** material: 100% cotton twill; fit: Loose

**Size options:** 28 (8), 30 (20), 32 (3), 34 (8), 36 (0)

**Tags:** pants,cargo

#### Baggy Denim Skate Shorts

![Baggy Denim Skate Shorts](images/shorts-denim.png)

- **SKU:** SK8-APP-008 · **Brand:** Sk8-Estate · **Colour:** Light Wash
- **Price:** $59.99 CAD
- **Rating:** 4.2 / 5 (206 reviews) · **Stock:** 80 units
- **Summary:** Light wash knee-length denim shorts.

Baggy, knee-length denim built for summer sessions.

**Specs:** material: 12 oz denim; fit: Baggy

**Size options:** 28 (30), 30 (15), 32 (12), 34 (8), 36 (15)

**Tags:** shorts,denim

### Headwear

#### Safety Orange Cuffed Beanie

![Safety Orange Cuffed Beanie](images/beanie-orange.png)

- **SKU:** SK8-HEAD-001 · **Brand:** Sk8-Estate · **Colour:** Orange
- **Price:** $24.99 CAD
- **Rating:** 4.6 / 5 (157 reviews) · **Stock:** 16 units
- **Summary:** Ribbed cuffed beanie.

Warm acrylic rib-knit beanie. Visible from a block away.

**Specs:** material: 100% acrylic

**Tags:** beanie,winter

#### Camp 5-Panel Cap

![Camp 5-Panel Cap](images/cap-5panel-navy.png)

- **SKU:** SK8-HEAD-002 · **Brand:** Sk8-Estate · **Colour:** Navy
- **Price:** $32.99 CAD
- **Rating:** 4.2 / 5 (388 reviews) · **Stock:** 37 units
- **Summary:** Unstructured navy 5-panel.

Lightweight nylon 5-panel with flat brim and adjustable strap.

**Specs:** material: Nylon

**Tags:** cap,5-panel

#### Woodland Bucket Hat

![Woodland Bucket Hat](images/bucket-hat-camo.png)

- **SKU:** SK8-HEAD-003 · **Brand:** Sk8-Estate · **Colour:** Olive Camo
- **Price:** $29.99 CAD
- **Rating:** 4.4 / 5 (292 reviews) · **Stock:** 9 units
- **Summary:** Olive camo cotton bucket hat.

Washed cotton bucket hat with eyelet vents.

**Specs:** material: 100% cotton

**Size options:** S/M (3), L/XL (6)

**Tags:** bucket-hat,camo

### Footwear & Socks

#### Crew Sock 3-Pack

![Crew Sock 3-Pack](images/socks-3pack.png)

- **SKU:** SK8-FOOT-001 · **Brand:** Sk8-Estate · **Colour:** Multi
- **Price:** $19.99 CAD
- **Rating:** 4.1 / 5 (139 reviews) · **Stock:** 36 units
- **Summary:** Striped and checker crew socks.

Three pairs of cushioned crew socks: red stripe, grey stripe and checker band.

**Specs:** material: Cotton blend; pack: 3 pairs

**Size options:** S (5-7) (3), M (8-10) (3), L (11-13) (30)

**Tags:** socks,bundle

#### Sk8-Estate Vulc Low: Grey Suede

![Sk8-Estate Vulc Low: Grey Suede](images/shoes-suede-low.png)

- **SKU:** SK8-FOOT-002 · **Brand:** Sk8-Estate · **Colour:** Grey
- **Price:** $99.99 CAD · ⭐ Featured
- **Rating:** 4.8 / 5 (364 reviews) · **Stock:** 88 units
- **Summary:** Grey suede low-top vulcanized skate shoe.

Suede upper, double-stitched toe cap and grippy vulc sole for board feel.

**Specs:** upper: Suede; sole: Vulcanized rubber

**Size options:** 6 (5), 7 (15), 8 (3), 9 (8), 10 (15), 11 (12), 12 (5), 13 (25)

**Tags:** shoes,low-top,suede

#### Sk8-Estate Vulc Hi: Black Canvas

![Sk8-Estate Vulc Hi: Black Canvas](images/shoes-canvas-high.png)

- **SKU:** SK8-FOOT-003 · **Brand:** Sk8-Estate · **Colour:** Black
- **Price:** $89.99 CAD
- **Rating:** 4.0 / 5 (58 reviews) · **Stock:** 104 units
- **Summary:** Black canvas high-top.

Classic high-top canvas with padded collar for ankle protection.

**Specs:** upper: Canvas; sole: Vulcanized rubber

**Size options:** 6 (12), 7 (30), 8 (0), 9 (30), 10 (12), 11 (3), 12 (5), 13 (12)

**Tags:** shoes,high-top,canvas

### Accessories

#### Curb Wax: Teal Swirl

![Curb Wax: Teal Swirl](images/skate-wax-bar.png)

- **SKU:** SK8-ACC-001 · **Brand:** Sk8-Estate · **Colour:** Teal/White
- **Price:** $8.99 CAD
- **Rating:** 4.5 / 5 (143 reviews) · **Stock:** 55 units
- **Summary:** Slick curb wax for smoother grinds.

Rub on ledges and curbs for faster slides. Long-lasting, low-residue formula.

**Specs:** weight g: 120

**Tags:** wax,grind

#### Roll-Top Skate Pack

![Roll-Top Skate Pack](images/backpack-skate.png)

- **SKU:** SK8-ACC-002 · **Brand:** Sk8-Estate · **Colour:** Black
- **Price:** $119.99 CAD · ⭐ Featured
- **Rating:** 4.6 / 5 (371 reviews) · **Stock:** 26 units
- **Summary:** Roll-top backpack with vertical board carry.

Ripstop nylon roll-top with board carry straps, side bottle pockets and a padded laptop sleeve.

**Specs:** capacity l: 24; material: Ripstop nylon

**Tags:** backpack,bag

#### Oak Deck Wall Rack

![Oak Deck Wall Rack](images/deck-wall-rack.png)

- **SKU:** SK8-ACC-003 · **Brand:** Sk8-Estate · **Colour:** Natural Oak
- **Price:** $39.99 CAD
- **Rating:** 4.1 / 5 (328 reviews) · **Stock:** 29 units
- **Summary:** Display your favourite deck on the wall.

Solid oak brackets angled to show off your graphic. Mounting screws included.

**Specs:** material: Solid oak; pack: 2 brackets

**Tags:** display,home

#### Shop Sticker Pack

![Shop Sticker Pack](images/sticker-pack.png)

- **SKU:** SK8-ACC-004 · **Brand:** Sk8-Estate · **Colour:** Multi
- **Price:** $6.99 CAD
- **Rating:** 4.5 / 5 (132 reviews) · **Stock:** 24 units
- **Summary:** Six die-cut vinyl stickers.

Pizza, eyeball, koi, pixel dragon, shark and flame. Weatherproof vinyl.

**Specs:** pack: 6 stickers

**Tags:** stickers

#### Backyard Rail & Cone Kit

![Backyard Rail & Cone Kit](images/rail-cones-kit.png)

- **SKU:** SK8-ACC-005 · **Brand:** Sk8-Estate · **Colour:** Black/Orange
- **Price:** $149.99 CAD (was $179.99)
- **Rating:** 4.0 / 5 (220 reviews) · **Stock:** 11 units
- **Summary:** Flat-bar grind rail plus six practice cones.

A 5 ft powder-coated steel flat bar with adjustable height and six mini cones for slalom and manual drills.

**Specs:** rail length ft: 5; rail height in: 10-14 adjustable; cones: 6

**Tags:** obstacle,rail,practice
