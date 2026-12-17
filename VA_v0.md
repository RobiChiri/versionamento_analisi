---
modello: IVA 2027
periodo_imposta: 2026
quadro: VA
titolo: Dati attività
file_sorgente: IVA2027 - VA_versioneZero.xlsx
data_file_sorgente: 2026-12-04
data_import: 2026-12-04
versione: v0
---

# IVA 2027 · Quadro VA

## Come leggere questo documento

| Segno | Significato |
|---|---|
| `VA001001-C01` | ID del controllo: `<campo>-Cnn`, numerato nell'ordine dell'Excel. Stabile: un controllo eliminato non libera il suo ID |
| <del>testo</del> | Testo eliminato (nella versione in corso o già barrato nell'Excel sorgente) |
| <ins>testo</ins> | Testo aggiunto nella versione in corso |
| ✏️ / 🆕 / ❌ | Campo modificato / nuovo / eliminato nella versione in corso |
| ⚠️ | Incongruenza da chiarire, vedi [Punti aperti](#punti-aperti) |
| (C) | Errore confermabile |

## Indice

- [Modifiche della versione in corso](#modifiche-della-versione-in-corso) · [Costanti e condizioni](#costanti-e-condizioni)
- **Sez. 1 - Dati analitici generali**: [VA000000](#VA000000) · [VA001001](#VA001001) · [VA001002](#VA001002) · [VA001003](#VA001003) · [VA001004](#VA001004) · [VA001005](#VA001005) · [VA002001](#VA002001) · [VA002001A](#VA002001A) · [VA003001](#VA003001) · [VA004001](#VA004001) · [VA004002](#VA004002) · [VA004003](#VA004003) · [VA005001](#VA005001) · [VA005002](#VA005002) · [VA005003](#VA005003) · [VA005004](#VA005004)
- **Sez. 2 - Dati riepilogativi relativi a tutte le attività**: [VA010001](#VA010001) · [VA011001](#VA011001) · [VA012001](#VA012001) · [VA012002](#VA012002) · [VA013001](#VA013001) · [VA014001](#VA014001) · [VA015001](#VA015001)
- [Catalogo messaggi](#catalogo-messaggi) · [Punti aperti](#punti-aperti) · [Storico versioni](#storico-versioni)

## Modifiche della versione in corso

| Data | Autore | Campo / ID | Modifica | Motivo / riferimento |
|---|---|---|---|---|

_Nessuna modifica dopo la versione v0._

## Costanti e condizioni

Dal foglio Costanti dell'Excel.

- **`AnnoCorrente`**: 2027. AnnoCorrente - 1 = 2026
- **`AnnoValiditaCodiciAttivita`**: Anno della tabella ATECO usata per validare il codice attività: "27" da configurazione
- **`ImportataAP`**: Dichiarazione creata per importazione dall'anno precedente
- **`DatiAttivitaCompilato`**: Sezione 1 compilata: almeno uno tra VA001001, VA001002, VA001003, VA001004 (≠ 0), VA001005, VA002001, VA003001, VA004001, VA004002, VA004003, VA005001, VA005002, VA005003, VA005004 (≠ 0) compilato. Esclusi VA000000 e la descrizione del codice attività
- **`DatiRiepilogativiCompilato`**: Sezione 2 compilata: VA010001 selezionato, oppure VA011001 barrato, oppure VA012001 compilato, oppure VA012002 ≠ 0, oppure VA013001 ≠ 0, oppure VA014001 o VA015001 barrati
- **`PrimoModulo`**: Nei controlli della sezione 1: modulo della prima attività della prima azienda della dichiarazione. Nei calcoli: prima attività dell'azienda che contiene il modulo
- **`PrimoModuloSez2`**: La sezione 2 esiste una volta per azienda; nel controllo su VA015001 è "primo modulo" quella della prima azienda della dichiarazione
- **`Monomodulo sezione 2`**: I campi della sezione 2 (VA010001-VA015001) appartengono all'entità DatiRiepilogativiTutteAttivita, una per azienda e non per attività
- **`CuratoreFallimentare / CommissarioLiquidatore`**: Valori dell'enum CodiceCarica (pacchetto ModelliDichiarativi.Core) del codice carica del rappresentante nel Frontespizio; secondo il messaggio corrispondono ai codici 3 e 4 )
- **`Archivio ATECO`**: Tabella dei codici attività per anno. codice non trovato = non corretto; codice trovato con CodiceEliminato = eliminato
- **`AziendaInternaRDV`**: dichiarazione importata da contabilità con provenienza RDV

## Sez. 1 - Dati analitici generali

<a id="VA000000"></a>
### VA000000 · "Verificata importazione da anno precedente"

- **Tipologia campo**: campo tecnico
- **Campo applicativo**: `VerificaImportazioneAnnoPrecedente`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA000000-C01** · Errore
   Se VA000000 = FALSE E importataAP = TRUE e AziendaInternaRDV = FALSE e
   DatiAttivitaCompilato  = TRUE (manuale o da import)
   allora errore ErroriGenerici.VerificaImportAnnoPrecedente  ({0} = "DatiAttivita")
   - Messaggio: [`ErroriGenerici.VerificaImportAnnoPrecedente`](#msg-VerificaImportAnnoPrecedente) → "{0}: Verificare i dati importati da Anno Precedente"

**Note**

Per analisi:
da verificare ogni anno se tutti i campi di import AP vengono da contabilità, in questo caso nessun errore; se almeno un campo di import AP non deriva da contabilità allora errore

<a id="VA001001"></a>
### VA001001 · Da compilare a cura del soggetto risultante da operazioni straordinarie
In caso di fusioni, scissioni, ecc. indicare la partita IVA del soggetto fuso, scisso, ecc.

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `PartitaIvaSoggettoFuso`
- **Formato**: PI
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA001001-C01** · Errore
   Se VA001001 > 0 e = P.IVA non valida, allora errore"Partita IVA non valida"
   - Messaggio: a testo libero "Partita IVA non valida"
2. **VA001001-C02** · Errore
   Se VA001001 = compilato e modulo = PrimoModulo, allora errore ErroriDatiAttivita.SoggettoFusoNon1Modulo,
   - Messaggio: [`ErroriDatiAttivita.SoggettoFusoNon1Modulo`](#msg-SoggettoFusoNon1Modulo) → "Il campo deve risultare assente nel primo modulo."
3. **VA001001-C03** · Errore
   altrimenti se Modulo > 1 e VA001001 = PartitaIva Contribuente, allora errore ErroriDatiAttivita.SoggettoFusoUgualeContribuente
   - Messaggio: [`ErroriDatiAttivita.SoggettoFusoUgualeContribuente`](#msg-SoggettoFusoUgualeContribuente) → "La partita Iva deve essere diversa dalla partita Iva del contribuente"

**Note**
- —

<a id="VA001002"></a>
### VA001002 · Barrare la casella se il soggetto trasformato continua a svolgere l’attività agli effetti dell’IVA

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `SoggettoFusoContinuaAttivita`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA001002-C01** · Errore
   Se  VA001002 = TRUE e VA001001 = 0, allora errore ErroriDatiAttivita.SoggettoFusoContinuaAttivitaNonImpostare
   - Messaggio: [`ErroriDatiAttivita.SoggettoFusoContinuaAttivitaNonImpostare`](#msg-SoggettoFusoContinuaAttivitaNonImpostare) → "Può essere presente solo se presente la partita IVA del soggetto fuso, incorporato in caso di fusioni, scissioni, ecc."

**Note**
- —

<a id="VA001003"></a>
### VA001003 · Da compilare a cura del soggetto dante causa nelle ipotesi di operazioni straordinarie
Barrare la casella se il contribuente ha partecipato ad operazioni straordinarie

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `ContribuenteHaPartecipatoOperazioniStraordinarie`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA001003-C01** · Errore
   Se VA001003 = TRUE e (VA001001 > 0 o VA001002  = TRUE), allora errore ErroriDatiAttivita.ContribuenteHaPartecipatoOperazioniStraordinarieNonImpostare
   - Messaggio: [`ErroriDatiAttivita.ContribuenteHaPartecipatoOperazioniStraordinarieNonImpostare`](#msg-ContribuenteHaPartecipatoOperazioniStraordinarieNonImpostare) → "Se presente non può essere presente la partita IVA del soggetto fuso, incorporato in caso di fusioni, scissioni, ecc."

**Note**
- —

<a id="VA001004"></a>
### VA001004 · Credito dichiarazione IVA/n ceduto

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `CreditoIvaAPCeduto`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA001004-C01** · Errore
   Se VA001004 = compilato e VA001003 = FALSE, allora errore ErroriDatiAttivita.CreditoIvaAPCedutoNonImpostare
   - Messaggio: [`ErroriDatiAttivita.CreditoIvaAPCedutoNonImpostare`](#msg-CreditoIvaAPCedutoNonImpostare) → "Può essere presente solo se presente la casella contribuente che ha partecipato ad operazioni straordinarie"

**Note**
- —

<a id="VA001005"></a>
### VA001005 · Riservato al soggetto non residente nelle ipotesi di passaggio da rappresentante fiscale a identificazione diretta e viceversa
Indicare la partita IVA relativa all’istituto in precedenza adottato

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `PartitaIvaRelativaIstitutoPrecedenzaAdottato`
- **Formato**: PI
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA001005-C01** · Errore
   Se VA001005 = compilato e = P.IVA non valida, allora errore "Partita IVA non valida"
   - Messaggio: a testo libero "Partita IVA non valida"

**Note**
- —

<a id="VA002001"></a>
### VA002001 · Indicare il codice dell’attività svolta - CODICE ATTIVITÀ

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `CodiceAttivita`
- **Formato**: AN
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Contabilità
- **Modificabile**: SI

**Calcoli**
- Codice ISTAT

**Controlli**
1. **VA002001-C01** · Errore
   Se VA002001 = compilato e non compreso in Archivio AnnoValiditaCodiciAttivita, allora errore ErroriDatiAttivita.CodiceAttivitaNonCorretto
   - Messaggio: [`ErroriDatiAttivita.CodiceAttivitaNonCorretto`](#msg-CodiceAttivitaNonCorretto) → "Il codice attività non è compreso nella tabella"
2. **VA002001-C02** · Errore
   Se modulo = PrimoModulo e VA002001 = vuoto, allora errore ErroriDatiAttivita.CodiceAttivitaManca
   - Messaggio: [`ErroriDatiAttivita.CodiceAttivitaManca`](#msg-CodiceAttivitaManca) → "Dato obbligatorio"
3. **VA002001-C03** · Errore
   Se VA002001 = compilato e tabella Ateco2025 CodiceEliminato = TRUE, allora errore ErroriDatiAttivita.CodiceAttivitaEliminato
   - Messaggio: [`ErroriDatiAttivita.CodiceAttivitaEliminato`](#msg-CodiceAttivitaEliminato) → "Il codice attività è soppresso dalla classificazione ATECO 2025"

**Note**

IVA BASE=SI

Ricerca da tabella codici ATECO

CONTROLLO DA SPECIFICHE TECNICHE:
'Il campo è obbligatorio per ogni modulo di cui si compone la dichiarazione IVA ad eccezione del caso in cui nei moduli successivi al primo siano presenti solo i quadri VD,VN, VP,VQ e/o VG.
-> Il controllo è superato grazie alla nostra gestione IVA. Il quadro VA non è multimodulo ed il controllo da specifiche avviene solo per i quadri multimodulo (VD, VN, VP,VQ e/o VG,)

<a id="VA002001A"></a>
### VA002001A · Descrizione codice attività

- **Tipologia campo**: campo tecnico
- **Campo applicativo**: `DescrizioneCodiceAttivita`
- **Formato**: AN
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Calcolato
- **Modificabile**: NO

**Calcoli**
- da tabella codici ATECO

**Controlli**
- —

**Note**

IVA BASE=SI

Ricerca da tabella codici ATECO

<a id="VA003001"></a>
### VA003001 · Riservato ai curatori e ai commissari liquidatori (da compilare soltanto per l’anno di inizio della procedura)
Barrare la casella se il modulo è relativo all’attività della prima frazione d’anno

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `ModuloRelativoAttivitaPrimaFrazioneAnno`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA003001-C01** · Errore
   Se VA003001 = TRUE e CodiceCarica Rappresentante Frontespizio (campo 67 record B) ≠ 3, 4, allora errore ErroriDatiAttivita.ModuloRelativoAttivitaPrimaFrazioneAnnoSolo3o4
   - Messaggio: [`ErroriDatiAttivita.ModuloRelativoAttivitaPrimaFrazioneAnnoSolo3o4`](#msg-ModuloRelativoAttivitaPrimaFrazioneAnnoSolo3o4) → "La spunta è ammessa se il codice carica del rappresentante è 3 o 4."

**Note**
- —

<a id="VA004001"></a>
### VA004001 · Riservato alle società di gestione del risparmio (art. 8, d.l. 351/2001) Denominazione del fondo

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `DenominazioneFondo`
- **Formato**: AN
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="VA004002"></a>
### VA004002 · Numero Banca d'Italia

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `NumeroBancaItalia`
- **Formato**: AN
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="VA004003"></a>
### VA004003 · Partita IVA della società di gestione del risparmio sostituita

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `PartitaIvaSostituita`
- **Formato**: PI
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA004003-C01** · Errore
   Se VA004003 > 0 e = P.IVA non valida, allora errore  "Partita IVA non valida"
   - Messaggio: a testo libero "Partita IVA non valida"

**Note**
- —

<a id="VA005001"></a>
### VA005001 · Acquisti apparecchiature - Totale imponibile

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `AcquistiApparecchiatureImponibile`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA005001-C01** · Warning
   Se (VA005001 > 0 e VA005002 = 0) o Se (VA005001 = 0 e VA005002 > 0), allora warning ErroriDatiAttivita.EntrambePresentiAssenti
   - Messaggio: [`ErroriDatiAttivita.EntrambePresentiAssenti`](#msg-EntrambePresentiAssenti) → "Le colonne 1 e 2 devono risultare contemporaneamente assenti o presenti."

**Note**

IVA BASE=SI

<a id="VA005002"></a>
### VA005002 · Acquisti apparecchiature - Totale imposta

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `AcquistiApparecchiatureImposta`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA005002-C01** · Warning
   Se (VA005001> 0 e VA005002 = 0) o Se (VA005001 = 0 e VA005002 > 0), allora warning ErroriDatiAttivita.EntrambePresentiAssenti
   - Messaggio: [`ErroriDatiAttivita.EntrambePresentiAssenti`](#msg-EntrambePresentiAssenti) → "Le colonne 1 e 2 devono risultare contemporaneamente assenti o presenti."
2. **VA005002-C02** · Warning
   Se VA005002 > Arrotonda intero (VA005001 x  0,22), allora warning ErroriGenerici.ImpostaSuperiore22PercImponibile
   - Messaggio: [`ErroriGenerici.ImpostaSuperiore22PercImponibile`](#msg-ImpostaSuperiore22PercImponibile) → "L'imposta non può essere maggiore del 22% dell'imponibile"

**Note**

IVA BASE=SI

<a id="VA005003"></a>
### VA005003 · Servizi di gestione - Totale imponibile

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `ServiziGestioneImponibile`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA005003-C01** · Warning
   Se (VA005003 > 0 e VA005004 = 0) o Se (VA005003 = 0 e VA005004 > 0), allora warning ErroriDatiAttivita.EntrambePresentiAssenti34
   - Messaggio: [`ErroriDatiAttivita.EntrambePresentiAssenti34`](#msg-EntrambePresentiAssenti34) → "Le colonne 3 e 4 devono risultare contemporaneamente assenti o presenti."

**Note**

IVA BASE=SI

<a id="VA005004"></a>
### VA005004 · Servizi di gestione - Totale imposta

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `ServiziGestioneImposta`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono Modulo**: Multiattività/Multiazienda
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA005004-C01** · Warning
   Se (VA005003 > 0 e VA005004 = 0) o Se (VA005003 = 0 e VA005004 > 0), allora warning ErroriDatiAttivita.EntrambePresentiAssenti34
   - Messaggio: [`ErroriDatiAttivita.EntrambePresentiAssenti34`](#msg-EntrambePresentiAssenti34) → "Le colonne 3 e 4 devono risultare contemporaneamente assenti o presenti."
2. **VA005004-C02** · Warning
   Se VA005004 > Arrotonda intero (VA005003 x  0,22), allora warning ErroriGenerici.ImpostaSuperiore22PercImponibile
   - Messaggio: [`ErroriGenerici.ImpostaSuperiore22PercImponibile`](#msg-ImpostaSuperiore22PercImponibile) → "L'imposta non può essere maggiore del 22% dell'imponibile"

**Note**

IVA BASE=SI

## Sez. 2 - Dati riepilogativi relativi a tutte le attività

<a id="VA010001"></a>
### VA010001 · Codice agevolazioni per eventi eccezionali

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `CodiceAgevolazioniEventiEccezionali`
- **Formato**: NP
- **Valori ammessi**: Vale 1 o 99
- **Mono Modulo**: —
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
- —

**Note**

IVA BASE=SI

<a id="VA011001"></a>
### VA011001 · Gruppo IVA art. 70-bis

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `GruppoIva`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono Modulo**: —
- **Origine dati**: Vincolato
- **Modificabile**: Si

**Calcoli**
- per aziende interne RDV: calcolato a zero non modificabile, altrimenti manuale

**Controlli**
- —

**Note**

IVA BASE=SI

<a id="VA012001"></a>
### VA012001 · Eccedenza di credito di gruppo relativa all’anno

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `AnnoRelativoEccedenzaCreditoGruppo`
- **Formato**: DA
- **Valori ammessi**: —
- **Mono Modulo**: —
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA012001-C01** · Errore
   Se VA012001 = compilato e < 1990 o > AnnoCorrente - 1, allora errore ErroriGenerici.ValoreNonConsentito  ({0} = "VA012001")
   - Messaggio: [`ErroriGenerici.ValoreNonConsentito`](#msg-ValoreNonConsentito) → "{0}: Valore non consentito"
2. **VA012001-C02** · Errore (C)
   ( C) Se VA012001 = 0 e VA012002 > 0, allora errore ErroriDatiRiepilogativiTutteAttivita.AnnoRelativoEccedenzaCreditoGruppoManca
   - Messaggio: [`ErroriDatiRiepilogativiTutteAttivita.AnnoRelativoEccedenzaCreditoGruppoManca`](#msg-AnnoRelativoEccedenzaCreditoGruppoManca) → "Se compilato l'importo deve essere compilato anche l'anno"

**Note**
- —

<a id="VA012002"></a>
### VA012002 · Importo compensato nell’anno n

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `ImportoCompensatoAnnoAP`
- **Formato**: NU
- **Valori ammessi**: —
- **Mono Modulo**: —
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA012002-C01** · Warning
   Se VA012002 = 0 e VA012001 > 0, allora warning ErroriDatiRiepilogativiTutteAttivita.ImportoCompensatoAnnoAPManca  ({0} = AnnoCorrente - 1 = 2026)
   - Messaggio: [`ErroriDatiRiepilogativiTutteAttivita.ImportoCompensatoAnnoAPManca`](#msg-ImportoCompensatoAnnoAPManca) → "Se presente l'anno, deve essere compilato il campo Importo compensato nell'anno {0}"

**Note**
- —

<a id="VA013001"></a>
### VA013001 · Operazioni effettuate nei confronti di condomini

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `OperazioniEffettuateNeiConfrontiCondomini`
- **Formato**: NU
- **Valori ammessi**: —
- **Mono Modulo**: —
- **Origine dati**: Contabilità
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
- —

**Note**

IVA BASE=SI

<a id="VA014001"></a>
### VA014001 · Barrare la casella se si tratta dell’ultima dichiarazione in regime ordinario IVA

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `UltimaDichiarazioneRegimeOrdinario`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono Modulo**: —
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
- —

**Note**

IVA BASE=SI

<a id="VA015001"></a>
### VA015001 · Società di comodo

- **Tipologia campo**: campo ministeriale
- **Campo applicativo**: `SocietaNonOperative`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono Modulo**: —
- **Origine dati**: Manuale
- **Modificabile**: SI

**Calcoli**
- —

**Controlli**
1. **VA015001-C01** · Errore
   Se  VA015001 = TRUE e Modulo ≠ 1, allora errore ErroriDatiRiepilogativiTutteAttivita.SocietaDiComodoSoloPrimoModulo
   - Messaggio: [`ErroriDatiRiepilogativiTutteAttivita.SocietaDiComodoSoloPrimoModulo`](#msg-SocietaDiComodoSoloPrimoModulo) → "Il campo può essere valorizzato solo nel primo modulo"

**Note**

IVA BASE=SI

## Catalogo messaggi

Dal foglio Messaggi dell'Excel, raggruppati per classe.

### ErroriDatiAttivita

| Chiave | Testo | Usato in |
|---|---|---|
| <a id="msg-CodiceAttivitaEliminato"></a>`CodiceAttivitaEliminato` | Il codice attività è soppresso dalla classificazione ATECO 2025 | [VA002001-C03](#VA002001) |
| <a id="msg-CodiceAttivitaManca"></a>`CodiceAttivitaManca` | Dato obbligatorio | [VA002001-C02](#VA002001) |
| <a id="msg-CodiceAttivitaNonCorretto"></a>`CodiceAttivitaNonCorretto` | Il codice attività non è compreso nella tabella | [VA002001-C01](#VA002001) |
| <a id="msg-ContribuenteHaPartecipatoOperazioniStraordinarieNonImpostare"></a>`ContribuenteHaPartecipatoOperazioniStraordinarieNonImpostare` | Se presente non può essere presente la partita IVA del soggetto fuso, incorporato in caso di fusioni, scissioni, ecc. | [VA001003-C01](#VA001003) |
| <a id="msg-CreditoIvaAPCedutoNonImpostare"></a>`CreditoIvaAPCedutoNonImpostare` | Può essere presente solo se presente la casella contribuente che ha partecipato ad operazioni straordinarie | [VA001004-C01](#VA001004) |
| <a id="msg-EntrambePresentiAssenti"></a>`EntrambePresentiAssenti` | Le colonne 1 e 2 devono risultare contemporaneamente assenti o presenti. | [VA005001-C01](#VA005001), [VA005002-C01](#VA005002) |
| <a id="msg-EntrambePresentiAssenti34"></a>`EntrambePresentiAssenti34` | Le colonne 3 e 4 devono risultare contemporaneamente assenti o presenti. | [VA005003-C01](#VA005003), [VA005004-C01](#VA005004) |
| <a id="msg-ModuloRelativoAttivitaPrimaFrazioneAnnoSolo3o4"></a>`ModuloRelativoAttivitaPrimaFrazioneAnnoSolo3o4` | La spunta è ammessa se il codice carica del rappresentante è 3 o 4. | [VA003001-C01](#VA003001) |
| <a id="msg-SoggettoFusoContinuaAttivitaNonImpostare"></a>`SoggettoFusoContinuaAttivitaNonImpostare` | Può essere presente solo se presente la partita IVA del soggetto fuso, incorporato in caso di fusioni, scissioni, ecc. | [VA001002-C01](#VA001002) |
| <a id="msg-SoggettoFusoNon1Modulo"></a>`SoggettoFusoNon1Modulo` | Il campo deve risultare assente nel primo modulo. | [VA001001-C02](#VA001001) |
| <a id="msg-SoggettoFusoUgualeContribuente"></a>`SoggettoFusoUgualeContribuente` | La partita Iva deve essere diversa dalla partita Iva del contribuente | [VA001001-C03](#VA001001) |

### ErroriDatiRiepilogativiTutteAttivita

| Chiave | Testo | Usato in |
|---|---|---|
| <a id="msg-AnnoRelativoEccedenzaCreditoGruppoManca"></a>`AnnoRelativoEccedenzaCreditoGruppoManca` | Se compilato l'importo deve essere compilato anche l'anno | [VA012001-C02](#VA012001) |
| <a id="msg-ImportoCompensatoAnnoAPManca"></a>`ImportoCompensatoAnnoAPManca` | Se presente l'anno, deve essere compilato il campo Importo compensato nell'anno {0} | [VA012002-C01](#VA012002) |
| <a id="msg-SocietaDiComodoSoloPrimoModulo"></a>`SocietaDiComodoSoloPrimoModulo` | Il campo può essere valorizzato solo nel primo modulo | [VA015001-C01](#VA015001) |

### ErroriGenerici

| Chiave | Testo | Usato in |
|---|---|---|
| <a id="msg-ImpostaSuperiore22PercImponibile"></a>`ImpostaSuperiore22PercImponibile` | L'imposta non può essere maggiore del 22% dell'imponibile | [VA005002-C02](#VA005002), [VA005004-C02](#VA005004) |
| <a id="msg-ValoreNonConsentito"></a>`ValoreNonConsentito` | {0}: Valore non consentito | [VA012001-C01](#VA012001) |
| <a id="msg-VerificaImportAnnoPrecedente"></a>`VerificaImportAnnoPrecedente` | {0}: Verificare i dati importati da Anno Precedente | [VA000000-C01](#VA000000) |

## Punti aperti

_Nessun punto aperto._

## Storico versioni

| Versione | Data | Descrizione |
|---|---|---|
| v0 | 2026-12-04 | Import da `IVA2027 - VA_versioneZero.xlsx` (modificato il 2026-12-04), fogli VA, Messaggi, Costanti |
