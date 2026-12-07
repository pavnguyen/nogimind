# meta-refresh spec

Request (verbatim): "dò xem có meta mới hay chiêu gì mới để bổ sung cho app của tôi không?"

Meaning: search whether there is new meta or new techniques worth adding to the app.

Short name for this work: **meta-refresh**.

Status: implemented on 2026-12-07. All ten skills in section 6 landed with EN/VI/FR content and
verified videos, the three positions in section 7.1 are in `content/shared/positions.json` and
`content/positions/`, and the archetype membership in section 7.3 is wired. The research and
reasoning below are kept as written, including the rejected table, so a re-run does not repeat
it. Still open from section 12: O1 (the emerging badge), and section 8 reframing.

This spec follows the working style of `skills-study-hub-spec.md` and
`meta-coverage-batch-plan.md`: locked decisions first, evidence per topic, then authoring order
and gates.

---

## 1. Locked decisions

Answers the user gave during this interview. These are binding unless explicitly revisited.

| # | Decision | Chosen | Round |
| --- | --- | --- | --- |
| D1 | What the spec decides | Research plus a ranked addition plan: gap evidence, proposed skills with ids, domains, levels, relations, authoring order, gates | 1 |
| D2 | Freshness bar | Include proven **and** emerging **and** niche/experimental candidates, each tagged honestly | 1 |
| D3 | Source proof | A live, verified no-gi instructional video is the authority. Written trend articles provide context only | 1 |
| D4 | Audience weighting | Balanced between recreational and competitive, but the plan is **ordered beginner-first**: everything a newer grappler can use comes before the hottest elite topic | 2 |
| D5 | Variants vs existing skills | A named modern system gets its own skill even when an adjacent skill touches part of it, and the two are linked by relations | 2 |
| D6 | Wiring | Plan the wiring too: every proposed skill lists its position, concept and archetype links | 2 |
| D7 | Old batch plan | Merge its remaining topics into this spec. `meta-coverage-batch-plan.md` stays untouched as the record | 3 |
| D8 | Batch layout | Themed slices, each with its own internal order, instead of one flat list | 3 |
| D9 | Rebalance | Flag over-covered and fading material, and propose reframing (merges, re-weighting, entry points) | 3 |
| D10 | Repeatability | Include a re-run procedure so the scan can be repeated later | 3 |
| D11 | Content depth | Full parity with existing skills: same field set, EN authoritative, VI and FR required | 4 |
| D12 | Video budget | As many verified no-gi references as genuinely exist, deduped, one `primary` | 4 |
| D13 | Surfacing | Tag the new material and plan a visible "emerging/experimental" badge on the skill page and catalogue card | 4 |
| D14 | Failed candidates | Keep a rejected table with the reason and what was checked, so the search is not repeated | 4 |
| D15 | Video verification timing | Verify every candidate video **now**, inside this spec, so nothing listed here is speculative | 5 |
| D16 | Batch size | No cap. Everything that passes the bar goes in the plan; the ranked order decides what is built first | 5 |
| D17 | Reframing timing | Reframing is actioned **after** all additions land, in a separate pass, so the batch never mixes adding and removing | 5 |

---

## 2. Baseline: what the repo contains

Measured with `grep`, `glob` and a `skill.json` scan, not copied from older docs.

### 2.1 Corpus shape

- **160 skills** in 10 domains.
- Levels: **20 beginner**, **79 intermediate**, **61 advanced**. The corpus is heavily weighted
  to intermediate and advanced material.
- Only **9 of 160** skills have no prerequisites, so the app has very few entry points.
- 40 positions in `content/positions/`, 28 concepts in `content/concepts/`, 8 archetypes in
  `src/data/archetypes.ts`.

| Domain | Skills |
| --- | --- |
| `submission_systems` | 46 |
| `guard_offense` | 28 |
| `wrestle_up_wrestling` | 19 |
| `pins_rides` | 16 |
| `positional_awareness` | 12 |
| `passing` | 10 |
| `escapes` | 9 |
| `back_control` | 8 |
| `survival_defense` | 7 |
| `guard_retention` | 5 |

Archetype ids available for wiring: `wrestle-up-player`, `pressure-passer`,
`front-headlock-player`, `back-control-finisher`, `leg-lock-safety-first`, `scramble-controller`,
`submission-chain-hunter`, `defensive-counter-grappler`.

Concept ids available for wiring (28): `positional-hierarchy`, `inside-position`,
`connection-before-control`, `control-before-submission`, `frames`, `wedges`, `levers`, `hooks`,
`posts`, `pummeling`, `head-position`, `hip-line-shoulder-line`, `knee-line`,
`elbow-knee-connection`, `base-balance`, `angle-creation`, `pressure-direction`,
`dilemma-attacks`, `failure-response`, `early-vs-late-defense`, `guard-retention-layers`,
`wrestle-up-philosophy`, `leg-lock-safety-hierarchy`, `deliberate-practice`,
`positional-rolling`, `exposure-before-finish`, `ride-vs-pin-vs-submission`,
`safe-unsafe-rotation`.

Relation types accepted by `SkillRelationSchema`: `prerequisite`, `supporting`, `chain`,
`alternative`, `recommended`. Nothing outside that enum may be authored.

### 2.2 State of the previous batch plan

`meta-coverage-batch-plan.md` listed six zero-coverage topics. Two have landed since it was
written, and the document is stale about one of them:

| Topic from the old plan | Reality now | Action in this spec |
| --- | --- | --- |
| `north-south-choke` | Landed in `content/skills/submissions/north-south-choke/` | Carried over as done |
| `duck-under` | **Landed** in `content/skills/wrestling/duck-under/` (all five files, 3 videos) even though the old plan still lists it as unauthored | Carried over as done. Do not author again |
| `reverse-closed-guard` | Zero files | Kept, and promoted to the leg-entanglement slice |
| `cradle` | Zero files | Kept, placement decided in section 5.3 |
| `banana-split` | Zero files | Kept |
| `eighty-twenty` | Zero files | Kept |

That is four carry-overs, not five. The stale line is recorded here so the next scan does not
re-author `duck-under`.

### 2.3 Constraints that apply to every item below

