# Bitlatin

**Latin-based DSL for digitally enforceable legal agreements**

---

## Thesis

Latin is the only neutral language for global contract specification:

- **Dead** — no native speakers, no party has home advantage
- **Legal foundation** — root of common law, civil law, and international legal vocabulary
- **Structurally precise** — grammar encodes logical relationships explicitly (case endings eliminate ambiguity, subjunctive mood maps to obligation/permission, ablative absolutes scope conditions)
- **Computationally accessible** — 2026 AI handles fluency; humans verify in vernacular

The grammar *is* the AST. Conditional formatting of contracts becomes native to the syntax.

---

## Architecture

```
Bitlatin (contract logic) → NOSTR (execution/attestation) → Bitcoin (settlement)
```

- Contracts published as structured NOSTR notes
- Counterparties commit via npub co-signature
- State transitions tracked on relay
- Optional Bitcoin collateral via Script

Designed for integration with [Bitcredit Protocol](https://bit.cr) — Bitlatin specifies terms, Bitcredit mints credit instruments.

---

## Status

**Phase: Discovery**

Current work:
- Latin grammar analysis for contract primitives
- Prior art survey (Attempto, Catala, Marlowe, legal DSLs)
- NOSTR event structure research
- Internal use case validation

---

## Use Cases (Internal Validation)

| Flow | Contract Type |
|------|---------------|
| Forestry → Joinery | Timber sale (grade, volume, delivery, payment terms) |
| Land → Training | Facility hosting (access, liability, completion attestation) |
| Tech → Operations | SaaS licence (grant scope, restrictions, renewal) |

---

## Deliverables — Phase 1

- [ ] Latin grammar research report
- [ ] Prior art survey
- [ ] NOSTR integration specification
- [ ] Formal grammar (BNF)
- [ ] Clause primitive library
- [ ] Parser implementation
- [ ] Compiler (Latin → NOSTR event)
- [ ] CLI tool
- [ ] Internal contract tests

---

## Why Latin?

> "The question is not 'why Latin?' The question is 'what else could possibly work?'"

International commerce currently operates in English — a language native to <5% of the global population. Latin is the only honest alternative: foreign to everyone, foundation of legal tradition, structurally superior for formal specification.

Compute has removed the human fluency constraint. What remains is Latin's structural advantage.

---

## Related

- [Bitcredit Protocol](https://bit.cr) — Bitcoin credit money via electronic bills of exchange
- [NOSTR Protocol](https://nostr.com) — Decentralised relay network

---

*Citadel Sigma · MMXXVI*
