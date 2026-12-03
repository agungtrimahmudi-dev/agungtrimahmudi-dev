# Agung Tri Mahmudi

I build automation and AI systems that replace tedious manual work with something
faster and more reliable. What I care about is the measured result: a pipeline that
turned a two-hour monthly report into one minute is worth more than a demo that
looks clever.

Most of these repositories come out of real problems — a bot that has to survive a
work group's messy photo albums, a form that has to keep region codes intact through
a spreadsheet, a validator that has to fail before a forty-minute render instead of
after it. Each one documents the problem, the design decisions, and the limitations
I know about.

## Selected work

**Archiving and document flow**

- [wa-office-archive-bot](https://github.com/agungtrimahmudi-dev/wa-office-archive-bot) —
  WhatsApp photo-album receiver that files captioned media into Google Drive with
  md5 verification before and after upload. 182 tests. Batches advance
  independently, so one bad album cannot block the queue.
- [document-generator](https://github.com/agungtrimahmudi-dev/document-generator) —
  five deterministic stages turn a YAML profile and a curated corpus into a styled
  DOCX and PDF. The corpus is the only content source, so a gap is fillable rather
  than hallucinated. 16 tests.
- [whatsapp-queue-sender](https://github.com/agungtrimahmudi-dev/whatsapp-queue-sender) —
  reads a Supabase outbox and sends one message at a time, fixing the four ways the
  naive version broke: duplicated loops, phantom failures, invalid recipients, and
  unrecoverable failures.
- [Rekap-Data-Dokter](https://github.com/agungtrimahmudi-dev/Rekap-Data-Dokter) —
  merges three mismatched Excel sources into a monthly PDF report: two hours to
  one minute, 95% time saved.
- [Jurnal-Siaga](https://github.com/agungtrimahmudi-dev/Jurnal-Siaga) — replaces
  30+ manual dropdown entries with a single form: 30 minutes to 2 minutes.

**Forms that keep their data clean**

- [public-service-intake-form](https://github.com/agungtrimahmudi-dev/public-service-intake-form) —
  one rule source compiled to both browser and server, so conditional logic cannot
  drift. 88 checks.
- [service-request-form](https://github.com/agungtrimahmudi-dev/service-request-form) —
  region codes resolved server-side, numeric columns forced to text so leading
  zeros survive the spreadsheet.
- [area-listing-viewer](https://github.com/agungtrimahmudi-dev/area-listing-viewer) —
  read-only viewer that drops half-filled rows instead of showing them as data.

**AI and retrieval**

- [recipe-rag-assistant](https://github.com/agungtrimahmudi-dev/recipe-rag-assistant) —
  answers only from 1,000 indexed recipes, cites the source, and says so when the
  answer is not there.
- [novel-translation-platform](https://github.com/agungtrimahmudi-dev/novel-translation-platform) —
  quota-aware LLM translation pipeline with a QC gate.
- [chatbot-umkm-warung-sore](https://github.com/agungtrimahmudi-dev/chatbot-umkm-warung-sore) —
  Telegram ordering bot, published as a case study including the bugs I found.

**Data and visualization**

- [laporan-hp-mingguan](https://github.com/agungtrimahmudi-dev/laporan-hp-mingguan) —
  weekly consensus ranking of phones per price class from 238 sources, no LLM in
  the scoring path so every number traces back.
- [city-3d-visualization](https://github.com/agungtrimahmudi-dev/city-3d-visualization) —
  Blender scaffold with a one-command public geodata fetch and a fast missing-layer
  validator.

## Stack

Python, JavaScript, n8n, Docker, Google Apps Script and Workspace APIs (Sheets,
Drive, Docs, Slides, Gmail, Gemini), Telegram and WhatsApp APIs, MySQL, PHP,
Supabase, Blender.

## Contact

Portfolio: [agungtrimahmudi.site](https://agungtrimahmudi.site) ·
Email: agungtrimahmudi.it@gmail.com ·
LinkedIn: [agung-tri-mahmudi](https://linkedin.com/in/agung-tri-mahmudi)

Open to collaboration and opportunities in AI and workflow automation.