- No invented technique detail, coach quotes or competition claims. Where a topic cannot be
  grounded, it stays out (see section 9).
- No-gi or modern sources only. Gi and kimono teaching is rejected, including videos whose
  mechanic depends on gi grips.
- Full content parity: `description`, `shortInstruction`, `summary`, `whyItWorks`,
  `commonMistakes`, `coachingCues`, `safetySummary`, `keyCorrections`, `fixItFast`,
  `moneyDetails`, `systemLogic`, in EN, VI and FR.
- Technique names stay in English in every locale: `Reverse Closed Guard`, `Banana Split`,
  `Crazy Dog Pass`, `Body Lock`, `Duck Under`, `Knee Pick`, `Slide By`.
- IDs are lowercase kebab-case and equal the folder name. `80/20` becomes `eighty-twenty`, and the
  slash form is an alias, not an id.
- Relations are authored in one direction only. The build mirrors the reverse direction.
- Every cross-reference must resolve. `validate:relations` is the gate.
- No em dash anywhere in copy, content or this spec.

---

## 3. Research: what the current no-gi meta actually says

Evidence was collected from competition journalism and verified instructionals. Search results
from `ingrappling.com`, `rollbook.app`, `yrciou.net` and `thejiujitsumindset.com` were treated as
unverified: they read as generated trend content, name no primary source, and disagree with the
competition data. **They are not used as evidence anywhere in this spec.** Two sources are used
for the trend layer, both with named authorship and tournament data:

- FloGrappling, "ADCC Trials Technical Trends: Five Takeaways From West Coast Trials"
  (2026-04-22).
- BJJ Heroes, "ADCC 2026 After Math, Data Compilation And Analysis" (2026-09-22).
- FloGrappling, "5 BJJ Trends We Could See In 2025" (2025-01-01), for the reverse closed guard
  breakout and the passing shift.

### 3.1 Leg entanglements became the transition layer, not just a finish

FloGrappling's 2026 trials analysis reports that inside and outside leg attacks have evened out,
that one-dimensional leg lockers are being exposed, and that **the evolution is now in entries**
rather than in breaking mechanics. BJJ Heroes' ADCC 2026 data shows heel hooks down to 4 finishes
from a 2019 peak, while the RNC stays the most-used finish.

Curriculum implication: the app does not need more heel-hook finishes, it needs the **entries and
the positional layer around them**. `reverse-closed-guard`, `eighty-twenty` and the reverse-X
family are exactly that layer. The corpus has zero files for all three names.

### 3.2 Chokes and upper-body attacks still win

FloGrappling's 2026 trials piece calls the triangle the key submission for open guard players and
notes front headlock adoption. The corpus already has `triangle-system`, `front-headlock-system`,
`guillotine-system`, `rear-naked-choke-system` and a `front-headlock-player` archetype, so this
theme yields **no new skill**. It yields one reframing recommendation (section 8.3) about
promoting those systems, and it supports `cradle`'s choke branch staying grounded in
`front-headlock-system` rather than being authored as a new choke.

### 3.3 Passing moved to cross grip, outside pressure, long step, crazy dog

FloGrappling's trends piece names outside passing, cross grip passing and crazy dog passing as the
current top-game tools. The corpus covers body lock, headquarters, outside, over-under, knee cut,
toreando, tripod and the split squat. It has **zero** mentions of `cross grip`, `crazy dog` or
`leg weave`. This is the largest genuinely missing slice relative to the meta, and it is also the
most learnable for a recreational grappler.

### 3.4 Reverse closed guard is a breakout position, not a fad yet resolved

FloGrappling's 2025 trends article calls reverse closed guard the breakout technique of 2024 and
expects its entries to keep evolving. FloGrappling's 2026 trials article shows the entries
maturing. Whether it is permanent is contested, which is why it is tagged `meta:emerging` and
ordered after the passing work rather than first.

### 3.5 Wrestling discipline wins rounds, but the app's wrestling surface is thin

BJJ Heroes' ADCC 2026 summary credits wrestling and positional discipline as a winning approach.
Relative to that, the corpus has 19 skills in `wrestle_up_wrestling` total, and one of them
(`lateral-drop-headlock-throw`) is the only skill physically filed under `wrestle_up_wrestling/`.
Named folkstyle exchanges that transfer cleanly to no-gi (`slide by`, `knee pick`, `cradle`) have
zero coverage, and they are the cheapest beginner-servable additions available.

---

## 4. Gap evidence

Case-insensitive file counts across `content/` and `src/data/`, run before proposing anything,
per the duplication gate in AGENTS.md section 4.4.

| Term | Files | Dedicated skill | Verdict |
| --- | --- | --- | --- |
| `reverse closed` / `reverse-closed` | 0 | none | genuine gap |
| `80/20` / `eighty twenty` | 0 | none | genuine gap |
| `cross grip` / `cross-grip` | 0 | none | genuine gap |
| `crazy dog` | 0 | none | genuine gap |
| `leg weave` | 0 | none | genuine gap |
| `cradle` | 0 | none | genuine gap |
| `banana split` / `suloev` | 0 | none | genuine gap |
| `slide by` / `slide-by` | 0 | none | genuine gap |
| `knee pick` | 1 (`dogfight-knee-tap/videos.json` only) | none | genuine gap |
| `donkey` | 0 | none | gap, but no grounding (section 9) |
| `mickey lock` | 0 | none | gap, but no grounding (section 9) |
| `reverse x` | 0 | none | gap, but weaker proof than the three kept (section 9) |
| `irimi` | 0 | none | covered in substance by `single-leg-x-control`, `outside-ashi`, `straight-ankle-lock-safety` |
| `cross ashi` | 17 | `backside-50-50-cross-ashi` | covered |
| `quarter guard` | 5, all incidental (mount escape content, one video) | none | genuine gap |
| `duck under` | 5 | `duck-under` | covered, do not re-author |

