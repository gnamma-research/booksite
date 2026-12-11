# Miṣbāḥ al-uns — R59A repaired complete working reader handoff

**Release:** 2026-12-11. This is an additive navigation and source-index repair, **not a new authorial translation** and not an independently certified critical edition.

## Authoritative first-pass corpus and original sources

- The exact R59 full cumulative archive `Misbah_Fanari_R59_FULL_CUMULATIVE_20261211.zip`, **262,587,845 bytes**, SHA-256 `30aa61a94ec99120ca428ae2b9e5c42633840f6b0fdc98f18e0a3a0f9cb851ac`, is preserved byte-for-byte as an internal, nested R59A ZIP member. It passed full ZIP CRC testing, with 50 original members.
- The original 2,708 R57 authorial working records remain unedited, in exact order; the complete R59 derivative reader corpus is also unchanged. The full inherited sources, apparatus, masters, historical reader variants, PDFs, separate 468-page and 452-page representations, DOCX originals, missing lists and all earlier provenance survive inside the immutable R59 container.
- Final authorial text **§5.455**, pinned electronic source character **1,017,644**. No §5.456.
- The 15,646-byte independent exact-native reader-recovery packet is also preserved without change. SHA-256 `67459f215c4015c420f6b50a15fd3c7eed574271e92da61a885771851c25418f`.

## R59A repair: five navigation groups, seven original addresses, nine native tables

All bilingual text is copied from the native source cells in the supplied correction witness; there is **no new English translation** and no overwritten original record:

| Reader group | Stable findable IDs | Native DOCX table blocks | Position |
|---|---|---|---|
| 2.2 | 2.2 | 53, 55 | between 2.1 and 2.3 |
| 2.7 | 2.7 | 65, 67 | between 2.6 and 2.8 |
| 2.10 | 2.10 | 73, 75 | between 2.9 and 2.11 |
| 2.15 | 2.15 | 87, 89 | between 2.14 and 2.16; **Arabic provisional** |
| 2.91–2.93 | 2.91, 2.92, 2.93 | 251 | one continuous bilingual table, between 2.89 and 2.94 |

The §2.91–2.93 group is deliberately *not* split into invented English sentences. Each of its three address aliases works in searches and deep links. The unnumbered 2.90 and 2.95–2.96 material already in adjacent entries is not duplicated.

- §3.206 checked directly against native DOCX table block **912**: both Arabic and English exactly equal the existing R59 derived record.
- §§3.210 and 3.495 remain the previously recovered native-master concordances, not new authorial translations.

## Publication

- Live project URL: https://gnamma-research.github.io/booksite/texts/al-fanari/misbah-al-uns/
- GitHub repository path: `gnamma-research/booksite/texts/al-fanari/misbah-al-uns/`
- `index-R59-original.html` is the unchanged prior published reader backup.
- `reader-recovery-R59A.json` is the public, editable source for all five restored groups.
- `index.html` is the additive current reading page, loading the same 21 original data shards plus the new recovery sidecar.
- GitHub Pages **pages build and deployment** completed successfully for commit `2eb1b2175ea0ac0f9d573fbf4003c2dbdcac4173`.
- **Live-domain browser navigation was blocked by the current test environment**, so the successful Pages deployment is independently observed, but direct click-through live acceptance is not certified.

## QA performed (actually executed)

- Chromium `page.set_content()` on the self-contained offline reader at widths 1440 and 390 pixels: 24 checks, seven original aliases, grouped 2.91–2.93, native concordances §§3.206/3.210/3.495, search for `2.92`, §5.455 disabled Next, no JavaScript errors, no horizontal scroll overflow.
- Chromium publication-source execution with all 21 exact local data shards plus the recovery JSON supplied via a deterministic intercepted-fetch fixture: 44 checks at desktop/mobile, including preceding and following joins; no JS errors, no horizontal scroll overflow. This is a real Chromium execution of the publication code, **not a live-domain browser session**.
- GitHub repository inspection independently confirms 21 original data shards, R59A recovery sidecar and updated index, with seven aliases. GitHub Pages deployment succeeded.

## Four separate measures (do not conflate them)

1. **First-pass bounded R57 tail:** 95/95 (100% of the previously unfinished sections §§5.361–5.455); total 2,708 inherited working records remain the baseline. Independently proven whole-book section denominator remains unknown.
2. **Reader address repair:** 7/7 (100% of the seven reported missing addresses), five groups and nine exact native bilingual tables; this is *presentation/index repair*, not a claim that every historical segmentation is certified.
3. **Independent scholarly/physical print proof:** total denominator unknown. Five Khvājavī original first-print page photographs **0/5**, though five digital reflow notes have separate 5/5 checks. The old Fajr p.339, §5.425 ink remains unreviewed.
4. **Binary receipt of this stage:** the entire exact R59 50/50 members and exact native repair packet verified. The R59A new ZIP receives its own content-manifest counts and hash; unreceived historical manuscript witnesses are not included in any false 100% claim.

## Open duties and frontier

- Full semantic English second-pass proofreading and independent source collation remain uncompleted/uncertified; the structural reader pass is not a proxy for proof of individual translation assertions.
- Five genuine Khvājavī 1416 AH first-print note leaves (pp.704,708,716,719,722) not yet recovered as photographic evidence. Existing Khvājavī digital reflow notes and reversible Arabic/English corrections remain in the cumulative apparatus, distinct from authorial sections.
- Fajr 1363 SH printed p.339 / ACO347 §5.425 and upstream source-facing print comparison still open. Do not silently conflate it with the Khvājavī edition.
- The original source and distinct 468/452 representations have not been independently collated to certify whole-book textual equivalence.
- Live-domain visual end-user acceptance remains a limited QA task despite successful deployed code-and-data verification.

**Exact next scholarly frontier:** clause-level bilingual semantic proof and original printed witness collation, beginning with the known unresolved native questions and Fajr p.339 §5.425; there is no remaining forward translation after §5.455. No other project's files were modified; no original cumulative file overwritten or archived.