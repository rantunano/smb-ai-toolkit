# 🧹 AI-Ready Data Check
*¿Tus datos están listos para la IA?*

**Live:** https://rantunano.github.io/smb-ai-toolkit/data-ready-check/

> AI doesn't fix the mess. It automates it.
> *La IA no arregla el desorden: lo automatiza.*

A free, no-sign-up tool for small businesses. Scan a customer list, price list or inventory (CSV or pasted from a spreadsheet) **before** you connect any AI tool or agent to it.

*Herramienta gratuita para PyMEs: revisa tu lista de clientes, precios o inventario antes de conectarle una herramienta o agente de IA.*

## What it does / Qué hace

- 👯 **Exact duplicates.** Rows identical to an earlier row.
- 🕵️ **Probable duplicates.** Same email, same phone (last 10 digits), same RFC, or the same name written differently ("Ferretería El Clavo S.A. de C.V." = "Ferreteria el Clavo").
- 🕳️ **Empty fields.** % blank per column.
- 🔤 **Spelling variants.** "CDMX" vs "Cdmx", "Monterrey" vs "monterrey".
- ⚠️ **Bad formats.** Emails without a domain, phones without 10 digits (MX), RFCs with the wrong length, prices written as text, mixed price styles.
- ␣ **Extra spaces.** Invisible to people, but they split one customer into two for a machine.
- 📊 **Score out of 100.** Completeness 35 · duplicates 30 · consistency 20 · format 15. A practical heuristic, not a certification.
- ⬇️ **Exports.** A clean copy (trims spaces, removes exact duplicates, optional: unify spelling variants), an issue list (CSV), and a `DATA-MAP.md` with your source-of-truth map and one-week plan.

Probable duplicates are never deleted automatically: a person should decide which record to keep.

## Privacy / Privacidad

🔒 100% in your browser. The file is never uploaded or stored. Only the source-of-truth map and checklist are saved in your own browser (localStorage).

*Todo corre en tu navegador. El archivo no se sube ni se guarda.*

## Accessibility / Accesibilidad

Aims for WCAG 2.2 AA: keyboard operable, visible focus, labelled fields, live status messages, 44px targets, light and dark mode, works at 320px wide, printable.

## Why data first / Por qué primero los datos

- 🇲🇽 In Mexico, only 4% of organizations reach the top level of AI readiness (about 13% globally). Only 13% keep their data consistently prepared and clean; 38% have it centralized; 19% have it connected automatically to their ERP or CRM. — Cisco AI Readiness Index Mexico (with Select; 220 organizations), as reported by [DPL News](https://dplnews.com/ia-mexico-empresas-experimentan-no-siguiente-paso/), Oct 1 2026.
- 🌎 Globally, 64% of companies struggle to centralize their data. — [Cisco AI Readiness Index 2025](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2025/m10/cisco-ai-research-the-most-ai-ready-companies-outpace-peers-in-the-race-to-value.html) (8,000+ AI leaders, 30 markets).
- 🗑️ 63% of organizations don't have, or aren't sure they have, the right data practices for AI; Gartner predicted that through 2026, organizations will abandon 60% of AI projects unsupported by AI-ready data. — [Gartner, Feb 26 2025](https://www.gartner.com/en/newsroom/press-releases/2025-02-26-lack-of-ai-ready-data-puts-ai-projects-at-risk) (1,203 data management leaders, July 2024).

## Contributing / Contribuir

Ideas welcome in [Discussions](https://github.com/rantunano/smb-ai-toolkit/discussions). Good first issue: add the tax-ID or phone format for your country.

Related: [AI Readiness Check](../ai-readiness-check/) · [Automation Hours Calculator](../hours-calculator/)

MIT License · Made by Rodrigo Torres