Adjacent skills that must be linked rather than duplicated: `outside-passing`, `bodylock-pass`,
`knee-cut-passing`, `headquarters-passing`, `over-under-pass`, `tripod-folding-pass`,
`half-guard-knee-shield`, `deep-half-guard`, `mount-escape`, `turtle-to-guard-recovery`,
`half-guard-bottom-escape`, `k-guard-entry`, `false-reap-entry`,
`reverse-de-la-riva-transitions`, `single-leg-x-control`, `backside-50-50-control`,
`saddle-inside-sankaku-control`, `truck-twister`, `calf-compression-locks`, `leg-lock-defense`,
`russian-tie`, `arm-drag-system`, `hand-fighting`, `snapdown-front-headlock`,
`ankle-pick-low-single`, `single-leg-bjj`, `mat-return-basics`, `turtle-ride`, `side-control-pin`.

---

## 5. Candidate skills, by slice

Ten skills pass. Every one below has a verified live no-gi video: the `youtubeId`, `title` and
`channel` values in this spec were copied from the live oEmbed response, not guessed.

### 5.1 Slice A: passing (highest learnability, biggest meta gap)

#### A1 `cross-grip-passing`

| Field | Value |
| --- | --- |
| Folder / domain | `passing/` / `passing` |
| Level | intermediate |
| Display name | `Cross Grip Passing` |
| Aliases | `cross grip pass`, `cross grip pressure pass`, `cross grip` |
| Tags | `family:passing`, `risk:low`, `meta:modern_common`, `group:passing` |

Named modern system: grip across the far side of the opponent's torso or leg and pass while the
grip is held, so the passer's weight beats the guard rather than racing it. Distinct from
`outside-passing` (positional route) and `bodylock-pass` (torso lock instead of grip).

- Prereqs: `knee-cut-passing`, `outside-passing`.
- Relations: `bodylock-pass` (chain), `headquarters-passing` (supporting),
  `tripod-folding-pass` (supporting), `half-guard-knee-shield` (supporting).
- Concepts: `pressure-direction`, `head-position`, `inside-position`, `base-balance`.
- Archetype: `pressure-passer`.
- Position wiring: `headquarters-top`, `knee-cut-position`, `bodylock-passing-position`.
- Safety: low. Knee and hip pressure on the bottom player is the only risk; no rotation.

| Video | Title (verbatim) | Channel | Relevance |
| --- | --- | --- | --- |
| `S6R7KtolPGQ` | Cross Grip Passing Overview (Inescapable Pressure Pass) | Dubious Dom | primary |
| `dLk19YVGb0A` | Cross grip passing mini-study | Amarto Rajaram | supplemental |
| `PuPUClsLA_s` | Cross Grip : pourquoi c’est l’un des meilleurs passages de garde actuels | Vincent Nguyen | supplemental |
| `azermlMlF_U` | NO-GI CROSS GRIP DEFENSE | Ursinho BJJ | related |

#### A2 `leg-weave-passing`

| Field | Value |
| --- | --- |
| Folder / domain | `passing/` / `passing` |
| Level | intermediate |
| Display name | `Leg Weave Passing` |
| Aliases | `weave pass`, `leg weave` |
| Tags | `family:passing`, `risk:low`, `meta:modern_common`, `group:passing` |

Knee and shin woven over the bottom player's thigh to pin the half guard and free the hips before
advancing. The corpus teaches the deep half and the knee shield but never the weave that beats
them.

- Prereqs: `half-guard-knee-shield`, `knee-cut-passing`.
- Relations: `deep-half-guard` (chain), `over-under-pass` (alternative),
  `tripod-folding-pass` (supporting), `quarter-guard` (supporting, cross-slice).
- Concepts: `pressure-direction`, `wedges`, `hip-line-shoulder-line`.
- Archetype: `pressure-passer`.
- Position wiring: `half-guard-bottom`, `knee-shield-half-guard`, `headquarters-top`.
- Safety: low. Watch the bottom player's knee line; do not torque the thigh.

| Video | Title (verbatim) | Channel | Relevance |
| --- | --- | --- | --- |
| `9rDzchSk4fw` | Leg weave pass no gi (Lachlan Giles) | Absolute MMA St Kilda - Melbourne | primary |
| `ymHa2f9QqnQ` | The Weave Pass (Lachlan Giles) | Absolute MMA St Kilda - Melbourne | supplemental |
| `RRgLRw-fRM0` | The Weave Pass: Why You Shouldn't Free Your Leg Too Early! | Absolute MMA St Kilda - Melbourne | advanced |

#### A3 `crazy-dog-passing`

| Field | Value |
| --- | --- |
| Folder / domain | `passing/` / `passing` |
| Level | intermediate |
| Display name | `Crazy Dog Passing` |
| Aliases | `crazy dog`, `crazy dog pass` |
| Tags | `family:passing`, `risk:medium`, `meta:emerging`, `group:passing` |

Cross-body control with the head low and a grip on the far hip or knee, used to sit past the guard
while eliminating the underhook. Named system, so per D5 it gets its own skill even though
`bodylock-pass` shares the torso-lock logic.

- Prereqs: `bodylock-pass`, `outside-passing`.
- Relations: `bodylock-pass` (chain), `knee-cut-passing` (alternative),
  `tripod-folding-pass` (supporting), `over-under-pass` (alternative).
- Concepts: `head-position`, `pressure-direction`, `base-balance`, `angle-creation`.
- Archetype: `pressure-passer`.
- Position wiring: `bodylock-passing-position`, `side-control-top`, `turtle-top`.
- Safety: medium, because the head is low next to the opponent's hips. Add the standard guidance
  against a postured-up scramble and against driving the head into the opponent's neck.

| Video | Title (verbatim) | Channel | Relevance |
| --- | --- | --- | --- |
| `lKuXwpfT1e4` | 3 No-Gi Versions of the Crazy Dog Pass | Grappling with Insanity | primary |
| `VZ0f1VZ656E` | Crazy Dog Pass Details - Andre Galvao | Atos Jiu-Jitsu HQ \| World's Best BJJ Academy - Home Page | supplemental |
| `tGFn5NO54Wg` | Crazy Dog Grip to Pressure Pass - Andre Galvao | Atos Jiu-Jitsu HQ \| World's Best BJJ Academy - Home Page | advanced |
| `FGsCJif8pRk` | How to Pass EVERYONE With The Crazy Dog | Adam Leddy BJJ | alternate |

