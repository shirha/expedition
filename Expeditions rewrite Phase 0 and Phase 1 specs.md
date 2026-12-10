# Expeditions rewrite: Phase 0 and Phase 1 specs

Stage 1 first: pip3.py, pipm3.py and pipk.py. Trade routes (pipt3.py) and class\_a5.py are out of scope for now.

Phases 0 and 1 write no new OCR code. Phase 0 builds the safety net, and Phase 1 defines the data contracts that every later phase has to honor.

## Scope and ground rules

- **Stage order.** Stage 1 (screenshots to data) must be correct before Stage 2 (data to HTML) starts.
- **Out of scope.** pipt3.py, class\_a5.py, and the trade-routes block in pipk.py. For the baseline, `if True:` becomes `if False:` as in the normal workflow.
- **One UI version.** The current NMS UI at 1920×1080 only. No best-of-N template selection and no support for old screenshots.
- **Assumed, pending confirmation:** Python 3.11+ and pydantic v2 (see Open items).

## Decisions that shape the data contracts

- **Perception and interpretation are separate.** `observations.json` holds raw OCR text, scores and provenance. `galaxy.json` is assembled from it after corrections.
- **Derived values are not stored.** The local-trade ⁺ marker, hostile and corrupted flags, dissonance, the pirate flag and `is_moon` are computed, never persisted.
- **Glyph rule.** A glyph screenshot always follows a `SYSINFO` screenshot, or a `CARD_SYSTEM` screenshot when that system has no glyph code yet. `SETSYS` never expects glyphs. Every system must end with a glyph code.
- **Set-system rule.** Planet data usually comes after all system data, so a `SETSYS` screenshot sets the current system again. It is a first-class screen type.
- **System cards.** For a stationless (red) system, a system card takes the place of the sysinfo screenshot. It adds a `Galaxy` line and has no star class.
- **Provenance.** Every system and planet keeps the screenshots it came from.

## Phase 0: safety net

**Goal:** be able to say, at any later point, exactly what the legacy tool produced and whether the new code differs from it.

### 0.1 Repository and environment

- Create a git repository. Commit the three legacy scripts untouched in `legacy/`, together with the files they need at run time: the `i/` template folder, `hostile.json`, the fonts and the background image.
- Add an empty `class_a5.py` stub so the subprocess call in pipk.py stays quiet.
- Pin the environment: Python version, opencv, numpy, pytesseract, imutils, and the Tesseract binary and its tessdata version. Use an `environment.yml` for the existing miniforge environment, plus a pinned requirements list.
- Record the hardcoded Windows paths (the Tesseract path, `TESSDATA_PREFIX`, `image_path`) in the README as things the rewrite moves into `config.toml`.
- Do not commit the full two-year screenshot archive. Commit only the fixture set below.

### 0.2 Baseline harness

The only edits allowed to the legacy copy are the screenshot folder (`image_path` and `dirs` in pip3.py) and the `if True:` to `if False:` change in pipk.py. Both edits are recorded as a diff.

`tools/freeze_baseline.py` does the following:

1. Snapshot `hostile.json` before the run. The legacy run rewrites it, because `hostile_set` grows when a hostile icon is seen.
2. Run `python pip3.py -t <title>` against the fixture folder.
3. Collect `<title>.json`, `<title>.html`, `jpegs.json`, the post-run `hostile.json` and the log.
4. Write a manifest with the SHA-256 of every file, the Python, OpenCV and Tesseract versions, the command line and the date.
5. Run the whole thing twice. The JSON, the HTML and `jpegs.json` must match exactly across runs. The log differs only in timestamps, which `tools/compare_baseline.py` strips before comparing.

If the two runs differ, find the nondeterminism and record it before going on.

### 0.3 Fixture set

Each fixture is a raw, unannotated screenshot. `card.jpg` has a yellow debug box drawn over it, so it is marked annotated and replaced by a clean capture when one is available.

Fixtures come in two classes:

- **Legacy-equal.** The expected output equals what the legacy code produces today. These are the seven files from the expedition run.
- **Hand-authored.** The legacy code is known to be wrong or untested for these, so the expected output is written by hand. These are the system cards, the planet card with a base row, and the future stellar, salvage, contraband and hostile fixtures.

**Fixture sequence (legacy-equal), in order:**

