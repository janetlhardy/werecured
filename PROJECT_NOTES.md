# We're Cured! — Project Notes

## Business Overview
- **Business name:** We're Cured!
- **Products:** Handmade resin jewelry (pendants, earrings) and home goods (coasters, home decor)
- **Physical location:** None currently — fully online
- **Selling channels:** Online at werecured.ca (Shopify checkout) + in person at markets via Shopify POS
- **Instagram:** @were_cured
- **Website email:** hello@werecured.ca

---

## Website

### Files
- **Location on computer:** `/Users/knitwit1/website/werecured/`
- **Main file:** `index.html` — this is the entire website (single file)
- **Photos:** Product photos live in **Shopify**, not here. The `images/` folder holds only the few images the website itself displays. See `shopify/ADDING_A_BATCH.md`.

### Design
- **Fonts:** Bagel Fat One (the **We're Cured!** wordmark — hero and footer), Bungee (section
  headings, product titles, cart), Righteous (labels/taglines), Nunito (body text) — all from Google Fonts
- **Color palette:** Hot pink, electric blue, lime green, orange, purple, yellow on a dark purple-black background
- **Sections:** Pendants, Earrings, Coasters, Bowls & Platters, Decorative Accents, About, Contact — the products in each are pulled live from Shopify, so the counts change on their own (306 pieces as of 2026-11-17)
- **Featured row (added 2026-11-18, her son's idea):** under the welcome banner, up to 8 pieces
  Janet tags **Featured** in Shopify. Sold ones drop out; with nothing tagged it shows the 8 newest
  as "New Arrivals". How-to: `shopify/FEATURED_PIECES.md`
- **NEW badges (added 2026-11-18):** a little lime-and-yellow "NEW" label sits on the photo of any
  piece that went live in the last 30 days and is still for sale. Nothing to do: it comes and goes
  by itself. The 30 days is one number (`NEW_DAYS`) in `index.html` if it ever needs changing
- **One category at a time (live 2026-11-17; her son likes it):** the home page has a "Shop by Category" row
  of tiles, each with a random photo and a count. Tapping one shows only that category, with the
  others as tiles at the bottom. Links like werecured.ca/#earrings go straight to that category.
  Janet's son is having a look. **Going back to the old long scroll is one quick step**: ask Claude
  to undo the "category pages" change

### Web Hosting
- **Service:** GitHub Pages (free)
- **Status:** ✅ Live at https://werecured.ca
- **GitHub repository:** https://github.com/janetlhardy/werecured (**public** — see note below)
- **GitHub account:** janetlhardy (knitwit1@telus.net — password in Dashlane)
- **How it works:** Website files are stored in a GitHub repository and automatically served as a live website. To update the site, changes are pushed to GitHub via git — usually live a minute or two later.
- ⚠️ **The repository is public.** `_config.yml` keeps this file off werecured.ca, but that only hides it from the *website* — it's still readable by anyone on github.com. Never put a password, recovery code or customer detail in this folder. (Passwords belong in Dashlane, which is where they are.)

### File Structure
```
werecured/
├── index.html        ← the entire website
├── AGENTS.md         ← start-here file for Claude
├── docs/             ← how the site works, decisions, current state
├── images/           ← only images the website itself displays
├── shopify/          ← guides for running the shop
├── marketing/        ← Instagram guides
├── print-materials/  ← business cards, stickers, gift wrap
├── PROJECT_NOTES.md  ← this file
├── PRICING_SCHEME.md ← how to price a piece
├── CNAME             ← points GitHub Pages at werecured.ca
├── _config.yml       ← keeps working files off the public site
└── .gitignore        ← tells git which files to ignore
```
_(`CLAUDE.md` lives one folder up, in `/Users/knitwit1/website/`, because it's shared with
The Shivering Sheep.)_

---

## Domain Names

- **Registrar:** Namecheap (namecheap.com)
- **Namecheap login email:** knitwit1@telus.net
- **Password:** Saved in Dashlane
- **Domains purchased:**
  - `werecured.com` — redirects to `https://werecured.ca` (redirect set up in Namecheap)
  - `werecured.ca` — primary domain

---

## Email

- **Service:** Google Workspace
- **Login email:** janethardy@werecured.ca
- **Password:** Saved in Dashlane
- **Domain connected:** `werecured.ca` ✅
- **Domain connected:** `werecured.com` ❌ Not yet added
- **DNS records added in Namecheap for werecured.ca:**
  - TXT record: host `google._domainkey` (for email authentication/DKIM)
  - MX record (for receiving email)

### To do — Email
- Add `werecured.com` to Google Workspace so email works for both domains
- This requires adding the same TXT and MX records in Namecheap under the `werecured.com` domain settings

---

## Outstanding To-Dos

### Next show (after the November 2026 gift show)
The November show sold almost nothing outside family: a $500 booth in a rec-centre gym, with a
bargain-hunting crowd. People loved the Monster Splats and the iridescent bowl. The booth photos
showed too much on display, a U-shaped layout people had to walk into, and the venue's red and
white drapes behind everything. Everything learned is in `print-materials/booth-checklist.pdf`.
- [ ] Gather the display gear on the checklist (black fabric for the racks, black tablecloth, warm lights, wine bottles, busts)
- [ ] Ask the questions on the checklist before booking the next show
- [ ] Make an "All pendants $50" sign (ask Claude)

### Big juried Vancouver gift show, November 2027 (added 2026-12-14)
High-end, expensive and hard to get into, with a crowd that comes ready to spend. **Applications open
in February 2027** and need high-quality photos of the work plus booth photos or a booth plan.
Don't use the November 2026 booth photos.
- [x] Pick about 8 pieces for the jury: Sapphire Cascade Drip Bowl, Lapis Gold Drip Bowl, Everlasting
      Stone, Cresting Wave, Aurora Bowl, Wildfire Drip Bowl, Sea Glass Shallows Tray, Seafoam Agate Tray.
      Contact sheet: `werecured-product-photos/vancouver-show/jury-picks.jpg` (outside the repo)
- [x] Booth plan, drawn as 10 × 10 ft (front view with the real pieces, jewellery table close-up, floor plan). Uses the 4 black grid panels across the back and the show's 8 ft table raised on bed risers along the left side:
      `werecured-product-photos/vancouver-show/booth-mockup/booth-plan.pdf`. Redraw once the booth size is known
- [ ] **January:** reshoot all 8 the same way: one piece per photo, same background and lighting, light
      shining through the resin. Keep these pieces unsold until the application is judged
- [ ] Check whether the jury wants photos of everything that will be sold (jewellery group shot?)
- [ ] Find out the booth sizes offered, and the fees
- [x] Check whether the application accepts a booth plan: Janet saw that a drawing is OK (2026-12-14)
- [ ] **January:** set up a practice booth at home (grid panels, black drape, raised table, lights, the jury pieces) and photograph it. Send that photo, with the drawn plan as backup
- [x] Jewellery to display: 8 pendants + 8 earrings picked (2026-12-14), contact sheet
      `werecured-product-photos/vancouver-show/jewellery-picks.jpg`. Keep these unsold until November
- [ ] Try a light under the jewellery (frosted acrylic over a white LED panel) so the resin glows
- [ ] Jewellery display gear: 3-tier spice rack (paint it black), open black felt case, a board with black chains for dangle earrings (lit from behind), 2 gooseneck lamps (use the earring cards you already have)
- [ ] Plinths from IKEA EKET cubes (35 cm / about 14 in each): hero = 3 stacked (about 41 in), group = 2 stacked and 1 single, so 6 cubes. Screw stacked cubes together, matte black, weight in the bottom cube, open sides facing away from the aisle for storage, museum putty under each piece
- [ ] Bed risers with deep cups for the show table, and a tablecloth long enough to reach the floor at 38 in. Check the show allows risers; ask whether a 6 ft table is possible
- [ ] Coasters: bring 15 to 20 sets and show only 3 or 4; gift boxes with ribbon. Singles go to local markets as a "build your own set" basket

### GitHub & Hosting
- [x] Create GitHub account ✅
- [x] Create GitHub repository ✅
- [x] Push website to GitHub ✅
- [x] Enable GitHub Pages on the repository ✅
- [x] Connect `werecured.ca` domain to GitHub Pages (CNAME file + Namecheap DNS) ✅
- [x] Enable "Enforce HTTPS" in GitHub Pages settings ✅ (the site serves over HTTPS correctly — if you ever want to double-check the setting itself, it's in the repo's Settings → Pages)
- [x] Confirm `werecured.com` redirect to `werecured.ca` still works ✅

### New Pieces — Earrings, bowls and platters (`2026-11e` to `2026-11h`)

Janet sent 226 photos on 2026-11-17. Named sheets showing which name goes with which piece are in
`werecured-product-photos/name-sheets-2026-11e/` (with `build.py`, which made the folders and files).

- [x] **All 42 pieces imported, photographed and live** ✅ (checked 2026-11-17: every one available, photos attached)
- [x] **Bowls and platters:** `shopify/new-bowls-platters-2026-11e.csv` (WC-4380–4400). Amber Tide Bowl $135 (201 g),
      Crystal Confetti Bowl $135 (281 g), Forest Stream and Red Canyon Platters $100 each (275 g, single pour,
      smaller mould), Midnight Gold Platter $90 (two pours on a secondhand platter)
- [x] Midnight Gold Platter weight added by Janet ✅ (2026-11-18)
- [x] **Earrings:** `shopify/new-earrings-2026-11f/g/h.csv` (37 pairs, WC-4405–4585). Midnight Lace Studs has
      **4** in stock (four near-identical pairs, one set of photos)
- [ ] **Already listed:** new photos for Electric Blue Oval and Frosted Periwinkle Teardrop are in
      `batch-2026-11-add-to-existing-earrings/`. Not added yet (both still show their old photos). Optional
- [x] Blue Galaxy Teardrop Studs bust shot added by Janet ✅ (2026-11-18)
- Janet confirmed the little white flowers are **Queen Anne's lace** and added that to the descriptions
- Final earring prices (Janet adjusted some in Shopify after import): picked-flower studs $35
  (Sunshine $30), Galaxy Dome Studs $25 (quick pour), Blue Galaxy Teardrop Studs $35 (crystallized, fiddly), colour-pour
  dangles $35, dangles with flowers, seeds, shells, bottles or frames $40, Pink Fern Hoop $25,
  Coffee Break $25 (quick and easy to make). All 10 g. Existing earrings in the shop already fit
- The "mermaid" heart and square earrings are tiny mermaid tails with a pearl

- [ ] **Two more hoop earrings** (found 2026-11-18): `shopify/new-earrings-2026-11i.csv` (WC-4590–4595),
      photos in `batch-2026-11i-earrings/`. Pink Blossom Hoop and Blush Petal Hoop, $25 to match
      Pink Fern Hoop
- [ ] **Sapphire Cascade Drip Bowl** (2026-11-18): `shopify/new-products-2026-11j.csv` (WC-4600),
      photos in `batch-2026-11j/sapphire-cascade-drip-bowl/`. Three draped pours of sapphire blue
      fading to frosty white, 600 g, **$195** (top of the drip bowls because of the three timed pours;
      Janet may drop it if it doesn't move). Ruler shot is photo 8

- [ ] **Three pieces from the ad reel** (2026-11-20): `shopify/new-products-2026-11k.csv`, photos in
      `batch-2026-11k/`. Seafoam Agate Tray $110 (WC-4605), Midnight Marble Thinkers — Pair $45
      (WC-4610), Ocean Cube Tealight Holder $45 (WC-4615). **Weights blank**, Janet adds them in Shopify

- [x] **Lapis Gold Drip Bowl** (2026-11-24): `shopify/new-products-2026-11l.csv` (WC-4620), $175, 620 g. LIVE

- [x] **Sea Glass Shallows Tray** (2026-11-26): `shopify/new-products-2026-11m.csv` (WC-4625), photos in
      `batch-2026-11m/sea-glass-shallows-tray/` (ruler shot is photo 9). Freehand crinkled aqua tray,
      two coats with ghost powder shimmer, separately poured handles holding shells, starfish, sea glass,
      pearls and moss. About 27 cm long. **$145**, name and price approved by Janet (between the agate trays at $130–135 and
      Golden Bough Platter at $150). 925 g. LIVE 2026-11-26 (checked: available, $145, 9 photos)

- [x] **Cresting Wave + Sunset Geode Bowl** (2026-12-04): `shopify/new-products-2026-12a.csv`, photos in
      `batch-2026-12a/<handle>/` (ruler shot last in each). **Cresting Wave** (WC-4630, Home Decor):
      freehand teal wave sculpture with a hand-built white foam crest and rhinestones, about 19 cm across,
      507 g, **$150** (matches the freeform drip bowls). **Sunset Geode Bowl** (WC-4635, Bowls and Platters):
      shallow oval bowl, red to copper to gold cells with a crystal seam, about 26 cm long, 370 g, **$110**
      (matches Moonlit Tide Bowl, 367 g). Names and prices approved by Janet. Weights are in the CSV.
      LIVE 2026-12-04 (checked: both available, right prices and weights, main photo first, ruler last)

Next SKU: **WC-4640**.

### New Pieces — Unsold show pendants (`2026-11` pendants)

- [x] First 11 named and written up; import file `shopify/new-pendants-2026-11.csv` (WC-4200–4250, $50, 15 g) ✅ (2026-11-14)
- [x] Photos in `werecured-product-photos/batch-2026-11-pendants/`, bust shot first ✅
- [x] Both pendant files imported and live ✅ (2026-11-14)
- [ ] Emerald Wave Oval shows as sold out: set its stock to 1
- [ ] Gumdrop Bubbles: Jewel Bubbles isn't on the site, so it gets its own import file `shopify/new-pendants-2026-11c-gumdrop.csv` (WC-4315); photos in `batch-2026-11-pendants/gumdrop-bubbles-pendant`
- [x] Next 12 (colour-shift nail-powder backs) named; import file `shopify/new-pendants-2026-11b.csv` (WC-4255–4310), photos in `batch-2026-11b-pendants/` ✅ (2026-11-14)
- [ ] One more iridescent copper "3D" pendant that's hard to photograph: held back for now

- [x] 12 picked-flower and dandelion "wish" pendants named; import file `shopify/new-pendants-2026-11d-flowers.csv` (WC-4320–4375, $50), photos in `batch-2026-11d-flower-pendants/` ✅ (2026-11-14). Descriptions stay general ("picked on one of her walks"), except the two purple ones from a neighbour's garden
- [x] Flower file imported ✅ (2026-11-14). "Two Wishes Oval" is really **Three Wishes** (three seeds): description fixed by Janet; rename the title in Shopify
- Some pendants have more than one in stock (similar pieces), so their quantity is above 1 on purpose

Every pendant comes on the buyer's choice of black cord, silver chain or gold chain (see the
Online Store section). Next SKU: see the earrings section above.

### New Pieces — Drip bowls (`2026-11`)

- [x] Four drip bowls named, priced and written up ✅ (2026-11-12)
- [x] Import file `shopify/new-products-2026-11.csv` built; photos in `werecured-product-photos/batch-2026-11/`, one folder per bowl ✅
- [x] Imported, photos added, all four live and in stock ✅ (2026-11-12)
- [x] Crystal Crown weighed: 480 g ✅
- [x] Wildfire put in a "Pickup only" shipping profile ✅ (2026-11-12)
- [ ] Test checkout once with Wildfire to confirm only pickup is offered

| Piece | SKU | Type | Weight | Price |
|---|---|---|---|---|
| Wildfire Drip Bowl (very delicate, **local pickup only**) | WC-4180 | Bowls and Platters | 250 g | $150 |
| Crystal Crown Drip Bowl (crushed glass rims and base) | WC-4185 | Bowls and Platters | 480 g | $150 |
| Copper Splash Drip Bowl (clear with copper flakes) | WC-4190 | Bowls and Platters | 330 g | $150 |
| Nebula Drip Bowl (purple/orange/blue shimmer) | WC-4195 | Bowls and Platters | 273 g | $135 |

The drip bowls drew a lot of attention at the November show. All four are decorative.
Next SKU: see the pendants section above.

### New Pieces — Petri dish coasters (`2026-10c`)

- [x] Two sets named, priced and written up ✅ (2026-10-14)
- [x] Weights in: 170 g a set ✅
- [x] Imported, photos added, both live and in stock ✅ (2026-10-14) — shop now at **228 products**
- [ ] Add a photo with the lids on to each listing

| Piece | SKU | Type | Weight | Price |
|---|---|---|---|---|
| Streptolaurenis — Petri Dish Coasters, Set of 4 (black colonies) | WC-4170 | Coasters | 170 g | $50 |
| Staphylaurenis — Petri Dish Coasters, Set of 4 (white colonies) | WC-4175 | Coasters | 170 g | $50 |

Poured in real lab petri dishes, each with its lid. Two pours plus UV resin for the "bacteria",
sealed under a clear top coat, so they work as coasters. The idea came from Janet's niece **Lauren**,
and the names are in her honour. Kept at $50 because most buyers will be Lauren's fellow students.
Next SKU: **WC-4180**.

### New Pieces — October 2026, second batch (`2026-10b`)

- [x] 123 photos sorted into 18 new pieces, named, weighed and priced ✅ (2026-10-14)
- [x] Photos in `werecured-product-photos/batch-2026-10b/`, one folder per piece ✅
- [x] Tea light photos for last batch's six holders, in `batch-2026-10b/add-to-existing-tealight-holders/` ✅
- [ ] Drag each of those six tea light photos into its holder's listing in Shopify
- [x] `shopify/new-products-2026-10b.csv` imported ✅
- [x] `shopify/new-products-2026-10b-autumn-wreath.csv` imported ✅ (found late, so it has its own file)
- [x] All 19 live with their photos ✅
- [x] All 19 confirmed in stock ✅ (2026-10-14)
- [x] More photos of Seashell Ring Tealight Holder, and a ruler shot of Glacier Agate Tray ✅
- [ ] Confirm Seashell Ring's weight (115 g is an estimate based on the other small round holders)

| Piece | SKU | Type | Weight | Price |
|---|---|---|---|---|
| Starry Night Platter | WC-4075 | Bowls and Platters | 465 g | $90 |
| Abalone Ripple Platter | WC-4080 | Bowls and Platters | 268 g | $90 |
| Twilight Anemone Bowl | WC-4085 | Bowls and Platters | 265 g | $80 |
| Labradorite Tray | WC-4090 | Bowls and Platters | 469 g | $110 |
| Glacier Agate Tray | WC-4095 | Bowls and Platters | 650 g | $130 |
| Flower Child Tray | WC-4100 | Bowls and Platters | 346 g | $95 |
| Hidden Cove Tray | WC-4105 | Bowls and Platters | 246 g | $70 |
| Cinnamon Spark Tray | WC-4110 | Bowls and Platters | 206 g | $65 |
| Falling Leaves Bowl | WC-4115 | Bowls and Platters | 564 g | $150 |
| Turning Leaf Bowl | WC-4120 | Bowls and Platters | 418 g | $85 |
| Bronze Leaf Dish | WC-4125 | Home Decor | 99 g | $50 |
| Copper Moss Geode — Set of 5 | WC-4130 | Coasters | 330 g | $85 |
| Harvest Agate — Set of 5 | WC-4135 | Coasters | 321 g | $85 |
| Blue Lace Agate — Set of 5 | WC-4140 | Coasters | 376 g | $80 |
| Meadow Lace Tealight Holder | WC-4145 | Home Decor | 120 g | $55 |
| Beach Treasure Tealight Holder | WC-4150 | Home Decor | 160 g | $85 |
| Seashell Ring Tealight Holder | WC-4155 | Home Decor | ~115 g | $55 |
| Dryad Bust | WC-4160 | Home Decor | 61 g | $45 |
| Autumn Wreath Platter | WC-4165 | Bowls and Platters | 399 g | $140 |

**Dryad Bust** is the first piece from Janet's new **bust mould**. **Meadow Lace** is ocean spray
from Janet's own garden. **Beach Treasure** is the middle size of three sea-themed square holders
(Starfish Cove small, Seashell Lantern large). The three coaster sets each have **five** coasters.
**Autumn Wreath Platter** was poured free-hand, shaped into a tray, and took three pours — priced
near Golden Bough and Falling Leaves ($150). Dryad Bust's veining is natural, not painted.
How Janet settled these prices is written up in `PRICING_SCHEME.md`. Next SKU: **WC-4170**.

### New Pieces — October 2026 batch (`2026-10`)

- [x] 99 photos sorted into 14 pieces, named, weighed and priced ✅ (2026-10-06)
- [x] Photos sorted into one folder per piece in `werecured-product-photos/batch-2026-10/` ✅
- [x] `shopify/new-products-2026-10.csv` imported ✅ (2026-10-08)
- [x] Photos added to all 13 and verified live, all Active ✅ — 8 / 8 / 8 / 8 / 7 / 5 / 4 / 4 / 5 / 7 / 10 / 14 / 5
- [x] All 13 confirmed in stock ✅ — Blackberry Agate Tray landed at 0 and was fixed by hand
- [ ] Add a photo of each tealight holder with a tealight sitting in it (for scale) — six holders
- [x] Stock sheet rebuilt ✅ (2026-10-08) — **207 products**, not 214, because seven earlier
      pieces had left the shop since 25 Sept (see below)

| Piece | SKU | Type | Weight | Price |
|---|---|---|---|---|
| Moonlit Tide Bowl | WC-4010 | Bowls and Platters | 367 g | $110 |
| Twilight Harbour Bowl | WC-4015 | Bowls and Platters | 145 g | $55 |
| Sangria Bowl | WC-4020 | Bowls and Platters | 145 g | $55 |
| Blackberry Agate Tray | WC-4025 | Bowls and Platters | 725 g | $135 |
| Copper Peacock Serving Board | WC-4030 | Bowls and Platters | 193 g | $85 |
| Copper Lagoon Tealight Holder | WC-4035 | Home Decor | 119 g | $45 |
| Mermaid Scale Tealight Holder | WC-4040 | Home Decor | 123 g | $45 |
| Autumn Jewel Tealight Holder | WC-4045 | Home Decor | 108 g | $45 |
| Dandelion Wish Tealight Holder | WC-4050 | Home Decor | 112 g | $50 |
| Starfish Cove Tealight Holder | WC-4055 | Home Decor | 83 g | $50 |
| Seashell Lantern | WC-4060 | Home Decor | 243 g | $100 |
| Garnet Thinkers — Set of 3 | WC-4065 | Home Decor | 239 g | $65 |
| Moonflower Geode — Set of 4 | WC-4070 | Coasters | 547 g | $70 |

**Moonlit Tide Bowl** is the first piece from Janet's new **wavy-edge bowl mould**. Janet raised it
from $85 to $110 because it's nearly Beachcomber's size; it stays below Beachcomber ($175) because
it's a single pour with no embedded flowers. **Seashell Lantern** is $100 because it took three pours
plus about $10 of real shells. The two straight-sided bowls are each about one Northern Lights bowl
($100 for the pair), and singles sell for a bit more than half a pair. Tealight listings
say flameless, or a tealight in its own glass cup. Next SKU: **WC-4075**.

**Seven pieces no longer in the shop** (found 2026-10-08, gone since the 25 Sept snapshot): Blue
Larimar Teardrop, Glow Skull Pendant, Teal Moon Pendant, Spilled Coffee Earrings, Flame Ruffled
Bowl, Midnight Forest Tray, Moonstone Thinkers. **Janet is keeping these for herself** and took them
out of the shop on purpose so no one could buy them by mistake. Leave them out.

**Held for the November show:** a new **Spilled Coffee** piece. The cup, the spill and a lid filled
with resin are all one piece, and the lid works as a real coaster. It has no logo, so it *could* be
listed, but it's delicate and needs a big box despite weighing 53 g. It's a great conversation
piece for the table.
Priced at **$45** on 2026-10-28, the same as Spilled Wine, and they share a sign on the back table.

**Wine bottle stoppers (show-only for now, not on the website):** about 20, resin tops Janet moulds
onto bought metal stoppers with rubber rings (~$1 each). Priced in three groups by how fiddly they
are: **flowers & dandelions $35** (two pours plus about 20 min to attach and sand), **seashells $30**,
**colour pours $25**. The sign is `print-materials/price-signs.pdf`.

### New Pieces — September 2026 batch (`2026-09c`)

- [x] Nine pieces named, priced and written up ✅ (2026-09-25)
- [x] `shopify/new-products-2026-09c.csv` imported ✅ — shop went 192 → **201 products**
- [x] Photos added to all nine and verified live ✅ — 8 / 8 / 9 / 9 / 17 / 7 / 8 / 8 / 7
- [x] All nine confirmed Active, in stock and showing correctly ✅
- [x] Stock sheet rebuilt at 201 products ✅ (2026-09-25)
- [ ] Weigh the ten pieces still without a weight on file — all confirmed genuinely for sale,
      just missed at photo time. The stock sheet's **Only missing a weight** button filters to them

| Piece | SKU | Type | Weight | Price |
|---|---|---|---|---|
| Beachcomber Bowl | WC-3965 | Bowls and Platters | 597 g | $175 |
| Everlasting Bowl | WC-3970 | Bowls and Platters | 366 g | $160 |
| Everlasting Stone | WC-3975 | Bowls and Platters | 552 g | $185 |
| Frozen Lagoon | WC-3980 | Home Decor | 205 g | $65 |
| Flower Power Hands — Pair | WC-3985 | Home Decor | 789 g | $165 |
| Everlasting Hands | WC-3990 | Home Decor | 615 g | $150 |
| Ember Bloom Bowl | WC-3995 | Bowls and Platters | 398 g | $120 |
| Limelight | WC-4000 | Home Decor | 180 g | $80 |
| Opal Halo | WC-4005 | Home Decor | 307 g | $70 |

The two Everlastings and the two Hands pieces are priced above heavier bowls because each is
**three separate pours of deep-pour resin** with days of curing between — see `PRICING_SCHEME.md`.
Flower Power Hands uses the **Green Thumb mould** (WC-3612, $60), which gave a same-mould anchor
to price against. Next SKU: **WC-4010**.

**Four pieces held back for the November show, deliberately not listed:** two ruffled square
coasters, the spilled-coffee coaster (it carries a real cafe's logo — a branded item on sale
invites a takedown, so it stays off the website), and **Wildfire**, the drip bowl, whose thin
flame-fingers would be very hard to post intact.

**Open, not urgent:** the five Hands pieces (Air Plant, Candy, Green Thumb, M&M, Moonbeam) are all
$60 at 362–674 g, which sits well under what `PRICING_SCHEME.md` produces — the same gap the
coasters had before the September repricing. Worth a look before the show.

### New Pieces — Thinker Statuettes (August 2026)
- [x] Set a price for each of the four thinker sets ✅ (2026-08-19)
- [x] Light box arrived and all four sets reshot ✅ (2026-08-24) — a big improvement on the
      outdoor shots
- [x] Backlit Garden Bloom reshoot ✅ (2026-08-24) — worked beautifully, 11 backlit shots now lead
- [x] Individual figure shots for **Gilded Lagoon** and **Liquid Metal** ✅ (2026-08-25)
      — **all four sets are now fully photographed and ready to import**
- [x] Import `shopify/new-thinkers-2026-08.csv` into Shopify ✅ (2026-08-25)
- [x] Photos added to all four ✅ — verified live: 13 / 13 / 7 / 20
- [x] Switched from Draft to Active ✅ — all four confirmed live and buyable
- [x] Photo replacements done for Amethyst Crystal Coasters, Blue Dahlia Coasters and the
      Golden Tide Trinket Dish ✅

Four sets of three seated "thinker" figures, all Product type **Home Decor**:

| Set | Handle | SKU | Price |
|---|---|---|---|
| Garden Bloom Thinkers — Set of 3 | `garden-bloom-thinkers` | WC-3820 | $109 |
| Liquid Metal Thinkers — Set of 3 | `liquid-metal-thinkers` | WC-3825 | $65 |
| Moonstone Thinkers — Set of 3 | `moonstone-thinkers` | WC-3830 | $65 |
| Gilded Lagoon Thinkers — Set of 3 | `gilded-lagoon-thinkers` | WC-3835 | $65 |

The Garden Bloom set is priced higher because it took roughly three times the active labour
(1.5 hr vs ~35 min) — materials were the same. See `PRICING_SCHEME.md`.

**Photos — all four sets complete:** Garden Bloom 13, Gilded Lagoon 20, Liquid Metal 13,
Moonstone 7. `batch-2026-08b/<handle>/` holds the shots to upload, numbered, `-1` first. Superseded shots are kept as backups in
`batch-2026-08b/outdoor-originals/` and `batch-2026-08b/lightbox-frontlit/` and aren't used.

**Photo replacements — done.** `reshoots-2026-08/` holds the light box photos that went onto
**Amethyst Crystal Coasters**, **Blue Dahlia Coasters** and the **Golden Tide Trinket Dish**.
A few of the older outdoor **macro close-ups were deliberately kept** — at that magnification the
background and harsh light don't show, and they reveal surface detail the light box shots don't.
`blue-dahlia-coasters-2` (in hand) is kept as the **scale** shot. Rule of thumb: whole-product
shots first, close-ups last.

⚠️ **Watch the stock quantity on CSV imports.** Garden Bloom imported at qty 0 and showed as sold
out on the live site despite looking perfect in admin. Always check `availableForSale` after an
import — see the storefront query in `shopify/ADDING_A_BATCH.md`.

The Moonstone set photographs best on a **black background** — it shows the iridescent ghost
pigment, which washes out to plain cream on white. A white group shot leads so the product grid
stays consistent, with the black singles at positions 3–5.

Translucent pieces (Garden Bloom especially) need **light coming through them from behind**, not
front lighting — that's what makes the flowers glow the way they do in person.

### New Pieces — Batch 2026-08c ✅ DONE (2026-08-25)

- [x] Import `shopify/new-products-2026-08c.csv` ✅
- [x] Drag photo folders from `werecured-product-photos/batch-2026-08c/` ✅
- [x] Stock quantity fixed on Wisteria Shell Bowl and Aurora Thinkers ✅
- [x] Switched from Draft to Active ✅ — all four verified live and buyable
- [x] Opal Wave Bowl raised $50 → $75 to match the two new bowls ✅

| Piece | Handle | SKU | Price | Photos |
|---|---|---|---|---|
| Sapphire Blossom Coasters — Set of 4 | `sapphire-blossom-coasters` | WC-3840 | $70 | 10 |
| Abalone Shell Bowl | `abalone-shell-bowl` | WC-3845 | $75 | 12 |
| Wisteria Shell Bowl | `wisteria-shell-bowl` | WC-3850 | $75 | 9 |
| Aurora Thinkers — Set of 3 | `aurora-thinkers` | WC-3855 | $65 | 24 |

Both bowls are from the same mould as the **Opal Wave Bowl** and are roughly 18 cm across. Opal
Wave was listed at $50; Janet is raising it to $75 so all three match.

The Aurora Thinkers have glitter bases and **ghost pigment** upper bodies, which look completely
different in shade, sunlight and the light box — the sunlit shots showing the opal rainbow effect
are included deliberately, and the description explains it.

Scale shots (bowl beside a tape measure) sit at **position 2** on both bowls.

### New Pieces — Batch 2026-08d ✅ DONE (2026-08-27)

- [x] Import `shopify/new-products-2026-08d.csv` ✅
- [x] Drag photo folders from `werecured-product-photos/batch-2026-08d/` ✅
- [x] Stock quantity checked — all three `availableForSale`, none stuck at 0 ✅
- [x] Switched from Draft to Active ✅ — all three verified live, right type, right price,
      photos in the intended order with `-1` leading
- [x] Instagram captions written and passed to Janet's daughter ✅ —
      `marketing/BATCH_2026_08D_POSTS.md`

| Piece | Handle | SKU | Price | Photos |
|---|---|---|---|---|
| Golden Bough Platter | `golden-bough-platter` | WC-3860 | $150 | 6 |
| Blue Hibiscus Coasters — Set of 4 | `blue-hibiscus-coasters` | WC-3865 | $70 | 8 |
| Moss Agate Bowl | `moss-agate-bowl` | WC-3870 | $70 | 9 |

**Golden Bough Platter** is the most involved piece in the shop — **three separate pours and cures**
plus the gold branch handles fitted afterwards. Priced above the Opal Sunset Tray ($110), which is
the closest comparable (scalloped tray, gold handles, but a single pour). Worth knowing:
`PRICING_SCHEME.md` run strictly would put this piece near **$300**; the catalogue ladder tops out
at $150, so $150 is the ceiling of the existing range rather than what the formula says. The gap
between the written scheme and the actual price ladder is real and applies across the shop.

**Blue Hibiscus Coasters** are the same five-petal mould as the Sapphire Blossom Coasters, so they
carry the same $70.

**Moss Agate Bowl** is a deeply fluted, ribbed bowl — a **mould piece, not freeform**, which is why
it sits at $70 rather than the $80 of the Sea Blue / Sea Green Splash Bowls. No other piece in the
shop uses this mould.

Scale shots: ruler at position 6 on the platter, position 3 on the bowl. **The coasters have none
deliberately** — see the note below.

**Coasters don't need scale shots.** Size is self-evident from the category and most existing
coaster sets have none. Recorded in `shopify/ADDING_A_BATCH.md` so it doesn't get asked again.

### ⚠️ Before the November show — Collections and POS (added 2026-09-11)
Found when Janet noticed pieces missing from Collections and from the POS app tiles. The website is
**unaffected** — it reads Product type directly and never touches collections. Full explanation and
step-by-step fix in `shopify/FIXING_COLLECTIONS_AND_POS.md`.
- [x] **Publish all products to the Point of Sale channel** ✅ (2026-09-11) — the channel had never
      been added to the store; installing the phone app doesn't do it. Verified by searching for
      Moonstone Thinkers in the POS app and finding it. **The show could run on search alone now** —
      tiles are only a convenience. Redo this after every future import.
- [ ] **Rebuild the five collections as automated ones** (condition: Product type equals …). They
      were made by hand and 121 products are missing from them — Earrings has none at all.
- [ ] Repoint the POS tiles at the new collections, then check each tile on the actual phone
- [ ] Practice sale through POS before the show

### Shop housekeeping — stock-take (added 2026-09-10)

✅ **Mostly cleared 2026-09-11/12.** Weights done, SKUs done, 36 products repriced, the five
collections rebuilt as automated ones, the Point of Sale channel added, and the September batch of
five pieces imported and live. The shop is at **181 products**.

**Still open:** the five new pieces have no weights yet — they went in before the new
weigh-at-photo-time habit. Worth catching on the next pass.


📋 **Printable stock sheet:** `shopify/stock-sheet.html` — **double-click it on your Mac** and hit
Print. (There's a web copy at <https://claude.ai/code/artifact/a987bc2c-4d28-4343-bf95-e6baf78b8707>,
but browsers block printing from a page shown inside another page, so the local file is the one to
use. `shopify/` is excluded in `_config.yml`, so it never appears on werecured.ca.)
All 176 products in one place — SKU, price, weight on file, and a blank column to write packed
weights into. Grouped by category, with a filter to show only the ones still missing a weight.
It's a snapshot taken 2026-09-10, not live — ask Claude to refresh it after a batch goes in.

- [x] **Fill in the 37 missing product weights** ✅ (2026-09-11/12) — 26 done in the big pass, the
      rest with the Thinkers weighed once and applied to all five. **New pieces now get weighed at
      photo time and the weight goes into the import CSV**, so this shouldn't build up again.
      _(original note kept below)_
- [ ] ~~Fill in the 37 missing product weights.~~ 139 of 176 products already have one, so this is
      smaller than it looks. Missing: 13 Coasters, 12 Bowls and Platters, 11 Home Decor, 1 Pendant.
      Weights don't change what a customer is charged under flat-rate shipping, but Shopify prefills
      the parcel weight from them when you buy a Canada Post label — at zero you're typing it in
      every time, and guessing low can mean a returned parcel or a bill for the shortfall. They also
      become mandatory if you ever move to calculated rates or add US shipping.
      **Quickest way:** weigh one packed example per category, then bulk-edit that figure onto the
      rest of that type. Close enough beats zero.
- [x] ~~Two products have no SKU~~ ✅ (2026-09-10) — WC-3900 and WC-3905. They were the only two
      products created by hand in Shopify rather than imported; hand-created products get no SKU.
- [ ] ~~Two products have no SKU~~ — `Sunrise/Sunset Trinket Dish - Set of 2` → type **WC-3900**,
      `Iridescent Dragon Platter` → type **WC-3905**. In Shopify it's Products → the product →
      the **Inventory** box → the **SKU** field. Thirty seconds each, and entirely optional —
      see the note on SKUs below.
- [x] ~~`Frosted Periwinkle Square Earrings` shows as sold out~~ ✅ **It sold!** (2026-09-10) — not
      the quantity-zero trap after all, an actual sale. The site handles this correctly on its own:
      a sold piece shows a **Sold** badge in place of the Add to Cart button. Nothing to do.
      Worth remembering before assuming a zero is a fault — for one-of-a-kind stock, sold out is
      the expected end state.
**What a SKU is, since it came up.** It stands for Stock Keeping Unit, which is a grand name for
a short code that stands in for a product — like a library number. Yours run `WC-1875`,
`WC-3890` and so on, and Claude assigns the next one whenever a batch is imported, so there's
nothing to keep track of.

It's genuinely optional for a shop like this. Where it earns its keep is at a **craft show**: every
piece is one-of-a-kind, so when something sells off the table, a code on the price tag tells you
exactly which listing to mark sold when you get home. Matching by name across 176 similar-sounding
pieces is much harder than matching `WC-3890`. Worth putting on the tags before November.

- [ ] Tidy `Candy Hands`, the only product with its weight in **kilograms** (0.562 kg). The value is
      right, it's just the odd one out — everything else is in grams.

### Email
- [ ] Add `werecured.com` to Google Workspace
- [ ] Add DNS records for `werecured.com` email in Namecheap
- [x] Fix hello@werecured.ca delivery ✅ (confirmed working with a test email, 2026-11-11)

### High Priority — Website Improvements
- [x] Add lazy loading to all images (`loading="lazy"` on all 617 img tags) ✅
- [x] Add meta description and Open Graph tags (in `index.html` head) ✅
- [x] Create a custom 404 page (`404.html`) — branded error page ✅

### Medium Priority — Website Improvements
- [x] Add a favicon — smiley emoji on a dark circle (`favicon.png`, `favicon-32.png`, `apple-touch-icon.png`) ✅ Easy to swap the emoji later on request.
- [x] Add `robots.txt` file — tells search engines how to crawl the site ✅
- [x] Add `sitemap.xml` file — helps Google find and index the site ✅
- [x] Move original HEIC photo files out of the website folder ✅ → now in `/Users/knitwit1/website/werecured-HEIC-originals` (49 photos + iPhone sidecar files)

### Lower Priority — Website Improvements
- [x] Add ARIA labels for screen readers ✅ (Quick Look buttons now name their product; lightbox close/prev/next buttons + dialog role labeled)
- [~] Improve alt text on thumbnail images — reviewed: the 231 "view N" thumbnails already include the product name (e.g., "Purple confetti pendant view 2"), which is reasonable for screen readers. Main product images have full descriptive alt text. Rewriting all 231 by hand risks inaccuracy without viewing each; leaving as-is unless we improve them gradually.

### ~~Future — Product Data Refactor (son's suggestion)~~ — no longer needed ✅

_This was a good idea for the problem at the time: keep all the product details in a `products.json`
file and write a build script that rewrites `index.html` from it, so adding a piece wouldn't mean
editing HTML by hand._

**The move to Shopify (July 2026) solved the same problem better** — products live in Shopify, the
website builds its galleries from them automatically, and inventory and checkout come along for
free. There's nothing left for a JSON file and build script to do, so **this isn't being built**.
Kept here so the idea doesn't get proposed again from scratch.

### Business
- [x] Update website Contact section with real email address (hello@werecured.ca) ✅
- [x] Decide on online selling method ✅ → **Shopify** (headless: Shopify runs products/inventory/checkout + in-person POS; werecured.ca stays as the custom storefront). Setup steps in `shopify/SHOPIFY_SETUP.md`; integration plan approved.
- [x] Add prices to product listings ✅ — all 153 pieces priced ($25–$150). Use `PRICING_SCHEME.md` for each new piece.
- [x] Write a privacy policy ✅ (Shopify template) — see `shopify/STORE_POLICIES.md`
- [x] Write a return/shipping policy ✅ (all-sales-final + damaged-refund; flat-rate shipping) — `shopify/STORE_POLICIES.md`
- [x] Turn OFF tax collection in Shopify ✅ (2026-07-15) — "Charge tax" unticked on all products (small seller — see Sales Tax section). Confirm via a test checkout showing $0 tax.
- [ ] Keep an eye on gross sales vs the **$10k BC PST** threshold (then $30k GST) — register when approaching
      - **2026-12-01:** a genuine Shopify email (no-reply@shopify.com) said the store "has exceeded the sales
        tax threshold in British Columbia". Checked Analytics: gross sales Jan 1–Dec 1 2026 were **$1,205**
        (15 orders). Nowhere near $10k, so the alert was ignored and tax stays off. Shopify's alert
        likely doesn't allow for BC's small-seller exemption
      - The Shivering Sheep's bag sales count toward the same $10k (same person), and they now run through
        this POS as Custom sales. Add both businesses together when checking

---

## Print & Packaging Materials

Print-ready designs live in the `print-materials/` folder (excluded from the public website).
They match the site branding, using a groovy retro wordmark font (**Bagel Fat One**) mixed with
Righteous and Nunito, on the rainbow-on-dark palette.

| File | What it is | Finished size |
|---|---|---|
| `business-cards.pdf` | Front + back | 3.5 × 2 in, double-sided |
| `stickers.pdf` | 3 designs | 3 in round die-cut |
| `thankyou-cards.pdf` | Front + inside | 5 × 7 in, double-sided |
| `wrapping-paper.pdf` | Repeating gift-wrap pattern | 12 × 12 in seamless tile |
| `gift-tags.pdf` | 9 "Thank You" tags per sheet | Letter cardstock (cut + punch at home) |
| `booth-banner.html` | Booth banner for the gift show | 72 × 24 in (6ft × 2ft) vinyl |
| `table-sign.html` | Table sign with the QR code | 5 × 7 in, two versions (print the dark one) |
| `jewellery-card.html` | Tent card for pieces not listed online | folds to 5 × 3.5 in |

- All files include a print "bleed" edge, ready for an online service (VistaPrint, Canva Print,
  Sticker Mule) or a local print shop. See `print-materials/README.md` for ordering steps.
- Featured close-up photos: IMG_3064, IMG_3309, IMG_3134, IMG_3131, IMG_3188.
- Business card front: name centred on the bright **Ocean Daisy** coaster (IMG_3091); back is **plain white** with the rainbow logo.
- `business-card-coaster-options.html/.png` keeps the four coaster mock-ups that were considered.

**The wordmark is Bagel Fat One everywhere** (decided 2026-09-06). The business cards were
already printed in it, so the website was changed to match the cards rather than the other way
round — the name now reads `We're Cured!` in lower case on the site's hero and footer, exactly as
it does on the cards, gift tags and thank-you cards.

**Bungee is still in use, but only for headings** — section titles, product names and the cart.
Worth knowing: Bungee has no lowercase letters at all. It draws capitals however you type it,
which is why the site's hero read `WE'RE CURED!` for months even though the HTML said
`We're Cured!`.

One catch when either wordmark is used with a rainbow gradient: the gradient is painted across
the whole element and then clipped to the letters, so a heading that spans the full page width
shows the letters only the middle of the sweep. Both the hero and the footer logo are set to
`display:inline-block` so the gradient shrink-wraps the text and the full rainbow lands on it.

### To do — Print materials
- [ ] Choose a print service and order a small test batch of business cards + stickers
- [ ] Decide on sticker cut type (die-cut vs kiss-cut) and quantity
- [x] Matching "Thank You" gift tags created (`gift-tags.pdf`) ✅

---

## Online Store (Shopify — headless)

Plan: **headless Shopify** — Shopify holds products, inventory, and checkout; werecured.ca stays
the custom storefront ("Enhance current cards" approach). In-person sales will use **Shopify POS**
so online + markets share one inventory. Full plain-language steps: `shopify/SHOPIFY_SETUP.md`.

- **Account:** created, signed in via the **Google account janethardy@werecured.ca**.
- **Status: ✅ Live since 2026-07-10.** Identity verification cleared, payments active, the website
  renders products straight from Shopify, and the cart and checkout work. **153 pieces live** as of
  2026-08-17, all priced and photographed.
- **Adding more:** one piece at a time → `shopify/ADDING_PRODUCTS.md`. A whole batch →
  `shopify/ADDING_A_BATCH.md`.

_The July 2026 setup steps (identity verification, the first CSV import, wiring up the cart) are all
finished. They're kept in `shopify/SHOPIFY_SETUP.md` as a record of how the shop was built._

### Pendant necklace choice (added 2026-11-12)

Every pendant comes on the buyer's choice of **black cord, silver chain or gold chain**, at no extra
charge (Janet has other colours, but three keeps it simple). On werecured.ca, a pendant in the cart
shows a **Necklace** dropdown, black cord by default. The choice appears on the order in Shopify
next to the pendant, as "Necklace: Gold chain" and so on. Check it before packing.

It's deliberately **not** set up as Shopify variants: each pendant is one of a kind, and three
variants would let the same pendant sell three times. It works on every pendant automatically,
old and new, as long as its product type is **Pendant**.

Orders from the **Facebook / Instagram shop** skip the website cart, so they don't get the
dropdown. Those come on black cord unless you message the buyer to ask.

### Sales Tax (BC) — currently charging NO tax

Janet lives in **BC** and operates as an unregistered **small seller / small supplier** (sole
proprietor, no business number, selling online from home + occasional markets). Under Canadian and
BC rules she is **not required to register for or charge any sales tax** while under the thresholds:

- **BC PST (7%):** exempt as a **"small seller"** while gross sales are **≤ $10,000** over the previous
  12 months **and** she has no established commercial premises (home + markets qualifies). This is the
  **lower threshold — the one to watch.**
- **GST (5%, federal):** exempt as a **"small supplier"** while total sales are **under $30,000**
  over a rolling 12 months.

**Decision (2026-07-15): charge no tax.** In Shopify, tax collection is being turned **off**:
- Settings → Taxes and duties → Canada: no GST/PST number entered, no tax collected.
- Per-product **"Charge tax on this item"** unticked. (Bulk-edit method: Products → select all →
  **Edit products** → add the **Charge tax** column → uncheck all → Save. New products: untick it on
  the product page before saving.)

⚠️ **Watch the $10k PST threshold.** Once gross sales approach $10,000 in any 12-month period, Janet
must register for BC PST and start charging 7% (and register for GST at $30,000). Use Shopify
Analytics to keep an eye on the running total. BC PST info line: **1-877-388-4440**.

### How to turn tax back ON later (when registering)

Two switches control tax: (1) the **store-level master switch** — Settings → Taxes and duties, where
you enter a GST/PST number and set a region to collect; and (2) the per-product **"Charge tax on this
item"** box. **Tax is only charged when BOTH are on.** Right now the master switch is off, so no tax is
charged regardless of the checkboxes; the per-product boxes were also unticked as a safety measure.

When gross sales hit the threshold and Janet registers:
1. **Master switch:** Settings → Taxes and duties → Canada → enter the **PST (and later GST) number**
   and set BC to collect. This is the main one.
2. **Re-tick the products in bulk** (not one-by-one): Products → select all → **Edit products** → add
   the **Charge tax** column → tick the first cell and copy it down the whole column → **Save**.
   (New products default to "Charge tax" already ticked, so only the previously-unticked ones need it.)
3. In **POS**, the same tax settings apply automatically once the master switch is on.

_Alternative lower-effort approach (not currently used): leave every product's "Charge tax" box ticked
and rely solely on the master switch being off. Then registering = flip the one master switch, no bulk
edit needed. Current setup unticks per-product instead, which is a touch safer._

_Note: general guidance, not accountant advice — confirm edge cases with the CRA / BC Ministry of Finance._

## In-Person Sales — Shopify POS (craft shows / markets)

In-person sales use the **Shopify Point of Sale (POS)** app, which shares one inventory with the
online store. POS sales live on the **Point of Sale** channel — completely separate from the
**Headless** channel that feeds werecured.ca, so nothing sold in person appears on the website.

### Taking card payments — Tap to Pay
- **Phone = the card reader.** Shopify **Tap to Pay** turns the phone itself into the reader; the
  customer taps their card/phone/watch on it. No separate device needed.
- **iPhone XS or newer** (recent iOS) supported; many newer **Android phones** too.
- **iPad/tablet can NOT be the tap reader** — it can run POS and ring up sales, but needs a separate
  card reader or manual card entry. **Use the phone for tap-to-pay.**
- **Manual card entry** (typing the number) works on either device as a backup.
- Card sales deposit to the **same Shopify Payments bank account** as online orders.

### One-time setup
- [ ] Download **Shopify Point of Sale** app (separate from the admin app) on the phone
- [ ] Sign in (janethardy@werecured.ca — Google sign-in; password in Dashlane)
- [ ] POS menu → **Settings → Payments → Set up Tap to Pay on iPhone** → accept terms
- [ ] Confirm **Shopify Payments** is active (same as online payments)
- [ ] Do a small **test sale + refund** to confirm it all works
- Note: **POS Lite is free/included** — no need for paid POS Pro for markets.

### Selling an in-person-only item (not on the website)
Two ways — neither touches werecured.ca:
1. **Quick custom sale (easiest for one-offs):** POS sale screen → **Add custom sale** → type a name
   + price → add to cart → checkout. Nothing gets added to the catalogue or website.
2. **POS-only product (if reselling / tracking stock):** create the product but publish it to the
   **Point of Sale** channel only — leave **Headless unchecked** so it stays off the website.

### Craft-show day checklist
- [ ] Phone charged + charging cable / battery bank
- [ ] Shopify POS app installed, signed in, Tap to Pay tested
- [ ] Internet available (wifi or cell data — required to take payment)
- [ ] Cash float for change (if taking cash); record cash sales in POS too
- [ ] Packaging: bags, thank-you cards, business cards, stickers
- [ ] Price list / prices visible on items

## Current focus (decided 2026-08-25)

**Pendant uploads are paused — everything else carries on as normal.** Bowls, platters, coasters
and home decor keep getting photographed and listed as they're finished. It's specifically the
**pendants** being held back: there are 30–40 of them, no two alike, and listing that many
one-of-a-kind variations is a lot of work for pieces that will likely sell at the show anyway.
(Clarified 2026-08-27 — an earlier version of this note said uploads were paused across the board,
which was wrong.)

Separately: with 173 products live nothing has sold online yet, and the cause is **reach, not
stock**. The Instagram account (@were_cured) is set up properly, bio and werecured.ca link in
place, with posts up — but around **59 followers** as of 2026-08-25. More products won't fix that;
that's an argument for putting effort into Instagram, not an argument against listing finished work.

**Listing finished pieces is also what makes an Instagram post worth doing** — if someone sees a
piece in a post and wants it, it needs to already be buyable on the site.

_Janet's daughter helps with Instagram._

So the plan is:
- **Keep the remaining inventory for the gift show, first weekend of November 2026.** Roughly 30–40
  pendants, no two alike, all around $50. Sell them via POS **Add custom sale** — no listings or
  photography needed (see the In-Person Sales section).
- **Photograph and list only what doesn't sell**, after the show.
- **Take one group photo of all the pendants before the show** — a strong pre-show Instagram post,
  a record of what was there, and insurance on ~$2,000 of stock.
- **Make sure every show customer leaves with the website address** — cards, stickers, a QR code on
  the table. Show buyers are the warmest possible audience for later online sales.

Note for pricing at the show: keep pendants at the online price (~$50) so nobody finds a different
price afterwards. A bundle (2 for $90, 3 for $130) moves stock and reduces what needs photographing
later.

## Marketing / Social Media

- **Instagram:** @were_cured — main channel for reaching new customers and driving traffic to werecured.ca.
- **Guide:** `marketing/INSTAGRAM_GUIDE.md` — plain-language starter kit (bio, weekly plan, Reel ideas,
  caption templates, copy-paste hashtag sets, First Week Checklist). Kept off the public site.
- **Show countdown:** `marketing/SHOW_POSTS.md` — ready-to-paste posts counting down to the
  November 2026 gift show, plus a local/show hashtag set and the after-the-show post that sends
  visitors to werecured.ca. Fill in the show name, venue and hours once at the top.
- **Strategy in a nutshell:** lean on **Reels** (process/pour/glow-reveal videos), post ~3×/week,
  always end with a call to action + link to werecured.ca. Consistency over perfection.

### To do — Marketing
- [x] Update Instagram bio + put werecured.ca in the profile website field ✅ (verified live 2026-08-25)
- [ ] Post first process/glow Reel and 2 finished-piece photos this week (First Week Checklist)
- [ ] Work through `marketing/FIRST_MONTH_POSTS.md` — 4 weeks of ready-to-paste captions for real pieces
- [ ] Fill in show name / venue / hours at the top of `marketing/SHOW_POSTS.md`
- [ ] Take the pendant group photo (needed for the first countdown post, ~5 Oct)
- [x] Booth banner designed ✅ — `print-materials/booth-banner.html`, 72" × 24" vinyl

**Booth size:** the November 2026 gift show booth is **10ft × 10ft**. The banner was still kept at
**6ft × 2ft** rather than sized up to 8ft, deliberately: 6ft fits a standard 6ft table front with
a clean 2ft drop *and* hangs behind, so it works at shows whose booth size isn't known yet. In a
10 × 10 booth, hang it centred on the back wall — the spare wall either side reads as intentional.
The artwork is 3:1 and would need re-cutting for a different shape; at 8ft × 2ft the same file
still prints at 38 dpi, so going bigger later is possible without a reshoot.
- [x] **Banner design chosen** ✅ 2026-09-06 — the Ocean Daisy photo full-bleed behind the
      Bagel Fat One wordmark, matching the business cards, at the middle of three brightness
      levels ("1B"). It is now `print-materials/booth-banner.html`; the options file is deleted.
      The all-caps and light-cream alternatives were dropped, as was an earlier medallions design
- [x] Banner photo settled ✅ 2026-09-07 — Janet reshot the coasters close-up and filling the
      frame. Ten candidates were scored; **IMG_4374** won: 50 dpi across 6 feet (was 28), richest
      colour of the set, and virtually no table in shot. `images/banner-background.jpeg` is a
      3600 × 1200 band from it. The Ocean Daisy coaster is no longer used by the banner — its
      white flecks are embedded in the resin, not surface dust
- [ ] Print the booth banner (open the file, Print → Save as PDF at 72 × 24 in, send to a printer)
- [x] Table sign made ✅ — `print-materials/table-sign.html`, 5" × 7", carries the QR code to
      werecured.ca (the banner deliberately has no QR: hung behind the table it is too far away
      for phones to read). Two versions — photo background and dark — print whichever matches
      the banner chosen
- [ ] Print the table sign (`table-sign.pdf`, page 1 — the dark version) and buy a cheap acrylic
      5 × 7 photo holder to stand it in
- [ ] Print two or three jewellery cards (`jewellery-card.pdf`), trim to 5 × 7 and fold in half —
      they stand on their own beside the pendants and earrings
- **Wording note:** neither the sign nor the card claims a piece on the table can be bought online.
      The show pendants and earrings are not listed individually, and show/online stock share one
      Shopify inventory, so anything sold at the booth disappears from the site at once. The sign
      offers **shipping** instead, which is true of everything on the table. The jewellery card
      leads with the hand-picked dried flowers — once the year's are used there are no more until
      they grow again, which is honest scarcity rather than a sales line
- [ ] Claude can help: captions for specific pieces, a monthly posting calendar, fresh hashtag sets

### Paid ads (started 2026-11-18)
- **Plan:** boosted posts first, not Ads Manager. **$5/day, 7 days at a time, Victoria + ~40 km**,
  goal "More website visits" to werecured.ca (or a category link like werecured.ca/#bowls). Then try
  **BC + Alberta** to compare. Last gift-season boost ends ~**December 10**. First month ~$100–150.
- **Guide:** `marketing/BOOSTING_POSTS.md` (steps, what the numbers mean, Page invites, a spending log)
- Catalogue/shop ads wait until the Facebook/Instagram shop product links are fixed (see below)
- [x] First boost started ✅ (2026-11-20): Sapphire Cascade photo post, product-tagged, $35 over 7 days,
      Victoria + Advantage+ audience, link werecured.ca/#product/sapphire-cascade-drip-bowl. Getting there:
      no reel could be boosted (library music), and the prepaid ad account needed funds added via
      **instagram.com in Safari on the phone → Ad tools → Payment settings** (the app says "Ad account
      restricted" until then)
- [x] First boost results ✅ (checked 2026-11-28): $34.88 spent, 4,220 people reached, 5,720 views, 203 post engagements, **190 link clicks = about 18¢ each** (guide says under $1 is good). **No sales** from it (Janet, 2026-11-28)
- [x] **Second boost: earrings carousel** ✅ boosted 2026-11-28. Eight close-up photos in
      `werecured-product-photos/boost-2026-11-earrings/`, caption and steps in `marketing/BOOSTING_POSTS.md`
      ("Boost 2"). Link werecured.ca/#earrings, Victoria makers audience, $35 over 7 days. Tests whether a
      $25–40 price point turns cheap clicks into sales
- [ ] Check the earrings boost results around 2026-12-05 (clicks, cost per click, any sales). No earrings sold as of 2026-12-04;
      log the final numbers in `marketing/BOOSTING_POSTS.md`
- [x] Paste the new Aurora Bowl description into Shopify before boost 3 starts (it's in Apple Notes,
      "Aurora Bowl description"; it says the LED light base in the video isn't included)
- [ ] Boost 3: Aurora Bowl video (filmed 2026-12-05 on a turntable with colour-changing light; silent copies made 2026-12-08). Victoria only, so it can run to about
      Dec 14–15 (local parcels arrive in a day or two). Plan in `marketing/BOOSTING_POSTS.md`
- [x] **Done 2026-11-28 (Janet chose it):** gave New Arrivals its own always-on row under Featured
      (8 newest, automatic) instead of only appearing when nothing is tagged Featured. Featured would keep
      showing whatever's tagged, up to 8. Small change to `renderFeatured()` in index.html
      Related: category galleries sort A–Z, so new pieces with a NEW badge get buried (Sea Glass Shallows Tray
      is no. 53 of 65 in Bowls). Not done: showing NEW pieces first in each category (Janet picked the row instead)
- **Where to link:** a reel showing several pieces → **werecured.ca** (tag those pieces Featured so they
  lead the home page); a post about one piece → `werecured.ca/#product/<handle>` opens just that piece
- [x] Invite friends to follow the Facebook Page ✅ (found already done, 2026-11-25: the invite list shows everyone as invited; Facebook offers this when a Page is first set up)

### Facebook & Instagram shop (set up 2026-11-11)
Connected through Shopify's **Facebook & Instagram** app. Choices made during setup: data sharing
**Conservative** (only worth raising to Enhanced if paid ads start), a new dataset, an ad account
Shopify created automatically (unused, no payment method), shop email **hello@werecured.ca**,
returns **0 days** to match "all sales final".
- [x] Catalogue synced: 228 items, all 228 approved; Facebook Page and @were_cured both Active ✅ (2026-11-12)
- [ ] Add the 4 drip bowls (and future batches) to the Facebook & Instagram channel — batch guide step 7
- [x] Facebook Page: no Shop tab is offered (Meta has shrunk it), so the Page buttons are **Message** +
      **Learn more → https://werecured.ca** instead. Checked from the iPad as a visitor ✅ (2026-11-12)
- [x] Instagram Shopping works ✅ (2026-11-20): product tags (name, photo, price) can be added to posts. There's
      no "Shopping" item in Instagram's Tools menu any more, so the product tag offer is the sign it's on
- [x] **How Janet posts (settled 2026-11-25):** post in the **Instagram app** first. It auto-shares to her
      personal Facebook (Accounts Centre → Sharing across profiles only offers personal profiles, never a Page).
      Then post the same thing to the **We're Cured! Page** from the **Meta Business Suite** app. Business Suite
      also holds The Shivering Sheep, so switch business with the name at the top and check it says We're Cured!
      Lessons from the first post (Lapis Gold Drip Bowl):
      - Piece links need the `#`: `werecured.ca/#product/<handle>`. Without it the page is "Page Not Found"
      - A link in the text attaches a **link preview** showing the website's share picture (a rainbow coaster),
        which replaces the photos on Facebook and blocks Instagram. Tap the ✕ on the grey preview box
      - Instagram needs every photo in a multi-photo post to be the **same shape**. Business Suite won't fix
        that, so it posts to Facebook only. The Instagram app crops them to match (square suits wide bowl shots)
- [ ] Tap a product in the Facebook/Instagram shop on a phone and see where it lands. Shoppers go to
      Shopify's own product page, not werecured.ca; if it shows a password or "opening soon" page, ask Claude
      **Checked 2026-11-18 from the outside: `fbkwka-jw.myshopify.com/products/<handle>` gives "page not
      found"**, because products are published to the Headless channel, not Shopify's Online Store. So a
      tap on a product in the Facebook/Instagram shop most likely dead-ends. Not yet confirmed on a phone.
      Fix before any catalogue/shop ads; plain boosted posts linking to werecured.ca aren't affected
- [x] **Shop-link fix** ✅ (2026-11-20): Janet pasted the forwarding code into the Shopify theme (Horizon →
      layout/theme.liquid) per `shopify/SHOP_LINKS.md`. Tested: `fbkwka-jw.myshopify.com/products/<handle>`
      now lands on werecured.ca with that piece open. **Don't press Horizon's "Update"** without
      re-checking the code survives. Still worth one real tap from the Instagram shop on a phone



| Service | Purpose | Login | Password |
|---|---|---|---|
| Namecheap | Domain registration | knitwit1@telus.net | Dashlane |
| Google Workspace | Business email | janethardy@werecured.ca | Dashlane |
| GitHub | Website hosting (GitHub Pages) | janetlhardy / knitwit1@telus.net | Dashlane |
| Shopify | Online store + POS | janethardy@werecured.ca (Google sign-in) | via Google / Dashlane |
| Facebook & Instagram (Meta) | Shop on Facebook/Instagram, synced from Shopify's **Facebook & Instagram** sales channel | Janet's Facebook login | Dashlane |