### 5.2 Slice B: wrestling and pins (cheapest, most beginner-servable)

#### B1 `knee-pick`

| Field | Value |
| --- | --- |
| Folder / domain | `wrestling/` / `wrestle_up_wrestling` |
| Level | **beginner** (the only beginner candidate in the batch) |
| Display name | `Knee Pick` |
| Aliases | `knee pick takedown`, `knee tap` |
| Tags | `family:takedown`, `family:wrestling`, `risk:low`, `meta:modern_common`, `group:wrestle_up` |

Low-risk entry that pairs with the existing `ankle-pick-low-single` and `single-leg-bjj`. The
corpus mentions it once, inside a video list, and never teaches it. Beginner-safe: no lift, no
landing on the opponent's head.

- Prereqs: `stance-movement-basics`, `hand-fighting`.
- Relations: `ankle-pick-low-single` (chain), `single-leg-bjj` (chain),
  `dogfight-knee-tap` (supporting), `slide-by` (chain, cross-slice).
- Concepts: `base-balance`, `knee-line`, `head-position`.
- Archetype: `wrestle-up-player`.
- Position wiring: `neutral-standing`, `hand-fighting-position`, `dogfight`, `seated-guard`.
- Safety: low. Knee and ankle are pulled, not cranked; nothing rotates.

| Video | Title (verbatim) | Channel | Relevance |
| --- | --- | --- | --- |
| `2d7cDfHxEX0` | Knee Pick Takedown \| Wrestling For Jiu Jitsu | Merge Grappling | primary |
| `VLYrAYJ-ES4` | Ankle Pick & Knee pick for Older BJJ guys! | Shintaro Higashi | supplemental |
| `rXjIDVMkWGI` | Underhook Knee Pick | Iron Faith Wrestling | advanced |
| `acwcFEYOOBE` | Gordon Ryan \| KNEE PICKS | Jiu Jitsu Moves | related |

#### B2 `slide-by`

| Field | Value |
| --- | --- |
| Folder / domain | `wrestling/` / `wrestle_up_wrestling` |
| Level | intermediate |
| Display name | `Slide By` |
| Aliases | `slide by takedown`, `slideby` |
| Tags | `family:takedown`, `family:wrestling`, `risk:low`, `meta:modern_common`, `group:wrestle_up` |

Tie-break that turns a collar tie or wrist control into a go-behind without changing levels. Fills
the standing back-take gap between `russian-tie`, `arm-drag-system` and `fhl-go-behind`, all of
which exist.

- Prereqs: `hand-fighting`, `stance-movement-basics`.
- Relations: `russian-tie` (chain), `arm-drag-system` (alternative), `fhl-go-behind` (chain),
  `knee-pick` (chain), `duck-under` (supporting, already authored).
- Concepts: `pummeling`, `head-position`, `base-balance`.
- Archetype: `wrestle-up-player`.
- Position wiring: `neutral-standing`, `hand-fighting-position`.
- Safety: low.

| Video | Title (verbatim) | Channel | Relevance |
| --- | --- | --- | --- |
| `vdLUKP5aBXM` | Why Your Slide-By NEVER Works (Fix This One Mistake) \| Upper Body Takedowns: Slide By | Systematic Wrestling | primary |
| `p6vwe-3ouxk` | Slide Bys & Snap Down \| Standup for NoGi | KD Grappling \| Kieran Davern | supplemental |
| `Kql-tZrZLy8` | NCAA/NAIA Champ Shows 3 Simple Slide By Takedowns for Nogi Jiu Jitsu | Daisy Fresh | advanced |

#### B3 `cradle`

| Field | Value |
| --- | --- |
| Folder / domain | `pins/` / `pins_rides` (settled: the pin lives on top, and the entries can be linked rather than owned) |
| Level | intermediate |
| Display name | `Cradle` |
| Aliases | `crossface cradle`, `near-side cradle`, `far-side cradle` |
| Tags | `family:pin`, `family:wrestling`, `risk:medium`, `meta:modern_common`, `group:wrestle_up` |

Head and near knee (or far knee) trapped together. Value in a no-gi BJJ context is threefold:
recognising why you are stuck on the bottom, using it as a pin, and using it to turn the opponent
to expose the back. `ride-vs-pin-vs-submission` is the concept that frames it.

- Prereqs: `side-control-pin`, `mat-return-basics`.
- Relations: `turtle-ride` (chain), `front-headlock-system` (supporting),
  `power-half-ride` (alternative), `north-south-control` (supporting),
  `half-guard-wrestle-up` (chain).
- Concepts: `ride-vs-pin-vs-submission`, `head-position`, `frames`, `pressure-direction`.
- Archetype: `pressure-passer`, `front-headlock-player`.
- Position wiring: `side-control-top`, `turtle-top`, `north-south`.
- Safety: medium. Neck pressure from the crossface must be described as positional, never as a
  crank, and no explosive application.

| Video | Title (verbatim) | Channel | Relevance |
| --- | --- | --- | --- |
| `XcjAnMPIrbY` | Using The Cradle To Smash BJJ Guys by Neil Melanson | BJJ Fanatics | primary |
| `xm1XKIxVw20` | The Most Deadly Grappling Choke From The Cradle Position by Neil Melanson | Bernardo Faria BJJ Fanatics | advanced |
| `EeOnHFnlz7Q` | The Cradle Pin System That Completely Immobilizes Guard Players | Nurik Grappler | supplemental |
| `8ZCWfEZ_K58` | Cradles BJJ | Energia Martial Arts | alternate |
| `O8DhlpZwti4` | Cross Face to Far Side Cradle! #cradle #wrestling #crossface | Iron Faith Wrestling | related |

Note on the choke video: the entry is legitimate no-gi material from a named no-gi instructor,
but its title overstates it. `whyUseful` must describe it as a control-to-choke branch, not as a
"deadly" technique. No violence-amplifying copy.

#### B4 `quarter-guard`

| Field | Value |
| --- | --- |
| Folder / domain | `guard/` / `guard_retention` |
| Level | intermediate |
| Display name | `Quarter Guard` |
| Aliases | `quarter guard`, `quarter-half` |
| Tags | `family:guard`, `risk:low`, `meta:modern_common`, `group:guard` |

