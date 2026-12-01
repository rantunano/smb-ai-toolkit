# ⏱️ Automation Hours Calculator
*Calculadora de horas para automatizar*

Free, no sign-up calculator for small businesses. Add your repetitive processes and see how many hours and how much money they cost every month, and which one to automate first.

*Calculadora gratuita y sin registro: agrega tus procesos repetitivos y ve cuántas horas y cuánto dinero te cuestan al mes, y cuál conviene automatizar primero.*

**Live:** https://rantunano.github.io/smb-ai-toolkit/hours-calculator/

## What it does / Qué hace
- 📋 Up to as many processes as you need: times per week, minutes each, people involved, cost of one hour.
- 📊 Hours per month, cost per month and per year, sorted from highest to lowest.
- 💲 Potential yearly savings at the share of work you think automation could take (an estimate, not a promise).
- 🎯 Suggests where to start: the most expensive process that follows the same steps every time.
- ⬇️ CSV download, copy-able summary, print-friendly page.
- 🔒 100% in your browser. Data is saved only in your own browser (localStorage) and never sent anywhere.

## Method / Método
- Runs per month = times per week × 4.33 (52 weeks ÷ 12 months)
- Hours per month = runs × minutes × people ÷ 60
- Cost per month = hours × cost of one hour of that person's time

## Accessibility / Accesibilidad
Built to WCAG 2.2 AA: labeled fields grouped by process, 44 px touch targets, visible focus, results announced to screen readers, real data table with headers, light and dark mode, no dependencies.

## Sources / Fuentes
1. World Economic Forum, *The Future of Jobs Report 2025*, ch. 1 — 86% of companies expect AI and information processing to transform their business by 2030 (1,043 companies, 55 economies). https://www.weforum.org/publications/the-future-of-jobs-report-2025/1-drivers-of-labour-market-transformation
2. SAS, *AI for SMBs: Closing the Readiness-Reality Gap* (2026) — only 9% of SMBs have fully embedded AI (1,600 leaders). https://www.sas.com/en/offers/ai-readiness-report-for-small-and-midsize-businesses.html
3. Alegra, *Pulso Pymes LATAM 2026*, as reported by descubre.vc — 77.7% of Mexican SMBs prioritize automation; 55.5% have low automation; lack of technical knowledge is the main barrier. https://www.descubre.vc/noticia/alegra-el-77-7-de-las-pymes-en-m-xico-busca-automatizar-procesos-para-2026-2026-08-05
4. IMCO, *Reporte Futuro del Empleo 2025* — 82% of employers in Mexico aim to accelerate automation. https://imco.org.mx/reporte-futuro-del-empleo-2025/

## License
MIT — part of the [SMB AI Toolkit](https://github.com/rantunano/smb-ai-toolkit).
