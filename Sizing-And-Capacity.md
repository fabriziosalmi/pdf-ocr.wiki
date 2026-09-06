# Sizing and capacity

The numbers that matter and how they interact. All of these are environment variables, documented individually in the [configuration reference](https://fabriziosalmi.github.io/pdf-ocr/reference/configuration); this page is about choosing values.

## The one rule that determines everything

**A conversion occupies one gunicorn worker for its entire duration.**

So `WEB_CONCURRENCY` (default `2`) is not a throughput knob, it is the number of conversions that can run at the same time. With the default, two people converting means a third waits.

Threads do not help here: `WEB_THREADS` serves the web pages and the status polling, not the OCR, which is CPU-bound work inside the worker.

## Sizing by use

| Situation | `WEB_CONCURRENCY` | Notes |
| --- | --- | --- |
| One person, occasional use | `2` (default) | One conversion, one worker free for the UI |
| A small team, a few conversions a day | `4` | Assume they will occasionally collide |
| Shared instance, regular use | number of CPU cores | Beyond that, workers compete for the same cores and everything gets slower |

Each worker is a full Python process with its OCR engine loaded. EasyOCR and PaddleOCR carry considerably more per-process weight than Tesseract, so raising concurrency with a heavy engine multiplies memory rather than adding a little.

## What bounds memory

**`RENDER_BATCH_SIZE`** (default `4`) is the important one: pages are rendered in batches rather than all at once, so a 200-page PDF never sits in memory as 200 images. If a conversion dies on a large document, lower this before anything else.

The interaction to keep in mind: peak memory is roughly `WEB_CONCURRENCY` times the batch working set. Raising concurrency and keeping the batch size high multiplies both.

**Quality** multiplies it too. High quality renders at 600 DPI against 300, which is four times the pixels per page.

## What bounds input

| Variable | Default | Effect |
| --- | --- | --- |
| `MAX_UPLOAD_MB` | `64` | Larger uploads get a 413 |
| `MAX_PAGES` | `200` | A longer PDF is rejected before rendering, not part-way through |
| `WEB_TIMEOUT` | `120` | gunicorn request timeout. It has to cover **the upload**, not the conversion, which runs in the background |
| `STALE_TASK_TIMEOUT` | `1800` | A conversion with no progress for this long is reported as failed rather than left pending forever |

Raising `MAX_PAGES` without watching memory is how you turn a rejection into an out-of-memory kill. Raise it together with a lower `RENDER_BATCH_SIZE`.

`WEB_TIMEOUT` catches people out in the other direction: it looks like it should be large enough for a long OCR run, but conversions are already in the background. Size it for uploading a 64 MB file on your slowest client connection.

## Storage

Everything lives under `UPLOAD_FOLDER`, which is what you mount as a volume: uploads, results and task records.

The lifecycle, swept at most once an hour:

- **The uploaded PDF is deleted as soon as the conversion ends**, whether it succeeded, failed or was cancelled
- **Converted files** stay until downloaded and discarded, or until they are older than 24 hours
- **Task records**, and the file each points at, are dropped an hour after their last update

So steady-state disk use is roughly a day of converted output, not a day of PDFs plus output. The hourly sweep means a burst can exceed that briefly.

## When it is too slow

In order:

1. **Standard quality instead of High** if the document does not need it. The largest single lever
2. **Tesseract instead of a heavier engine**, when the document suits it
3. **More workers**, up to the number of cores, if the problem is people waiting rather than one conversion being slow
4. **Fewer pages per conversion**. There is no parallel page processing within a conversion, by design: concurrency comes from separate workers

One thing that will not help: threads. See the rule at the top.
