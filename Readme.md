# ShelfSense 🛒

**Turn any retail shelf photo into a structured out-of-stock report — then query your whole store in plain English.**

Built entirely on [Perceptron's](https://perceptron.inc) **MK-1** vision-language model. One VLM replaces the per-SKU, custom-trained computer-vision models retailers traditionally need for shelf monitoring.

---

## 🎥 Demo

**▶️ Watch the walkthrough:** _[VIDEO LINK — paste here]_

**🔗 Try it live:** _[Gradio share link — paste here]_

![ShelfSense detecting shelf gaps](outputs/annotated_shelf_01.jpg)
*MK-1 detecting out-of-stock gaps — red = fully empty, orange = running low.*

---

## The problem

Retailers lose an estimated **$1T+ globally each year** to out-of-stock shelves nobody catches in time. Today the fix is manual: staff walk the aisles with a clipboard. ShelfSense automates the entire audit from a single photo — and lets a manager query the whole store in plain English.

## What it does

Point it at a shelf photo and MK-1:
- **Detects out-of-stock gaps** — bounding boxes on empty slots, color-coded by severity (fully empty vs. running low)
- **Flags misplaced products** — e.g. spotting cabbage and broccoli where they don't belong, and explaining *why*
- **Returns clean structured JSON** — straight from the model via constrained decoding, ready to feed an inventory system
- **Ranks the whole store** — batch-audit every shelf into a prioritized restock list

---

## Two modes, one engine

Both modes call the **same** `detect_shelf()` function — the detection engine is built once and reused. That reusability is the core design decision: one capability serves the ops team and the developer building on top.

### 🗂️ Mode 1 — Inventory Audit
Batch-process a folder of shelf photos into a ranked store report: total gaps, severity breakdown, and a restock-priority score (0–100) per shelf. Annotated before/after images saved for review.

### 🤖 Mode 2 — Perceptive Agent
The vision engine is exposed as **tools an LLM can call** — one for single-shelf analysis, one for a full-store batch scan. Ask a plain-English question — *"which shelf needs restocking most urgently?"* — and the agent decides which tool to call, runs MK-1, reasons over the structured results, and returns an action brief. **The language model never sees a pixel** — it only consumes the vision model's structured JSON. That's the perceptive-agent pattern: vision as a callable tool for reasoning.

---

## Who it's for

- **Retail operations teams** — replace manual shelf walk-throughs with automated, prioritized audits
- **Developers building retail AI** — a working reference for exposing MK-1 as a callable vision tool for agents

---

## How it works

```
shelf image ──▶ MK-1 detect()          ──▶ gaps + severity ──┐
shelf image ──▶ MK-1 (pydantic_format) ──▶ misplaced + notes ┤
                                                             ▼
                                          structured ShelfReport (JSON)
                                                             │
                          ┌──────────────────────────────────┤
                    Mode 1: batch ──▶ ranked restock report
                    Mode 2: LLM tool-call ──▶ plain-English answer
```

- **Structured output** comes directly from MK-1 via `pydantic_format` constrained decoding — not string-parsed after the fact. Downstream systems consume the JSON as-is.
- **Detection coordinates** are returned on a normalized 0–1000 grid and scaled to pixels for annotation.
- **A minimum-area filter** removes sub-threshold slivers (gaps between individual facings) so counts reflect true out-of-stock slots, not noise.
- **Severity tiers** and the **restock-priority score** are simple, tunable v1 heuristics — designed to be adjusted per retailer's standard.

---

## Run it yourself

### Prerequisites
- A Perceptron API key ([platform.perceptron.inc](https://platform.perceptron.inc))
- An OpenAI API key (for the Mode 2 agent)
- 15–20 shelf images in an `images/` folder

### Setup
```bash
pip install perceptron pillow gradio openai pandas python-dotenv
```

Create a `.env` file (keep it out of git):
```
PERCEPTRON_API_KEY=your-key
OPENAI_API_KEY=your-key
```

### Run
Open `ShelfSense.ipynb` and run top-to-bottom, or in Colab: upload the notebook, add shelf images to `images/`, add your keys, run all. The final cell launches the Gradio UI with a public share link.

---

## Tech stack

| Component | Tool |
|---|---|
| Vision / detection | Perceptron MK-1 |
| Structured output | `pydantic_format` constrained decoding |
| Agent orchestration | OpenAI function-calling (2 tools) |
| UI | Gradio |
| Batch reporting | pandas |

---

## What's next

- **Scheduled batch processing** — run store-wide audits on a recurring cadence (e.g. hourly or per shift) from uploaded shelf photos, keeping compute predictable and cost-efficient rather than streaming video continuously
- **Per-retailer custom standards** — teach ShelfSense a store's specific definition of "out-of-stock" from a few examples via in-context learning, no fine-tuning
- **Inventory / POS integration** — close the loop from detection to automated replenishment

---

*Built in ~2 days on the Perceptron API as a Developer Relations take-home. Code is clean, commented, and fully runnable.*