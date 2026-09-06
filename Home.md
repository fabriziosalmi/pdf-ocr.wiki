# pdf-ocr Wiki

Self-hosted Flask app that OCRs scanned PDFs into DOCX, TXT, Markdown or HTML, with a choice of four OCR engines.

The [documentation site](https://fabriziosalmi.github.io/pdf-ocr/) is the reference: installation, engines, configuration, endpoints, the pipeline, deployment, troubleshooting, security and privacy. This wiki does not repeat it. It answers the three questions the reference leaves to you.

## Pages

- **[Choosing settings](Choosing-Settings)**: which engine, which quality, which preprocessing, by the kind of document you are feeding it. The single most common question, and the one with no universal answer
- **[Sizing and capacity](Sizing-And-Capacity)**: how many people can share one instance, what bounds memory, and what to change when it is too slow
- **[Hosting it for other people](Hosting-For-A-Team)**: what "no authentication, by design" means in practice, and what the cleanup does and does not guarantee
- **[FAQ](FAQ)**: short answers, with links to where the long ones live

## Reference

[Quickstart](https://fabriziosalmi.github.io/pdf-ocr/guide/quickstart) · [Installation](https://fabriziosalmi.github.io/pdf-ocr/guide/installation) · [OCR engines](https://fabriziosalmi.github.io/pdf-ocr/guide/engines) · [Configuration](https://fabriziosalmi.github.io/pdf-ocr/reference/configuration) · [Endpoints](https://fabriziosalmi.github.io/pdf-ocr/reference/endpoints) · [Pipeline](https://fabriziosalmi.github.io/pdf-ocr/reference/pipeline) · [Deployment](https://fabriziosalmi.github.io/pdf-ocr/guide/deployment) · [Troubleshooting](https://fabriziosalmi.github.io/pdf-ocr/guide/troubleshooting) · [Security](https://github.com/fabriziosalmi/pdf-ocr/blob/main/SECURITY.md) · [Privacy](https://fabriziosalmi.github.io/pdf-ocr/privacy)

## The thing to understand first

**OCR output is limited by the scan, not by the software.** No engine, DPI or preprocessing option recovers what was not captured. When output is poor, the honest order of operations is: check the source, then raise the quality, then try another engine, and only then start turning on preprocessing.

The app is deliberate about this too. Its clean-up pass strips control characters, rejoins words hyphenated across a line break, fixes punctuation spacing and collapses blank lines, and **never rewrites a character the engine recognised**. Nothing here is guessing at what a word should have been.
