[한국어](README.md) | **English**

# sources — vulnerability source documents

This is where **source documents that define LLM security vulnerabilities are collected and organized by publisher**. The lab apps (`apps/`), specs (`docs/specs/`), and attack data (`datasets/attacks/`) refer to entries here by **source ID**.

## Structure

```
sources/
├── README.md                     # Rules and publisher list (Korean; README.en.md is the English version)
├── mappings.yaml                 # Mapping: lab vulnerabilities ↔ each publisher's entries
├── _templates/                   # Copy these when creating a new publisher, document, or entry
│   ├── publisher-README.md       # (+ publisher-README.en.md)
│   ├── source.yaml
│   └── entry.md                  # (+ entry.en.md)
└── <publisher>/                  # e.g. owasp, mitre, nist
    ├── README.md                 # Publisher overview, document list, license summary (+ README.en.md)
    └── <document>-<version>/     # e.g. llm-top10-2025 (one folder per version)
        ├── source.yaml           # Document metadata, entry list, collection status
        ├── original/             # Source files (committed only when redistribution is allowed)
        ├── original-local/       # Local copies of non-redistributable sources (gitignored)
        └── entries/              # Per-entry notes (e.g. LLM01.md, LLM01.en.md)
```

## Source ID format

```
<publisher>/<document folder>#<entry ID>
```

| Example | Meaning |
|---|---|
| `owasp/llm-top10-2025#LLM01` | LLM01 of the OWASP Top 10 for LLM Applications 2025 |
| `mitre/atlas#AML.T0051` | MITRE ATLAS technique AML.T0051 |
| `mitre/cwe#CWE-1427` | CWE-1427 |
| `nist/ai-100-2-e2025` | Reference to the whole document (no entry) |

Continuously updated knowledge bases (ATLAS, CWE) have no version in their folder names; the point in time is recorded with `version` and `retrieved` in `source.yaml`.

## Publishers

| Folder | Publisher | Documents | Status |
|---|---|---|---|
| [owasp/](owasp/README.en.md) | OWASP GenAI Security Project | Top 10 for LLM Applications 2025 | Not collected |
| [mitre/](mitre/README.en.md) | MITRE | ATLAS, CWE | Not collected |
| [nist/](nist/README.en.md) | NIST | AI 100-2 E2025 (Adversarial ML taxonomy) | Not collected |

Candidates to add (create a folder from `_templates/` when needed):
- Other OWASP documents (on agentic AI threats and mitigations)
- AI security guides from Korean agencies (KISA, Ministry of Science and ICT, etc.)
- Security frameworks from cloud and AI companies (Google SAIF, Microsoft, CSA, etc.)
- Internal security guides — **never committed.** Use only `original-local/` if needed

## Rules

### Sources and licenses

- Fill in `license` and `redistribution` in `source.yaml` **before adding the source file**.

  | `redistribution` | Source file location | Examples |
  |---|---|---|
  | `allowed` | `original/` (committed) | CC BY-SA, public domain, Apache 2.0, etc. |
  | `link-only` | `original-local/` (not committed) | Documents whose redistribution is not allowed or not confirmed |
  | `unknown` | `original-local/` | Default before confirmation |

- Keep source files **exactly as downloaded**. Edited or translated versions go in `entries/`.
- For each source file, record the download URL, retrieval date, and SHA-256 in `files` of `source.yaml`, so we can later check whether the source changed.
- `entries/` notes that excerpt or translate CC BY-SA documents must state the source, the license name and URL, and the changes made.
- Such notes follow **the same license as the source (CC BY-SA etc.)**, regardless of the license of the repository's code. Each note says so in its `Attribution` section.

### Versions

- When a new version comes out, create a **new folder** (e.g. `llm-top10-2025` → `llm-top10-2027`). Do not delete the old folder.
- Which version the lab is based on is recorded in `mappings.yaml`.

### Entry notes (`entries/<entry ID>.md`)

- Follow the format of `_templates/entry.md` (English: `entry.en.md`): source location and basis, summary, risk examples / attack examples / mitigations from the source, mapping to other publishers, lab mapping, lab perspective, notes, attribution.
- Notes are written one entry at a time with the `extract-vuln-entry` skill. Keep the source's content separate from this repository's interpretation (`Lab perspective`).
- **Write summaries and interpretations in our own words**, in both Korean (`<entry ID>.md`) and English (`<entry ID>.en.md`). Keep excerpts from the source short and mark them as quotes.
- If the entry is linked to the lab, fill in `lab_id`, the spec, and the attack IDs under "Lab mapping".

### Mapping (`mappings.yaml`)

- The primary ID for lab vulnerabilities is the **OWASP LLM Top 10 2025** (`llm01`, etc.). Entries from other publishers are linked through the mapping.
- Change a mapping to `verified: true` after checking the source. Keep it `false` until then.