The last half-guard layer: the opponent's knee is past the hip line and the bottom player has one
leg trapped. It is where mount and turtle escapes actually land, and where the modern wrestle-up
and leg-entry chains start. The corpus mentions it only inside `mount-bottom` content and one
video, with no skill behind it. This is the missing joint between `mount-escape`,
`turtle-to-guard-recovery` and `half-guard-wrestle-up`.

- Prereqs: `mount-escape`, `half-guard-bottom-escape`.
- Relations: `turtle-to-guard-recovery` (chain), `half-guard-knee-shield` (chain),
  `deep-half-guard` (alternative), `wrestling-up-from-guard` (chain),
  `dogfight-knee-tap` (chain), `leg-weave-passing` (supporting, cross-slice).
- Concepts: `guard-retention-layers`, `frames`, `inside-position`, `wrestle-up-philosophy`.
- Archetype: `wrestle-up-player`, `defensive-counter-grappler`.
- Position wiring: new `quarter-guard` position (section 7), plus `half-guard-bottom`,
  `mount-bottom`, `turtle-bottom`.
- Safety: low.

| Video | Title (verbatim) | Channel | Relevance |
| --- | --- | --- | --- |
| `oOMpgtyVYa8` | Quarter Guard System: Wrestle Up & Attack the Legs with Kyle Boehm | Gold BJJ | primary |
| `9YEcY0Smj88` | Quarter Guard: No-Gi BJJ Techniques - Pressure, Back Attack, Sweep. | Gavin Boardman - Predators MMA and BJJ Manchester | supplemental |
| `_w5pb-sMzHY` | He Steps Back? Take the Back from Quarter Guard \| BJJ No-Gi Class | Knots and Collar | advanced |
| `sMsgoChdaHE` | MTS 205 Quarter Guard Concepts | Eddie Bravo | alternate |

### 5.3 Slice C: leg entanglements (the elite entry layer)

#### C1 `eighty-twenty`

| Field | Value |
| --- | --- |
| Folder / domain | `submissions/` / `submission_systems` |
| Level | advanced |
| Display name | `80/20` (id `eighty-twenty`, alias `80/20`, `8020`, `eighty twenty` so search finds the slash form) |
| Tags | `family:leg-lock`, `risk:high`, `meta:emerging`, `tier:modern-expansion`, `group:leg_lock` |

Entanglement between the 50/50 and the saddle where the attacker's inside leg and hip position give
roughly four fifths of the control. It is the step in the modern chain
`50/50 -> 80/20 -> saddle`, and the corpus has no file for it. Named system, so per D5 it is a
skill rather than a section inside `backside-50-50-control`.

- Prereqs: `backside-50-50-control`, `fifty-fifty-to-heel-exposure`.
- Relations: `saddle-inside-sankaku-control` (chain), `backside-50-50-control` (chain),
  `inside-outside-heel-hook` (supporting), `straight-ankle-lock-safety` (supporting),
  `leg-lock-defense` (supporting), `reverse-closed-guard` (chain, cross-slice).
- Concepts: `leg-lock-safety-hierarchy`, `exposure-before-finish`, `knee-line`,
  `safe-unsafe-rotation`.
- Archetype: `leg-lock-safety-first`.
- Position wiring: new `eighty-twenty` position, plus `backside-50-50`, `saddle-inside-sankaku`,
  `outside-ashi`.
- Safety: high. Never remove or soften the leg-lock safety guidance, and never encourage explosive
  application. This skill teaches entry and control before any finishing mechanics.

| Video | Title (verbatim) | Channel | Relevance |
| --- | --- | --- | --- |
| `6fLuhvhUw-w` | 80/20 to Outside Sankaku When They Block the Reaping Leg by Lachlan Giles | BJJ Fanatics | primary |
| `lEoEl_fDYOg` | 80/20 Straight Ankle Lock (and Toe Hold) | Revolution BJJ | supplemental |
| `qaKOMDnmXEM` | Island Top Team BJJ 50/50 Seminar 8 the 80/20 Guard | Island Top Team | advanced |

#### C2 `reverse-closed-guard`

| Field | Value |
| --- | --- |
| Folder / domain | `guard_offense/` / `guard_offense` |
| Level | advanced |
| Display name | `Reverse Closed Guard` |
| Aliases | `reverse closed guard`, `reverse-closed`, `inverted closed guard` (only if the alias is accurate to the teaching; otherwise drop it) |
| Tags | `family:guard`, `family:leg-lock`, `risk:high`, `meta:emerging`, `tier:modern-expansion`, `group:leg_lock` |

The bottom player closes the guard with the head facing the opponent's legs, so the legs control
both knees and the hips instead of only breaking posture. In modern no-gi framing it is a
leg-lock entry: it feeds K-Guard, the 50/50 and the outside sankaku. Distinct from the existing
`reverse-de-la-riva-guard` position, where the legs are hooked on one leg rather than closed.

- Prereqs: `k-guard-entry`, `closed-guard-posture-control`.
- Relations: `false-reap-entry` (chain), `reverse-de-la-riva-transitions` (supporting),
  `k-guard-matrix` (chain), `half-butterfly-to-leg-entanglements` (chain),
  `single-leg-x-control` (supporting), `eighty-twenty` (chain), `leg-lock-defense` (supporting).
- Concepts: `leg-lock-safety-hierarchy`, `inside-position`, `knee-line`,
  `guard-retention-layers`.
- Archetype: `leg-lock-safety-first`, `defensive-counter-grappler`.
- Position wiring: new `reverse-closed-guard` position, plus `closed-guard`, `k-guard-position`,
  `outside-ashi`.
- Safety: high. It is a leg entanglement entry, so the leg-lock safety hierarchy applies to
  everything it feeds. No reaping instruction that ignores the safety framing.

