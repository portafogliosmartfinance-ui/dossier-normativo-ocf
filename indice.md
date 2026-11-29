# Indice — Normativa OCF

Copia di consultazione dei documenti normativi ufficiali monitorati dalla routine
settimanale di controllo. Ogni PDF in `documenti/` è identico all'originale scaricato
dalla fonte ufficiale (nessuna rielaborazione del testo).

**Ultimo controllo:** 29 novembre 2026
**Esito:** 🆕 **nessuna modifica ai documenti già tracciati**, ma **aggiunta 1 nuova fonte**; **mail inviata** (nuova fonte). **Tutti i 20 documenti già tracciati** sono stati ri-scaricati dalle fonti ufficiali e confrontati via hash SHA-256: **tutti invariati** rispetto all'esecuzione precedente del 01/11/2026 (TUF D.Lgs. 58/1998 incluso, hash `92eb9344…`, edizione «Settembre 2026», 500 pagine, 56,9 MB; Codice di condotta OCF all'edizione del 17/09/2026). Il **GDPR consolidato su EUR-Lex** (voce 16), irraggiungibile nelle ultime quattro esecuzioni, questa settimana è tornato **raggiungibile** (HTTP 200) con hash **identico** (`ac72be7c…`): confermato invariato, `last_checked` riportato al 29/11/2026.

**🆕 Nuova fonte aggiunta (voce 21):** sulla pagina indice dei regolamenti OCF è comparso un nuovo documento non ancora monitorato — **«Delibera n. 966 — Criteri generali per la partecipazione al procedimento amministrativo, per l'esercizio dei poteri cautelari di cui all'art. 7‑septies del TUF e modalità per lo svolgimento degli adempimenti di natura istruttoria»** (adottata dal Comitato di Vigilanza OCF in attuazione degli artt. 14 e 15 del RIO; file pubblicato/caricato ~12/11/2026, 7 pagine, hash `97411ca8…`). È **pertinente** per un consulente finanziario autonomo iscritto all'Albo perché disciplina la sua partecipazione al procedimento amministrativo di vigilanza/sanzionatorio, i poteri cautelari di **sospensione dall'Albo** (art. 7‑septies TUF), gli accertamenti istruttori/ispettivi e l'accesso agli atti; integra il quadro disciplinare/sanzionatorio OCF già monitorato (affianca i «Criteri generali per l'audizione», delibera 2634/2024, voce 18). Scaricata, archiviata in `documenti/` e sottoposta ad hash SHA‑256.

