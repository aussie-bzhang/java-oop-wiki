# Java OOP Programming — LLM Wiki

A structured knowledge base for Object-Oriented Programming in Java, built from real teaching materials including multi-year assignment marking data, weekly lab exercises, and lecture content.

**Focus**: OOP concepts from Week 5 onwards — classes, objects, inheritance, polymorphism, exception handling, abstract classes, interfaces, GUI basics, and event-driven programming.

---

## Repository Structure

```
java-oop-wiki/
├── README.md                    This file
├── NAVIGATOR.md                 LLM routing guide
│
├── raw/                         Original source materials (not published)
│   └── README.md                Explains what raw materials exist and KTRR flow
│
├── wiki/                        Compiled knowledge — distilled from raw sources
│   ├── 01-objects-classes/      facts.md + pitfalls.md
│   ├── 02-thinking-in-objects/  facts.md + pitfalls.md
│   ├── 03-inheritance-polymorphism/ facts.md + pitfalls.md
│   ├── 04-exception-handling/   facts.md + pitfalls.md
│   ├── 05-abstract-interfaces/  facts.md + pitfalls.md
│   ├── 06-gui-basics/           facts.md + pitfalls.md
│   └── 07-event-driven/         facts.md + pitfalls.md
│
├── ontology/
│   └── java-oop-concepts.yaml   Concept graph: IDs, relationships, mistake cross-refs
│
├── curriculum/
│   └── syllabus.md              Week-by-week topic sequence and rubric overview
│
├── common-mistakes/
│   └── README.md                Synthesised from 4 years of assignment marking
│
├── exercises/
│   └── README.md                Assignment design patterns and rubric reference
│
├── labs/
│   └── README.md                Lab topic mapping (Week 6–15)
│
└── examples/
    └── library-management-skeleton.md   Annotated structural example
```

---

## KTRR Layer Alignment

This wiki is structured according to the Knowledge Triage and Representation Routing (KTRR) framework:

| Layer | Location | Description |
|---|---|---|
| **Raw** | `raw/` | Original PPT slides, lab sheets, assignments, marking records |
| **Wiki** | `wiki/*/facts.md` | Distilled, atomic knowledge — the compiled layer |
| **Rule** | `common-mistakes/`, `exercises/` | Assessment-derived rules and patterns |

The `wiki/` folder is the core deliverable: human-readable, LLM-consumable, GitHub-renderable Markdown.

---

## Who This Is For

- **Students** learning Java OOP: clear explanations + common pitfall warnings
- **LLM assistants**: structured context for tutoring and code review
- **Instructors**: reusable, maintainable knowledge base linked to teaching practice

---

## Design Rationale

**Why Markdown + YAML, not Prolog?**  
This wiki targets GitHub publication and LLM retrieval. Markdown + YAML gives zero deployment overhead, direct GitHub rendering, and minimal token cost — while the `ontology/java-oop-concepts.yaml` provides the concept graph that a Prolog system would encode.

**Why separate `facts.md` and `pitfalls.md`?**  
Facts are positive knowledge (what to do). Pitfalls are error patterns (what students actually do wrong). Keeping them separate makes it easy for an LLM to route "how do I..." queries to `facts.md` and "why doesn't my code work" queries to `pitfalls.md`.

**Why `common-mistakes/` in addition to per-topic `pitfalls.md`?**  
Some errors (missing comments, no input validation, exceptions defined but never thrown) cross all topics and appear every year. They deserve a dedicated file at the top level rather than being buried under one topic.

---

## Contributing

1. Add content to `wiki/<topic>/facts.md` or `pitfalls.md`
2. New mistakes → update `common-mistakes/README.md` + add a mistake ID in `ontology/java-oop-concepts.yaml`
3. Keep all content anonymous — describe patterns, not individuals
4. New topics → create `wiki/08-newTopic/` with `facts.md` and update `NAVIGATOR.md`

---

## Course Context

Based on the Java Programming course at NingboTech University (ZJUT), International Class.  
Textbooks: *Introduction to Java Programming* (Y. Daniel Liang); *Java Software Solutions* (Lewis & Loftus, 8th ed.)

---

## 🔮 Two Ways to Explore

### 1. Obsidian (Local Graph Navigation)

```bash
git clone https://github.com/YOUR_USERNAME/java-oop-wiki.git
# Open Obsidian → Open folder as vault → select java-oop-wiki/
```

The `.obsidian/` folder is pre-configured with:
- Graph view with colour-coded topic clusters
- `[[wikilink]]` cross-references between concepts
- Recommended layout: file explorer + graph + editor

### 2. GitHub Pages (Browser, Zero Install)

**Live demo**: `https://YOUR_USERNAME.github.io/java-oop-wiki`

An interactive concept graph showing all 7 OOP topics, their relationships, and student pitfall patterns — no installation required.

To enable: go to your repo → Settings → Pages → Source: **GitHub Actions**.  
The workflow in `.github/workflows/deploy-pages.yml` deploys automatically on every push to `main`.
