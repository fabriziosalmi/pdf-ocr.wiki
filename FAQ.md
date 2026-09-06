# FAQ

### Which engine should I use?

Tesseract unless you have a reason. It is the default, the lightest, and the only one whose Python dependency is installed by default. The reasons to switch are photographed pages (EasyOCR) and CJK text (PaddleOCR or EasyOCR). See [Choosing settings](Choosing-Settings).

### I installed the Python package and the engine still does not work

Installing the Python dependency is not installing the engine. Tesseract and PyOCR need the `tesseract` binary on `PATH`, and PDF rendering needs Poppler (`pdftoppm`). Check with `tesseract --version` and `pdftoppm -v`, and use `/system-check` to see what the app itself can find.

### Does it preserve the layout of my document?

No. Output is plain paragraphs, not a reproduction of the source layout, and there is no heading or structure detection. Both are in the "not built yet" list rather than "decided against", so the answer may change.

### Can it deskew a crooked scan?

No, and it is not planned. That is an explicit decision: doing it properly needs OpenCV, roughly 60 MB on an image that already carries Tesseract with a dozen language packs. Straighten the scan before uploading.

### Can I convert several PDFs at once?

Not through the UI: one uploaded PDF per conversion. Concurrent conversions are handled by separate gunicorn workers, so several people can convert at the same time, but there is no batch or folder mode.

### Why is my conversion so slow?

One page at a time within a conversion, by design. High quality renders at 600 DPI, four times the pixels of Standard. The heavier engines cost more per page. See [Sizing and capacity](Sizing-And-Capacity).

### The app started converting and I closed the tab. Did it stop?

No. Navigating away does not cancel: the conversion continues in the background. Cancelling is an explicit action on the progress page, and it stops at the next page boundary leaving nothing behind.

### Where do my files go, and for how long?

Under `UPLOAD_FOLDER`, on your disk. The uploaded PDF is deleted as soon as the conversion ends. The converted file survives until you download and discard it, or until it is more than 24 hours old. Task records are dropped an hour after their last update. The sweep runs at most once an hour. Details in [Hosting for a team](Hosting-For-A-Team).

### Does it send my documents anywhere?

No. No telemetry, no analytics, no update check, and the page loads no third-party assets. The one outbound connection to know about is EasyOCR and PaddleOCR downloading their language models on first use, which is a download of model data and never involves your documents. Tesseract does not do this.

### Can I put it on the internet?

Not directly. There is no authentication and no rate limiting, deliberately. Put it on a private network or behind an authenticating proxy.

### Why does it refuse to start?

Most often `SECRET_KEY` is not set: it signs the session cookie and the app will not start without it. Generate one with `python -c 'import secrets; print(secrets.token_hex(32))'`. For local work, `FLASK_ENV=development` runs without it, and enables the Werkzeug debugger, which is why it belongs on a laptop and nowhere else.

### My session keeps getting lost

Check `SESSION_COOKIE_SECURE`. Set to `true` while serving plain HTTP, the browser discards the cookie, and with it the list of conversions that session started. It should be `true` only when you actually serve HTTPS.

### A large PDF is rejected

`MAX_PAGES` defaults to 200 and `MAX_UPLOAD_MB` to 64. Both are configurable, but raise `MAX_PAGES` together with a lower `RENDER_BATCH_SIZE`, or you trade a clean rejection for an out-of-memory kill.

### Is the OCR text cleaned up?

Conservatively: control characters stripped, words rejoined across hyphenated line breaks, punctuation spacing fixed, blank lines collapsed. It never rewrites a character the engine recognised. There is no spellcheck, which is the right call for documents you intend to trust.
