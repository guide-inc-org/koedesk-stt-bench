# Amendments

Append-only, dated (PREREGISTRATION §9). Each amendment states the change, the reason, and carries the §5 obligation: headline tables are published under the amended rule **and** the pre-amendment rule side by side for every affected cell.

---

## Amendment 1 — §5.4 whitespace handling for unspaced scripts (2026-07-05)

**Change.** For languages whose reference orthography does not use inter-word whitespace (ja, zh, th), **all whitespace is removed** from both reference and hypothesis before CER computation. For spaced languages §5.4 stands as frozen (collapse runs to a single space; strip). WER is unaffected (tokenizers are whitespace-independent by construction).

**Reason — a spec defect found by the declared pilot (§7), not an outcome preference.** §5.4 as frozen says only "collapse runs to single space; strip", so inter-token spaces surviving in a hypothesis count as CER insertions against space-free references. The pilot showed this lets a *formatting* habit dominate a *transcription accuracy* metric: one engine (Gemini 3.1 Flash-Lite) emits token-spaced Japanese under the neutral fixed instruction required by R-2.3, and under the literal reading its pilot ja CER was inflated roughly eightfold by whitespace insertions alone (≈ +33 points), while every other engine moved by only 1–5 points from the same rule choice. A character-error metric in which spaces outweigh actual character errors does not measure what §1 declares is being measured.

**What this amendment does *not* do.** It does not absolve the behavior. Token-spaced CJK output is a real usability defect for dictation — such output requires post-processing before it can be inserted into Japanese text. This is recorded as a **standing auxiliary finding** (same class as the quiet-audio robustness finding in §4/§7): the engines that emit token-spaced Japanese are named in the results publication, with examples, outside the headline table. The dual-table obligation above additionally keeps the literal-rule numbers permanently visible.

**Scope note.** ko keeps §5.4 as frozen (Korean orthography uses inter-word spacing; spacing differences there are genuine orthographic choices, handled by WER/CER as-is).

---

## Amendment 2 — engine addition: MAI-Transcribe-1.5 (2026-07-05)

**Change.** Microsoft **MAI-Transcribe-1.5** (Microsoft first-party STT, GA announced 2026-06-02, accessed via the Azure Speech LLM Speech API) is added to the §2 engine list as engine #8. Version pinning: model name (`mai-transcribe-1.5`) + `api-version` recorded per run, per the §2 convention.

**Reason.** The model was released *after* this plan was drafted and *is the class of claim this benchmark exists to test*: Microsoft claims best-in-class WER across 43 languages and publishes a named speed comparison against ElevenLabs Scribe — a vendor-self-reported claim with no independent per-language verification. Adding it **before any headline measurement has been run** is consistent with the purpose of the engine-list freeze: the freeze exists to prevent outcome-driven inclusion/exclusion, and no headline outcome exists yet for any cell (only the declared §7 pilot, which did not include this engine and whose numbers are never published). Excluding a major new engine for the lifetime of v1 because it shipped weeks after drafting would make the benchmark stale on arrival.

**TOS audit (R-2.1 ordering respected).** Audited 2026-07-05, *before any API call to the engine* — see `tos-audit.md` §2.11. Verdict: conditional, identical to Azure (§2.9): the Microsoft Product Terms "Competitive Benchmarking" clause imposes reciprocity only (provide replication info on request — satisfied by this repo's design — and accept counter-benchmarks); no prohibition, no prior-consent requirement, no xAI-clause-(j)-type language. No MAI-specific additional terms exist (first-party "Models sold directly by Azure" → Microsoft Product Terms apply).

**Declared conditions.**
1. The serving API is in **public preview** at the time of this amendment; every published MAI number is annotated as measured via the preview API.
2. Languages among our 12 that are not in MAI's supported 43 are shown as "not supported" for this engine, not scored. (Checked against the model's Learn documentation on 2026-07-05: **all 12 of our languages are in the supported list**, so this clause is currently vacuous; it stands in case the supported list changes before the run.)
3. No scoring or normalization rule changes accompany this amendment, so the dual-table obligation is not triggered; no existing cell is affected (no headline cell has been measured yet).
4. **`transcribeStyle` declared before measurement.** MAI-Transcribe-1.5 documents that its default output is *readability-optimized* and offers an explicit `transcribeStyle: "verbatim"` mode that "preserves the original spoken content, including filler words and disfluencies". R-2.4 (default settings) was written to prevent per-engine tuning of recognition behavior, not to force scoring a documented rewriting layer against verbatim references: §1 declares that *transcription accuracy* is being measured, and our references are verbatim. Therefore the headline MAI runs use **`transcribeStyle: "verbatim"`**, declared here before any measurement; the default (readability) mode may additionally be reported as a labeled auxiliary view, never as the headline. `phraseList` (entity biasing) is never used, per R-2.3. Locale is always forced via `locales` per R-2.2.

