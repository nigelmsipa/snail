# Snail 🐌 — the alignment engine

Snail takes **raw audio + raw text** and produces **word-precise timing data** (`-aligned.json`) for read-along playback. That's its one job: alignment. Nothing else.

Part of the **Wolf & Word** ecosystem, but a standalone, independently-usable tool:

```
raw audio + raw text  ──▶  Snail (alignment)  ──▶  <base>-aligned.json + <base>-words.html
```

- **Downstream:** [`wolf-and-word`](https://github.com/nigelmsipa/wolf-and-word) consumes the timing data to render read-along videos.
- **Sibling:** [`memory-method-bible`](https://github.com/nigelmsipa/memory-method-bible) provides the pericope/story structure (cartography) — separate concern.

## Scripts

- `align_words.py` — exact word timings by forced alignment (the core).
- `align_from_audio.py` — the reverse compiler: known text → align to existing audio.
- `align_and_split.py` / `align_section.py` — forced-align a whole book / a LibriVox section.
- `align_book.py` / `align_book_vtt.py` / `align_book_tw.py` — whole-book audiobook → per-chapter read-alongs (raw / VTT-cued / transcript-word boundaries).
- `align_kjv_batch.py` — fast batched aligner (loads the MMS model once, loops all chapters on GPU).
- `add_words.py` — sentence-level timings → word timings (+ the shared `PLAYER` HTML template).
- `asv_segment.py` / `tw_boundaries.py` — segmentation / boundary-derivation helpers.
- `make_geneva_manifest.py` — pre-flight a book set into a verified work manifest.
- `bible_player.py` — build the word read-along player for a chapter.

## Output artifacts

Per chapter: `<base>-aligned.json` (word timings) + `<base>-words.html` (the read-along player).
