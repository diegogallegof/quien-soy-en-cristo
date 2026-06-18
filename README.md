# ¿Quién soy en Cristo Jesús? — A Biblical Identity Knowledge Graph

*This is the English README. For the Spanish version, see [README.es.md](README.es.md) / Para la versión en español, ver [README.es.md](README.es.md).*

## What this is

This repository is an **Obsidian vault** — a personal knowledge-management ("second brain") system built around **100 statements of who a Christian believer is "in Christ,"** each one anchored to a specific New Testament passage. The list was transcribed from a printed handout dated **May 23, 2026**.

Every identity, every verse, and every book is its own atomic note, and all of them are cross-linked. Opening Obsidian's **graph view** turns the flat list into a visual map that reveals patterns: which books concentrate the most identity statements (Romans and 1 Corinthians are the biggest hubs), which single verses pack several identities into one declaration (Rom 8:17, 1 Cor 3:9, 1 Pet 2:9, Gal 2:20...), and so on.

## Repository / vault structure

```
.
├── 00 - Indice/        1 note   — Master Index (MOC) listing all 100 identities
├── 10 - Identidades/   100 notes — one per identity, numbered 001–100
├── 20 - Versiculos/    97 notes  — one per unique Bible passage
└── 30 - Libros/        20 notes  — one per New Testament book cited
```

