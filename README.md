# SubmissionOps

A working submission-intake pipeline for UK commercial property (property owners).
A broker's covering email and three attachments go in; eight structured fields come
out, each traceable to a document, a page and the exact text it was read from — with
the ones that can't be trusted flagged for a person.

**The demo fails visibly on two of the eight fields. That is deliberate.** A pipeline
that reports 100% on real submission documents is either lying or hasn't met a real
submission. What is being demonstrated is not accuracy; it is knowing what it got wrong.

---

## Run it

Requires Node 20+. Python 3.9+ only if you want to regenerate the sample documents.

```bash
npm install
npm start          # builds the UI, serves everything from http://127.0.0.1:4000
```

Open <http://127.0.0.1:4000> and press **Process submission**.

For development with hot reload, run two processes:

```bash
npm run dev:api    # API on :4000
npm run dev:ui     # Angular dev server on :4200, proxied to the API
```

### Tests

```bash
npm test           # 74 backend + 22 frontend
```

The backend tests run the real pipeline over the real documents — real `.eml` parsing,
real OCR of the real degraded scan, real spreadsheet arithmetic — and assert every value
against [`TRUTH.md`](TRUTH.md). Nothing is stubbed, so if a sample document changes and
quietly breaks extraction, the build fails rather than the prospect call.

### Look at the screen without running anything

- [`docs/review-screen.html`](docs/review-screen.html) — the amber flag: the £1,500 discrepancy, with the confidence arithmetic open
- [`docs/review-screen-missing-field.html`](docs/review-screen-missing-field.html) — the red exception: the blank box on the scanned form

Both are rendered from the real components and a real pipeline run. Regenerate with
`npm run snapshot`.

---

## Using a model

Extraction runs through a swappable provider. Two ship:

| Provider | What it is | When it is used |
|---|---|---|
| `ollama` | A local model server on `127.0.0.1:11434`. Nothing leaves the machine. | Whenever Ollama answers. |
| `pattern` | Deterministic label-anchored parsing over the same prepared text. | When no model server is reachable. |

```bash
ollama serve
ollama pull llama3.1:8b            # text documents
ollama pull qwen2.5vl:7b           # the scanned proposal form
npm run check:ollama               # confirms both, and tests a real schema call
npm start
```

`npm run check:ollama` answers the three questions that matter before a demo: is
the server there, are the models pulled, and does a schema-constrained call come
back as JSON. Run it rather than finding out mid-recording.

### When Ollama misbehaves

| Symptom | Cause | What happens |
|---|---|---|
| **404** from `/api/chat` | The configured model is not pulled | Named in the UI with the `ollama pull` command that fixes it; the run continues on the pattern extractor |
| **500** on a schema call | The server could not compile the JSON schema into a decoding grammar | Retried once without the schema constraint, transparently |
| **`unknown model architecture: 'mllama'`** | `llama3.2-vision` is retired — see below | The page image is dropped and the scan is read from its OCR transcription by the text model. The model stays in play; the cost is stated on screen. |
| Server not running | — | Falls back to the pattern extractor, says so on screen |
| Model returns prose | Older Ollama, or an unconstrained retry | JSON is recovered from the response; if it cannot be, that document falls back |

Nothing in that table stops the demo. Every degradation is shown in an amber
banner rather than swallowed, so a degraded run is never mistaken for a clean
one — and you can always force the deterministic path:

```bash
set LLM_PROVIDER=pattern && npm start     # Windows
LLM_PROVIDER=pattern npm start            # macOS / Linux
```

If only the vision model is the problem, keep the text model and turn vision off:

```bash
set USE_VISION=off && npm start           # Windows
USE_VISION=off npm start                  # macOS / Linux
```

The scan is then read from its OCR transcription. Handwriting is less reliable
that way, which is why the screen says so rather than quietly losing accuracy.

### Do not use `llama3.2-vision`

It pulls without complaint and then fails at load time with
`unknown model architecture: 'mllama'`. Ollama carried mllama on a private fork
and dropped it when the new engine landed in 0.30; llama.cpp never supported it
upstream. **Upgrading Ollama does not fix this and never will** — the model is
retired, not the server.

The default is `qwen2.5vl:7b`, which the current engine supports and which is
specifically strong on documents and charts. The app refuses to promise vision
when a retired model is configured, so it degrades before the run rather than
failing during it.

The extraction schemas are deliberately free of untyped properties and type
unions, because Ollama's schema-to-grammar converter rejects both with a 500. A
test enforces that (`backend/test/provider-failure.spec.ts`), so the constraint
cannot be reintroduced by accident.

The active provider is shown in the header, and the app says plainly when it has fallen
back. Override with `LLM_PROVIDER=ollama|pattern|auto`, `OLLAMA_MODEL`,
`OLLAMA_VISION_MODEL`, `OLLAMA_HOST`.

The provider seam exists because "can this run on our own hardware, or an EU endpoint?"
is a first-call question for a UK MGA, and the answer should be a config change rather
than a rewrite.

