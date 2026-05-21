# EDGE3 OVT — Official Visit Tour

The family operating system for the official visit cycle. Built per athlete, per visit, per program.

**Class:** Athlete + family-facing decision intelligence
**Product line:** Risk/Fit reports, onboarding flow, follow-up sequence
**Source data:** PFF NCAA defense 2014-2024, MileSplit verified track PRs, public recruiting media, EDGE3 staff research

---

## What's in this repo

| Path | What it is |
|---|---|
| `index.html` | Master OVT landing — links to all deliverables for the current build |
| `risk-fit/index.html` | Risk/Fit OVT report — Maryland (full) + Oklahoma State (teaser) + Kansas (teaser) |
| `onboarding/index.html` | EDGE3 services + pricing onboarding doc |
| `email/follow-up.md` | Follow-up email Kenyon sends to Kevin Sr. + Mrs. Jackson |
| `data/db-room-snapshots.json` | PFF 2024 DB-room data powering the depth charts and fit grades |

---

## Build #1 — Kevin Jackson II (Shadow Creek '27)

**Visit slate:** Maryland (Wed 5/27), Oklahoma State, Kansas
**Expiration:** 14 days from build date
**Audience:** Kevin and family — visual, color-coded, easy to digest

---

## Setup — push to GitHub

The repo is scaffolded locally. To create the remote and push:

```bash
cd ~/Documents/GitHub/edge3-ovt

# If you haven't moved the scaffold yet:
# cp -R "/Users/kenyon.rasheed/Documents/Claude/Projects/Edge3/edge3-ovt" ~/Documents/GitHub/

git init
git add .
git commit -m "EDGE3 OVT v1 — Kevin Jackson II build (MD/OSU/KU)"
gh repo create glove2044/edge3-ovt --private --source=. --push
```

If you want Pages live (so the family can open the URL):

```bash
gh repo edit --visibility public
gh api -X POST /repos/glove2044/edge3-ovt/pages -f source[branch]=main -f source[path]=/
```

---

## Data layer

PFF NCAA defense data pulled from `edge3-model/edge3-pff-integration/data/pff/ncaa/pff_defense_2014_2025.csv` (53,301 rows, 2014-2024 — 2025 not yet ingested at time of build).

Snapshots cached locally in `data/db-room-snapshots.json` so the report renders without re-querying.

---

## Brand

EDGE3 master brand per `edge3-model/docs/BRAND.md`:

- Dark base `#0A0F1C`, brand green `#1AB874`, blue `#3B82F6`
- Inter font family throughout
- Logo: "EDGE" white on dark, "3" in brand green
- School-color accents on individual program tabs (Maryland red/gold, OSU orange, KU crimson/blue) — same exemption as `docs/demo/fickell` and `docs/demo/olen`

---

## Voice

Fewer words. More impact. Calm, clear, reassuring. Family is making a six-figure-future decision. Every word earns its place.

No transfer-risk language anywhere in athlete-facing copy. "Program Trend" / "Room Opportunity" / "Fit" only.

---

## Caveats — printed on the artifacts as footnotes

- Confirmed offer list (Kentucky, Texas Tech, UCLA, Maryland, Oklahoma State, Kansas) reflects family verbal confirmation on the 2026-05 call. 247Sports public profile listed only Kentucky/Tech/UCLA at time of build.
- 2025 PFF NCAA defense data not yet ingested at build time. All snap-count and grade figures are 2024 season.
- Monachino's Maryland-specific coverage tendencies are unfilmed publicly as of May 2026 — projection rests on his NFL Ravens/Colts/Falcons lineage.
- Kansas 2026 safeties-coach successor (post-Peterson to K-State) not publicly identified at build time — flagged in the report.

---

Vision Sports Portal, LLC / EDGE3 Athlete Intelligence
