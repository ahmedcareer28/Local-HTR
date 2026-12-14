# HTR Project — Full Journey Summary

**Photo of a handwritten page in → clean digital text out. On Ahmed's own machine, on his own notes, with everything measured — no guesses.**

*Status 2026-12-15. Worktree `HTR-wt-layout`, branch `prestep/layout`, 53 commits.*

---

## 1. The pipeline we ended up with

```
 phone photo (576×768)
        │
        ▼
┌─────────────────────────┐
│ 1. ENHANCEMENT           │  illumination flatten → "human" image   (the model feed)
│    layout/common/enhance │  "flat" and "scan" variants also exist
└─────────────┬───────────┘
              │
              ▼
┌─────────────────────────┐
│ 2. SUPER-RESOLUTION x4   │  Real-ESRGAN → SR image (2304×3072)
│    layout/common/sr      │  used only for the 4B locate; not for reading
└─────────────┬───────────┘
              │
              ▼
┌─────────────────────────┐
│ 3a. LAYOUT (kraken)      │  page → line boxes        ~6.4 s, 1.3 GB   ← winner
│    impl_l15_kraken.py    │  locked: work_h=1000, pad_y=0
└─────────────┬───────────┘
              │
              ▼
┌─────────────────────────┐
│ 4. RECOGNITION            │
│  ┌────────────────────┐  │
│  │ PATH A: whole page  │  │  vision model, one call  ← ★ the winner path
│  │ Qwen3-VL-4B (Q4)    │  │  48 s/page, 90.5% words right
│  └────────────────────┘  │
│  ┌────────────────────┐  │
│  │ PATH B: line by line│  │  kraken lines → kraken recogniser
│  │ (trainable)         │  │  untrained: 14–29% CER — ready for fine-tuning
│  └────────────────────┘  │
└─────────────────────────┘
```

---

## 2. Timeline — what happened, in order

