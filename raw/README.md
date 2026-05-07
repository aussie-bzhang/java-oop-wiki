# raw/ — Original Teaching Materials

This folder holds the unprocessed source materials from which the `wiki/` content is compiled.

**Not published in this repository** (files are too large / contain institutional content).  
The materials that informed this wiki include:

---

## Source Materials Inventory

| Folder | Contents | KTRR Layer |
|---|---|---|
| `raw/ppt/` | Lecture slides (Lecture 8–23, OOP focus) | Raw |
| `raw/lab/` | Weekly lab exercise sheets + reference answers (Week 6–15) | Raw |
| `raw/tutorial/` | Tutorial question sheets + reference answers (Week 8–14) | Raw |
| `raw/assignments/` | Assignment task sheets (2022–2025) | Raw |
| `raw/marking/` | Multi-year marking records and grading comments | Raw → Rule |
| `raw/syllabus/` | Official course teaching outline | Raw |

---

## KTRR Processing Flow

```
raw/ppt/          ──distil──►  wiki/0N-topic/facts.md
raw/lab/          ──distil──►  wiki/0N-topic/facts.md  (examples section)
raw/marking/      ──synthesise►  common-mistakes/README.md
                               ontology/java-oop-concepts.yaml (mistakes index)
raw/assignments/  ──abstract──►  exercises/README.md
raw/syllabus/     ──structure──►  curriculum/syllabus.md
```

---

## How to Add New Raw Materials

1. Place files in the appropriate subfolder above
2. Extract atomic facts → add to `wiki/<topic>/facts.md`
3. Extract new error patterns → add to `common-mistakes/README.md` and update `ontology/java-oop-concepts.yaml` with a new mistake ID
4. Update `curriculum/syllabus.md` if the topic sequence changes
