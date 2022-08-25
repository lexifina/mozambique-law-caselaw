# Mozambique: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Mozambique's case law, which global-law reads at `mozambique/national/caselaw/`.

Decisions of the courts of Mozambique, one file per decision and one commit per decision, in decision-date order, dated the day of decision:

| Pasta | Conteúdo | Fonte |
| --- | --- | --- |
| `conselho-constitucional/<ano>/` | Acórdãos e deliberações do Conselho Constitucional | cconstitucional.org.mz (camada de texto do PDF) |
| `tribunal-administrativo/<ano>/` | Acórdãos do Tribunal Administrativo (Plenário, 1.ª, 2.ª e 3.ª Secções) | portallab.ta.gov.mz, jurisprudência (camada de texto do PDF) |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family, sexual offences, health, asylum) are left out. Text as published (PDF text layer; Juricaf's pseudonymised text for the CCJA).

Currently: 192 decisions from 2003-11-17 to 2022-08-25, 6.03% of 3,184 (conselho_constitucional 282; tribunal_administrativo 2902); 2,949 held back (no text layer 1,920, PDF missing on the site 1,027, no decision date 2). By court: Conselho Constitucional de Moçambique 192.

Not here yet: the Tribunal Supremo's acórdãos (ts.gov.mz is behind a bot wall, not used) and every decision published only as an image scan: almost all Tribunal Administrativo PDFs are scans without a text layer and wait for an OCR decision.