**The `pattern` provider is not a lookup table of the right answers.** It reads the same
prepared text a model would, including the OCR of the scanned form, and pulls values out
by anchoring on printed labels. When the OCR mangles the handwritten amendment on the
proposal form, it reports that region as unreadable — which is the correct answer, and is
exactly what happens in the shipped demo.

---

## What it does, step by step

```
        sample-submission/
                │
                ▼
   ┌────────────────────────┐
   │  1. INGEST             │  parse .eml, extract attachments, SHA-256 each
   ├────────────────────────┤
   │  2. CLASSIFY           │  → covering_email | proposal_form
   │                        │    | schedule_of_values | loss_run
   ├────────────────────────┤
   │  3. PREPARE            │  PDF → text + page images; scans → OCR for
   │                        │  provenance; XLSX → structured rows
   ├────────────────────────┤
   │  4. EXTRACT            │  per-field prompts; each value returns
   │                        │  {value, source_doc, page, verbatim quote}
   ├────────────────────────┤
   │  5. RECONCILE          │  cross-document checks, normalisation,
   │     no model           │  deterministic confidence scoring
   ├────────────────────────┤
   │  6. REVIEW QUEUE       │  Angular — the centrepiece
   ├────────────────────────┤
   │  7. EXPORT ──────────▶ │  8. AUDIT LOG (append-only)
   │     mock PAS endpoint  │
   └────────────────────────┘
```

**Step 5 is deliberately not a model.** Reconciliation and confidence have to be
explainable line by line, because the first technical question anyone asks is "how do you
know it's 92%?" — and "the model said so" loses the deal.

**The schedule of values never goes to a model either.** Counting 84 rows and summing
three columns is arithmetic on structured data. Asking a language model to do it would be
slower, less accurate, and impossible to defend to an underwriter.

---

## The eight fields, and how the demo ends

| Field | Value | Confidence | State |
|---|---|---|---|
| Insured name | Harborne Estates Ltd | 0.95 | ● auto-approved |
| Cover type | Commercial property owners | 0.95 | ● auto-approved |
| Inception date | 01/10/2026 | 0.95 | ● auto-approved |
| Location count | 84 | 0.96 | ● auto-approved |
| **Total sum insured** | **£42,608,500** | **0.92** | **▲ flagged — documents disagree** |
| Trade | Property owners - retail parade | 0.95 | ● auto-approved |
| Claims (5yr incurred) | 3 claims / £118,400 | 0.95 | ● auto-approved |
| **Previous insurer** | **NOT FOUND** | **—** | **✕ escalated — blank on the form** |

Six green, one amber, one red. That distribution is the story.

### The three planted inconsistencies

**1. The total sum insured is £1,500 out.** The proposal form declares £42,610,000; the
schedule totals £42,608,500. The schedule wins, because it is the itemised primary record
— and the difference is put in front of a person rather than resolved silently. This is
the kind of thing a human misses at 4pm on a Friday.

**2. Previous insurer is blank on the signed form.** The covering email says "currently
with Aviva", but a broker's covering note is prose, not a declaration. The pipeline does
not fill it in. It escalates the field and offers "Aviva" as a clearly-labelled
non-authoritative suggestion the reviewer can accept in one click.

**3. Claims are ambiguous between paid and incurred.** One claim is still open with a
£25,950 reserve, so paid (£92,450) and incurred (£118,400) differ. The pipeline uses
incurred and records `"basis": "incurred"` on the export, so it cannot be misread
downstream.

There is a fourth, quieter one: the location count on the form was amended by hand from
82 to 84, and OCR cannot read the handwriting. Rather than guess, the pipeline counts the
schedule rows and notes that the form's figure was hand-amended and unreadable.

---

## How confidence is computed

Base 1.00, minus named deductions. No model is consulted, and the review screen renders
the arithmetic line by line under "How was this confidence derived?".

| Rule | Δ | Applies when |
|---|---|---|
| R-01 | −0.15 | The value appears in only one of the documents expected to state it |
| R-02 | −0.25 | Two sources disagree and neither is the primary record |
| R-03 | −0.20 | Read from a scanned region with no independent confirmation |
| R-04 | −0.05 | Read from a scanned region, but another document confirms it |
| R-05 | −0.10 | Normalisation was needed and nothing confirms the result |
| R-06 | −1.00 | Absent from every authoritative source → **MISSING** |
| R-07 | −0.08 | A declared figure conflicts with the primary record → **DISCREPANCY** |
| R-08 | −0.05 | More than one reporting basis is available (paid vs incurred) |
| R-09 | −0.04 | An authoritative source carries an unreadable hand-amendment here |
| R-10 | 0 | A non-authoritative candidate exists; offered, never applied |

Thresholds: **≥ 0.95 auto-approve · 0.80–0.94 review · < 0.80 or missing escalate.**