| Video | Title (verbatim) | Channel | Relevance |
| --- | --- | --- | --- |
| `61DvbMGUpUk` | Reverse Closed Guard: The Hidden Leg Lock System in No-Gi BJJ | Energia Martial Arts | primary |
| `w4vKleMFhRc` | Owen Jones Teaches The Finer Points Of Reverse Closed Guard | FloGrappling | supplemental |
| `R2AQskVzey0` | Reverse Closed Guard: The Missing Piece Of Your Jiu Jitsu | Tarik BJJ | alternate |
| `XOEczJl0tmU` | The Best Sweep From Reversed Closed Guard | Tarik BJJ | advanced |
| `nyiexJoGHmA` | Reverse Closed Guard & Outside Passing Concepts \| Fix My Game With Owen Jones | FloGrappling | related |

"Submeta" and "Lachlan" branding must not be attached to FloGrappling-owned clips; keep channel
names exactly as returned by oEmbed.

### 5.4 Slice D: back and finishing layer

#### D1 `banana-split`

| Field | Value |
| --- | --- |
| Folder / domain | `submissions/` / `submission_systems` |
| Level | advanced |
| Display name | `Banana Split` |
| Aliases | `suloev stretch`, `suloev`, `banana split submission` |
| Tags | `family:compression`, `family:leg-lock`, `risk:high`, `meta:modern_common`, `tier:safety-critical`, `group:leg_lock` |

Legs pried apart from the truck or the backside, loading the groin and hamstrings. `truck-twister`
teaches the truck and the twister and never mentions the split, so this is a real gap rather than
a duplicate. Kept as its own skill per D5.

- Prereqs: `truck-twister`, `calf-compression-locks`.
- Relations: `calf-slicer-system` (supporting), `crab-ride` (chain),
  `leg-lock-safety-basics` (prerequisite), `leg-lock-defense` (supporting),
  `back-attack-system` (supporting).
- Concepts: `leg-lock-safety-hierarchy`, `safe-unsafe-rotation`, `control-before-submission`,
  `exposure-before-finish`.
- Archetype: `leg-lock-safety-first`.
- Position wiring: `crab-ride-position`, `back-control-position`, `saddle-inside-sankaku`.
- Safety: high, compression and stretch on hip and hamstring. Slow application rule, tap education,
  and explicit guidance that this is not a neck or spine crank. Reuse the existing compression and
  stretch language from `calf-compression-locks`.

| Video | Title (verbatim) | Channel | Relevance |
| --- | --- | --- | --- |
| `_TPwJM8JCD4` | The Banana Split Submission by Andre Galvao | BJJ Fanatics | primary |
| `7YDQCszyooI` | BJJ (No Gi) Single Leg Grapevine to Banana Split - ELITEBJJ.COM - Deerfield Beach, FL | Gabriel Leite | supplemental |
| `MyQfzMiFZwM` | MTS 155 Advanced Truck Banana Split | Eddie Bravo | advanced |
| `vXJa12teBYE` | No Gi - Ninja Roll To Banana Split | Esteem Jiujitsu HQ | alternate |

---

## 6. Authoring order

Ordered beginner-first per D4, then by how much verification each skill needs, cheapest first.
This is one commit per skill, and each commit must leave every gate green on its own.

| Order | Skill | Why here |
| --- | --- | --- |
| 1 | `knee-pick` | Only beginner-level candidate, zero safety risk, pure gap |
| 2 | `slide-by` | Beginner-servable, links three existing wrestling skills |
| 3 | `cradle` | Beginner-servable recognition plus a pin, fills `pins_rides` |
| 4 | `cross-grip-passing` | Highest meta-to-learnability ratio in the batch |
| 5 | `leg-weave-passing` | Pairs with existing half-guard material |
| 6 | `quarter-guard` | Missing joint between escapes and wrestle-ups; needs one new position |
| 7 | `crazy-dog-passing` | Named passing system, medium risk, `meta:emerging` |
| 8 | `eighty-twenty` | Elite leg-lock entry, needs the new position and safety copy |
| 9 | `reverse-closed-guard` | Most contested meta item, most relation verification |
| 10 | `banana-split` | High-risk compression, needs the safety pass last |

### 6.1 Per skill checklist

1. Duplication search before writing: `grep -ril "<term>" content/skills`.
2. `npm run create-skill <folder> <skill-id>`.
3. `skill.json`: id, domain, level, name, aliases, tags using the existing vocabulary
   (`tier:modern-expansion|advanced-niche|safety-critical`,
   `meta:modern-common|emerging|specialized|experimental`, `risk:*`, `family:*`, `group:*`),
   `prerequisiteSkillIds`, `relatedSkills` with a type from the enum, `relatedConceptIds`,
   `relatedPositionIds`, `archetypeIds` limited to ids that already exist.
4. `content.{en,vi,fr}.json` with the full field set (section 2.3). EN authoritative. VI reads as
   Vietnamese with BJJ loanwords kept, never a translated technique name. FR must exist and be
   real French, not English with accents.
5. `videos.json` from the table in section 5, metadata verbatim, one `primary`, no duplicate
   `youtubeId` with conflicting title or channel.
6. Wiring: position ids, concept ids, archetype membership (section 7).
7. Rebuild and run: `build:content`, `validate:content` (0 errors, 0 warnings),
   `validate:relations` (0 errors), `validate:videos` (0 broken), `audit:vi`, `typecheck`,
   `lint`, `test`, `build`.
8. Second `build:content` run must leave `public/generated/` byte-identical.
9. Em dash sweep before commit: `grep -rnP '\x{2014}' content/ src/ meta-refresh-spec.md`.

### 6.2 Batch-level rules

- Relations are authored once. Where this spec says "chain" on the new skill, the mirror is
  derived by the build; do not also add the reverse entry to the old skill by hand unless the
  build does not yet mirror it, in which case the manual entry is added to the **old** skill only
  and the note is left in the commit message.
- No skill may be committed while unreachable from any position or archetype.
- A skill whose videos all fail `validate:videos` is not committed; it moves to the rejected table
  with the reason.

---

## 7. Wiring plan (D6)

### 7.1 New positions (3)

| Position id | Name EN / VI / FR | Where it goes in `content/shared/positions.json` |
| --- | --- | --- |
| `reverse-closed-guard` | Reverse Closed Guard / Reverse Closed Guard / Reverse Closed Guard | after `closed-guard`, before `half-guard-bottom` |
| `quarter-guard` | Quarter Guard / Quarter Guard / Quarter Guard | after `half-guard-bottom`, before `knee-shield-half-guard` |
| `eighty-twenty` | 80/20 / 80/20 / 80/20 | after `backside-50-50`, before `dogfight` |