---

## Amendment 3 — normalizer defect fixes from the pre-run adversarial verification pass (2026-07-05)

Before any headline measurement, the normalizers for all 12 languages were subjected to an independent adversarial verification pass (fresh reviewers, real FLEURS reference text swept in bulk, ~500 adversarial probes). Three classes of defect found in the **already-published** `ja` normalizer are fixed here; the same fixes ship in the first publication of `zh`/`th`/`ko`, which are not amendments (per §5.6, language rules ship in code with tests before the headline run). Per §7, post-freeze normalizer changes are allowed for defects only — each item below is a conformance defect against rules already declared, not an outcome preference; no headline cell has been measured under either behavior, so the dual-table obligation is vacuous (declared for completeness).

**Fix 1 — whitespace removal order under Amendment 1 (ja, zh, th).** Amendment 1 declares that for unspaced scripts all whitespace is removed "before CER computation". The implementation removed it *after* number equivalence (§5.5), so a token-spaced hypothesis such as `两千 零 二十 六` fragmented into per-token conversions (`20000206`) instead of converging to `2026`, and blocklist protections for ambiguous classes were bypassed (`万 一 下 雨` → `100001下雨`). This defeats Amendment 1's stated purpose for exactly the engines it addressed. All-whitespace removal now applies before number equivalence in the CER (strip) mode. The literal (frozen §5.4) mode is byte-for-byte unchanged.

**Fix 2 — bare scale-character runs (ja; zh shipped with the guard).** A scale character with no coefficient (`万`, `千`, `百`, `十` standing alone) was converted to its unit value, so the reference orthography `4 万` (digit + space + scale, present in FLEURS zh and possible in ja) became `410000` in strip mode. Bare scale runs are no longer converted.

**Fix 3 — declared converter range enforced (ja).** §5.5 declares the ja converter covers integers 0–99,999; the implementation had no upper-bound check (`一千万` → `10000000`). Runs whose parsed value exceeds 99,999 are now left untouched in full, matching the declared range and the shipped `zh`/`ko` behavior.

All fixes carry regression tests that fail on the pre-fix implementation; the full suite (12 languages + scoring) passes.

---

## Amendment 4 — th normalizer defect fix from the Track A reference-text audit (2026-07-05)

Before any headline measurement, the full Track A reference corpus (FLEURS, first 200 test-split utterances per language, all 12 languages) was swept through the published normalizers with the numeral-conversion stage diffed on/off, and every firing was reviewed by eye. One defect was found; it is fixed here under §7's defects-only rule. No headline cell has been measured under either behavior, so the dual-table obligation is vacuous (declared for completeness).

**Fix — th lexicalized blocklist entry `โกหก`.** The common verb **โกหก** ("to lie") ends in the numeral spelling **หก** (six) and was not in `_LEXICALIZED_BLOCKLIST`, so it was corrupted to `โก6` — the same word-final-numeral-spelling class the blocklist already covers (`เรียบร้อย`, `กองพัน`, …), observed in 2 of the 200 FLEURS th references (th_0018, th_0128). The word is added to the blocklist with regression tests that fail on the pre-fix implementation; the full suite passes. Because both reference and hypothesis pass through the same deterministic normalizer, the pre-fix behavior was symmetric and did not bias any comparison; this is a conformance fix against the §5.5 conservative-conversion rule, not an outcome adjustment.

