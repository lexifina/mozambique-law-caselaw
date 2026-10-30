# Mozambique: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Mozambique's case law, which global-law reads at `mozambique/national/caselaw/`.

Decisions of the courts of Mozambique, one file per decision and one commit per decision, in decision-date order, dated the day of decision:

| Pasta | Conteúdo | Fonte |
| --- | --- | --- |
| `conselho-constitucional/<ano>/` | Acórdãos e deliberações do Conselho Constitucional | cconstitucional.org.mz (camada de texto do PDF) |
| `tribunal-administrativo/<ano>/` | Acórdãos do Tribunal Administrativo (Plenário, 1.ª, 2.ª e 3.ª Secções) | portallab.ta.gov.mz, jurisprudência (camada de texto do PDF) |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family, sexual offences, health, asylum) are left out. Text as published (PDF text layer; Juricaf's pseudonymised text for the CCJA). 470 decisions published only as scans without a text layer are read by OCR, and each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`); OCR text is checked (vocabulary of the courts' typed decisions, the decision's own number, a date that fits its year) and held when it fails.

Currently: 662 decisions from 1999-10-27 to 2026-10-30, 20.79% of 3,184 (conselho_constitucional 282; tribunal_administrativo 2902); 2,470 held back (no text layer 1,409, PDF missing on the site 1,021, minor 17, no decision date 12, health 10, sexual offence 1). By court: Tribunal Administrativo de Moçambique 392, Conselho Constitucional de Moçambique 270.

Not here yet: the Tribunal Supremo's acórdãos (ts.gov.mz is behind a bot wall, not used) and the decisions published only as image scans whose OCR text has not yet been read or has not passed its checks: almost all Tribunal Administrativo PDFs are scans without a text layer.