1. `20261203060010_1.jpg`: `SYSINFO`. Station Boveyki. Info lines: 4 Planets // 2 Moons, Vy'keen (OCR reads `Vy keen`), Experimental // Medium Supply, Perilous.
2. `20261203060020_1.jpg`: `GLYPHS`. Code `102f025af41f` (legacy sum 3.737).
3. `20261203060030_1.jpg`: `AVAIL`, system kiosk. 17 market items, of which Instability Injector, Neutron Microscope and De-scented Bottles carry the local-trade marker.
4. `20261203060100_1.jpg`: `AVAIL`, technology kiosk. Begins with `[B]Life Support`, `[C]Movement`, `[C]Shield`, `[S]Underwater Protection`.
5. `20261203060300_1.jpg`: `SETSYS`. Current system becomes Boveyki.
6. `20261203060310_1.jpg`: `RESOURCE`. Planet Nabeau; weather Caustic Moisture; sentinels Frequent; flora Bountiful; fauna Fair with a total of 6; resources Fungal Mould, Salt, Ammonia, Copper.
7. `20261203060410_1.jpg`: `CARD_PLANET`. Card title Naghampto, biome Unstable Planet.

These values come from the log and JSON excerpts. Phase 0 confirms them against the actual baseline files.

**Hand-authored fixtures available now:**

