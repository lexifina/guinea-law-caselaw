# Guinea: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Guinea's case law, which global-law reads at `guinea/national/caselaw/`.

Decisions of the courts of Guinée and of the international courts that judge its cases, one file per decision and one commit per decision, in decision-date order, dated the day of decision:

| Folder | Contents | Source |
| --- | --- | --- |
| `cour-supreme/`, `cour-de-cassation/`, `cour-d-etat/`, `cour-d-appel-*/`, ... `<année>/` | Decisions of the courts of Guinée held by Juricaf | Juricaf (AHJUCAF), pseudonymised text |
| `ccja/<année>/` | OHADA Cour commune de justice et d'arbitrage judgments on appeals from courts of Guinée | Juricaf (AHJUCAF); earlier rows from the Hugging Face OHADA CCJA corpus |
| `cour-de-justice-cedeao/<année>/` | ECOWAS Court of Justice judgments in cases involving Guinée | courtecowas.org (judgment PDFs, text layer) |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family, sexual offences, health, asylum) are left out. Text as published: Juricaf's text is the pseudonymised version it publishes. 11 ECOWAS Court judgments the Court publishes only as scans without a text layer are read by OCR, and each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`); OCR text is checked (vocabulary of the Court's typed judgments, the judgment's own number, a date in the judgment's year) and held when it fails.

Currently: 204 decisions from 2002-11-19 to 2026-10-07, 95.3% of the 214 published by these sources (juricaf 128; ccja_found 50; ccja_read 1323; ccja_total 1323; ccja_scaled 50; ecowas_cases 16; legacy_not_elsewhere {'national': 1, 'ccja': 19}); 10 held back (family 4, minor 4, sexual offence 1, no text layer 1). By court: Cour suprême (Guinée) 118, Cour commune de justice et d'arbitrage (OHADA) 69, Cour de justice de la Communauté (CEDEAO) 14, Cour d'appel de Conakry (Guinée) 3.

Contains information from Juricaf (https://juricaf.org), made available by the AHJUCAF under the Open Database License (ODbL) 1.0; see LICENSE.
