# OpenCare-Consent (`OCC-SPEC-001`)

**Transparencia de Herramientas Clínicas y Consentimiento Informado Modular**  
*Modular Clinical Tool Transparency & Revocable Informed Consent*

**OpenCare-Consent** is a lightweight, open standard designed for general clinical care—usable by psychologists, nurses, physiotherapists, physicians, and allied health professionals—both **in print (paper)** and **in digital/AI-assisted workflows**.

## Core Focus
- **Transparent Tool Declaration:** Clearly state what digital or AI tools support care (notes, scoring/assessment support, scheduling, storage), what they do *not* do (no autonomous diagnosis or replacement of clinical judgment), and where data goes.
- **Unbundled, Revocable Consent:** Separate clinical care from optional digital/AI tools, guarantee a friction-free manual alternative, and allow single-step revocation without penalty.
- **Prudence Under Strain:** Avoid pushing new or expanded digital permissions when a patient or user experiences acute pain, fatigue, sedation, distress, or cognitive overload.

## Honest Scope & Boundaries
- **Not a legal certification or medical seal:** It does not replace professional ethics codes (such as Ley 1090 de 2006 in Colombia), health record laws, or data protection regulations. Responsibility for clinical judgment and legal compliance remains with the practitioner and care provider.
- **Standalone with optional bridges:** Works on paper or simple forms without requiring third-party software adoption, and can optionally connect with `Cortex-Protocol` or local inference setups such as `neuro-synapse-core`.

## How to Use / Uso práctico

- **On paper (in-person care or workshops):** Print the sheets in `printable/` (`ES_ficha_transparencia_clinica.md`, `ES_consentimiento_modular.md`, or `EN_modular_clinical_consent.md`) to disclose support tools and record modular choices, keeping a manual/non-digital path available without penalty.
- **Structured records (JSON):** Validate consent records against `schemas/clinical-consent.schema.json` using `examples/` (`enfermeria_seguimiento.json`, `fisioterapia_valoracion.json`, `psicologia_consulta.json`) to track states (`ACTIVE`, `PAUSED`, `REVOKED`) independently of any single app.
- **Clinical & legal note:** These templates and schemas support transparency and documentation; they do not replace professional judgment, ethics codes, or local health/data regulations.

## Repository Contents
- `STANDARD.md` — Normative specification (`OCC-SPEC-001`).
- `printable/` — Ready-to-print sheets in Spanish and English (A4/Letter friendly).
- `schemas/clinical-consent.schema.json` — Minimal JSON schema for structured records.
- `examples/` — Sample records for nursing (`enfermeria`), physiotherapy (`fisioterapia`), and psychology (`psicologia`).