R-07 is a smaller deduction than R-02 on purpose: the conflict is resolved by a stated
precedence rule (the itemised schedule beats a declared summary), not left open.

Which documents may decide a field, and which may only corroborate, is declared per field
in `backend/src/domain/fields.ts`. That single table is what stops the pipeline filling
"Previous insurer" from a sentence in an email.

---

## The review screen

Two panes. Click a field on the left; the right pane jumps to the source document and
highlights the exact region the value came from. It answers "how do I check it?" before
anyone has to ask.

- **Three states, distinguished by shape as well as colour** — green dot, amber triangle,
  red cross — because roughly one man in twelve cannot separate the first two by colour.
- **Highlights are colour-coded by role**: the source of the value, an independent
  confirmation, a conflicting figure, or a non-authoritative mention.
- **The blank field points at the empty box** on the scan, not at nothing.
- **Every field is editable**, and shows an "amended by reviewer" marker afterwards.
- **Export is blocked** until every amber and red item has been cleared by a person. Try
  it with the missing field outstanding and the button refuses with a plain-English reason.

Three renderings on the right, because the four documents are genuinely different things:
a page image with an overlay for the PDFs, the message body for the email, and the grid
for the spreadsheet — with the summed cells highlighted.

---

## Export and audit

Export POSTs to a local endpoint labelled `MOCK PAS ENDPOINT (demo)` in the UI. It is a
stand-in for a policy administration system; no real system is contacted, and the screen
says so.

```json
{
  "submission_ref": "SUB-2026-0818-001",
  "insured_name": "Harborne Estates Ltd",
  "cover_type": "Commercial property owners",
  "inception_date": "2026-10-01",
  "location_count": 84,
  "total_sum_insured_pence": 4260850000,
  "trade": "Property owners - retail parade",
  "claims_5yr": { "count": 3, "incurred_pence": 11840000, "basis": "incurred" },
  "previous_insurer": "Aviva",
  "exported_at": "2026-08-18T14:22:09Z",
  "exported_by": "d.reviewer",
  "review_summary": { "auto_approved": 6, "flagged": 1, "amended": 1, "escalated": 1 }
}
```

The audit log is append-only, one row per event: ingest with a SHA-256 per file,
classification with its confidence, every extracted value with its source and score,
every flag with the rule that raised it, every human amendment with old value, new value
and actor, and the export. It is also written to `audit.log.jsonl` in the submission's
working directory as it happens.

---

## The sample submission

Built first, before any code, because insurance people recognise realistic documents
instantly and recognise fake ones just as fast.

| File | What it is |
|---|---|
| `submission.eml` | Real RFC 5322 message with the three attachments embedded |
| `Proposal_form_signed.pdf` | Printed, signed, and scanned: greyscale, rotated ~0.6°, JPEG artefacts, platen dust, no text layer. Handwritten signature and a struck-through figure. |
| `SOV_2026_final_v3.xlsx` | 84 West Midlands locations. Merged title block in rows 1–3, real headers in row 4, ~30% of money cells stored as text, three blank postcodes, a stray half-finished `Sheet2`. |
| `loss run 21-25.pdf` | Carrier-format claims report, dense and unfriendly, tiny-print footer disclaimer. |

Regenerate them with `npm run docs` (needs `pip install -r tools/requirements.txt`).
Everything is seeded, so the output is byte-stable. If you change a document, update
[`TRUTH.md`](TRUTH.md) and the tests will tell you what you broke.

All names, addresses, company numbers and the insurer letterhead are fictional. The one
real carrier name that appears — as the incumbent on the loss run and in the broker's
covering note — is doing the job a real name does in a real submission.

---

## Honest limitations

- **The mock PAS endpoint is a mock.** There is no Acturis or Open GI integration and
  none is claimed.
- **It is tuned to four seeded documents.** The classifier and the label-anchored
  fallback would need work for another broker's formats. That work is what a paid
  discovery measures.
- **Confidence is a communication device, not a calibrated probability.** It is a
  transparent, auditable score that decides routing — nothing more, and the arithmetic
  is on screen.
- **OCR is used for provenance, not extraction.** It locates text on the scanned page so
  the highlight can be drawn. The value itself comes from the vision model when one is
  available.
- **No authentication, no multi-tenancy, no database.** One submission at a time, in
  memory, on purpose. A schema built now would be thrown away the moment a real
  prospect's format arrives.

---

## Layout

```
sample-submission/   the four documents, and the .eml that carries them
TRUTH.md             the accuracy baseline the tests assert against
tools/               Python generators for the sample documents
backend/             .NET-shaped pipeline in TypeScript: ingest → reconcile, plus the API
  src/domain/        field specs, normalisation, the confidence rule table
  src/llm/           provider seam: ollama, pattern, prompts
  src/pipeline/      the eight steps
  test/              74 tests over the real documents, including provider failure
frontend/            Angular review screen
  src/app/components/  field list, source pane, audit table
docs/                static snapshots of the review screen
```
