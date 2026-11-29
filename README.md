# DevPaths

Ten complete, project-first collections — nine technical paths and one pantry-first recipe book — delivered as browsable markdown.

| Folder | What it is |
| --- | --- |
| [`AI Developer/`](./AI%20Developer) | **AI Developer** — 4 weeks. From working software developer to shipping AI products. |
| [`Java Developer/`](./Java%20Developer) | **Java Developer** — 9 weeks. Language core, concurrency, toolchain, JVM, interview Q&A, and a Java programming round, up to Java 27. |
| [`Spring Boot Developer/`](./Spring%20Boot%20Developer) | **Java Spring Boot Developer** — 7 weeks. From modern Java to a containerised, secured, tested service, plus interview Q&A and a backend programming round. |
| [`Database & SQL/`](./Database%20%26%20SQL) | **Database & SQL** — 7 weeks. Correct queries, window functions, query plans, indexes, transactions, schema design, distributed data, and a SQL programming round. |
| [`Claude Certification/`](./Claude%20Certification) | **Claude Certification** — 6 weeks. Preparation for Anthropic's four Claude exams, built around the Developer track. |
| [`System Design/`](./System%20Design) | **System Design** — 6 weeks. From "it works" to "it survives 100x, a region failure, and a cost review". |
| [`Fine-Tuning/`](./Fine-Tuning) | **Fine-Tuning** — 3–4 weeks. Turn a downloaded model into your own: datasets, LoRA/QLoRA, first training run, honest evaluation, GGUF in LM Studio. |
| [`Train From Scratch/`](./Train%20From%20Scratch) | **Train From Scratch** — 3–4 weeks. Build a transformer with your own hands: tokenizer, attention, training loop, SFT. |
| [`RAG Engineering/`](./RAG%20Engineering) | **RAG Engineering** — 3–4 weeks. Make a model answer from your own documents, with citations, hybrid retrieval, and a measured eval suite. |
| [`Everyday Recipe Book/`](./Everyday%20Recipe%20Book) | **Everyday Recipe Book** — cook anytime. 37 collections and 200+ Indian and world dishes built from pantry staples, with substitutions, doneness cues and cook-alongs. |

211,000+ words across 105 modules, 584 runnable code blocks, and a **practical section in
every single module**: a hands-on lab, a set of debugging drills, a deliverable to push to
GitHub, and a self-check. The recipe book alone holds 37 collections with more than 200 dishes.

---

## Stack

| Layer | Technology |
| --- | --- |
| Content | Markdown files with YAML frontmatter (the source of truth) |
| Backend | Python 3.10+ · FastAPI · Uvicorn · PyYAML · markdown-it-py |
| Frontend | TypeScript · React 18 · Vite 5 · Tailwind CSS 3 · marked + DOMPurify |
| Data | None — all 105 modules ship in the repository |

The frontend prefers the live FastAPI API when it is running and falls back to a bundled
snapshot, so the site works even with no backend up. The snapshot is split in two —
`curriculum.json` (metadata, eager) and `modules.json` (module bodies, loaded on demand) —
so the initial bundle stays around 104 kB gzipped.

---

## Layout

```
AI Developer/              # markdown — AI Developer path
Java Developer/            # markdown — Java Developer path
Spring Boot Developer/     # markdown — Spring Boot path
Database & SQL/            # markdown — Database & SQL path
Claude Certification/      # markdown — Claude certification path
System Design/             # markdown — System Design path
Fine-Tuning/               # markdown — fine-tuning an existing model
RAG Engineering/           # markdown — RAG engineering
Train From Scratch/        # markdown — training a model from scratch
Everyday Recipe Book/      # markdown — Indian and world pantry recipes
api/
  main.py                     # FastAPI: parses the markdown, serves tracks/modules/search
  export_content.py           # regenerates the bundled JSON snapshots
  requirements.txt
src/
  content/curriculum.json     # generated manifest (metadata only)
  content/modules.json        # generated module bodies (lazy-loaded chunk)
  lib/                        # api client, markdown renderer, progress hook
  components/                 # sidebar, search palette, module card
  pages/                      # home, track overview, module reader
scripts/smoke.ts              # renders every module, fails on any pipeline error
```

---

## Getting started

```bash
bun install

# 1. Frontend (works standalone, using the bundled snapshot)
bun run dev

# 2. Optional: the content API, for live markdown reloading
python3 -m venv .venv && source .venv/bin/activate
pip install -r api/requirements.txt
uvicorn api.main:app --reload --port 8000     # Vite proxies /api to it
```

### Regenerating the content snapshots

After editing any markdown file:

```bash
source .venv/bin/activate && python api/export_content.py
```

### Checks

```bash
bun run typecheck        # tsc -b --noEmit
bun run build            # typecheck + production bundle into dist/
bun run smoke            # render every module through the markdown pipeline
```

---

## API

| Endpoint | Returns |
| --- | --- |
| `GET /api/health` | Liveness plus module counts |
| `GET /api/tracks` | All tracks with their full module outline |
| `GET /api/manifest` | Module metadata only, no body text |
| `GET /api/modules/{track}/{slug}` | One module: metadata, raw markdown, rendered HTML |
| `GET /api/search?q=…` | Ranked matches across titles, summaries, tags, headings |
| `GET /api/docs` | Interactive OpenAPI docs |

`track` is `ai`, `java`, `spring`, `database`, `claude`, `system`, `finetune`, `scratch`, `rag`, or `recipes`.

---

## Why the content lives in markdown

The files are the source of truth, not a rendering of some database. You can read the whole
AI path in a terminal, diff it in a pull request, fork it, or move it into your notes app —
and the site is a viewer for it. The JSON snapshots are generated output, regenerated with
one command.