All note titles, headings, and content are written in **Spanish** (the source material's language); this README simply documents the repository in English for wider accessibility.

## The data model (linking graph)

```
Identity ──cites──▶ Verse(s) ──belongs to──▶ Book
   │                                            │
   └───────────── back-link ───────────────────┘
                        │
                        ▼
              Index (Master MOC)
```

- Each **Identity** note links to one or more **Verse** notes. Sub-references with letters (e.g. Rom 1:7a / Rom 1:7b) share a single verse note (`Ro 1.7`), since they're the same passage.
- Each **Verse** note links back to every Identity it supports, plus its **Book**.
- Each **Book** note lists every verse and every identity that belongs to it.
- The **Index** is the single Map of Content (MOC) that lists all 100 identities, each with its verse reference(s), and also groups them by book.

## Note templates

### 1. Identity note — `10 - Identidades/NNN - Name.md`

```markdown
---
tags:
  - identidad
  - libro/2-corintios
numero: 1
---

# 1. Nueva Criatura

**Declaración:** En Cristo Jesús, yo soy **nueva criatura**.

## Referencias bíblicas

- [[2Co 5.17|2 Corintios 5:17]] — [[2 Corintios]]

## Notas personales

> _Escribe aquí tu reflexión sobre esta identidad._

---
Índice: [[¿Quién soy en Cristo Jesús?]]
```

### 2. Verse note — `20 - Versiculos/Bk C.V.md`

```markdown
---
tags:
  - versiculo
  - libro/romanos
---

# Romanos 8:17

**Libro:** [[Romanos]]

🔗 [Ver las 5 versiones en paralelo](https://www.biblegateway.com/passage/?search=Romanos+8%3A17&version=RVR1960;RVC;PDT;NVI;NBV)

## Texto

### Reina-Valera 1960 (RVR1960)
> _Pega aquí el texto._ — [Abrir en BibleGateway](...)

### Reina Valera Contemporánea (RVC)
> _Pega aquí el texto._ — [Abrir en BibleGateway](...)

### La Palabra de Dios para Todos (PDT)
> _Pega aquí el texto._ — [Abrir en BibleGateway](...)

### Nueva Versión Internacional (NVI)
> _Pega aquí el texto._ — [Abrir en BibleGateway](...)

### Nueva Biblia Viva (NBV)
> _Pega aquí el texto._ — [Abrir en BibleGateway](...)

## Identidades que declara este pasaje

- [[017 - Heredero de Dios|17. Heredero de Dios]]
- [[018 - Co-heredero con Cristo|18. Co-heredero con Cristo]]
```

### 3. Book note — `30 - Libros/Name.md`

```markdown
---
tags:
  - libro
---

# Romanos

Identidades en Cristo encontradas en **Romanos**: **25**

## Versículos
- [[Ro 1.17]]
- ... (one entry per unique verse in this book)

## Identidades
- [[007 - Amado de Dios|7. Amado de Dios]]
- ... (one entry per identity that cites this book)

---
Índice: [[¿Quién soy en Cristo Jesús?]]
```

### 4. Index / MOC — `00 - Indice/¿Quién soy en Cristo Jesús?.md`

Two views into the same 100 items:

- **By book** — all 20 books, ranked by how many identities they contain, each linking to its book note.
- **The 100 identities** — the full numbered list (1–100), each linking to its identity note and verse reference(s).

## Tags

In addition to wikilinks, every note carries one or more tags for Obsidian's tag pane and search:

| Tag | Applied to |
|---|---|
| `#identidad` | all 100 identity notes |
| `#versiculo` | all 97 verse notes |
| `#libro` | all 20 book notes |
| `#libro/<slug>` | every note, scoped to the book it belongs to |

Book slugs are lowercase, unaccented, hyphen-separated, e.g. `libro/romanos`, `libro/1-corintios`, `libro/galatas`, `libro/1-tesalonicenses`, `libro/2-corintios`.

## Statistics

**100 identities · 97 unique verses · 20 New Testament books.**

Identity count per book (some identities cite verses in more than one book — e.g. #66 "Salvo por gracia" spans Ephesians, Galatians and 2 Thessalonians — so the totals below add up to slightly more than 100):

| Book (vault name) | English name | Identities |
|---|---|---|
| Romanos | Romans | 25 |
| 1 Corintios | 1 Corinthians | 17 |
| 1 Pedro | 1 Peter | 12 |
| 2 Corintios | 2 Corinthians | 10 |
| Efesios | Ephesians | 10 |
| Gálatas | Galatians | 9 |
| Colosenses | Colossians | 4 |
| 1 Tesalonicenses | 1 Thessalonians | 3 |
| Filipenses | Philippians | 3 |
| Hebreos | Hebrews | 3 |
| Mateo | Matthew | 2 |
| Marcos | Mark | 1 |
| Lucas | Luke | 1 |
| Hechos | Acts | 1 |
| 2 Tesalonicenses | 2 Thessalonians | 1 |
| Juan | John | 1 |
| 2 Pedro | 2 Peter | 1 |
| 1 Juan | 1 John | 1 |
| Judas | Jude | 1 |
| Apocalipsis | Revelation | 1 |

## Getting started (Obsidian)

1. Clone (or copy) this repository.
2. In Obsidian: **Open folder as vault** → select this folder.
3. Open the **graph view** (`Ctrl/Cmd + G`). Suggested filters/colors, grouped by:
   - `path:"10 - Identidades"`
   - `path:"20 - Versiculos"`
   - `path:"30 - Libros"`

## Content status — what's filled in vs. what's a placeholder

This vault ships as a **complete scaffold**: every structural piece and cross-link is in place, but two categories of content are intentionally left as placeholders for the reader to complete personally:

- **Bible text** (`20 - Versiculos/*.md`) — each verse note has 5 empty sections, one per translation (RVR1960, RVC, PDT, NVI, NBV), each with a direct BibleGateway link and a `_Pega aquí el texto._` placeholder. The Scripture text itself is **not included**, because these translations are copyrighted — paste your own citation from the linked BibleGateway page (publishers permit personal citation of individual verses).
- **Personal reflection** (`10 - Identidades/*.md`) — every identity note ends with a `_Escribe aquí tu reflexión sobre esta identidad._` placeholder, meant for journaling your own reflection on that identity.

## Known transcription notes / possible errata

References were transcribed **exactly as printed** on the source handout. A few may not match the most commonly cited reference for that identity — worth double-checking if you're studying these passages:

- **#97 "Casa de Cristo. He 3:14"** — traditionally cited as **Hebrews 3:6** (Hebrews 3:14 is actually the reference for #98, "Participante de Cristo").
- **#87 "Nación santa. 1P 2:9a"** — the verse-letter sequencing for #85–88 suggests this should be **1 Peter 2:9c/d** (the handout repeats letter "a" for both #85 and #87).
- **#66 "Salvo por gracia"** lists **2 Thessalonians 2:3** among its references, which is not about salvation by grace; it may have been intended as **2 Timothy 1:9**.

Letter suffixes on a single verse (e.g. Rom 1:7a and Rom 1:7b) share one verse note, since they refer to the same passage.

## Technical notes

### macOS filename Unicode normalization (NFC vs. NFD)

If you clone this repo on macOS (APFS) and `git status` shows filenames with accents/ñ (e.g. `Más`, `Gálatas`, `Nación`, `Día`) as **untracked**, even though they're already committed and identical in content, run:

```bash
git config core.precomposeunicode true
```

**Why this happens:** APFS returns filenames from `readdir()` in NFD (decomposed accents — `a` + combining acute accent as two code points), while this repository's git index stores them in NFC (precomposed — `á` as one code point). Without `core.precomposeunicode`, git compares raw bytes and sees two different paths for the same file. This setting tells git to normalize filenames to NFC before comparing, matching the index, so `git status` comes up clean.

## Publishing to GitHub

From a terminal inside this folder:

```bash
git init                     # already done for this repo
git add .
git commit -m "..."
# With GitHub CLI (gh auth login first):
gh repo create quien-soy-en-cristo --public --source=. --push
# Or manually: create an empty repo on github.com, then:
# git remote add origin https://github.com/<your-user>/quien-soy-en-cristo.git
# git branch -M main && git push -u origin main
```

If you're using **Claude Code** locally, you can simply ask it to unzip this vault into `~/Documents`, open it as an Obsidian vault, and publish it as a repository on your GitHub — it will run the steps above (you handle GitHub authentication).

## License / copyright

No formal license is declared for the vault's structure and notes. Bible text linked via BibleGateway remains the copyright of its respective publisher (RVR1960, RVC, PDT, NVI, NBV) — only personal citation of individual verses is included/permitted, not bulk reproduction.