- `20261203060910_1.jpg`: planet card with a base row (Pinanc V39, biome Radioactive Planet, base text `Moldcard2 & 4 other bases`).
- `cosmos_system.jpg`: system card with a base row (Kihariqi, base text `Pitina Outpost`, galaxy Hilbert Dimension, Korvax, Minerals // Promising, Sporadic).
- `red_system.jpg`: system card without a base row (Biybloe, Uncharted, economy and conflict unavailable).

**Still needed:** a stellar screenshot (to confirm `guide2`), salvage and contraband kiosk screenshots, a hostile-sentinel card, and a glyph screenshot that follows a red system card.

Each fixture has a sibling `expected.json`: screen type, state before and after, and the payload fields that matter. A `sequence.json` lists the ordered chains, so state-dependent screens (glyphs, set-system, resource) are tested with the state they need.

### 0.4 Template inventory

- **Keep, confirmed by logs:** `small2`, `avail4` (system kiosk), `avail5` (technology kiosk), `resrc1`, `visit3`, `card`, `glyph`, `mask`, `icons`, `salt`, `snow`, `steam1`, and the kiosk footers `system` and `technol`.
- **Keep, unconfirmed:** `avail6` (assumed to cover salvage and contraband), `guide2` (chosen by the owner, no stellar fixture yet), the `salvage` and `contrab` footers, and `sicon`, `bicon` and `hostile` (no fixture proves them yet).
- **Drop:** `avail1`, `avail2`, `avail3`, `visit1`, `visit2`, `resrc2`, `guide`, `steam2`, `xboxx`, `blank`, `trade1` and `trade2`.
- The `card` template is replaced by a color-run probe in a later phase, but the file stays in the inventory until then.

### 0.5 Legacy defect register

These are recorded now so they are not ported by accident. None of them is fixed in Phase 0.

- `re.sub(..., re.MULTILINE)` passes the flag as `count` in `isVisited2`, and the loop stops at `range(6)`, so the Economy, Conflict and Galaxy label fixes never run on cards.
- The system-card text crop is 101 rows tall, enough for four lines. The card now has five, so the last line is clipped and values shift by one line.
- In `isSysInfo`, the loop that applies `fn_fix` to values rebinds a local variable and never changes `sysinfo`.
- `addPt` has no `return`. `Point.__sub__` refers to a field that does not exist.
- The `search()` log line prints the x coordinate twice.
- `null_lookup` stores an HTML entity (`E&#x203A;`) inside data.
- A glyph match failure falls through silently. A sysinfo screenshot followed immediately by a set-system screenshot is misread (the `Relics.7z` case).
- Placeholder names (`_dummy_`, `_N_`, `_name_`) are written into the data with no flag.

### 0.6 Exit criteria

- The legacy pipeline reproduces the baseline twice with identical output.
- All available fixtures exist with `expected.json`, and the legacy-equal ones match the baseline.
- The manifest, the environment files and the defect register are committed.
- The list of still-needed fixtures is written down.

## Phase 1: schemas and models

**Goal:** define, validate and test the data contracts before any detector is rewritten. Nothing in this phase reads an image.

### 1.1 Package skeleton

```
expeditions/
├─ pyproject.toml
├─ config.toml
├─ src/expeditions/
│  ├─ cli.py
│  ├─ models/            common.py, observation.py, galaxy.py,
│  │                     expedition.py, corrections.py
│  ├─ io_json.py         canonical load and save
│  ├─ slug.py
│  ├─ stage1/validate.py
│  └─ legacy/adapter.py  temporary, removed in the final cleanup
├─ data/reference/       vocabularies learned from the baseline
└─ tests/
```

### 1.2 Core types

```python
class ScreenType(str, Enum):
    SYSINFO = 'sysinfo'
    GLYPHS = 'glyphs'
    AVAIL = 'avail'
    SETSYS = 'setsys'
    CARD_PLANET = 'card_planet'
    CARD_SYSTEM = 'card_system'
    RESOURCE = 'resource'
    STELLAR = 'stellar'
    UNKNOWN = 'unknown'
    AMBIGUOUS = 'ambiguous'

class Kiosk(str, Enum):
    SYSTEM = 'system'
    TECHNOL = 'technol'
    SALVAGE = 'salvage'
    CONTRAB = 'contrab'

class TechClass(str, Enum):
    S = 'S'
    A = 'A'
    B = 'B'
    C = 'C'
    X = 'X'

class Expect(str, Enum):
    NONE = 'none'
    GLYPHS = 'glyphs'
```

All models are frozen, forbid extra fields, and carry `schema_version = 1` at the file level.

### 1.3 observations.json (Stage 1, raw)

One record per screenshot, in processing order:

- **Identity:** `file`, `seq`.
- **Classification:** `screen_type`.
- **Session state:** `state_before` and `state_after`, each `{system, expect}`.
- **Probes:** a list of `{name, template, score, threshold, accepted, location, margin, fragile}`. A probe measures and never logs. The classifier builds the table. Zero or two accepted probes gives `unknown` or `ambiguous` with the whole table attached.
- **Payload:** depends on the screen type.
- **Warnings:** free-text list.

Payloads:

- **`sysinfo`:** raw name, corrected name, the raw OCR lines, the cleaned lines.
- **`glyphs`:** the 12-digit code, the sum score, and for each of the 12 columns the best score and the gap to the second-best template. The `low_confidence` flag is set when the sum is over its threshold, a column is bad, or a column gap is small.
- **`avail`:** kiosk and a list of rows. Each row has the raw text, the corrected name, the tech class letter (technology and salvage only), and the row's match score.
- **`setsys`:** raw header text, resolved system, and the edit distance to the resolved name.
- **`card_planet`:** card rectangle anchor, `base_row`, `biome_dy`, raw and corrected title, biome text, and the hostile-icon score.
- **`card_system`:** the same card fields plus galaxy, bodies, lifeform, economy, conflict, and the raw base-row text.
- **`resource`:** raw and corrected planet name, planet index, the four profile lines (weather, sentinels, flora, fauna), the fauna total read from the separate region, and the resource list.
- **`stellar`:** the raw text, and parsed letter, digit and suffix, with `unresolved` set when the text does not fit the grammar.

### 1.4 galaxy.json (Stage 1 to Stage 2 contract)

A list of systems, each with:

- **Identity:** `id` (slug), `name`, `provisional` (true when the name was never resolved), `sources` (screenshots).
- **Info:**
  - `galaxy` (nullable), `star` (`raw, letter, digit, suffix`, all nullable), `lifeform`, `conflict` (plain text; the pirate flag is derived).
  - `economy` as `{type, tier}`, or null when the game shows unavailable.
  - `bodies` as `{planets, moons}`, `glyphs` (12 hex characters, required), and `info_source` (`sysinfo` or `card`).
- **Bases:** a list of raw base-row texts with the optional extra-base count parsed out (`& N other bases`).
- **Station:** null for a stationless system, otherwise `{technology, market, contraband}`. Each technology item is `{name, tech_class, kiosk}` and each market or contraband item is `{name, kiosk}`.
- **Planets:** a list, each with `id`, `name`, `biome`, `weather`, `sentinels` (`level` only), `flora`, `fauna` (`count`, `level`), `resources`, and `sources`.

Not stored: the local-trade marker, hostile and corrupted flags, dissonance, the pirate flag and `is_moon`. The adapter and the assembler never write them, and the validator rejects files that contain them.

**ID rules.** Each segment is slugified: lowercase, with every run of non-alphanumeric characters replaced by one hyphen. Planet IDs are `system-slug/planet-slug`. Names such as `Akka 42/P8` contain a slash, which is why the segments are slugified before joining. Collisions get a numeric suffix and a warning. The display name is kept exactly as corrected.

**Moons.** `is_moon` is derived when the biome text ends with `Moon`. This is an assumption to confirm.

### 1.5 expedition.json and corrections.json

Phase 1 defines these as stubs only: the model classes, empty-file loading and schema export. Their content is filled in during Stage 2 and the corrections phase.

- **`expedition.json`:** milestones and annotations that point at systems and planets by ID, replacing the raw-HTML `poi` dictionary.
- **`corrections.json`:** OCR fixes scoped by field type (system name, planet name, resource, weather, lifeform), so a fix for a planet name cannot touch a resource.

### 1.6 Validation rules

Each finding has a code, a severity and the offending path. Errors make the CLI exit non-zero.

- **Errors**
  - `G001`: a system has no glyph code.
  - `G002`: a glyph code is not 12 hex characters.
  - `T001`: a tech class is not one of S, A, B, C, X.
  - `N001`: a placeholder name is present (`_dummy_`, `_N_`, `_name_`).
  - `N002`: a provisional system was never resolved.
  - `P001`: a planet has no system.
  - `P002`: two planets in one system share an ID.
  - `S001`: a derived field was written into the file.
- **Warnings**
  - `V001`: a lifeform, resource, weather or sentinel value is not in the reference vocabulary. New game updates add values, so this is never an error.
  - `V002`: the economy tier is unknown.
  - `V003`: the star class is unresolved.
  - `C001`: the planet and moon counts derived from the planet list differ from the `bodies` counts. Unvisited planets can cause this legitimately.
  - `F001`: a fauna count is missing.
  - `D001`: a name was normalized (for example `Vy keen` to `Vy'keen`).

The reference vocabularies in `data/reference/` are learned once from the baseline and reviewed by the owner.

### 1.7 Legacy adapter

The adapter converts the legacy JSON plus `jpegs.json` into `galaxy.json`. It proves the schema can hold real data, and the validator should flag the known junk in that data.

Mapping rules:

- **System Info lines** are matched by label: Stellar Classification, Celestial Bodies, Dominant Lifeform, Economy, Conflict level, Glyphs and Galaxy.
- **Bodies:** `4 Planets // 2 Moons`, `6 Planets` and `5 Planets // 1 Moon` all parse into numbers. A missing moons part means zero.
- **Economy:** `- Data Unavailable -` becomes null. Otherwise split on `//`.
- **Technology keys:** `[B]Life Support` gives class B and name Life Support. A key whose class letter is outside S, A, B, C, X is kept and flagged (`T001`), for example `[O]Mining Beam`.
- **Buy Sell keys:** a trailing ⁺ is removed and not stored.
- **Kiosk:** the legacy file merges technology with salvage and market with contraband, so the adapter writes `kiosk = null` and does not guess.
- **Planet Info:** `Biome:`, `Weather:`, `Sentinels:`, `Flora:` and `Fauna:` prefixes are split off. `Fauna:6 Fair` gives count 6 and level Fair, and `Fauna: Fair` gives a null count.
- **Resources:** `Dissonance detected` is removed from the list, because dissonance is derived.
- **Names:** HTML entities are unescaped. A system key of the form `_name_` becomes a provisional system.
- **Provenance:** `jpegs.json` maps system and planet to screenshots and fills `sources`. The empty planet key is the system-level screenshots.
- **Lifeform:** known lifeforms are canonicalized, with a `D001` warning when the text changed.

The legacy file has no observations, so `observations.json` cannot be produced from it.

### 1.8 CLI

- `expeditions adapt-legacy --db <title>.json --jpegs jpegs.json --out galaxy.json`
- `expeditions validate galaxy.json`
- `expeditions schema --out schemas/` exports the JSON Schema for every model.

Serialization is canonical: two-space indent, `ensure_ascii=False`, fixed key order from the models, systems in first-seen order.

### 1.9 Tests

- Each model accepts a valid sample and rejects one invalid sample per field.
- A load and save round trip produces byte-identical output.
- The adapter run on the baseline produces a `galaxy.json` that validates, and running it twice gives identical output.
- The validator reports exactly the known junk in the baseline, stored in a golden `findings.json`. The expected set includes the `[O]` class, `_dummy_` sentinels, `Vile Brood Detectec` and the `Vy keen` normalization.
- Validator unit tests use small hand-built files for every rule code.
- The slug function is tested on the awkward names (`Akka 42/P8`, `Sode 99/R5`, names with apostrophes).

### 1.10 Exit criteria

- The baseline converts to `galaxy.json` with no crashes and validates with only the expected findings.
- The schemas are exported and reviewed by the owner.
- The round trip and idempotence tests pass.
- The open schema questions below are answered or recorded as accepted assumptions.

**Out of scope for Phase 1:** reading images, OCR, anchors, the layout file, the matcher, and anything in Stage 2.

## Open items

- **Python version and pydantic.** The plan assumes Python 3.11+ and pydantic v2.
- **`avail6`.** Assumed to belong to the salvage and contraband kiosks. No log covers it.
- **`guide2`.** Chosen by the owner as the stellar template, with no stellar screenshot to confirm it.
- **`is_moon`.** Derived from the biome text ending in `Moon`. Confirm that this holds for every moon biome.
- **Base rows.** Stored as raw text on systems and planets. The Cosmos-update ownership explanation is plausible, but unverified.
- **Stage 2 hosting.** Assumed to remain a single HTML file next to an `i/` folder. Not needed until Stage 2.
- **Fixtures still needed:** stellar, salvage, contraband, hostile card, a clean replacement for `card.jpg`, and a glyph screenshot after a red system card.
