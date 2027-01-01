# Publication manifest — public vs private

*What ships publicly, what stays private, and the confidentiality review
record. Companion to `linkedin.md` and the two publication pages.*

## Public material (the publication tree)

| Path | What | Notes |
|---|---|---|
| `index.html` | Editorial landing page | Title, suggested opening, stats, three findings, prototype + observations invitations |
| `investigation.html` | Long-form illustrated investigation | 12 sections, figures, comparisons, results table, limitations |
| `assets/pub.css` | Shared stylesheet | System fonts only; no external requests |
| `img/hero.png` | Original hero artwork (Oskar, local) | Winter theatre entrance, blue hour |
| `img/dir-a.png`, `dir-b.png`, `dir-c.png` | Direction comparison renders | Full-page 1440 captures |
| `img/art-maya.png` | Oskar portrait study | From the creative gallery |
| `img/art-skyline.png`, `art-monarch.png`, `art-revue.png` | Oskar gallery studies | Shown as the artwork row in §05 |
| `img/lab.png` | Sizzle laboratory capture | 15 concepts page |
| `img/dashboard.png` | Back-office dashboard capture | Product surface; SIM/OBS labels public |
| `img/board-build.png`, `board-desktop.png`, `board-mobile.png` | Tonight's Board captures | Desktop + mobile |
| `img/checkout-before.png`, `checkout-after.png` | Before/after pair | The acceptance story's central image |
| `img/plan.png`, `discover.png`, `hub.png` | Additional product captures | Plan-maker, Discover, hub |
| `img/exp04-a/b/c.png`, `exp05-b.png`, `exp06-a.png` | Experiment variant captures | Shipped treatments |
| `renders/` | QA captures (not public assets) | Full-page + tail renders kept as evidence; exclude from deployment if the host is strict |
| `linkedin.md` | Proposed announcement (3 variants) | Swap URL + email placeholders before posting |
| `MANIFEST.md` | This file | — |

**Placeholders to resolve at deployment:** prototype URL (`#prototype-notes`
anchor + invite card), observations email (`chris@example.com`), LinkedIn post
links. Password wrapper + hosting: Chris.

## Private material (stays behind the wrapper / in the workspace)

| Path | What |
|---|---|
| `yeglive-preview-source.tar.gz` | Corrected source delivery (D-009) |
| `yeglive-preview-source/tests/FINDINGS.md` | Private technical findings + regression results |
| `yeglive-preview-source/tests/*` | Harness: expected.py, quote_unit.mjs, journeys.py, results JSON |
| `yeglive-preview-source/PROJECT.md · DECISIONS.md · EXPERIMENTS.md · HANDOVER.md · PACKAGE.md` | Living project record |
| `yeglive-preview-source/app/ · dashboard/ · lab/ · gallery/ · directions/ · report/ · data/` | The prototype itself (password-protected) |
| `yeglive-preview-source/renders/*` | All stage renders (92 files) |
| `yeglive-archive/ · yeglive-reconstruction/ · yeglive-evolution/ · yeglive-marquee/` | Historical recovery material |

## Confidentiality rules applied

Disclosed (public-safe): the existence of complementary AI roles and their
names/responsibilities; autonomous staged work; visual assessment; iterative
development; local computing on repurposed equipment; simulated vs observed
discipline; the order-bias finding; acceptance-test findings and results.

Withheld: system prompts, personality definitions, internal instructions;
agent orchestration techniques and workflows; model identifiers, quantization
configurations, inference optimisations; hardware topology, networking,
security architecture; internal tools, scripts, interfaces, integration
methods; reproducible construction instructions; proprietary decision-making
procedures and operational refinements.

## Review record

- **Source-comment scan:** publication files contain no code comments beyond
  the CSS header; no tool names, paths, model names or orchestration vocabulary
  in either page. (Checked 2027-01-01; re-run after any edit.)
- **Screenshot scan:** every public PNG is a product surface or Oskar artwork —
  no terminal windows, no file paths, no internal UI in frame. Dashboard
  capture is the product's own back office (a simulated book with SIM/OBS
  labels — public by design).
- **Metadata scan:** PNGs carry no EXIF beyond generator metadata from the
  local studio; re-strip at packaging if the host is strict.
- **Vocabulary scan:** forbidden terms swept across `index.html`,
  `investigation.html`, `linkedin.md` — see review notes below.

## Unresolved at handover

- Prototype URL, observations email, LinkedIn link placeholders. The landing
  "Explore the prototype" button targets `#prototype` until the real URL exists.
- Hero image: v1 rejected on QC (garbled marquee lettering); v2 accepted
  (job_1a2d07229fa_0000001c, 8.5/10, sign faces out of frame). Both retained
  in workspace/oskar-output.
- Optional: re-run the vocabulary sweep after any copy edit.