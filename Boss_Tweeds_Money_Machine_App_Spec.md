# "Boss Tweed's Money Machine" — App Specification
### Unit 1 Interactive App · The Gilded Age (1877–1898) · *Common Build Standards apply (Pattern B — Standalone Widget)* · US History Build Standards Addendum applies (Federal Navy palette, 7th grade reading level)

## 1. At a Glance
| **TEKS** | §113.41(d)(3)(A) — political machines, civil service reform | **Type** | Clickable city-budget ledger + cartoon-decoder widget — single HTML, GitHub Pages, Wix |
|---|---|---|---|
| **Interaction** | A mock 1871 New York City budget ledger: tap a plain line item to flip it over and reveal the real, shocking price Tammany Hall billed the city. A second tab holds three Thomas Nast cartoons; tap glowing hotspots on each to decode the symbols. A closing panel explains how the scandal led to the Pendleton Civil Service Act. |

**Pitch:** You are auditing New York City's books in 1871. Every plain-sounding expense hides a con. Flip the ledger cards to catch Boss Tweed in the act, then crack the code in the cartoons that finally brought him down.

## 2. Content Inventory (real facts — sourced from the Gilded Age study guide)

### 2.1 Ledger cards (front = innocent description, back = the real bill + explanation)
| Front (what was billed for) | Back (the real price + the truth) |
|---|---|
| "2 days of plaster work" | **$137,000** — paid to a plasterer for two days of labor. A fair job might have cost a few hundred dollars. The rest was a kickback to the Tweed Ring. |
| "3 tables and 40 chairs" | **$179,000** — a furniture bill for one small order of tables and chairs, padded so contractors and Tweed's circle could split the profit. |
| "New County Courthouse — original budget" | Budgeted at **$250,000**. By 1871 it had cost more than **$13 million** — a national symbol of Gilded Age corruption. |
| "Public works jobs, various" | Tweed handed out thousands of city jobs to loyal supporters, including **12 'manure inspectors'** — a job invented just to reward one follower. |
| "Total funds diverted, Tweed Ring era" | Historians estimate Tweed and his ring stole between **$25 million and $200 million** from New York City — billions of dollars in today's money. |
| "A bag of coal for a poor family" | The other side of the machine: Tammany Hall leaders also handed out real help — coal, jobs, legal aid — to immigrant families the rest of the city ignored. This built fierce loyalty, even while the same machine robbed the city blind. |

### 2.2 Nast cartoon decoder (3 cartoons, each with 2–3 tappable hotspots)
1. **"The Brains" (1871)** — Tweed's body topped with a giant **moneybag for a head**. *Hotspot: the moneybag head* → "Nast drew Tweed's head as a bag of money to say one thing: greed was literally what ran his mind." *Hotspot: the diamond stickpin* → "Tweed really did wear a large diamond — Nast used it to mock his flashy, stolen wealth."
2. **The Tammany Tiger** — a snarling tiger mauling a woman labeled "The Republic," while Tweed and his ring watch from an emperor's box like Roman rulers at the Colosseum. *Hotspot: the tiger* → "The tiger was Tammany Hall's own fire-company mascot. Nast turned the machine's proud symbol into a monster attacking the public." *Hotspot: the Roman emperor's box* → "Showing Tweed's ring as Roman emperors enjoying the show compared city corruption to the cruelty of the ancient arena."
3. **A "Boss Tweed Convention" cartoon** — Tweed depicted as a giant, controlling puppet-like delegates. *Hotspot: Tweed's oversized hand* → "Nast drew Tweed larger than everyone else in the room to show how completely he controlled New York's politics — no vote happened without his say-so."

Each card also carries the real quotes: Tweed's boast, *"The ballots made no result; the counters made the result,"* and his complaint about Nast, *"My constituents can't read, but damn it, they can see pictures!"* Explain in one plain sentence why cartoons hurt Tweed more than newspaper articles did: many voters couldn't read, but everyone could understand a picture.