**Observed and intentionally retained — Unicode vulgar fractions under NFKC (pt).** The same audit surfaced one cosmetic corner of the declared pipeline: NFKC (step 1 of the Latin-script normalizers) decomposes `29¾` to `29` + `3⁄4`, and fraction-slash removal then yields `293 4` (pt_0028; 1 of 200 pt references). This is a direct consequence of the declared NFKC step, is deterministic and symmetric across reference and hypothesis, and no engine output format is advantaged; it is recorded here for transparency and left unchanged. If a future amendment changes fraction handling, this entry marks that the behavior was known before any measurement.

---

## Amendment 5 — engine addition: Mistral Voxtral Mini Transcribe V2 (2026-07-05)

**Change.** Mistral **Voxtral Mini Transcribe V2** (hosted batch transcription API) is added to the §2 engine list as engine #9. Version pinning: the **dated model ID `voxtral-mini-2602`** is used for every call — not the `voxtral-mini-latest` alias, which the `/v1/models` listing resolves ambiguously (it appears aliased to both `voxtral-mini-2507` and `voxtral-mini-2602`; the transcription endpoint resolves it to 2602, confirmed by response `model` field on 2026-07-05).

**Reason.** Voxtral Mini Transcribe V2 is a current-generation, named-comparison claimant against this benchmark's engines: Mistral publishes ~4% average FLEURS WER and claims parity with ElevenLabs Scribe v2 at one-fifth the price, plus wins over GPT-4o mini Transcribe, Gemini 2.5 Flash and Deepgram Nova — exactly the class of vendor-self-reported claim this benchmark exists to verify independently. Unlike MAI (Amendment 2), this model predates the plan's drafting; its absence from the frozen list was a drafting oversight, not an outcome-driven choice. The engine-list freeze exists to prevent outcome-driven inclusion/exclusion, and **no headline cell has been measured for any engine**, so adding it now cannot be outcome-driven. "Mini" is the flagship: Mistral offers no larger dedicated transcription model (the transcription endpoint rejects `voxtral-small-2507`, verified 2026-07-05; that model is the 2025 audio-understanding LLM, not the STT product).

**TOS audit (R-2.1 ordering respected).** Audited 2026-07-05, before any API call — see `tos-audit.md` §2.12. Verdict: publishable; no benchmark-restricting clause in the Commercial Terms of Service (2026-05-28), Usage Policy (2026-06-11), or Additional Product Terms (2026-05-28). After the audit and before this amendment, a connectivity smoke (en/ja, 2 utterances) was run — permitted by the declared adapter-then-amendment-then-headline ordering; no headline measurement has occurred.

