<div align="center">

# OpenCare-Consent (`OCC-SPEC-001`)

**Estándar Abierto para la Transparencia de Herramientas Clínicas y el Consentimiento Informado Modular**  
*Open Standard for Clinical Tool Transparency & Revocable Modular Informed Consent*

[![Spec](https://img.shields.io/badge/Spec-OCC--SPEC--001-0f766e?style=flat-square)](STANDARD.md)
[![Release](https://img.shields.io/badge/Release-v0.2.0--pragmatic-2563eb?style=flat-square)](https://github.com/Cortex-psylead/OpenCare-Consent/releases)
[![Format](https://img.shields.io/badge/Format-Paper%20%2B%20JSON%20Schema-475569?style=flat-square)](printable/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-1e293b?style=flat-square)](LICENSE)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0002--2763--5949-a6ce39?style=flat-square)](https://orcid.org/0009-0002-2763-5949)

</div>

---

## Descripción general / Overview

**[ES]** **OpenCare-Consent (`OCC-SPEC-001`)** es un estándar abierto, ligero e interdisciplinario diseñado para entornos clínicos y asistenciales reales —psicología, enfermería, fisioterapia, medicina y áreas afines— aplicable tanto **en papel (formatos imprimibles A4/Carta)** como **en flujos digitales o asistidos por IA**. Traduce principios éticos de autonomía, transparencia y cuidado frente a la sobrecarga en herramientas prácticas que no exigen adoptar software propietario.

**[EN]** **OpenCare-Consent (`OCC-SPEC-001`)** is a lightweight, discipline-agnostic open standard for clinical and healthcare settings—usable in **print (A4/Letter)** as well as **digital or AI-assisted workflows**—translating autonomy, bounded transparency, and prudence under cognitive or physical strain into practical clinical documentation.

---

## Principios fundamentales / Core Principles

- **Transparencia acotada (`Bounded Transparency`):** Declarar de forma comprensible qué herramienta apoya la atención (notas, registro, seguimiento o valoración), qué **no** hace (no diagnostica ni reemplaza el juicio clínico) y cómo se resguardan los datos.
- **Consentimiento desagregado (`Unbundled Consent`):** Separar la atención clínica de la autorización de herramientas digitales o de IA opcionales.
- **Alternativa manual sin penalización (`Manual Alternative`):** Garantizar que rechazar herramientas digitales conserve una atención digna, oportuna y sin desventajas.
- **Revocación directa (`Direct Revocability`):** Permitir retirar o pausar el consentimiento en cualquier momento de forma sencilla, sin afectar la continuidad clínica ni el registro asistencial exigido por norma.
- **Prudencia ante carga o vulnerabilidad (`Prudence Under Strain`):** Evitar solicitar nuevas autorizaciones digitales o ampliaciones de alcance cuando la persona atraviesa dolor agudo, fatiga, sedación, crisis emocional o sobrecarga cognitiva.

---

## Uso práctico

### 1. En papel (consulta, talleres o atención presencial)
1. **Divulgar herramientas:** Imprime [`printable/ES_ficha_transparencia_clinica.md`](printable/ES_ficha_transparencia_clinica.md) para presentar de manera transparente qué apoyos se emplean, sus límites clínicos y el manejo de datos.
2. **Registrar elección modular:** Entrega [`printable/ES_consentimiento_modular.md`](printable/ES_consentimiento_modular.md) (o [`printable/EN_modular_clinical_consent.md`](printable/EN_modular_clinical_consent.md) en inglés) para que el usuario o su representante marque punto por punto qué acepta, qué rechaza o si prefiere registro manual, dejando disponible la sección de revocación posterior.

### 2. En registros estructurados (JSON)
1. **Validar estructura:** Usa [`schemas/clinical-consent.schema.json`](schemas/clinical-consent.schema.json) para estructurar registros de consentimiento con estados explícitos (`ACTIVE`, `PAUSED`, `REVOKED`), independencia de proveedor y garantías obligatorias (`no_autonomous_diagnosis`, `manual_alternative_available`, `revocable_anytime`).
2. **Tomar referencia por disciplina:** Consulta los ejemplos listos en [`examples/`](examples/) para enfermería, fisioterapia y psicología.

---

## Estructura del repositorio

| Ruta | Descripción |
| :--- | :--- |
| [`STANDARD.md`](STANDARD.md) | Especificación normativa de `OCC-SPEC-001` (`v0.2.0-pragmatic`). |
| [`printable/`](printable/) | Hojas listas para imprimir en Carta/A4 en español e inglés (`ES_ficha_transparencia_clinica.md`, `ES_consentimiento_modular.md`, `EN_modular_clinical_consent.md`). |
| [`schemas/clinical-consent.schema.json`](schemas/clinical-consent.schema.json) | Esquema JSON mínimo y agnóstico para registros clínicos modulares. |
| [`examples/`](examples/) | Ejemplos prácticos por disciplina (`enfermeria_seguimiento.json`, `fisioterapia_valoracion.json`, `psicologia_consulta.json`). |
| [`CITATION.cff`](CITATION.cff) | Metadatos normalizados de citación vinculados a ORCID. |
| [`LICENSE`](LICENSE) | Licencia abierta GNU General Public License v3.0 (`GPL-3.0`). |

---

## Alcance honesto y ecosistema

- **No es un aval legal ni sello médico:** `OpenCare-Consent` es una herramienta de transparencia y documentación clínica. No sustituye los códigos de ética profesional (como la Ley 1090 de 2006 en Colombia), las normas de historia clínica ni la regulación vigente de protección de datos; la responsabilidad clínica y legal permanece siempre en el profesional y la entidad prestadora.
- **Autónomo con puentes opcionales:** Funciona por sí solo en papel o formularios simples, y dialoga de forma opcional con [`Cortex-Protocol`](https://github.com/Cortex-psylead/Cortex-Protocol) y entornos de inferencia local como [`neuro-synapse-core`](https://github.com/Cortex-psylead/neuro-synapse-core).

---

## Autoría y citación

Desarrollado por **Jhon Andry Marín Bravo** — Psicólogo Clínico, Diplomado en Neuropsicología (Cali, Colombia) · ORCID: [`0009-0002-2763-5949`](https://orcid.org/0009-0002-2763-5949).

    @software{marin_bravo_2026_opencare_consent,
      author       = {Marín Bravo, Jhon Andry},
      title        = {OpenCare-Consent: Modular Clinical Tool Transparency and Revocable Informed Consent},
      year         = {2026},
      version      = {0.2.0-pragmatic},
      url          = {[https://github.com/Cortex-psylead/OpenCare-Consent](https://github.com/Cortex-psylead/OpenCare-Consent)},
      license      = {GPL-3.0}
    }