### 2.3 Closing panel — from Scandal to Reform
- Tweed was convicted, escaped jail, was **recaptured in Spain** (an official recognized him from a Nast cartoon), and died in prison in 1878.
- The scandal was a local case of a national problem: the **spoils system**, where winning politicians handed out government jobs to loyal supporters instead of qualified workers.
- On July 2, 1881, disappointed office-seeker **Charles Guiteau** shot President **James Garfield**, who died 80 days later. The assassination of a president by a man demanding a patronage job shocked the country.
- Congress responded with the **Pendleton Civil Service Act (1883)**, signed — ironically — by former spoils-system insider **President Chester A. Arthur**. It required many federal jobs to be won through **competitive exams**, created a **Civil Service Commission**, and made it illegal to fire workers for political reasons.
- One-line takeaway card: "A cartoon helped topple a crooked boss in New York. A president's murder helped topple the spoils system nationwide. Both taught the same lesson: government jobs should be earned, not bought with loyalty."

## 3. Build Notes
**Data shape:**
```json
{
  "ledgerCards": [{ "id", "front", "backPrice", "backExplanation" }],
  "cartoons": [{ "id", "title", "image", "hotspots": [{ "x", "y", "label", "explanation" }] }],
  "closingPanel": { "cards": [{ "title", "text" }] }
}
```
**Interaction detail:** Ledger view = a grid of flip cards (CSS 3D flip on tap/click); a small "$" badge pulses on unflipped cards to invite taps. Cartoon view = full-width image with numbered glowing dot hotspots (tap → info popover with a short arrow pointing to the detail). Bottom nav: **Ledger → Cartoons → Pendleton Act** tabs. A running "Items uncovered" counter (not a score — just a completion nudge) encourages tapping every card and hotspot.

**Palette — Federal Navy system (restate explicitly; do not use Texas brown/tan/parchment):**
`--paper #f6f7fb` (page background) · `--card #ffffff` · `--ink #20242b` · `--ink-soft #565f6e` · `--brand #1f3864` (deep federal navy — headers, hero, ledger card backs) · `--brand-deep #152947` (gradient/hover) · `--gold #b8860b` (price numbers, stars, accent underlines) · `--app #2f6f8f` (steel-teal — this app's accent, tab highlights) · `--line #dde2ea` (borders). Hero gradient `linear-gradient(135deg,#152947,#1f3864 55%,#2c4a7c)`. System-UI font stack, 14px rounded cards, cool soft shadows, 16px+ body text, colorblind-safe hotspot markers (icon + number, not color alone), responsive to 360px. Footer: "Made for 11th Grade U.S. History · TEKS §113.41(d)(3)(A)."

**Higgsfield prompts** (append this art-direction line to each: *"Semi-realistic historical illustration, 1870s New York City. Dignified, no caricature exaggeration of real ethnic or immigrant groups, no gore, no text baked into the image, warm but restrained tone."*):
1. Hero: "A cluttered 1871 city clerk's desk with an open ledger book, quill, and a stack of oversized bills, lamplight, New York City Hall visible through a window."
2. Ledger card back backdrop: "A simple textured navy ledger-paper background with a faint dollar-sign watermark, for use behind flipped price reveals."
3. Nast cartoon frame: "An ornate 1870s engraved frame border suitable for displaying a political cartoon, aged paper texture, no image inside."
4. Courthouse: "The unfinished New York County Courthouse under scaffolding, workers and wagons of stone nearby, overcast sky, 1871."
5. Pendleton panel: "A formal 1880s civil service exam room, rows of desks, applicants writing, a proctor at the front, calm and orderly."
6. Tweed's capture: "A dockside scene in a Spanish port town, 1876, a plainly dressed man being quietly escorted by officials — restrained, no violence."

**Model & effort workflow:** Fable writes all ledger-card and hotspot explanation copy at a 7th grade level (short sentences, define "civil service," "spoils system," and "patronage" on first use) → Sonnet builds the flip-card and hotspot components, wires the navy palette, and handles responsiveness → deploy to GitHub Pages → embed in Wix. **Opus is not needed** — the flip/hotspot interaction reuses a pattern already proven in the Texas apps, so this is a Sonnet-only build; prompt Matt to stay on Sonnet unless the flip-card component behaves unexpectedly on mobile, in which case raise to Opus briefly for the CSS/state fix.

*Everything else per the Common Build Standards and the US History Build Standards Addendum.*
