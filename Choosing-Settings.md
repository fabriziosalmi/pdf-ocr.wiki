# Choosing settings

Four engines, two quality levels and four preprocessing controls. This page picks for you by document type, then explains the reasoning so you can override it.

## Start here

| Your document | Engine | Quality | Preprocessing |
| --- | --- | --- | --- |
| A clean scan of printed text | Tesseract | Standard | Grayscale, optionally Otsu |
| A faint or low-contrast scan | Tesseract | High | Grayscale plus contrast, then Otsu |
| A photo of a page, taken with a phone | EasyOCR | High | Grayscale only |
| Small print, dense text, footnotes | Tesseract | High | Grayscale, Otsu |
| Chinese, Japanese or Korean | PaddleOCR or EasyOCR | High | Grayscale only |
| Several languages in one document | Tesseract with a `+`-joined language set | Standard | Grayscale |
| A crooked scan | Fix it before uploading | | |

## Engines

**Tesseract** is the default and the only one whose Python dependency is installed by default. It is fast, light, and the strongest choice on clean printed text. It needs the `tesseract` binary present.

**EasyOCR** pulls in PyTorch, which is a large dependency. It earns its weight on photographed pages and awkward backgrounds, where Tesseract's assumptions about clean printed lines do not hold.

**PyOCR** is a thin wrapper over the Tesseract and Cuneiform binaries. Useful if you already have that toolchain and want its behaviour; not a different recognition engine in any meaningful sense.

**PaddleOCR** is heavy and pins the 2.x line. Its strength is CJK. One quirk to know: **it loads one language per reader**, so if you give it a `+`-joined set it uses the first entry and ignores the rest.

All four still need their engine present. Installing the Python package is not the same as installing the engine.

## Quality

Standard renders at 300 DPI, High at 600.

600 DPI is not automatically better: it quadruples the pixels, so it is slower and uses more memory, and on an already clean scan it changes nothing. It earns its cost on small print, faint text and dense pages.

If a conversion runs out of memory, dropping back to Standard is the first thing to try, followed by lowering `RENDER_BATCH_SIZE`.

## Preprocessing

Each control is opt-in and does one thing:

- **Grayscale**: almost always helps, costs nothing. A reasonable default
- **Sharpen**: helps slightly blurred scans, hurts already sharp ones by amplifying noise
- **Contrast slider**: for faint originals. Push it too far and thin strokes disappear
- **Otsu binarisation**: turns the page black and white at a computed threshold. Excellent on clean documents, **actively harmful on photographs**, where uneven lighting means one global threshold cannot fit the page

The pattern is: on documents that look like documents, binarise. On documents that look like photographs, do not.

## Languages

The form offers `eng`, `fra`, `deu`, `spa`, `ita`, `por`, `chi_sim`, `chi_tra`, `jpn`, `kor`, `rus`, `ara`, `hin`, plus one `+`-joined combination. The server accepts **any** `+`-joined set of Tesseract codes, so you are not limited to what the dropdown shows.

Two caveats:

- More languages is not free. Each one added widens the search and can make recognition worse on a document that is really monolingual. Add the second language when you actually have a second language
- EasyOCR and PaddleOCR receive these three-letter codes mapped to their own naming, and PaddleOCR uses only the first of a set

## When the output is still poor

In order, cheapest first:

1. **Look at the source PDF at full zoom.** If you cannot read a word, neither can the engine
2. **Raise quality to High.** The single most effective change on small or faint print
3. **Switch engine**, following the table above
4. **Turn on preprocessing one control at a time**, and re-run. Turning on all four at once means you learn nothing about which one helped
5. **Preprocess outside the app** for a crooked scan. Deskewing is deliberately not built in, and the README explains why: doing it properly needs OpenCV, roughly 60 MB added to an image that already carries Tesseract and a dozen language packs

## What the clean-up does

After recognition, a conservative pass strips control characters, rejoins words hyphenated across a line break, fixes punctuation spacing and collapses blank lines.

It **never rewrites a character the engine recognised**. There is no spellcheck and no language model second-guessing the output. That is a deliberate choice: a cleanup that "fixes" words invents text that was never on the page, which is worse than a visible OCR error in a document you are going to trust.