*Resto della discovery: **(Consob)** la pagina indice HTML «tuf-e-regolamenti-consob» non è stata accessibile questa settimana per **bot-protection Radware/perfdrive** persistente (redirect 302 a `validate.perfdrive.com` su tutti i tentativi; il rendering browser è stato bloccato dal classificatore di sicurezza come possibile aggiramento del WAF, quindi non forzato). Tuttavia **tutti i 7 documenti ospitati su quella pagina (TUF + 6 regolamenti) sono stati scaricati via i rispettivi URL `/documents/` e hash-verificati invariati**, e la pagina parallela «storico-modifiche-intermediari3» (seconda fonte fissa Consob) è stata letta e conferma il Regolamento Intermediari 20307/2018 fermo alla delibera 22430/2022 (nessuna modifica 2023‑2026). **(OCF)** oltre alla nuova delibera 966, restano non tracciati, confermati marginali, il «Testo coordinato Disposizioni prova valutativa» (accesso all'albo, per un consulente già iscritto) e il «Regolamento per la disciplina del diritto di accesso ai documenti amministrativi» (materia amministrativa/trasparenza già coperta). **Banca d'Italia** (vigilanza e antiriciclaggio): nessun nuovo documento rilevante datato 2026. **Privacy**: Codice 196/2003 invariato; GDPR invariato e raggiungibile.* Totale fonti monitorate: **21** (tutte archiviate in `documenti/`).

## Documenti monitorati

### Consob — TUF e regolamenti attuativi
| # | Documento | File | Fonte (pagina indice) | Ultimo controllo |
|---|-----------|------|-----------------------|------------------|
| 1 | Regolamento Intermediari Consob n. 20307/2018 (consolidato, delibera 22430/2022) | `reg_consob_2018_20307.pdf` | [TUF e regolamenti](https://www.consob.it/web/area-pubblica/tuf-e-regolamenti-consob) · [Storico modifiche intermediari](https://www.consob.it/web/area-pubblica/storico-modifiche-intermediari3) | 29/11/2026 |
| 2 | Regolamento Emittenti Consob n. 11971/1999 | `reg_consob_1999_11971.pdf` | [TUF e regolamenti](https://www.consob.it/web/area-pubblica/tuf-e-regolamenti-consob) | 29/11/2026 |
| 3 | Regolamento Operazioni con Parti Correlate Consob n. 17221/2010 | `reg_consob_2010_17221.pdf` | [TUF e regolamenti](https://www.consob.it/web/area-pubblica/tuf-e-regolamenti-consob) | 29/11/2026 |
| 4 | Regolamento Mercati Consob n. 20249/2017 | `reg_consob_2017_20249.pdf` | [TUF e regolamenti](https://www.consob.it/web/area-pubblica/tuf-e-regolamenti-consob) | 29/11/2026 |
| 5 | Regolamento Crowdfunding Consob n. 22720/2023 | `reg_consob_2023_22720.pdf` | [TUF e regolamenti](https://www.consob.it/web/area-pubblica/tuf-e-regolamenti-consob) | 29/11/2026 |
| 6 | Regolamento Emissione e Circolazione Digitale Strumenti Finanziari Consob n. 22923/2023 | `reg_consob_2023_22923.pdf` | [TUF e regolamenti](https://www.consob.it/web/area-pubblica/tuf-e-regolamenti-consob) | 29/11/2026 |

### Consob — TUF (Testo Unico della Finanza) *(archiviato dal 27/09/2026)*
| # | Documento | File | Fonte (pagina indice) | Ultimo controllo |
|---|-----------|------|-----------------------|------------------|
| 20 | Testo Unico della Finanza — D.Lgs. 58/1998 (PDF ufficiale Consob, edizione «Settembre 2026», 500 pagine, 56,9 MB, agg. D.Lgs. 128/2026) — **archiviato dal 27/09/2026** (l'edizione precedente ~116 MB superava il limite 100 MB/file di GitHub) | `TUF_dlgs58_1998.pdf` | [TUF e regolamenti](https://www.consob.it/web/area-pubblica/tuf-e-regolamenti-consob) → `dlgs58_1998.pdf` | 29/11/2026 |

### Banca d'Italia — Testo Unico Bancario
| # | Documento | File | Fonte (pagina indice) | Ultimo controllo |
|---|-----------|------|-----------------------|------------------|
| 7 | Testo Unico Bancario (D.lgs. 385/1993 e s.m.i.) | `Testo-Unico-Bancario.pdf` | [Vigilanza / Normativa](https://www.bancaditalia.it/compiti/vigilanza/normativa/index.html) | 29/11/2026 |

### OCF — regolamenti dell'Organismo *(nuovi, agg. 09/07/2026)*
| # | Documento | File | Fonte (pagina indice) | Ultimo controllo |
|---|-----------|------|-----------------------|------------------|
| 8 | **Codice di condotta OCF** — parte integrante del Modello 231/2001 (**agg. CD 17/09/2026**; nuovo Cap. 18 misure restrittive UE + previsioni su IA) | `OCF_Codice_di_condotta.pdf` | [OCF — Regolamenti](https://www.organismocf.it/portal/web/portale-ocf/regolamenti) | 29/11/2026 |
| 9 | Disposizioni generali sui procedimenti amministrativi OCF (procedimenti di vigilanza, sanzionatori e disciplinari) | `OCF_Disposizioni_procedimenti_amministrativi.pdf` | [OCF — Regolamenti](https://www.organismocf.it/portal/web/portale-ocf/regolamenti) | 29/11/2026 |
| 10 | Regolamento Interno generale di Organizzazione e Attività (RIO) — 2022 | `OCF_Regolamento_Interno_RIO_2022.pdf` | [OCF — Regolamenti](https://www.organismocf.it/portal/web/portale-ocf/regolamenti) | 29/11/2026 |
| 11 | Statuto OCF — 2022 | `OCF_Statuto_2022.pdf` | [OCF — Regolamenti](https://www.organismocf.it/portal/web/portale-ocf/regolamenti) | 29/11/2026 |
| 12 | Disposizioni per la presentazione della domanda di iscrizione all'albo (delibera 28/05/2018 n. 925) | `OCF_Disposizioni_iscrizione_albo.pdf` | [OCF — Regolamenti](https://www.organismocf.it/portal/web/portale-ocf/regolamenti) | 29/11/2026 |
| 17 | **Testo coordinato Disposizioni sui procedimenti amministrativi OCF — efficace dal 1° gennaio 2026** (delibera 6/07/2022 n. 1967, come modif. da delibera 18/02/2025 n. 2671 e delibera 18/12/2025 n. 2873). *Versione vigente; aggiorna la voce 9, che resta come testo storico 2022.* | `OCF_Testo_coordinato_procedimenti_amministrativi_2026.pdf` | [OCF — Regolamenti](https://www.organismocf.it/portal/web/portale-ocf/regolamenti) | 29/11/2026 |
| 18 | **Criteri generali per l'audizione nei procedimenti di vigilanza** (delibera Comitato di Vigilanza 17/12/2024 n. 2634) — diritto del consulente di essere sentito nel procedimento sanzionatorio (art. 196 TUF) | `OCF_Criteri_generali_audizione.pdf` | [OCF — Regolamenti](https://www.organismocf.it/portal/web/portale-ocf/regolamenti) | 29/11/2026 |
| 19 | **Procedura di trattazione delle segnalazioni sui Consulenti Finanziari** *(nuova, agg. 09/08/2026)* — ricezione ed elaborazione di esposti/whistleblowing su possibili violazioni dei soggetti vigilati (inclusi i consulenti finanziari autonomi e le società di consulenza), ex art. 141, c. 1, lett. i, del Reg. Intermediari 20307/2018 | `OCF_Procedura_segnalazioni_CF.pdf` | [OCF — Regolamenti](https://www.organismocf.it/portal/web/portale-ocf/regolamenti) | 29/11/2026 |
| 21 | **Criteri generali per la partecipazione al procedimento amministrativo** *(nuova, agg. 29/11/2026)* — Delibera n. 966 del Comitato di Vigilanza OCF (attuazione artt. 14 e 15 del RIO): partecipazione del consulente iscritto al procedimento di vigilanza/sanzionatorio, poteri cautelari di sospensione dall'Albo (art. 7‑septies TUF), accertamenti istruttori/ispettivi, accesso agli atti e pubblicazione dei provvedimenti sanzionatori e cautelari | `OCF_Criteri_partecipazione_procedimento.pdf` | [OCF — Regolamenti](https://www.organismocf.it/portal/web/portale-ocf/regolamenti) | 29/11/2026 |

### Antiriciclaggio — Banca d'Italia *(nuovi, agg. 09/07/2026)*
| # | Documento | File | Fonte (pagina indice) | Ultimo controllo |
|---|-----------|------|-----------------------|------------------|
| 13 | Disposizioni in materia di adeguata verifica della clientela (versione integrale) | `Antiriciclaggio_BdI_adeguata_verifica.pdf` | [BdI — Antiriciclaggio / Adeguata verifica](https://www.bancaditalia.it/compiti/supervisione-normativa-antiriciclaggio/normativa/archivio-norme/adeguata-verifica-clientela/index.html) | 29/11/2026 |
| 14 | Disposizioni su organizzazione, procedure e controlli interni antiriciclaggio (versione integrale) | `Antiriciclaggio_BdI_organizzazione_procedure_controlli.pdf` | [BdI — Antiriciclaggio / Organizzazione](https://www.bancaditalia.it/compiti/supervisione-normativa-antiriciclaggio/normativa/archivio-norme/disposizioni-organizzazione/index.html) | 29/11/2026 |

### Privacy — protezione dati dei clienti *(nuovi, agg. 09/07/2026)*
| # | Documento | File | Fonte (pagina indice) | Ultimo controllo |
|---|-----------|------|-----------------------|------------------|
| 15 | Codice in materia di protezione dei dati personali — testo coordinato (D.Lgs. 196/2003 + D.Lgs. 101/2018) | `Privacy_Codice_196_2003_consolidato.pdf` | [Garante Privacy — Codice](https://www.garanteprivacy.it/codice) | 29/11/2026 |
| 16 | Regolamento (UE) 2016/679 — GDPR, testo consolidato (CELEX 02016R0679, versione IT) | `Privacy_GDPR_2016_679_consolidato.pdf` | [EUR-Lex — GDPR consolidato](https://eur-lex.europa.eu/legal-content/IT/TXT/?uri=CELEX:02016R0679-20160504) | 29/11/2026 |

## Fonti stabilizzate (aree da monitorare)

- **OCF regolamenti** — [organismocf.it/.../regolamenti](https://www.organismocf.it/portal/web/portale-ocf/regolamenti) — copre codice deontologico e regolamento disciplinare/sanzionatorio OCF.
- **Antiriciclaggio (soggetti obbligati)** — [Banca d'Italia — Supervisione e normativa antiriciclaggio](https://www.bancaditalia.it/compiti/supervisione-normativa-antiriciclaggio/normativa/) · [UIF](https://uif.bancaditalia.it/normativa/norm-antiricic/index.html). Testo base: D.Lgs. 231/2007 (consolidato su Normattiva, pagina HTML).
- **Privacy (dati dei clienti)** — [Garante Privacy — Codice](https://www.garanteprivacy.it/codice) (D.Lgs. 196/2003 coordinato con D.Lgs. 101/2018) · [GDPR Reg. UE 2016/679](https://eur-lex.europa.eu/legal-content/IT/TXT/?uri=CELEX:02016R0679-20160504).
  ✅ **Acquisita il 09/07/2026:** host raggiungibili in questa esecuzione (erano bloccati con 403 la settimana precedente). Scaricati e sottoposti ad hash i due PDF stabili (voci 15 e 16). L'area privacy è ora coperta come le altre.

## Note

- **TUF (D.lgs. 58/1998):** dal 12/07/2026 individuato come **PDF ufficiale Consob** (`dlgs58_1998.pdf`) e monitorato con hash SHA-256. Cronologia edizioni: «~435 pagine, ~106 MB» (hash `55e49633…`) → «Aggiornamento: luglio 2026», 512 pagine, ~116 MB (hash `082365b9…`, non archiviabile perché >100 MB). **Aggiornamento 27/09/2026:** Consob ha ri-pubblicato allo stesso URL una nuova edizione consolidata «**Settembre 2026**» (**500 pagine, 56,9 MB**, hash `92eb9344…`), aggiornata con il **D.Lgs. n. 128 del 25 giugno 2026 (in vigore dal 7 agosto 2026)**. Con 56,9 MB il file rientra ora sotto il limite di 100 MB/file di GitHub ed è quindi **archiviato in `documenti/TUF_dlgs58_1998.pdf`**. Consob ne mantiene anche una versione HTML consolidata come riferimento di lettura.
- I **Decreti Ministeriali** richiamati dall'OCF (DM 472/1998, DM 206/2008, DM 66/2012, D.lgs. 129/2017) e i testi consolidati su **Normattiva/EUR-Lex** restano pagine HTML non-PDF-stabili: si monitorano tramite le pagine di riferimento, non con hash del contenuto.
- La routine confronta ogni documento con la versione della settimana precedente tramite **hash SHA-256** del contenuto e invia una mail solo in caso di modifica o di nuova fonte aggiunta.

---
*Cartella mantenuta automaticamente. Non modificare manualmente i PDF: devono restare identici agli originali ufficiali.*
