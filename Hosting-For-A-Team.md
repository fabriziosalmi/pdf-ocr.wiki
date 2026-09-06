# Hosting it for other people

Running this for yourself and running it for a team are different exercises, mostly because of one deliberate design decision.

## There is no authentication, and that is on purpose

The README puts it in the "decided against" list rather than the "not built yet" list: authentication and rate limiting are **deliberately absent rather than half-built**.

The consequence is simple. **Anyone who can reach the URL can upload a document and consume a worker.** There is no login, no quota, no per-user limit.

So the deployment boundary is the network, and it is not optional:

- A private network, a VPN or a tailnet, or
- An authenticating reverse proxy in front, which is where you also add rate limiting

Never expose it directly to the internet. It is an unauthenticated endpoint that runs CPU-heavy work on request, which is a denial-of-service target even before you consider what people would upload to it.

## What session scoping does and does not give you

Conversions are **scoped to the browser session that started them**. A task id on its own returns 404 from the status, cancel, success and download routes.

That means colleagues sharing an instance do not see each other's conversions, and a leaked task id is not a download link.

It is **not** access control. It stops accidental cross-visibility between browsers; it does not stop anyone who reaches the app from using it. Session scoping and authentication solve different problems, and only one of them is present.

## What the cleanup guarantees

Worth being precise, because people host this for documents they care about:

- **The uploaded PDF is deleted as soon as the conversion ends.** Success, failure or cancellation, all three
- **Converted output** survives until it is downloaded and discarded, or until it is more than 24 hours old
- **Task records** are dropped an hour after their last update, along with the file each points at
- The sweep runs **at most once an hour**, so "24 hours" is a floor, not a promise of prompt deletion

Cancelling from the progress page stops at the next page boundary and leaves nothing behind: no output file, no uploaded PDF. Simply navigating away does **not** cancel: the conversion continues in the background and its output goes through the normal lifecycle.

If your retention requirement is stricter than a day, the answer is a volume you control plus your own sweep, not a setting.

## Logs

Logs contain filenames, the options chosen and errors. They go to stdout by default, and to a file only if you set `LOG_FILE`.

Filenames are often the sensitive part of a document workflow. If you ship logs to a central collector, that is where the document names end up.

## The outbound connection to know about

The application sends nothing anywhere: no telemetry, no analytics, no update check, and the web page loads no third-party assets.

The exception is **language model downloads**. EasyOCR and PaddleOCR fetch models from their own project infrastructure on first use. That is a download, not an upload, and your documents are never involved, but it is an outbound connection to a third party. Tesseract, the default, does not do this: its language packs come from your system package manager.

On an air-gapped deployment, that makes Tesseract the engine that works and the other two the ones that need their models staged in advance.

## A sensible deployment shape

1. Container, with the volume mounted at `UPLOAD_FOLDER`
2. `SECRET_KEY` set to a real random value. The app refuses to start without one
3. `SESSION_COOKIE_SECURE=true` **when serving over HTTPS**, and not before: setting it on plain HTTP makes the browser discard the cookie, which breaks session scoping
4. An authenticating proxy in front, terminating TLS
5. `WEB_CONCURRENCY` sized as in [Sizing and capacity](Sizing-And-Capacity)
6. `/healthz` wired to your orchestrator, and `/system-check` when you want to know whether the dependencies are actually present

The image runs as an unprivileged user. The read-only root filesystem and dropped capabilities come from **how you run it**: `docker-compose.yml` sets them, and the deployment command in the README passes the equivalent flags. Rolling your own `docker run` without them silently gives up that hardening.
