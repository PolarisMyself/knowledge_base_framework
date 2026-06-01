**English** | [中文](./README.zh.md)

---

# Personal Knowledge Base Skeleton

An LLM-assisted Obsidian knowledge base. The core philosophy: transform source materials into structured, navigable, evidence-aware knowledge, optimized for human reading, comparison, and learning.

## Design Principles

- **Human-AI collaboration**: LLM Agent handles knowledge organization and structure maintenance; humans make decisions and confirmations
- **Source traceability**: Every piece of knowledge traces back to its original source, preserving the evidence chain
- **Structured layering**: Abstract concepts separated from concrete entities; relationships stored independently; theme pages handle navigation
- **Atomic concept pages**: Concept pages contain only definitions and taxonomic relationships; complex organization lives in theme pages
- **Chinese-first**: Filenames, titles, and body text default to Chinese; proper nouns may remain in original language

## Directory Structure

```
knowledge_base/
├── AGENTS.md                  # Agent behavior spec & rule navigation entry
├── .claude/                   # Claude Code configuration
├── .agents/                   # Agent management rules (persona, user prefs, tool strategies)
│
├── raw/                       # Raw material ingestion queue (articles, papers, notes, etc.)
│   ├── assets/                #   Attachments for raw sources (images, etc.)
│   └── archived/             #   Archive of fully ingested sources
│
└── wiki/                      # Persistent knowledge layer
    ├── index.md               #   Main navigation skeleton
    ├── log.md                 #   Operation log
    ├── concepts/              #   Abstract concepts, mechanisms, theories, methods
    ├── entities/              #   Concrete objects (tools, papers, people, projects, etc.)
    ├── relations/             #   Evidence-backed relationships between concepts/entities
    ├── sources/               #   Source summaries and impact records
    ├── themes/                #   Theme pages, learning paths, comparison tables
    └── assets/                #   Attachments referenced by wiki pages
```

## Knowledge Workflow

```
Source Material ──→ Ingestion Confirmation ──→ Structured Knowledge ──→ Archive
    (raw/)           (candidate lists)              (wiki/)           (raw/archived/)
```

1. Place articles, papers, notes, etc. into `raw/`
2. Agent reads sources and compiles candidate concepts, entities, and relationships
3. After user confirmation, Agent creates or updates structured pages under `wiki/`
4. Record source contributions and wiki changes in `wiki/sources/`
5. Update `wiki/index.md` and `wiki/log.md`
6. Archive processed sources to `raw/archived/`

## Page Types

| Type | Directory | Purpose |
|------|-----------|---------|
| Concept | `wiki/concepts/` | Abstract definitions, hypernym/hyponym relationships, boundaries |
| Entity | `wiki/entities/` | Concrete object attributes, related concepts |
| Relation | `wiki/relations/` | Connection explanations, evidence, scope, and limitations |
| Source | `wiki/sources/` | Source contributions summarized by topic |
| Theme | `wiki/themes/` | Concept organization, learning paths, cross-topic links |

## Usage

### Prerequisites

- [Obsidian](https://obsidian.md/) — used as the reading and editing frontend for the knowledge base
- Claude Code (optional) — for Agent-assisted knowledge management

### Quick Start

1. Clone this repository
2. Open the repo root as an Obsidian vault
3. Place source materials to be processed into the `raw/` directory
4. When using Claude Code, the Agent follows the rules in `AGENTS.md`

### Manual Use

You can also maintain the knowledge base manually without an LLM Agent:

- Write concept definitions in `wiki/concepts/`
- Document concrete objects in `wiki/entities/`
- Establish relationships between concepts in `wiki/relations/`
- Organize learning paths in `wiki/themes/`
- Use Obsidian wikilinks `[[]]` to connect related pages

## License

MIT
