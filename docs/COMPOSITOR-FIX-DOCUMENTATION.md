# PDF Compositor Fix — Documentation

**Fixed by:** Zeeshan Hameed
**Date:** March 16, 2026
**Status:** Working in production

---

## The Problem

Each book cover has a gold scrollwork frame (medallion) surrounding an illustration area. When new AI art is generated, it needs to be placed inside this frame with the frame sitting perfectly on top. The frame was getting **damaged or incorrectly handled** — art bled over the frame, destroying the gold scrollwork.

Tim's previous developer tried 10+ approaches (PROMPT-07A through 07H, PROMPT-09 series, PROMPT-19, PROMPT-20) — all failed.

## Why Previous Approaches Failed

The source PDF contains a single image object called **Im0** (2480x2470 pixels, CMYK) which holds **both the illustration AND the gold frame** as one combined flat image. An **SMask** (transparency mask) controls where Im0 is visible on the cover.

The fundamental problem: at **SMask=255** (fully opaque), frame metal pixels and illustration pixels are **indistinguishable**. You cannot tell them apart by looking at one book's data alone.

| Approach | Why it failed |
|----------|--------------|
| Color detection (gold pixel heuristics) | Gold frame has many shades; illustration also has warm tones |
| Circle-based radius (r=840, r=950, r=1020) | Frame is irregular scrollwork, not a circle. Too big = damages frame, too small = old art shows |
| SMask-guided blend | SMask only separates semi-transparent edges (5-250), not opaque frame vs opaque illustration (both 255) |
| PDF Im0 swap + pdftoppm render | CMYK color space conversion issues — PIL's CMYK convention doesn't match PDF standard |
| Frame overlay from single book | Old illustration baked into the opaque frame pixels, shows through |

## The Solution: 3-Book Diff Frame Overlay

### Key Insight

All 2,500 books use the **same frame template**. The frame pixels are **identical** across all books. The illustration pixels are **different** per book. By comparing Im0 data across multiple books, we can perfectly separate frame from illustration — no guessing, no heuristics.

### How It Works

**Step 1: Create the frame overlay (one-time, done)**

1. Downloaded 3 books' source PDFs (Book 1, Book 2, Book 4)
2. Extracted Im0 CMYK data (2480x2470x4) from each
3. Compared all 3 pixel-by-pixel:
   - Pixels **identical** across all 3 books (max diff <= 5) = **frame** (60.2% of Im0)
   - Pixels that **differ** = **illustration** (39.8% of Im0)
4. Created an RGBA overlay PNG:
   - **Frame pixels**: RGB from the original Illustrator-rendered JPG, alpha=255 (opaque)
   - **Illustration pixels**: alpha=0 (transparent hole for new art)
5. Saved at `config/frame_overlay_template.png` (1360x1353, JPG-space resolution)

**Step 2: Composite each new cover (runs per generation)**

1. Start with the original Illustrator-rendered JPG (has perfect text, corners, navy background)
2. Navy-fill the medallion interior (erases old illustration)
3. Paste new AI art — but ONLY where the frame overlay is transparent (the art hole)
4. Paste the opaque frame overlay on top
5. Save as high-quality JPG at 300 DPI

The art only appears inside the frame hole. The frame sits on top, pixel-perfect from the original JPG. Navy background is preserved everywhere outside.

### Critical Bug Fix: White Rectangle

The first version of the overlay was built at **Im0 native resolution** (2480x2470) using Im0's CMYK-to-RGB pixel colors. The corners of Im0 have CMYK values (0,0,0,0) = no ink = **white**. When composited, these white pixels showed as a visible white rectangle around the circular frame.

**Fix:** Rebuilt the overlay at **JPG-space resolution** (1360x1353) using pixel colors directly from the **original Illustrator-rendered JPG**. The JPG has navy (5,32,75) at the corners — correct.

## Files Changed

| File | Change |
|------|--------|
| `src/pdf_compositor.py` | Rewritten to use frame overlay approach instead of SMask blend |
| `src/pdf_swap_compositor.py` | Added SMask-based art mask + proper RGB-to-CMYK conversion (fallback path) |
| `src/cover_compositor.py` | Updated `composite_single()` to prefer frame overlay compositor when template exists |
| `scripts/quality_review.py` | Updated `_rebuild_saved_composite_from_raw_art()` to use frame overlay compositor; skip Drive validation when no credentials |
| `config/frame_overlay_template.png` | New file — the frame overlay asset (1360x1353 RGBA PNG) |
| `.env` | Added OpenRouter API key, switched to inline worker mode |

## How to Regenerate the Frame Overlay

If the frame template ever changes or you need to regenerate:

1. Need source PDFs from at least 3 different books
2. Run the 3-book diff (compare Im0 CMYK data across books)
3. Build RGBA overlay from original JPG pixels + diff mask
4. Save to `config/frame_overlay_template.png`

The overlay only needs to be generated once — it works for all 2,500 books since they share the same frame.

## Verification

To verify the fix works:

```bash
.venv/bin/python3 -c "
from src.pdf_compositor import composite_cover_pdf
composite_cover_pdf(
    source_pdf_path='Input Covers/1. A Room with a View - E. M. Forster copy/A Room with a View - E. M. Forster.pdf',
    ai_art_path='tmp/test_ai_art.png',
    output_pdf_path='tmp/verify.pdf',
    output_jpg_path='tmp/verify.jpg',
    source_jpg_path='Input Covers/1. A Room with a View - E. M. Forster copy/A Room with a View - E. M. Forster.jpg',
)
print('Check tmp/verify.jpg')
"
```

Expected result: Gold frame intact, AI art fills the interior, no white background, no old illustration ghost, navy background clean.