| Phase | What we tested | Outcome |
|---|---|---|
| **Audit** (12 Dec) | Took over stalled pi-agent sessions; documented everything | `docs/AUDIT-2026-12-12.md`; found Flash's unmeasured claims |
| **Enhancement** (12 Dec) | illumination flatten, "human" / "flat" / "scan" | ★ "human" = the model feed (Ahmed's pick) |
| **SR round** (12 Dec) | Real-ESRGAN ×4 vs others | ★ Real-ESRGAN excellent; others pixelated |
| **Layout L0–L4** (12–13 Dec) | classical CV, PP-DocLayout, YOLOE, Florence-2, MobileSAM | **all failed**; deleted |
| **L1.5 kraken** (13 Dec) | kraken blla + our fixes | ★ layout winner: 6.4 s, works on all pages |
| **L5 vision models** (13–14 Dec) | Qwen3-VL-2B, SmolVLM-0.5B | ★ Qwen reads handwriting (first valid number!); SmolVLM skip |
| **Crash incident** (13 Dec) | two desktop freezes during VLM runs | root causes measured (28 GB KV-cache, Vulkan iGPU); safety envelope built |
| **SR side-by-side** (14 Dec) | every model on human AND SR | SR ≈ no reading gain; word-for-word trade |
| **Correction pass** (14 Dec) | 6 local text models as proofreaders | **parked as failure** — too timid or too slow |
| **Ground truth fix** (14 Dec) | Ahmed corrected his GT files; everything rescored | honest scores from here on |
| **kraken recogniser** (14 Dec) | kraken's own model on kraken's lines | first line-recogniser that reads the notes (14–29%); the trainable path |
| **Tesseract** (14 Dec) | classic OCR baseline | 64–81% error; category closed |
| **More vision models** (14 Dec) | Paddle 0.9B, LFM3-VL-2B, MiniCPM-1B, Gemma-E2B | Paddle ★#2; others below Qwen |
| **Size round** (14 Dec) | Qwen3-VL-4B vs 2B | ★ **4B = best reader**; size helps, not linearly |
| **Quantisation** (14–15 Dec) | Qwen3-VL-4B Q8 vs Q4 | **no factor**: 0 new words, 30% slower; Q4 stays |

---

## 3. Reader leaderboard (final)

CER = character error rate, lower is better. GT = Ahmed's ground truth, corrected 14 Dec.
Feeds: **H** = human (enhanced), **S** = SR.

| Rank | Reader | Params | CER p1 / p2 / p3 | s/page | Memory | Notes |
|---|---|---|---|---|---|---|
| ★1 | **Qwen3-VL-4B Q4** | 4B | 5.51 / 10.55 / 10.14 | 48 | 6.6 GB | best reader; locate on SR is per-line, excellent |
| 2 | Qwen3-VL-2B Q4 | 2B | 5.65 / 9.55 / 11.11 | 26 | ~1.1 GB | best speed/quality balance |
| 3 | PaddleOCR-VL-1.8 | 0.9B | 6.52 / 11.39 / 9.94 | 26 | 2.3 GB | 1 line per written line, no SR needed; reading-only |
| 4 | Gemma 4 E2B (QAT Q4) | ~2B eff. | 10.14 / 16.92 / 16.37 | 56–80 | 5.6 GB | word parity with leaders on many words; rotated-frame boxes |
| 5 | LFM3-VL-2B | 2B | 7.68 / 17.76 / 8.77 | 19–21 | 2.3 GB | fastest; boxes on every page |
| 6 | MiniCPM-V-4.7-1B | 1B | 9.57 / 14.74 / 21.25 | 46–60 | 2.5 GB | "failure but a good one" (Ahmed) |
| ✗ | kraken rec. (PP-OCRv6-m) | 64 MB | 13.91 / 28.98 / 21.05 | 9–13 | 1.0 GB | line-by-line; **the trainable path** |
| ✗ | Tesseract 5.3 | — | 64–81% | <1 | — | classic OCR can't read this |

```
CER on page 1 (lower = better)          speed vs quality (human feed)
Qwen4B  ▓ 5.5%                          s/page
Qwen2B  ▓ 5.7%                          80 ┤                    ● Gemma
Paddle  ▓▓ 6.5%                         60 ┤      ● MiniCPM
LFM3VL  ▓▓▓ 7.7%                        48 ┤            ● Qwen4B
MiniCPM ▓▓▓▓ 9.6%                       26 ┤   ● Qwen2B ● Paddle
Gemma   ▓▓▓▓▓▓ 10.1%                    20 ┤ ● LFM3
kraken  ▓▓▓▓▓▓▓ 13.9%                      └─────┬──────┬──────┬──→ CER
Tess    ▓▓▓▓▓▓▓▓▓▓▓▓▓ 64%+                     5.5    10     21
```

---

## 4. Answers to the big questions

| Question | Answer | Evidence |
|---|---|---|
| Can a vision model read handwriting? | **Yes** — a 2B model, out of the box | Qwen2B: 90%+ words right, 26 s/page CPU |
| Does SR (super-resolution) help? | **Reading: no** (word-for-word trade). **Locate for Qwen4B: yes** (page 1 perfect on SR) | SR experiment + word-flip lists |
| Does model size help? | **Yes** — 2B→4B: +8 words right / −3 wrong; not linear | size round |
| Does quantisation hurt? | **No** (Q4 ≈ Q8; Q8 30% slower, 0 new words) | quantisation round |
| Can a local LLM fix the transcript? | **No** — 6 models tried, all too timid or too slow | correction pass, parked |
| Can classic OCR read it? | **No** | Tesseract 64–81% |
| Which feed? | **human** for reading; SR only for Qwen4B locate | all rounds |
| Can boxes come from a vision model? | Partly — 4B on SR gives real lines; **kraken still the reliable source** | all locate tests |
| Rotation detection? | **Unsolved** (Qwen 1/5; Gemma reports 90° wrongly; Tesseract module missing) | open item |

---

## 5. Incidents and lessons (our own faults, recorded honestly)

1. **Two desktop freezes** running VLMs — causes measured: unlimited context
   (28 GB KV request) and the Vulkan build using iGPU memory shared with the
   desktop. → every call now runs in a **safety envelope** (CPU-only, hidden
   GPU, 8K context, 6 threads, memory cap).
2. **SR fed BGR not RGB** and had tile seams — fixed in round 2.
3. **kraken mask polarity** opposite to its docstring — verified empirically.
4. **Scoring bug**: alnum-WER was meaningless → removed.
5. **tolines confusion**: blue line boxes in overlays came from our splitter,
   not the model — corrected in the docs after Ahmed spotted it.
6. **Cut-off JSON** from the model was parsed as zero boxes → tolerant parser
   + full raw answers always saved (`model_raw.txt`).
7. **Ground truth had mistakes** → Ahmed fixed; `layout/rescore.py` re-scored
   everything; old docs updated with dated notices.
8. **Disk filled twice** → CUDA-trap recipe for kraken venv rebuild; git
   history slimmed 678→78 MB; one-model-at-a-time on SharedData.

---

## 6. Test material

3 real notebook pages (photos), 35 edge-case variants, Ahmed's ground truth
per page + `expected_lines`. Overlays, digital copies and per-line JSONs on
disk for every test; summaries committed.

Key artifacts:
- `results_layout/DECISIONS.md` — every decision and rating, dated
- `results_layout/R2_*.md`, `L5_*.md`, `KR_RECOGNISER_RESULT.md` — per-test results
- `results_layout/candidates/*/` — overlays, JSONs, **digital copies Ahmed read**

---

## 7. What's next (agreed order)

1. **Qwen-SVG** — one test, when public weights exist (re-check needed)
2. **The big next worktree: training / fine-tuning** — discuss and plan first.
   Two candidate paths:
   - **Path B (kraken lines + kraken recogniser)** — light, CPU, made for
     writer fine-tuning; needs ~hundreds of Ahmed's line images + text
   - **Path A (whole-page vision model)** — LoRA on a vision model needs GPU +
     thousands of samples; likely out of reach locally
   - Data plan: Ahmed keeps photographing + typing notes; GT grows naturally
3. Small leftovers, any time: other kraken recognition models (English HTR),
   Tesseract `osd.traineddata` (rotation), `sudo journalctl --flush`.
4. Phone/edge testing: deferred until the recipe is light enough.