**Declared conditions.**
1. **Language coverage 9/12.** The documented supported set (en, zh, hi, es, ar, fr, pt, ru, de, ja, ko, it, nl) excludes **vi, id, th**. Those cells are shown as "not supported" for this engine, not scored (same treatment as AmiVoice outside ja).
2. `context_bias` (vocabulary biasing) is never used, per R-2.3. `diarize` off, timestamps off, defaults otherwise, per R-2.4. Language is always passed explicitly, per R-2.2 (plain ISO-639-1 codes; the API offers no regional variants, so es/pt map to `es`/`pt` and this is recorded in the adapter's mapping table).
3. No scoring or normalization rule changes accompany this amendment; the dual-table obligation is not triggered (no cell measured under any prior rule).
4. Pricing recorded at amendment time: $0.003/min (vendor announcement); to be cross-checked against the billing dashboard after the first run.

---

## Amendment 6 — correction of the §6 latency measurement-environment description (2026-07-05)

**Defect.** §6 described the latency measurement environment as "one machine/network (Mac mini, Tokyo-region ISP)". This is factually wrong in two ways, discovered after the Track A publication when the operator flagged it: the measurement machine (Mac mini) is physically located in **Vietnam**, and its egress is not a Tokyo ISP but a **company VPN exit node on AWS ap-northeast-1 (Tokyo)** (measured RTT from the machine to the exit node ≈ 86 ms at correction time). Every request from every engine cell traversed this identical path.

**Impact on published numbers: none are changed.** Latency (RTF p50/p90) is an informational metric, not a ranking axis (§6). Because the VPN hop is common to all engines, relative RTF comparison is unaffected; absolute RTF values include a fixed per-request overhead from the Vietnam→Tokyo hop and TLS setup over it. `results/scores.json` is untouched by this amendment. Accuracy metrics never depended on the network description.

**Change.** The §6 environment sentence is corrected in place with a reference to this amendment, and the leaderboard page's footer and latency note are corrected to match. This is a defects-only documentation fix under §7; no scoring, normalization, or data change accompanies it.

---

## Amendment 7 — v1 scope: Track A only; Track B cancelled (2026-07-06)

**Change.** The v1 scope of this benchmark is **Track A only**. Track B (fresh 2026 recorded audio, §4) is **cancelled** — not "pending", not deferred. The §9 commitment *"Track A vs Track B divergence is reported prominently"* is withdrawn. The §4 Track B design section remains in the document unedited as the record of what was planned; it is no longer a commitment of this benchmark.

**Reason.** Track B's pipeline is human at every load-bearing step: scripts are authored per language by humans, native speakers naturalize phrasing before recording, and the reference is produced by a human re-transcription of the recording. Each of those steps injects judgment that cannot be frozen in code, cannot be diffed, and cannot be reproduced deterministically by a third party. This benchmark's declared value (§1, §5, §8) is mechanical reproducibility — every published number can be recomputed from published audio, published code, and published raw API responses with zero human decisions in the loop. Track B as designed cannot meet that bar, so it is dropped rather than shipped at a lower evidentiary standard than Track A.

**Not outcome-driven — and why that is verifiable.** No Track B audio was ever recorded and no Track B measurement of any engine was ever run; the repository's full public history contains no Track B artifact of any kind. A scope decision cannot be conditioned on results that do not exist. The §4 v1 scope decision (2026-07-04, pre-freeze) had already shipped v1 with zero Track B recordings; this amendment converts that "fresh audio pending" state into a definitive cancellation.

**What remains.** Track A's known limitation stands and is stated prominently wherever results are shown: public test sets (FLEURS) may appear in engine training data, so Track A connects to vendor-claimed numbers and public leaderboards rather than proving real-world accuracy (§4). The contamination question is real; this benchmark now answers it by disclosure, not by measurement. Anyone may record their own contamination-proof audio and run the full published pipeline on it via §8 — the §4 Track B design is CC-BY 4.0 like the rest of the documents and may serve as a recipe.

**Mechanical edits carried by this amendment.** §4 and §9 receive a dated pointer to this amendment (no frozen text is deleted); §8's `TRACK=<a|b>` switch and Track B audio references become vacuous for v1; the leaderboard banner changes from "Track B is pending" to the v1-is-Track-A-only wording; README status updated. No scoring, normalization, or data change accompanies this amendment; `results/scores.json` is untouched; the dual-table obligation is not triggered.

---

## Amendment 8 — no scheduled refresh; correction of what this repository contains (2026-10-13)

**Change 1 — §9.** The §9 commitment *"The leaderboard states per-engine run dates and the next scheduled refresh (quarterly)"* is narrowed to *"The leaderboard states per-engine run dates."* **No refresh is scheduled.** The quarterly refresh that the leaderboard footer announced for 2026-10 will not take place. v1 stays published as a dated snapshot (run window 2026-07-05, UTC). If the benchmark is run again, that run will be announced by a further amendment before any measurement.

**Reason.** The operator decided on 2026-07-24 not to maintain a periodic refresh. The leaderboard footer kept announcing "Next scheduled refresh: quarterly (2026-10)" after that decision. That was an omission on our side, and this amendment corrects it.

**Change 2 — §8 and R-2.3.** §8 says that `make bench LANG=<lang> ENGINE=<engine|all> TRACK=<a|b>` re-runs any cell with your own API keys, that this repository contains dataset fetch scripts, and that the leaderboard is generated from `results/scores.json` by CI. R-2.3 says that the fixed Gemini instruction is published verbatim in the engine adapter. **This repository has never contained a Makefile, engine adapters or dataset fetch scripts, and the leaderboard is not built by CI.** The description is corrected to what is actually published:

- the frozen methodology (`PREREGISTRATION.md`), the amendments and the terms-of-service audit;
- all normalizer and scoring code with tests (`normalizers/`, `scoring/`, `make_scores.py`);
- the audio delivery normalization (`normalize_audio.py`);
- every raw API response together with the request parameters that were sent (the `params` field of each file under `results/raw/`; for Gemini variants it holds the fixed instruction verbatim);
- `results/scores.json` and the leaderboard generator (`make_site.py`), which is run by hand and writes no hand-edited numbers.

What this means for reproduction: every published score can be recomputed from the published raw responses with the code in this repository (`python3 make_scores.py`). That requires Python with numpy and the third-party packages named in the code, at the versions they were verified with (regex 2026.6.28, more-itertools 11.1.0, fugashi 1.5.2, unidic-lite 1.0.8, OpenCC 1.4.0, jieba 0.42.1). Checked on 2026-10-13 in a fresh environment with those versions (Python 3.13, numpy 2.5.4): the regenerated `results/scores.json` is byte-identical to the published file. Re-running an engine requires writing the API call yourself from the published request parameters. The test audio is reconstructed from FLEURS as described in the Hugging Face dataset card (test split, first 200 utterances per language, then `normalize_audio.py`).

**Impact on published numbers: none.** No scoring, normalization or data change accompanies this amendment; `results/scores.json` is untouched; the dual-table obligation is not triggered.

**Mechanical edits carried by this amendment.** §8, §9 and R-2.3 receive a dated pointer to this amendment (no frozen text is deleted); the leaderboard footer changes from "Next scheduled refresh: quarterly (2026-10)" to "No refresh is scheduled (Amendment 8)" in all 36 locales; README status updated.

---

## Amendment 9 — engine additions: ElevenLabs Scribe v3 and Microsoft MAI-Transcribe-2 (2026-11-27)

**Change.** Two engines are added to the §2 engine list and measured on Track A with the v1 design unchanged:

| # | key | Engine | Version pinning | Languages |
|---|---|---|---|---|
| 10 | `elevenlabs_v3` | ElevenLabs Scribe v3 (batch) | `model_id` = `scribe_v3`, recorded per request | all 12 |
| 11 | `mai_transcribe_2` | Microsoft MAI-Transcribe-2 (Azure Speech fast transcription, `enhancedMode`) | `enhancedMode.model` = `MAI-Transcribe-2` and `api-version=2025-10-15`, recorded per request; the served model reported in the response header `ms-azure-ai-mai-model` is kept with every raw response | all 12 |

**Reason, and the conflict of interest that comes with it.** koedesk — the product that funds this benchmark — is replacing its two speech-to-text engines, ElevenLabs Scribe v2 and MAI-Transcribe-1.5, with their successors: Scribe v3 (released 2026-11-10) and MAI-Transcribe-2 (Microsoft lists MAI-Transcribe-1.5 as deprecated on 2026-12-19). Both vendors make accuracy claims for the new models that this benchmark exists to check independently (ElevenLabs, 2026-11-10: "Across 102 languages on FLEURS, Scribe v3 reduces WER by 27% compared with Scribe v2"; Microsoft's announcement of 2026-09-03 is titled "MAI Transcribe 2 is the fastest, most accurate and cheapest speech recognition model in the world"). koedesk therefore has a direct commercial interest in these two engines measuring well. The protection is the same as in v1: every measurement condition below is the one v1 already used for the engine's predecessor — none was chosen for this run — and all 24 new cells are published as measured, including every language where Scribe v3 or MAI-Transcribe-2 loses to its predecessor or to any other engine.

**Relation to Amendment 8.** Amendment 8 stated that no refresh is scheduled and that any further run would be announced by an amendment before any measurement. This is that amendment. It is not a refresh: the other 13 engine variants are not re-run.

**Measurement conditions (as in v1 unless stated).**
1. *Material.* FLEURS test split, first 200 utterances in dataset order, same 12 languages and configs, delivered through `normalize_audio.py` (16-bit PCM, −6 dBFS peak), identical file to both engines. Before the first request, the rebuilt manifest is checked against the published v1 records for all 2,400 utterances (`utt_id`, `ref_text_raw`, `ref_text_normalized`, `duration_sec`), and for ja the downloaded source audio is compared byte-for-byte (sha256) with a copy downloaded on 2026-08-08. Any mismatch stops the run before the first request.
2. *Scribe v3 request.* Exactly the v1 Scribe v2 request with the model changed: `model_id=scribe_v3`, `language_code=<ISO 639-1>`, `tag_audio_events=false`, `diarize=false`. Nothing else is sent — `keyterms`, `no_verbatim`, `temperature` and v3's new options (`numbers_format`, `secondary_language_codes`) stay at the API defaults (R-2.3, R-2.4).
3. *MAI-Transcribe-2 request.* The Amendment 2 conditions for MAI-Transcribe-1.5 (locale forced with the same two-letter codes, `phraseList` never used, verbatim style), written where the MAI-Transcribe-2 documentation puts them: `{"locales": ["<code>"], "enhancedMode": {"enabled": true, "model": "MAI-Transcribe-2", "modelOptions": {"transcribeStyle": "verbatim"}}}`. Microsoft documents `verbatim` as MAI-Transcribe-2's default, so the declared style is also the default (R-2.4). The profanity filter stays at its default, as in v1. The full `definition` JSON sent is recorded in each raw record's `params`.
4. *Pacing and retries.* As v1: one sequential process per engine, 0.7 s between requests, 3 retries with exponential backoff, then one final retry pass after all cells complete (§6). R-2.6's ≤72 h window applies, starting after this amendment is pushed.
5. *Hard failures.* If an utterance still fails after that procedure, the run stops and the case is resolved by a further amendment before any score is computed, because §6's "dropped for all engines in that language" would change already-published v1 numbers. Failed attempts are never written to `results/raw/`.
6. *Quality gates* as in v1 (empty-transcript rate, language mismatch, latency against the engine's predecessor, length ratio).
7. *Raw records.* Same layout and fields as v1 (`results/raw/{engine}/a/{lang}/{utt_id}.json`, full raw responses, exact request parameters). For MAI-Transcribe-2 the response headers that identify the served model and the billing meter are also kept.

**Scoring — unchanged.** Same normalizers, scoring code, bootstrap (n = 10,000, seed 20260704) and headline metric per language. No normalization or scoring rule changes, so the dual-table obligation is not triggered.

**What does not change, and what does.**
- The other 13 engine variants are not re-run. Their raw responses and every per-engine number (rates, CIs, utterance means, RTF, empty counts, prices, run dates) stay exactly as published; this is checked mechanically (each v1 engine's block in `results/scores.json` must be identical before and after).
- The leaderboard will show July 2026 measurements next to November 2026 measurements. A vendor may have changed a July engine since; each row describes the engine as of its run date, shown per row. In particular, Scribe v2 and MAI-Transcribe-1.5 stay as measured in July and are not re-measured next to their successors.
- Tie groups (§6) are formed over all engines of a language, so adding two engines recomputes them: tier numbers of v1 engines can change although their values do not. The published v1 scores file is kept verbatim as `results/scores-v1.json` (identical to `results/scores.json` at commit 17682eba), so the 13-engine groups stay available next to the new ones.
- Counts that change with this addition: engine variants 13 → 15; raw transcriptions 28,400 → 33,200; scored cells 142 → 166; tie groups and the #T1 counts are recomputed for all 12 languages. Every page or text that quotes these counts must be regenerated or corrected.
- *Latency environment.* v1 rows were measured from a Mac mini in Vietnam through a VPN exit node in AWS Tokyo (Amendment 6). The two new engines are measured from a temporary AWS EC2 instance in ap-northeast-1 (Tokyo) with direct egress; the MAI-Transcribe-2 requests go to an Azure Speech resource in southeastasia. RTF of the new rows is not comparable with v1 rows in absolute terms and stays informational (§6).
- *Price.* Vendor list price per audio-hour at run date, as in v1. Scribe v3: $0.20 (elevenlabs.io/pricing/api, 2026-11-27; the same page now lists Scribe v2 at $0.20 — the v1 row keeps its July value). MAI-Transcribe-2: $0.54, the Azure Retail Prices API meter `MAI-Transcribe-2 AzSp Audio` (effective 2026-10-01); Azure's pricing page shows $0.10 as a limited-time promotional offer until 2026-12-31, which is stated next to the number rather than used as the list price.
- *Preview status.* At Amendment 2, MAI-Transcribe-1.5 was served by a public-preview API (annotated in v1). On 2026-11-27 the Microsoft Learn pages for MAI-Transcribe (dated 2026-11-20) and LLM Speech (dated 2026-11-24) carry no preview notice; no GA date was found. The MAI-Transcribe-2 rows state that access date rather than a GA claim.

**Prior use of these engines on this material — disclosed, handled like the §7 pilot.** Earlier on 2026-11-27 (09:22–09:37 UTC), before this amendment, koedesk's product team ran an internal comparison for the engine switch: FLEURS ja test utterances ja_0000–ja_0089 (90 of the 200 Track A ja utterances) were sent to Scribe v2, Scribe v3, MAI-Transcribe-1.5, MAI-Transcribe-2 and Azure's `task` mode with koedesk's production request shape (e.g. Scribe `no_verbatim=true`, `apply_text_normalization=off`, `temperature=0`; Azure without `transcribeStyle`, `profanityFilterMode=None`, locale `ja-JP`) and koedesk's production audio format (OGG/Opus, 16 kHz mono, 24 kbps), and scored with this repository's ja normalizer and CER. The same day the team also sent further audio to these engines to probe long-audio latency, language-code acceptance, keyword biasing, filler handling and one paraphrase case: concatenations of FLEURS ja test utterances (from ja_0000 on), ja_0006 again, and synthesized speech. As with the §7 pilot: those parameters and that audio differ from the benchmark's, those numbers are internal and are never published as benchmark results, and the Track A cells for both engines are measured from scratch under the conditions above. The conditions in this amendment were not selected from those results; each is the condition v1 already used for the engine's predecessor.

**TOS audit (R-2.1).** Re-audited 2026-11-27 — `tos-audit.md` §2.13 and §2.14. ElevenLabs: the Terms of Service, Service-Specific Terms and Speech to Text Terms (all dated 2026-10-09) contain no benchmark-restricting clause; Scribe v3 is generally available (public model documentation without an alpha/beta/preview designation, public list price, public launch on 2026-11-10), so the Beta Services Addendum — whose confidentiality clause requires prior written approval for public announcements — does not apply. Microsoft: MAI-Transcribe-2 is a Microsoft first-party model sold directly by Azure; the Product Terms "Competitive Benchmarking" clause is unchanged (reciprocity only), as in Amendment 2. The product team's calls described above were made under koedesk's existing customer relationship with both providers, whose terms were audited in July (§2.1, §2.11); this model-level re-audit was completed before the smoke test below and before any benchmark request.

**Smoke test before this amendment.** After the re-audit, one non-benchmark clip (a 7-second synthesized Japanese sentence) was sent to each engine with each of the 12 language codes in the request shapes above — 24 requests, all HTTP 200, ending 2026-11-27 14:27 UTC; for MAI-Transcribe-2 the response header reported `mai-transcribe-2`. Permitted by the adapter-then-amendment-then-headline ordering, as in Amendment 5; no benchmark utterance was sent.

**Mechanical edits carried by this amendment (made together with the results).** `make_scores.py`: price entries for the two engines. `make_site.py`: display names for the two engines, and the MAI-Transcribe-1.5 display name gains its version number (it read "Microsoft MAI Transcribe (Azure Speech)"). Leaderboard copy that states the counts, the run window and the latency environment: updated in all 36 locales. Hugging Face dataset card and builder: updated for 15 engines. No normalizer or scoring code changes.

**Same-day addendum (2026-11-27, written 14:55 UTC) — the Scribe v3 run moves to 2026-11-28.** The ElevenLabs API key available for this run accepts requests only from allow-listed addresses (the company VPN exit), so requests from the temporary EC2 instance were rejected with HTTP 403 `ip_not_allowed`. Six benchmark utterances (ja_0000–ja_0005) were sent to Scribe v3 between 14:46:37 and 14:47:28 UTC and rejected (24 attempts including retries); no transcription was returned. They are listed in `results/errata/elevenlabs_v3.jsonl`, and the Scribe v3 run was stopped. The Scribe v3 cells will be measured from scratch on 2026-11-28 (UTC) with the request parameters declared above; how the requests reach ElevenLabs from the measuring instance will be recorded with the results, and its RTF stays informational and not comparable with v1 rows. The MAI-Transcribe-2 run continues as declared. Nothing else in this amendment changes.