Each needs a folder under `content/positions/<id>/` with `position.json` and
`content.{en,vi,fr}.json`, plus an entry in the shared list so it does not land alphabetically at
the end. Note that the Learn tab only shows the first 18 positions, so these three are discoverable
through `/positions` and the position pages rather than the Learn tab. That is acceptable for
advanced material and must be stated in the commit message rather than hidden.

`cradle` deliberately gets **no** new position. It is wired to the existing `side-control-top`,
`turtle-top` and `north-south`, because a cradle is a control on top of existing positions and a
new position would fragment the pin map.

### 7.2 Concepts

No new concepts and no new categories. The 28 existing ids cover every candidate. This avoids the
four-file-plus-three-locale update that a new `ConceptCategory` requires.

### 7.3 Archetypes

Extend `src/data/archetypes.ts` membership only, no new archetypes:

- `wrestle-up-player`: `knee-pick`, `slide-by`, `quarter-guard`
- `pressure-passer`: `cross-grip-passing`, `leg-weave-passing`, `crazy-dog-passing`, `cradle`
- `leg-lock-safety-first`: `eighty-twenty`, `reverse-closed-guard`, `banana-split`
- `defensive-counter-grappler`: `quarter-guard`, `reverse-closed-guard`
- `front-headlock-player`: `cradle`
- `submission-chain-hunter`: `banana-split`

### 7.4 Search and aliases

- `eighty-twenty` must be findable by `80/20` and `8020`. Both are aliases, and the search text
  normalization already folds the slash away for matching, but the alias list is what surfaces the
  result on a literal slash query.
- `crazy-dog-passing` needs the `crazy dog` alias, because users type the space form.
- `slide-by` needs `slideby`.

### 7.5 Badge (D13)

Scope: a small `meta:emerging` / `meta:experimental` badge on the skill page header and on the
catalogue card. Constraints:

- No new dependency and no new modal. Reuse the existing card badge pattern.
- Badge only when the tag is present, so `meta:modern-common` items stay unbadged.
- Because every experimental candidate was rejected (section 9), the badge will only fire for
  `meta:emerging` in this batch. Open question in section 12 on whether to also badge
  `tier:modern-expansion`.
- Accessibility: the badge is text, not an emoji-only chip, so it has a real accessible name.
- Badge copy must be localised in EN, VI and FR, and `audit:vi` must stay clean.

---

## 8. Reframing proposals (D9, actioned after the additions per D17)

These are written down now so the additions do not quietly hide them. None of them is executed in
this batch.

### 8.1 Stale previous plan

`meta-coverage-batch-plan.md` still lists `duck-under` as unauthored and `north-south-choke` as in
progress. Recommendation: add a one-line status header pointing to this spec as the live plan, and
keep the file as the record (D7). No deletion.

### 8.2 Level skew and entry points

20 beginner skills against 61 advanced, and only 9 of 160 skills with no prerequisites. This batch
adds exactly one beginner skill, so it does not fix the skew. Recommendation for the follow-up
pass: a beginner-entry pass that re-levels or splits the few skills that are genuinely teachable
early, instead of adding more advanced material.

### 8.3 Upper-body attack promotion

The competition data says chokes and upper-body attacks are the highest percentage, while the app's
discovery surfaces favour the leg-lock cluster. Recommendation: promote `triangle-system`,
`guillotine-system`, `rear-naked-choke-system` and `front-headlock-system` in the relevant
archetypes and path steps so their weight matches their finish rate. This is a discovery change, not
a content change.

### 8.4 Duplicate-risk clusters to measure, not merge

- K-Guard: 52 files mention it, including `k-guard-entry`, `k-guard-matrix`,
  `k-guard-to-outside-ashi`, `clamp-guard-control`, plus position content. Overlap is plausible.
- Octopus guard: `octopus-guard-control`, `octopus-guard-sweep`, `octopus-back-take`.
- S-mount: `s-mount-control`, `s-mount-armbar`, and mounted triangle work.
- Calf locks: `calf-compression-locks`, `calf-slicer-system`, `z-lock`.

Recommendation: measure these with a concept-level overlap check before any merge, and do not merge
in this batch. Named systems and their control/attack/exit skills are legitimately separate.

### 8.5 Naming inconsistency worth one decision

`submissions/back-control` is a skill inside the `back_control` domain, and its folder name repeats
the domain. Renaming ids is high risk (search URLs, videos, relations), so this is advisory: either
rename in a dedicated pass with all references updated, or leave it and document that the folder
name is historical.

### 8.6 Tag vocabulary drift

`duck-under` uses `meta:modern_common` with an underscore while AGENTS.md documents
`meta:modern-common` with a hyphen. Whatever the app actually normalises, the new skills should
match the existing corpus convention rather than the doc, and the divergence should be recorded.
Check which form the validator accepts before authoring.

---

## 9. Rejected candidates

Kept because D14 requires it, and because the next scan should not repeat this work.

