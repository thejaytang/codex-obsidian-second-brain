<p align="center"><img src="assets/cover.svg" alt="Give Codex a source-aware Obsidian vault for organizing notes and reusing them in projects." width="100%"></p>

<p align="center"><a href="README.md"><img src="assets/lang-en.svg" alt="Read in English" width="132" height="40"></a> <a href="README.zh-CN.md"><img src="assets/lang-zh.svg" alt="切换到简体中文" width="132" height="40"></a></p>

# Codex + Obsidian Second Brain

**Give Codex a source-aware Obsidian vault for organizing notes and reusing them in projects.**

[Project usage and maintenance](../README.md) · [Report an issue](https://github.com/thejaytang/codex-obsidian-second-brain/issues)

## 1. What you can do

- Start with standalone English or Chinese vault templates and fictional sample notes.
- Separate external sources, durable knowledge and your own writing with explicit editing rules.


### Follow the existing fictional notes

| Stage | Existing example | What to inspect |
|---|---|---|
| Preserve a source | [Source note](../en/20%20Sources/Example%20-%20Building%20A%20Personal%20Knowledge%20Flywheel.md) | Fictional-source label, useful claims and limits |
| Distill a concept | [Memory note](../en/30%20Memory/Second%20Brain%20As%20Active%20Context.md) | Reusable concept with a link back to the source |
| Apply it to a project | [Knowledge sprint](../en/10%20Projects/Example%20Knowledge%20Sprint/Example%20Knowledge%20Sprint%20Overview.md) | Related notes connected to a goal and actions |

## 2. Start here

Clone the repository, copy the language vault into a new directory, and open that directory in Obsidian. Use the same directory as the Codex workspace.

```bash
git clone https://github.com/thejaytang/codex-obsidian-second-brain.git
cp -R codex-obsidian-second-brain/en ./MySecondBrain
# Use zh-CN instead of en for the Chinese vault
```

## 3. Use cases

These are illustrative scenarios. Only explicitly linked execution artifacts represent checks performed for this update.

| Input or request | Expected result |
|---|---|
| An article excerpt | A source note with its link and bounded summary |
| Several related source notes | A reusable knowledge note linked back to its evidence |
| An active project | Relevant existing notes and a source-backed writing outline |

```mermaid
flowchart TD
  N0["Inbox capture"]
  N1["Preserved source notes"]
  N2["Reusable memory notes"]
  N3["Project and authored work"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

## 4. Requirements and current limits

Requires Obsidian and a Codex environment with authorized access to the copied folder. Instructions guide an agent; they do not run a background organizer or grant permission to delete or publish notes. The template contains fictional examples. Keep private vault content outside a public repository.

## 5. Documentation and sources

These links identify the implementation, operating instructions or related projects for a closer fit check.

- [Project guide](../README.md)
- [English sample vault](../en)
- [Chinese sample vault](../zh-CN)

## 6. License and maintenance

See the root [LICENSE](../LICENSE) for terms and attribution. Third-party materials retain their own terms.

This is the public introduction. Linked project documents remain authoritative for operation, constraints and maintenance. Presentation updated: 2026-09-22.

<!-- storage-location -->
---

Storage: materials for this project that are not code (data, documents, large files), if any, are kept in the owner's Google Drive at `归档/ai-lab/codex-obsidian-second-brain/`.