| Candidate | Verdict | Reason and what was checked |
| --- | --- | --- |
| `mickey-lock` | reject, revisit later | Zero corpus mentions and mention as an ADCC 2026 finish. Searches returned only generic toe-hold videos (`J46XupR3ybc` Danaher toe hold, `8FsV3LjJqsU` toe hold variations, `7pKkEbJ59OY` corkscrew toe hold) and no dedicated no-gi instructional teaching the named lock. Fails D3. |
| `donkey-guard` | reject, revisit later | Zero corpus mentions. A YouTube search for `donkey guard no gi` returned only unrelated open-guard and half-guard results (`gFzyfTxkvWQ`, `t2MGRSc1xh4`, `zNmrvurVcVE`, `jbxv4EIcRlE`). No grounded source, fails D3. |
| `reverse-x-guard` | defer | Zero corpus mentions, but the concept overlaps `single-leg-x-control`, `outside-ashi` and `backside-50-50-cross-ashi`. No dedicated verified no-gi instructional surfaced. Revisit if the position stabilises as a named system. |
| `irimi-ashi-garami` | reject | The mechanic is already taught by `single-leg-x-control`, `outside-ashi`, `straight-ankle-lock-safety` and `inside-outside-heel-hook`. Adding it would be a near-duplicate under a different name, which AGENTS.md forbids. |
| `cross-ashi` stand-alone skill | reject | Covered: `backside-50-50-cross-ashi` exists and 17 files mention cross ashi. A separate skill would split one concept across two ids. |
| `double-trouble` heel hook | defer | Only weak evidence surfaced (`mBjjFZy-w-0` Matrix Jiu Jitsu, `jBqSFB_sl7o` RobertDiggleJJ) and `z-lock` already mentions the term. Not enough grounding for a named skill. |
| `suloev-stretch` as its own skill | reject | It is the same technique as `banana-split`; it is an alias, not a second skill. |
| `guard-pull` / `better guard pulls` | reject | Already covered by `escapes/guard-pulling-strategy`; the trend is a behavioural recommendation, not a new technique. |
| `leg-drag` | reject | Covered by `leg-drag-basics`, `leg-drag-pass` and `leg-drag-to-back-take`. |
| `long-step` passing | reject for this batch | Mentioned in passing in 4 files and in one gi-flavoured video (`6s4f4x_vcZY`, `Use the Gi Against Them - Long Step & Crazy Dog Passing Blueprint`). The only candidate video was gi-first, so the no-gi grounding does not exist yet. |
| `smash-pass` as a new skill | reject | 5 files already mention it and the route is covered by `over-under-pass` and `tripod-folding-pass`. A cross-grip skill covers the pressure-passing gap. |
| `quarter-guard` as a position-only change | superseded | Promoted to a full skill (B4) because the corpus mentions it in five places with no teaching behind it. |

---

## 10. Re-run procedure (D10)

The scan is repeatable. It is a research step, not a code step, and it produces an append to this
spec plus a new batch entry.

### 10.1 Watch list

- Events: ADCC World Championship, ADCC Trials, CJI, WNO, Polaris.
- Analysis: FloGrappling technical-trends articles, BJJ Heroes post-event data compilations.
- Instruction: B-Team, Craig Jones, Lachlan Giles / Submeta, Jozef Chen, Dante Leon, Neil Melanson,
  BJJ Fanatics no-gi sets, Gordon Ryan breakdowns, BJJ Mental Models.
- Explicitly distrusted: SEO trend blogs with no author, no data and no primary links
  (`ingrappling.com`, `rollbook.app`, `yrciou.net`, `thejiujitsumindset.com` in this scan).

### 10.2 Steps

1. Collect the trend layer from the watch list, and write down which claim came from which source.
   A claim with no named source is not evidence.
2. Convert each claim into candidate technique terms.
3. Gap check per term:
   ```bash
   for t in "<term>" "<slug-form>"; do
     printf "%-24s %s\n" "$t" "$(grep -ril "$t" content/ src/data/ 2>/dev/null | wc -l | tr -d ' ')"
   done
   ```
   Zero files is a gap. One or two incidental files is a maybe. A dedicated skill folder is covered.
4. Find the video before believing the topic. Search YouTube with a no-gi qualifier, then verify
   every candidate id:
   ```bash
   curl -s "https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=<id>&format=json"
   ```
   Copy `title` and `author_name` verbatim. A 401, 403 or 404 means dead or private.
5. Reject gi-first teaching, even when the title says "No Gi" in a "Gi & No Gi" combination, unless
   the clip itself is the no-gi version.
6. Check the duplication gate and the adjacent-skill list in section 4.
7. Add the surviving candidates to the themed slices, the failures to section 9, and the decisions
   to section 1 if a new interview is held.

### 10.3 Cadence

After each major event cycle, and at least twice a year. Each run appends a dated section rather
than rewriting the tables, so the history of what was rejected and why survives.

---

## 11. Non-goals

- No merges, renames or deletions in this batch. Reframing is section 8, actioned after (D17).
- No new concept categories, no new archetypes.
- No new positions beyond the three in section 7.1.
- No UI work beyond the emerging/experimental badge, no filter facet, no new route.
- No gi or kimono material, no gi-adapted mechanics written as if they were no-gi.
- No new dependencies, no search-engine changes, no changes to `public/generated/` by hand.
- No re-litigating the skill hub plan in `skills-study-hub-spec.md`.

---

## 12. Open decisions

| # | Question | Current recommendation |
| --- | --- | --- |
| O1 | Should the badge also fire for `tier:modern-expansion`, or only for `meta:emerging` / `meta:experimental`? | Only the `meta:` tags, because `tier:` is an editorial scope marker, not a maturity signal. Confirm before building the badge |
| O2 | `reverse-closed-guard` as a new position, or reachable from `closed-guard` and `k-guard-position` only? | New position, because the legs are closed around both knees, which is a different map from either neighbour |
| O3 | Also add an `eighty-twenty` position, or treat it as a section of `backside-50-50`? | New position. The skill needs a home and the chain `50/50 -> 80/20 -> saddle` is a real positional step |
| O4 | Does `cradle` need a `cradle-top` position after all? | No for now (section 7.1). Revisit if multiple cradle skills appear |
| O5 | Which tag spelling is canonical, `meta:modern_common` or `meta:modern-common`? | Check the validator's accepted set first, then match the corpus, then fix the doc rather than the data |
| O6 | Should the VI copy for these ten be drafted by the authoring session or reviewed separately? | Drafted in-session with the AGENTS.md style rules, then reviewed as a dedicated VI pass, because ten new VI files is a lot of prose to review at once |
| O7 | Should section 9's rejected list move into a separate `meta-watch-log.md` once the batch is done? | Yes, if a third scan happens. Keep one log, not three |

---

## 13. Definition of done

The batch is complete when all ten skills exist with three locales and verified videos, the three
positions are in `content/shared/positions.json` and their folders, every skill is reachable from a
position and an archetype, the badge renders for the two `meta:emerging` items, and all gates exit 0:
`validate:content` with 0 errors and 0 warnings, `validate:relations` with 0 errors,
`validate:videos` with 0 broken, `audit:vi` clean, plus `typecheck`, `lint`, `test` and `build`.
