---
modello: REDDITI PF 2026
periodo_imposta: 2025
quadro: RC
titolo: Redditi di lavoro dipendente e assimilati
file_sorgente: PF2025_Quadro RC_ProspettoCU.xlsx
data_file_sorgente: 2026-12-09
data_import: 2026-12-09
stato_analisi: colore linguetta #92D050 non presente nella Legenda
versione: v1.2
versione_precedente: v1.1 (RC_v1.1.md)
data_versione: 09/12/2026
autore_versione: Daniela
---

# REDDITI PF 2026 · Quadro RC

## Come leggere questo documento

| Segno | Significato |
|---|---|
| `RC001001-C01` | ID del controllo: `<campo>-Cnn`, numerato nell'ordine dell'Excel. Stabile: un controllo eliminato non libera il suo ID |
| <del>testo</del> | Testo eliminato (nella versione in corso o già barrato nell'Excel sorgente) |
| <ins>testo</ins> | Testo aggiunto nella versione in corso |
| ✏️ / 🆕 / ❌ | Campo modificato / nuovo / eliminato nella versione in corso |
| ⚠️ | Incongruenza da chiarire, vedi [Punti aperti](#punti-aperti) |
| (C) | Errore confermabile |
| (rif. Dnn) | Rimando alla differenza Dnn del report delle differenze, che riporta fonte, pagina e affidabilità |

## Indice

- [Modifiche della versione in corso](#modifiche-della-versione-in-corso) · [Modifiche versioni precedenti](#modifiche-versioni-precedenti) · [Costanti e condizioni](#costanti-e-condizioni)
- **header 1**: [RC0000000](#RC0000000)
- **Sezione I**: [RC000000](#RC000000) · [RC001001](#RC001001) · [RC001002](#RC001002) · [RC001003AA](#RC001003AA) · [RC001003AB](#RC001003AB) · [RC001003AB1](#RC001003AB1) · [RC001003AB2](#RC001003AB2) · [RC001003AC](#RC001003AC) · [RC001003AC1](#RC001003AC1) · [RC001003AC2](#RC001003AC2) · [RC001003AD](#RC001003AD) · [RC001003AK](#RC001003AK) · [RC001003AF](#RC001003AF) · [RC001003AL](#RC001003AL) · [RC001003AG](#RC001003AG) · [RC001003AH](#RC001003AH) · [RC001003AI](#RC001003AI) · [RC001003](#RC001003) · [RC001004](#RC001004) · [RC001003A](#RC001003A) · [RC001003B](#RC001003B) · [RC001003C](#RC001003C) · [RC001003D](#RC001003D) · [RC001003EA](#RC001003EA) · [RC001003E](#RC001003E) · [RC001003F](#RC001003F) · [RC001003G](#RC001003G) · [RC001003H](#RC001003H) · [RC001003I](#RC001003I) · [riga-32](#riga-32) · [riga-33](#riga-33) · [RC004001AA](#RC004001AA) · [RC004001](#RC004001) · [RC004002](#RC004002) · [RC004003](#RC004003) · [RC004003A](#RC004003A) · [RC004004](#RC004004) · [RC004005](#RC004005) · [RC004006](#RC004006) · [riga-42](#riga-42) · [riga-43](#riga-43) · [RC004007](#RC004007) · [RC004008](#RC004008) · [RC004009](#RC004009) · [RC004010](#RC004010) · [RC004011](#RC004011) · [RC004012](#RC004012) · [RC004013](#RC004013) · [RC005001](#RC005001) · [RC005002](#RC005002) · [RC005003](#RC005003) · [RC005004](#RC005004) · [RC005005](#RC005005) · [RC005006](#RC005006) · [RC006001](#RC006001) · [RC006002](#RC006002)
- **Sezione II**: [RC001003AE](#RC001003AE) · [RC007001](#RC007001) · [RC007002](#RC007002) · [RC007002A](#RC007002A) · [RC007002B](#RC007002B) · [RC007002C](#RC007002C) · [RC007002D](#RC007002D) · [RC007002E](#RC007002E) · [RC007003](#RC007003) · [riga-68](#riga-68) · [riga-69](#riga-69) · [RC009001](#RC009001) · [RC009002](#RC009002)
- **Sezione III**: [RC010001](#RC010001) · [RC010002](#RC010002) · [RC010003](#RC010003) · [RC010004](#RC010004) · [RC010005](#RC010005) · [RC010006](#RC010006)
- **Sezione IV**: [RC011001](#RC011001) · [RC012001](#RC012001)
- **Sezione V**: [RC014001](#RC014001) · [RC014002](#RC014002) · [RC014003](#RC014003) · [RC014004](#RC014004) · [RC014005](#RC014005) · [RC014006](#RC014006) · [RC014007](#RC014007) · [RC014008](#RC014008) · [RC014009](#RC014009) · [RC014010](#RC014010)
- **Sezione VI**: [RC015001](#RC015001) · [RC015002](#RC015002) · [RC015003](#RC015003)
- **Sezione VII**: [RC016001AA](#RC016001AA) · [RC016001](#RC016001) · [RC016002](#RC016002) · [RC016003](#RC016003) · [RC016004](#RC016004) · [riga-95](#riga-95) · [riga-96](#riga-96) · [RC016005](#RC016005) · [RC016006](#RC016006) · [RC016007](#RC016007) · [RC016008](#RC016008) · [RC016009](#RC016009) · [RC016010](#RC016010) · [RC016011](#RC016011)
- **Sezione VIII**: [RC017001](#RC017001) · [RC017002](#RC017002) · [RC017003](#RC017003) · [RC017004](#RC017004) · [riga-108](#riga-108) · [riga-109](#riga-109)
- **Sezione IX**: [RC018001](#RC018001) · [RC018002](#RC018002)
- [Catalogo messaggi](#catalogo-messaggi) · [Punti aperti](#punti-aperti) · [Storico versioni](#storico-versioni)

## Modifiche della versione in corso

| Data | Autore | Campo / ID | Modifica | Motivo / riferimento |
|---|---|---|---|---|
| 09/12/2026 | Daniela | [RC000000](#RC000000) | ✏️ Valori ammessi: eliminati i codici 14 e 15; nota senza i codici 14 e 15 | |
| 09/12/2026 | Daniela | [RC000000-C03](#RC000000) | ✏️ Codici con stato estero obbligatorio: "da 12 a 17" → "da 12 a 13 e da 16 a 17" | |
| 09/12/2026 | Daniela | [RC000000-C05](#RC000000) | 🆕 Se = 14 errore NonValido | |

**Riepilogo v1.2**: campi modificati 1 (RC000000), nuovi 0, eliminati 0; controlli modificati 1 (RC000000-C03), nuovi 1 (RC000000-C05), eliminati 0.

## Modifiche versioni precedenti

### v1.1

| Data | Autore | Campo / ID | Modifica | Motivo / riferimento |
|---|---|---|---|---|
| 09/12/2026 | Lucia | [RC004001](#RC004001) | ✏️ Valori ammessi: aggiunto il codice 4; nota con il nuovo valore (descrizione da definire) | Uscito aggiornamento delle specifiche tecniche|

Riepilogo v1.1: campi modificati 1 (RC004001), nuovi 0, eliminati 0. Controlli modificati 0, nuovi 0, eliminati 0.

### v1.0

| Data | Autore | Campo / ID | Modifica | Motivo / riferimento |
|---|---|---|---|---|
| 09/12/2026 | Daniela | Intestazione | ✏️ Modello REDDITI PF 2026, periodo d'imposta 2025 | — |
| 09/12/2026 | Daniela | [RC004001](#RC004001) | ✏️ Valori ammessi: aggiunto il codice 3 (limite 5.000 euro); nota con il nuovo valore | Specifiche 2026 p. 350; Istruzioni 2026 p. 50 |
| 09/12/2026 | Daniela | [RC005006](#RC005006) | ✏️ ⚠️ Calcolo: aggiunto "+ RC018001 - RC018002" | Istruzioni 2026 p. 51; Specifiche 2026 p. 350 |
| 09/12/2026 | Daniela | [RC007002](#RC007002) | ✏️ Descrizione: punto 4, 5 e 480 CU | Istruzioni 2026 p. 53 |
| 09/12/2026 | Daniela | [RC007003](#RC007003) | ✏️ Valori ammessi "Vale 1 o 3 o 5"; nota con il codice 3 (compensi corse ippiche) | Specifiche 2026 p. 352; Istruzioni 2026 p. 53 |
| 09/12/2026 | Daniela | [RC009001](#RC009001) (v0) | ❌ Scheda "TOTALE" eliminata: il codice cambia significato | Specifiche 2026 p. 352 |
| 09/12/2026 | Daniela | [RC009001](#RC009001) (v1.0) | 🆕 Reddito esente compensi ippici: min tra totale compensi ippici (RC7/RC8 con codice 3) e 15.000 | Specifiche 2026 p. 352; Istruzioni 2026 p. 53 |
| 09/12/2026 | Daniela | [RC009002](#RC009002) | 🆕 TOTALE = Somma(RC007002+RC008002) - RC009001 | Specifiche 2026 p. 352 |
| 09/12/2026 | Daniela | Sezione V | ✏️ Titolo: bonus tredicesima sostituito da somma che non concorre al reddito e ulteriore detrazione | Istruzioni 2026 pp. 54-55 |
| 09/12/2026 | Daniela | [RC014003-C01](#RC014003), [RC014004-C01](#RC014004) | ✏️ ⚠️ Da rivedere: citano RC014005-RC014007, che cambiano significato | Specifiche 2026 p. 354 |
| 09/12/2026 | Daniela | [RC014005](#RC014005) (v0) | ❌ Scheda "Redditi da lavoro dipendente" eliminata, con i controlli C01-C03 | Specifiche 2026 p. 354 |
| 09/12/2026 | Daniela | [RC014005](#RC014005) (v1.0) | 🆕 ⚠️ Tipologia (N1, vale 1 o 2, punto 718 CU) | Specifiche 2026 p. 354; Istruzioni 2026 p. 56 |
| 09/12/2026 | Daniela | [RC014006](#RC014006) (v0) | ❌ Scheda "Bonus erogato" eliminata, con i controlli C01-C02 | Specifiche 2026 p. 354 |
| 09/12/2026 | Daniela | [RC014006](#RC014006) (v1.0) | 🆕 ⚠️ Redditi di lavoro dipendente (punto 719 CU); 🆕 C03 (ripreso da RC014006-C01), C04 e C05 (ripresi da RC014005-C02, C03) | Specifiche 2026 p. 354; Istruzioni 2026 p. 56 |
| 09/12/2026 | Daniela | [RC014007](#RC014007) (v0) | ❌ Scheda "Restituzione Bonus per assenza dei requisiti" eliminata, con il controllo C01 | Specifiche 2026 p. 354 |
| 09/12/2026 | Daniela | [RC014007](#RC014007) (v1.0) | 🆕 ⚠️ Redditi lavoro sportivo dilettantistico (NP, punto 720 CU) | Specifiche 2026 p. 354; Istruzioni 2026 p. 56 |
| 09/12/2026 | Daniela | [RC014008](#RC014008) (v0) | ❌ Scheda "Giorni bonus" eliminata, con i controlli C01-C04 | Specifiche 2026 p. 354 |
| 09/12/2026 | Daniela | [RC014008](#RC014008) (v1.0) | 🆕 ⚠️ Giorni lavoro dipendente (punto 721 CU); 🆕 C05-C08 (ripresi da RC014008-C01..C04; C05 e C07 ⚠️ da confermare) | Specifiche 2026 p. 354; Istruzioni 2026 p. 56 |
| 09/12/2026 | Daniela | [RC014009](#RC014009) | 🆕 Codice somma che non concorre al reddito (N1, 1 o 2, punto 724 CU) | Specifiche 2026 p. 354; Istruzioni 2026 p. 56 |
| 09/12/2026 | Daniela | [RC014010](#RC014010) | 🆕 ⚠️ Somma che non concorre al reddito (NP, punto 725 CU); 🆕 ⚠️ C01 presente solo con RC014009 = 1 | Specifiche 2026 p. 354; Istruzioni 2026 p. 56 |
| 09/12/2026 | Daniela | [RC015001-C01](#RC015001), [RC015002-C01](#RC015002), [RC015003-C01](#RC015003) | ✏️ ⚠️ Limite 611 (e 571 in RC015002-C01) → 459 (detrazione 458,50 euro) | Istruzioni 2026 p. 57 |
| 09/12/2026 | Daniela | Sezione IX, [RC018001](#RC018001), [RC018002](#RC018002) | 🆕 Nuovo rigo RC18 welfare canoni e spese di manutenzione dei neoassunti: importo (punto 476 CU) e quota esente (min tra RC018001 e 5.000) | Specifiche 2026 p. 355; Istruzioni 2026 p. 59 |
| 09/12/2026 | Daniela | Foglio Calcoli_RC4 | ✏️ B11 tetto 4.000; 🆕 A12-B13 benefit codice 3; ✏️ A15 + codice 3; ❌/🆕 A20-B23 riscritti (limiti per codice 1/2/3, eccedenze 2 e 3) | Specifiche 2026 pp. 65-68 (par. 8.1) |
| 09/12/2026 | Daniela | Foglio Calcoli_RC16 | ✏️ B9: limite agevolazione mance x 0,30 (era 0,25) | Specifiche 2026 p. 69 (par. 8.2); Istruzioni 2026 p. 57 |
| 09/12/2026 | Daniela | Catalogo · BonusSuperioreAlLimite | ❌ Messaggio non più usato | Specifiche 2026 p. 354 |

Riepilogo v1.0: campi modificati 9 (RC004001, RC005006, RC007002, RC007003, RC014003, RC014004, RC015001, RC015002, RC015003); campi eliminati 5 e reinseriti come nuovi perché lo stesso codice ha un altro significato (RC009001, RC014005, RC014006, RC014007, RC014008); altri campi nuovi 5 (RC009002, RC014009, RC014010, RC018001, RC018002). Controlli modificati 5, nuovi 8, eliminati 10. Fogli di calcolo modificati 2 (Calcoli_RC4, Calcoli_RC16). Messaggi eliminati 1. Differenze del report senza effetto sulle schede: nessuna (D01-D05 sono coperte dalle differenze di dettaglio; D16 e D17 compaiono come note e punti aperti).

## Costanti e condizioni

Dal foglio Costanti dell'Excel.

- **`RedditoRC1_Compilato`**: regola in codice C#

<details><summary>Codice</summary>

```csharp
public bool Compilato()
        {
            return
                this.TipoReddito != TipologiaRedditoRC.NonSelezionato ||
                this.IndetDet != IndeterminatoDeterminato.NonSelezionato ||
                this.RedditiLavoroDipendentePensione != 0 ||
                this.AltriDati != 0;
```

</details>

- **`QuadroRC_Compilato`**: regola in codice C#

<details><summary>Codice</summary>

```csharp
public bool Compilato()
{
    return
        this.RigoLavoroDipendente.Any(x => x.Compilato()) ||
        this.RigoPremiRisultato.Any(x => x.Compilato()) ||
        this.CasellaTipoTassazione != TipologiaTassazionePremi.NonSelezionato ||
        this.CasellaControlloCondizioniImpostaSostitutivaVerificate ||
        this.SommeImpostaSostitutivaAssoggettareTassazioneOrdinaria != 0 ||
        this.SommeTassazioneOrdinariaAssoggettareImpostaSostitutiva != 0 ||
        this.ImpostaSostitutivaDebito != 0 ||
        this.EccedenzaImpostaSostitutivaTrattenutaVersata != 0 ||
        this.CasiParticolari != 0 ||
        this.QuotaEsenteFrontalieri != 0 ||
        this.QuotaEsentePensioni != 0 ||
        this.QuotaEsenteLavoroSportivo != 0 ||
        this.SommaDeiRedditiLavoriSocialmenteUtili != 0 ||
        this.SommaDeiRedditi != 0 ||
        this.GiorniLavoroDipendente != 0 ||
        this.GiorniPensione != 0 ||
        this.SommaDeiRedditiAssimilatiLavoroDipendente != 0 ||
        this.RitenuteIrpefSubite != 0 ||
        this.AddizionaleRegionaleAllIrpefTrattenutaDalDatoreLav != 0 ||
        this.AccontoAddizionaleComunaleAllIrpefTrattenutaDalDatore != 0 ||
        this.SaldoAddizionaleComunaleAllIrpefTrattenutaDalDatore != 0 ||
        this.RitenuteAccontoAddizionaleComunaleAllIrpefTrattenuta != 0 ||
        this.RitenutaImpostaSostitutivaRITA != 0 ||
        this.RitenuteLavoriSocialmenteUtiliTrattenuteDalDatoreL != 0 ||
        this.AddizionaleRegionaleAllIrpefTrattenutaDalDatoreLav2 != 0 ||
        this.RigoRC014Compilato() ||
        this.RigoAltroRedditoDipendente.Any(x => x.Compilato()) ||
        this.RigoRC016Compilato() ||
        this.RigoRC017Compilato();
}
```

</details>

- **`Metodo_GestioneTipoErrori_DaRiportoCalcolatrici`**:
  Se presente almeno un errore nel prospetto, allora messaggio "Presenza di errori nel dettaglio del campo {nomeCampoInCuiRiportare}" Se presenti warning nel prospetto, allora messaggio "Presenza di avvertimenti nel dettaglio del campo {nomeCampoInCuiRiportare}"

## header 1

<a id="RC0000000"></a>
### RC0000000 · Verifica dati inseriti/importati nel quadro

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `DatiVerificati`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
1. **RC0000000-C01** · Errore
   Se DatiVerificati=False e QuadroRC_Compilato = TRUE allora errore MessaggiGenericiPF.VerificaDati
   - Messaggio: [`MessaggiGenericiPF.VerificaDati`](#msg-VerificaDati) → "Verifica dati inseriti/importati"

**Note**
- —

## Sezione I
Redditi di lavoro dipendente e assimilati

<a id="RC000000"></a>
### RC000000 ✏️ ⚠️ · Casi particolari

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `CasiParticolari`
- **Formato**: N2
- **Valori ammessi**: Vale 2,4,6,8,9,10,11,12,13,<del>14,15</del>, 16, 17
- **Mono modulo**: SI
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
1. **RC000000-C01** · Errore
   Se QuadroRC_Compilato = FALSE e  casella quadro RC con impegno alla trasmissione compilato allora errore MessaggiGenericiPF.QuadroNonCompilato
   - Messaggio: [`MessaggiGenericiPF.QuadroNonCompilato`](#msg-QuadroNonCompilato) → "Nessun dato presente, eliminare il quadro."
2. **RC000000-C02** · Errore (C)
   (C) Può essere presente solo se è stato compilato almeno uno dei righi da RC1 a RC3 nei quali a colonna 1 è presente il codice 2 o 3 o 4 o 8 o 9 ovvero almeno uno dei righi da RC6 a RC7 per quali non è barrata la casella di colonna 1 “Assegno del coniuge” altrimenti errore QuadroRCMessaggi.CondizionePresenzaCasiParticolari
   - Messaggio: [`QuadroRCMessaggi.CondizionePresenzaCasiParticolari`](#msg-CondizionePresenzaCasiParticolari) → "{0}: E' necessario che almeno un rigo di dettaglio da RC1 a RC3 abbia nel campo 1 (Tipologia Reddito) il codice 2, 3 o 4 ovvero che per almeno uno dei righi RC7 o RC8 non sia barrata la casella di colonna 1 (Assegno del coniuge)"
3. **RC000000-C03** ✏️ · Errore (C)
   (C) Se vale da 2 a 9 e  da 12 a <del>17</del> <ins>13 e da 16 a 17</ins>  deve essere presente il campo 170 del record B (Frontespizio.CodiceStatoEstero) altrimenti errore QuadroRCMessaggi.SeValeDeveEsserePresente "RC000000" "da 2 a 9 e da 12 a <del>17</del><ins>13 e da 16 a 17</ins>" "il campo Codice stato estero nel Frontespizio"
   - Messaggio: [`QuadroRCMessaggi.SeValeDeveEsserePresente`](#msg-SeValeDeveEsserePresente) → "{0}: Se vale {1} deve essere presente {2}"
4. **RC000000-C04** · Errore
   Se ≠ 0,2,4,6,8,9,10,11,12,13,14,15,16,17 allora errore MessaggiGenericiPF.NonValido "RC000000"
   - Messaggio: [`MessaggiGenericiPF.NonValido`](#msg-NonValido) → "{0} non valido"
<!-- ins -->
5. **RC000000-C05** 🆕 · Errore
   Se = 14 allora errore MessaggiGenericiPF.NonValido "RC000000"
   - Messaggio: [`MessaggiGenericiPF.NonValido`](#msg-NonValido) → "{0} non valido"
<!-- /ins -->

**Note**
Valori ammessi:
2 - 	Agevolazione per docenti e ricercatori (i redditi concorrono alla formazione del reddito complessivo nella misura del 10%)
4 - 	Agevolazione per lavoratori impatriati rientrati in Italia ai sensi art.16 D.Lgs 147/2015 e art.1 c.150 e 151 L.232/2016 (i redditi concorrono alla formazione del reddito complessivo nella misura del 50%)
6 - 	Agevolazione per lavoratori impatriati rientrati in Italia ai sensi art.16 D.Lgs 147/2015 (i redditi concorrono alla formazione del reddito complessivo nella misura del 30%)
8 - 	Agevolazione per lavoratori impatriati che hanno trasferito la residenza in Abruzzo, Molise, Campania, Puglia, Basilicata, Calabria, Sardegna e Sicilia ai sensi art.16 c.5-bis D.Lgs 147/2015 (i redditi concorrono alla formazione del reddito complessivo nella misura del 10%)
9 - 	Agevolazione per lavoratori impatriati che rientrano in Italia e possiedono la qualifica di sportivo professionista ai sensi art.16 c.5-quater D.Lgs 147/2015 (i redditi concorrono alla formazione del reddito complessivo nella misura del 50%)
10 - 	Superati i limiti di deducibilità dei contributi per previdenza complementare certificati in più modelli di Certificazione Unica non conguagliati
11 - 	Opzione per la tassazione ordinaria delle somme percepite sotto forma di rendita integrativa temporanea anticipata (RITA)
12 - 	Il beneficio di cui al codice ‘9’ è stato riconosciuto dal datore di lavoro (punto 462 della CU è compilato con il codice 9)
13 -	Agevolazione per lavoratori che hanno trasferito la residenza in Italia prima del 30/04/2019, fruisce in dichiarazione della detassazione del 50%
<del>14 -	Agevolazione per lavoratori che hanno trasferito la residenza in Italia prima del 30/04/2019, fruisce in dichiarazione della detassazione del 90%</del>
<del>15 -	Agevolazione per lavoratori che hanno trasferito la residenza in Italia prima del 2020, fruisce della detassazione del 90%</del>
16 - Nuovo regime agevolativo per lavoratori impatriati ai sensi art.5 co.1,2 e 3 D.Lgs. 209/2023 (i redditi concorrono alla formazione del reddito complessivo entro il limite annuo di 600.000 euro limitatamente al 50% del loro ammontare)
17 - Nuovo regime agevolativo per lavoratori impatriati ai sensi art.5 co.4 D.Lgs. 209/2023 (i redditi concorrono alla formazione del reddito complessivo entro il limite annuo di 600.000 euro limitatamente al 40% del loro ammontare)

<a id="RC001001"></a>
### RC001001 · Tipologia reddito

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `TipoReddito`
- **Formato**: N1
- **Valori ammessi**: Vale da 1 a 4, 7 o 8 o 9
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC001001-C01** · Errore
   Se = vuoto e RC001003 = compilato, allora errore MessaggiGenericiPF.DatoObbligatorioSeCompilata "RC001003"
   - Messaggio: [`MessaggiGenericiPF.DatoObbligatorioSeCompilata`](#msg-DatoObbligatorioSeCompilata) → "Dato obbligatorio se compilata casella {0}"
2. **RC001001-C02** · Errore
   Se (RP72 compilato) E (Non presente alcun rigo con RC001001 = 2) allora errore QuadroRCMessaggi.RigoRP72CompilatoPresenzaRedditoCodice2QuadroRC
   - Messaggio: [`QuadroRCMessaggi.RigoRP72CompilatoPresenzaRedditoCodice2QuadroRC`](#msg-RigoRP72CompilatoPresenzaRedditoCodice2QuadroRC) → "In presenza di valori nel rigo 72 del quadro RP deve essere presente un rigo con codice 2 con almeno un reddito"

**Note**
Valori ammessi:
 - 1 Redditi di pensione
- 2 Redditi di lavoro dipendente e assimilati, trattamenti pensionistici integrativi
- 3 Compensi percepiti per lavori socialmente utili in regime agevolato
- 4 Redditi di lavoro dipendente prestato in qualità di frontaliere
- 7 Redditi di pensione in favore dei superstiti corrisposte agli orfani
- 8 Reddi di lavoro dipendente o assimilati percepiti dai lavoratori sportivi operanti nel settore dilettantistico
- 9 Reddi di lavoro dipendente percepiti dai lavoratori sportivi operanti nel settore professionistico di età inferiore a 23 anni

Replicare per RC2 e RC3

<a id="RC001002"></a>
### RC001002 · Indeterminato/Determinato

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `IndetDet`
- **Formato**: N1
- **Valori ammessi**: Vale 1, 2 o 3
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**:
  Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale  Se RC001001 = 2,3,4,8,9, allora abilita, altrimenti sbianca e blocca (per codice 7 il campo al momento è abilitato sempre)

**Calcoli**
- Se (RC001001=1 o 7) allora RC001002=sbianca e blocca

**Controlli**
1. **RC001002-C01** · Errore (C)
   (C) Se (RC001001=2 o 3 o 4 o 8 o 9) allora RC001002= 1 o 2 altrimenti errore QuadroRCMessaggi.IndetDetObbligatorio
   - Messaggio: [`QuadroRCMessaggi.IndetDetObbligatorio`](#msg-IndetDetObbligatorio) → "Il dato è obbligatorio se la colonna 1 assume i valori 2 o 3 o 4 o 8 o 9"
2. **RC001002-C02** · Errore
   Se (RC001001 non compilato) E (RC001002 compilato) allora errore QuadroRCMessaggi.CompilareTipologiaReddito
   - Messaggio: [`QuadroRCMessaggi.CompilareTipologiaReddito`](#msg-CompilareTipologiaReddito) → "Compilare Tipologia Reddito"

**Note**
Valori ammessi:
- vuoto
- 1 Contratto di lavoro a tempo Indeterminato
- 2 Contratto a termine
- 3 Contratto a chiamata

Replicare per RC2 e RC3

<a id="RC001003AA"></a>
### RC001003AA · Numero CU

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `NumeroCULavoroDipendente`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Riportare il riferimento alla CU collegata al riporto in RC001003A

**Controlli**
- —

**Note**
- —

<a id="RC001003AB"></a>
### RC001003AB · Numero giorni dipendente

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `NumeroGiorniDipendente`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003AB1"></a>
### RC001003AB1 · Periodo lavoro dipendente - Dal

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `PeriodoLavoroDipendenteDal`
- **Formato**: DT
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003AB2"></a>
### RC001003AB2 · Periodo lavoro dipendente - AL

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `PeriodoLavoroDipendenteAl`
- **Formato**: DT
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003AC"></a>
### RC001003AC · Numero giorni  pensione

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `NumeroGiorniPensione`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003AC1"></a>
### RC001003AC1 · Periodo lavoro pensione - Dal

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `PeriodoLavoroPensioneDal`
- **Formato**: DT
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003AC2"></a>
### RC001003AC2 · Periodo lavoro pensione - AL

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `PeriodoLavoroPensioneAl`
- **Formato**: DT
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003AD"></a>
### RC001003AD ⚠️ · Ritenute Irpef - CU021

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `RitenuteIrpefCU21`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003AK"></a>
### RC001003AK ⚠️ · Ritenute Irpef - CU498 (LSU)

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `RitenuteIrpefCU498`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003AF"></a>
### RC001003AF ⚠️ · Addizionale regionale Irpef - CU022

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `AddizionaleRegionaleIrpefCU22`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003AL"></a>
### RC001003AL ⚠️ · Addizionale regionale Irpef - CU499 (LSU)

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `AddizionaleRegionaleIrpefCU499`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003AG"></a>
### RC001003AG ⚠️ · Addizionale comunale Irpef acconto - CU026

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `AddizionaleComunaleIrpefAcconto`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003AH"></a>
### RC001003AH ⚠️ · Addizionale comunale Irpef saldo - CU027

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `AddizionaleComunaleIrpefSaldo`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003AI"></a>
### RC001003AI ⚠️ · Addizionale comunale Irpef acconto AC - CU029

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `AddizionaleComunaleIrpefAccontoAC`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003"></a>
### RC001003 · Redditi (punto 1, 2 e 3 CU n+1)

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RedditiLavoroDipendentePensione`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- arrotonda RC001003A

**Controlli**
- —

**Note**
Replicare per RC2 e RC3

<a id="RC001004"></a>
### RC001004 · Altri dati

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `AltriDati`
- **Formato**: N1
- **Valori ammessi**: Vale 1,2,5,6
- **Mono modulo**: —
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
1. **RC001004-C01** · Errore
   Può assumere '1' se RC001001 vale '1', '2' o '4' altrimenti errore QuadroRCMessaggi.ControlloAltriDati "RC001004" "1" "1,2 o 4"
   - Messaggio: [`QuadroRCMessaggi.ControlloAltriDati`](#msg-ControlloAltriDati) → "{0}: può assumere il valore {1} solo se la tipologia di reddito è {2}"
2. **RC001004-C02** · Errore
   Può assumere '2' se RC001001 vale '1' o '7' altrimenti errore QuadroRCMessaggi.ControlloAltriDati "RC001004" "2" "1,o 7"
   - Messaggio: [`QuadroRCMessaggi.ControlloAltriDati`](#msg-ControlloAltriDati) → "{0}: può assumere il valore {1} solo se la tipologia di reddito è {2}"
3. **RC001004-C03** · Errore
   Se =5 allora errore QuadroRCMessaggi.CampioneNonGestito
   - Messaggio: [`QuadroRCMessaggi.CampioneNonGestito`](#msg-CampioneNonGestito) → "Attenzione il calcolo con relativi abbattimenti per Campione d'Italia non è attualmente gestito"
4. **RC001004-C04** · Errore
   Può assumere '6' se RC001001 vale '2', '8', '9'  altrimenti errore QuadroRCMessaggi.ControlloAltriDati "RC001004" "6 "2 ,8,9"
   - Messaggio: [`QuadroRCMessaggi.ControlloAltriDati`](#msg-ControlloAltriDati) → "{0}: può assumere il valore {1} solo se la tipologia di reddito è {2}"

**Note**
Può assumere i seguenti valori:
- vuoto;
- 1 "Redditi di fonte estera";
- 2 "Pensione ai superstiti di fonte estera";
- 5 "Redditi prodotti in euro dai residenti a Campione d'Italia"
- 6 "Redditi prodotti all’estero in via continuativa e come oggetto esclusivo del rapporto e determinati sulla base delle retribuzioni convenzionali"

Replicare per RC2 e RC3

<a id="RC001003A"></a>
### RC001003A ⚠️ · Redditi (punto 1, 2 e 3 CU n+1)

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `RedditiLavoroDipendentePensioneSupporto`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC001003A-C01** · Errore
   Se =0 E RC001001>0 allora errore QuadroRCMessaggi.InserireRedditoNelRigo
   - Messaggio: [`QuadroRCMessaggi.InserireRedditoNelRigo`](#msg-InserireRedditoNelRigo) → "Inserire il reddito relativo nel rigo"
2. **RC001003A-C02** · Errore
   Se = 0 e RC001003E <>0 allora errore QuadroRCMessaggi.InserireRedditoNelRigo
   - Messaggio: [`QuadroRCMessaggi.InserireRedditoNelRigo`](#msg-InserireRedditoNelRigo) → "Inserire il reddito relativo nel rigo"

**Note**
Replicare per RC2 e RC3

<a id="RC001003B"></a>
### RC001003B ⚠️ · Ritenute IRPEF (punto 21 CU n+1)

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `RitenuteIrpef`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Se riporto Prospetto CU=FALSE allora manuale altrimenti
  se riporto Prospetto CU=TRUE allora (per ogni primo rigo con RC00103A >0  di ogni singola/stessa RC001003AA con - RC001001 = 1  o 2 o 4 o 7 allora riporta RC001003AD; - RC001001 = 3 allora riporta RC001003AK; altrimenti vuoto)

**Controlli**
1. **RC001003B-C01** · Errore (C)
   (C) Se >0 E RC001003=0 allora errore QuadroRCMessaggi.PresenteSeInseritoReddito
   - Messaggio: [`QuadroRCMessaggi.PresenteSeInseritoReddito`](#msg-PresenteSeInseritoReddito) → "Può essere presente solo se inserito un reddito"
2. **RC001003B-C02** · Gravità non indicata ⚠️
   sommaRitenuteAddizionali = RC001003B + RC001003F + RC001003G + RC001003H + RC001003I
3. **RC001003B-C03** · Warning
   Se sommaRitenuteAddizionali > RC001003 allora warning QuadroRCMessaggi.SommaRitenuteEAddizionaliMaggioriDiReddito
   - Messaggio: [`QuadroRCMessaggi.SommaRitenuteEAddizionaliMaggioriDiReddito`](#msg-SommaRitenuteEAddizionaliMaggioriDiReddito) → "La somma delle ritenute e delle addizionali (acconto e saldo) indicate nel singolo rigo non può risultare superiore al campo reddito del medesimo rigo"
4. **RC001003B-C04** · Warning
   Se sommaRitenuteAddizionali = 0 e RC001003 <> 0 allora warning: QuadroRCMessaggi.AssenzaDiRitenute
   - Messaggio: [`QuadroRCMessaggi.AssenzaDiRitenute`](#msg-AssenzaDiRitenute) → "Assenza di ritenute trattenute (acconto e saldo) indicate per il reddito di riferimento"

**Note**
Replicare per RC2 e RC3

PER ANALISI: ATTENZIONE!!! Controllo confermabile su campo tecnico in linea con errore confermabile su campo da modello in rigo RC10

<a id="RC001003C"></a>
### RC001003C ⚠️ · Inizio periodo

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `InizioPeriodo`
- **Formato**: DT
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Se riporto Prospetto CU=FALSE allora manuale altrimenti
- se riporto Prospetto CU=TRUE allora
  SE RC001003AB1 diverso da "vuoto" allora: Per ogni RC00103A >0 di ogni singola/stessa RC001003AA aggiorna solo sul primo rigo: - se RC001001 = 2 e RC001002 = 1 allora riporta RC001003AB1 - se RC001001 = 2 e RC001002 = 2 allora riporta RC001003AB1 solo se non presente per lo stesso RC001003AA un rigo con  RC001002 = 1 - se RC001001 = 8,9 e RC001002 = 1 allora riporta RC001003AB1 - se RC001001 = 8,9 e RC001002 = 2 allora riporta RC001003AB1 solo se non presente per lo stesso RC001003AA un rigo con  RC001002 = 1 - se RC001001 = 3  e RC001002 = 2 allora riporta RC001003AB1 solo se non presente per lo stesso RC001003AA un rigo con  RC001002 = 1 o 2 - se RC001001 = 4  e RC001002 = 1 allora riporta RC001003AB1 - se RC001001 = 4 e RC001002 = 2 allora riporta RC001003AB1 solo se non presente per lo sresso RC001003AA un rigo con  RC001002 = 1; altrimenti non compilare
- SE RC001003AC1 > 0 allora:
  Per ogni RC00103A >0 di ogni singola/stessa RC001003AA: - se RC001001 = 1 allora riporta RC001003AC1 - se RC001001 = 7 allora riporta RC001003AC1 altrimenti non compilare

**Controlli**
1. **RC001003C-C01** · Errore
   Se >31/12/n allora errore MessaggiGenericiPF.NoMaggioreDi, "Inizio periodo" "31/12/n"
   - Messaggio: `MessaggiGenericiPF.NoMaggioreDi` → messaggio non presente nel catalogo ⚠️
2. **RC001003C-C02** · Errore
   Se <01/01/n allora errore MessaggiGenericiPF.NoInferioreDi, "Inizio periodo"1/1/n"
   - Messaggio: [`MessaggiGenericiPF.NoInferioreDi`](#msg-NoInferioreDi) → "{0}: Non pu&ograve; essere inferiore di  {1}"
3. **RC001003C-C03** · Errore
   Se =0 e RC001003D>0 allora errore MessaggiGenericiPF.ObbligatorioSePresente, "Inizio periodo", "Fine periodo"
   - Messaggio: `MessaggiGenericiPF.ObbligatorioSePresente` → messaggio non presente nel catalogo ⚠️
4. **RC001003C-C04** · Errore
   Se almeno un rigo senza Date e almeno uno con Date allora errore QuadroRCMessaggi.UtilizzareDate
   - Messaggio: [`QuadroRCMessaggi.UtilizzareDate`](#msg-UtilizzareDate) → "Utilizzare le date per ogni periodo o per nessuno"

**Note**
Replicare per RC2 e RC3

<a id="RC001003D"></a>
### RC001003D ⚠️ · Fine periodo

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `FinePeriodo`
- **Formato**: DT
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Se riporto Prospetto CU=FALSE allora manuale altrimenti
- se riporto Prospetto CU=TRUE allora
  SE RC001003AB2 diverso da "vuoto" allora: Per ogni RC00103A >0 di ogni singola/stessa RC001003AA aggiorna solo sul primo rigo: - se RC001001 = 2 e RC001002 = 1 allora riporta RC001003AB2 - se RC001001 = 2 e RC001002 = 2 allora riporta RC001003AB2 solo se non presente per lo stresso RC001003AA un rigo con  RC001002 = 1 - se RC001001 = 8,9 e RC001002 = 1 allora riporta RC001003AB2 - se RC001001 = 8,9 e RC001002 = 2 allora riporta RC001003AB2 solo se non presente per lo stresso RC001003AA un rigo con  RC001002 = 1 - se RC001001 = 3  e RC001002 = 2 allora riporta RC001003AB2solo se non presente per lo stesso RC001003AA un rigo con  RC001002 = 1 o 2 - se RC001001 = 4  e RC001002 = 1 allora riporta RC001003AB2 - se RC001001 = 4 e RC001002 = 2 allora riporta RC001003AB2 solo se non presente per lo sresso RC001003AA un rigo con  RC001002 = 1; altrimenti non compilare
- SE RC001003AC2 > 0 allora:
  Per ogni RC00103A >0 di ogni singola/stessa RC001003AA: - se RC001001 = 1 allora riporta RC001003AC2 - se RC001001 = 7 allora riporta RC001003AC2 altrimenti non compilare

**Controlli**
1. **RC001003D-C01** · Errore
   Se > 31/12/n allora errore MessaggiGenericiPF.NoMaggioreDi, "Fine periodo" "31/12/n"
   - Messaggio: `MessaggiGenericiPF.NoMaggioreDi` → messaggio non presente nel catalogo ⚠️
2. **RC001003D-C02** · Errore
   Se < 01/01/n allora errore MessaggiGenericiPF.NonPuoEssereInferioreDiP, "Inizio periodo"  "1/1/n"
   - Messaggio: [`MessaggiGenericiPF.NonPuoEssereInferioreDiP`](#msg-NonPuoEssereInferioreDiP) → "Non può essere inferiore a {0}"
3. **RC001003D-C03** · Errore
   Se <RC001003C allora errore "MessaggiGenericiPF.NonPuoEssereInferioreDiP, "Inizio periodo"
   - Messaggio: [`MessaggiGenericiPF.NonPuoEssereInferioreDiP`](#msg-NonPuoEssereInferioreDiP) → "Non può essere inferiore a {0}"
4. **RC001003D-C04** · Errore
   Se = 0 e RC001003C>0 allora errore MessaggiGenericiPF.ObbligatorioSePresente, "Fine periodo", "Inizio periodo"
   - Messaggio: `MessaggiGenericiPF.ObbligatorioSePresente` → messaggio non presente nel catalogo ⚠️

**Note**
Replicare per RC2 e RC3

<a id="RC001003EA"></a>
### RC001003EA · —

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `GiorniLavorati`
- **Formato**: —
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: —
- **Modificabile**: —
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC001003E"></a>
### RC001003E ⚠️ · GIORNI

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `GiorniLavoratiCU`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: SI se Riporto prospetto CU = false e (RC001003C=0 o RC001003D=0)
- **Regole Frontend**:
  Se RiportaProspetto36 = TRUE, allora campo bloccato, Se RC001003C > 0 e RC001003D > 0, allora calcolato; altrimenti manuale

**Calcoli**
- SE RC001003AB > 0 allora:
  Per ogni RC00103A >0 di ogni singola/stessa RC001003AA aggiorna solo sul primo rigo: - se RC001001 = 2 e RC001002 = 1 allora riporta RC001003AB - se RC001001 = 2 e RC001002 = 2 allora riporta RC001003AB solo se non presente per lo stesso RC001003AA un rigo con  RC001002 = 1 - se RC001001 = 8,9 e RC001002 = 1 allora riporta RC001003AB - se RC001001 = 8,9 e RC001002 = 2 allora riporta RC001003AB solo se non presente per lo stesso RC001003AA un rigo con  RC001002 = 1 - se RC001001 = 3  e RC001002 = 2 allora riporta RC001003AB solo se non presente per lo stesso RC001003AA un rigo con  RC001002 = 1 o 2  o RC001001 = 1 o 7 - se RC001001 = 4  e RC001002 = 1 allora riporta RC001003AB - se RC001001 = 4 e RC001002 = 2 allora riporta RC001003AB solo se non presente per lo sresso RC001003AA un rigo con  RC001002 = 1; Altrimenti se RC001003AB = "vuoto" allora minimo(365;RC001003D - RC001003C+1)
- SE RC001003AC > 0 allora:
  Per ogni RC00103A >0 di ogni singola/stessa RC001003AA: - se RC001001 = 1 allora riporta RC001003AC - se RC001001 = 7 allora riporta RC001003AC Altrimenti se RC001003AC = "vuoto" allora minore(365;RC001003D - RC001003C+1)

**Controlli**
1. **RC001003E-C01** · Errore
   Se >365 allora errore MessaggiGenericiPF.NonPuoEssereMaggioreDiP  "365"
   - Messaggio: [`MessaggiGenericiPF.NonPuoEssereMaggioreDiP`](#msg-NonPuoEssereMaggioreDiP) → "Non può essere maggiore di {0}"
2. **RC001003E-C02** · Warning
   Se =0 E RC001003>0 allora warning MessaggiGenericiPF.DatoObbligatorioSePresente "reddito"
   - Messaggio: [`MessaggiGenericiPF.DatoObbligatorioSePresente`](#msg-DatoObbligatorioSePresente) → "Dato obbligatorio se presente {0}"
3. **RC001003E-C03** · Warning
   Se RC001003C = 0 E RC001003D = 0 e RC001003E > 0 e somma dei GiorniLavoratiCU > 365, allora warning QuadroRCMessaggi.VerificareNonSovrapposizione
   - Messaggio: [`QuadroRCMessaggi.VerificareNonSovrapposizione`](#msg-VerificareNonSovrapposizione) → "Verificare autonomamente la non sovrapposizione dei periodi"
4. **RC001003E-C04** · Errore
   Se ≠ 0 e RedditoRC1_Compilato = FALSE e RC001003G = 0 e RC001003F = 0 e RC001003I = 0  e RC001003B = 0 e RC001003H= 0, allora errore QuadroRCMessaggi.PresenzaGiorniInAssenzaAltriCampi
   - Messaggio: [`QuadroRCMessaggi.PresenzaGiorniInAssenzaAltriCampi`](#msg-PresenzaGiorniInAssenzaAltriCampi) → "Presenza di giorni lavorativi in assenza degli altri campi del rigo"

**Note**
vale da 0 a 365

Replicare per RC2 e RC3

PER ANALISI: I calcoli gestiscono anche il caso di anno bisestile

<a id="RC001003F"></a>
### RC001003F ⚠️ · Ritenute addizionale regionale (punto 22 CU n+1)

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `AddizionaleRegionale`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Se riporto Prospetto CU=FALSE allora manuale altrimenti
- se riporto Prospetto CU=TRUE allora
  per ogni primo rigo con RC00103A >0  di ogni singola/stessa RC001003AA con - RC001001 = 1  o 2 o 4 o 7 o 8 o 9 allora riporta RC001003AF; - RC001001 = 3 allora riporta RC001003AL; altrimenti vuoto

**Controlli**
1. **RC001003F-C01** · Errore (C)
   (C) Se >0 E RC001003=0 allora errore QuadroRCMessaggi.PresenteSeInseritoReddito
   - Messaggio: [`QuadroRCMessaggi.PresenteSeInseritoReddito`](#msg-PresenteSeInseritoReddito) → "Può essere presente solo se inserito un reddito"

**Note**
Replicare per RC2 e RC3

PER ANALISI: ATTENZIONE!!! Controllo confermabile su campo tecnico in linea con errore confermabile su campo da modello in rigo RC10

<a id="RC001003G"></a>
### RC001003G ⚠️ · Ritenute acconto addizionale comunale n (punto 26 CU n+1)

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `AccontoAddizionaleComunale`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Se riporto Prospetto CU=FALSE allora manuale altrimenti
- se riporto Prospetto CU=TRUE allora
  per ogni primo rigo con RC00103A >0  di ogni singola/stessa RC001003AA con RC001001 = 1  o 2 o 4 o 7 o 8 o 9 allora riporta RC001003AG altrimenti vuoto

**Controlli**
1. **RC001003G-C01** · Errore (C)
   (C) Se >0 E RC001003=0 allora errore QuadroRCMessaggi.PresenteSeInseritoReddito
   - Messaggio: [`QuadroRCMessaggi.PresenteSeInseritoReddito`](#msg-PresenteSeInseritoReddito) → "Può essere presente solo se inserito un reddito"
2. **RC001003G-C02** · Warning
   Se RC001001 = 3 E (RC001003G <>0 oppure RC001003H <> 0 oppure RC001003I <> 0) allora Warning QuadroRCMessaggi.AddizionaliComunaliNonPreviste
   - Messaggio: [`QuadroRCMessaggi.AddizionaliComunaliNonPreviste`](#msg-AddizionaliComunaliNonPreviste) → "Addizionali comunali non previste rif. lavori socialmente utili - Verificare il tipo reddito"

**Note**
Replicare per RC2 e RC3

PER ANALISI: ATTENZIONE!!! Controllo confermabile su campo tecnico in linea con errore confermabile su campo da modello in rigo RC10

<a id="RC001003H"></a>
### RC001003H ⚠️ · Ritenute saldo addizionale comunale n (punto 27 CU n+1)

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `SaldoAddizionaleComunale`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Se riporto Prospetto CU=FALSE allora manuale altrimenti
- se riporto Prospetto CU=TRUE allora
  per ogni primo rigo con RC00103A >0  di ogni singola/stessa RC001003AA con RC001001 = 1  o 2 o 4 o 7 o 8 o 9 allora riporta RC001003AH altrimenti vuoto

**Controlli**
1. **RC001003H-C01** · Errore (C)
   (C) Se >0 E RC001003=0 allora errore QuadroRCMessaggi.PresenteSeInseritoReddito
   - Messaggio: [`QuadroRCMessaggi.PresenteSeInseritoReddito`](#msg-PresenteSeInseritoReddito) → "Può essere presente solo se inserito un reddito"

**Note**
Replicare per RC2 e RC3

PER ANALISI: ATTENZIONE!!! Controllo confermabile su campo tecnico in linea con errore confermabile su campo da modello in rigo RC10

<a id="RC001003I"></a>
### RC001003I ⚠️ · Ritenute acconto addizionale comunale n+1 (punto 29 CU n+1)

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `RitenuteAccontoAddizionaleComunale`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Se riporto Prospetto CU=FALSE allora manuale altrimenti
- se riporto Prospetto CU=TRUE allora
  per ogni primo rigo con RC00103A >0  di ogni singola/stessa RC001003AA con RC001001 = 1  o 2 o 4 o 7 o 8 o 9 allora riporta RC001003AI altrimenti vuoto

**Controlli**
1. **RC001003I-C01** · Errore (C)
   (C) Se >0 E RC001003=0 allora errore QuadroRCMessaggi.PresenteSeInseritoReddito
   - Messaggio: [`QuadroRCMessaggi.PresenteSeInseritoReddito`](#msg-PresenteSeInseritoReddito) → "Può essere presente solo se inserito un reddito"

**Note**
Replicare per RC2 e RC3

PER ANALISI: ATTENZIONE!!! Controllo confermabile su campo tecnico in linea con errore confermabile su campo da modello in rigo RC10

<a id="riga-32"></a>
### (senza codice) · Pulsante aggiungi reddito

- **Tipologia campo**: pulsante
- **Campo Applicativo**: —
- **Formato**: —
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: —
- **Modificabile**: —
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="riga-33"></a>
### (senza codice) · Pulsante elimina reddito

- **Tipologia campo**: pulsante
- **Campo Applicativo**: —
- **Formato**: —
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: —
- **Modificabile**: —
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC004001AA"></a>
### RC004001AA · Numero CU

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `NumeroCUPremiRisultato`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Riportare il riferimento alla CU collegata al riporto in RC004001

**Controlli**
- —

**Note**
- —

<a id="RC004001"></a>
### RC004001 · Codice

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `Codice`
- **Formato**: N1
- **Valori ammessi**: Vale 1 o 2 o 3 o 4
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC004001-C01** · Warning
   Se >0 e ( RC004002 = 0) e (RC004003 = 0) e (RC004004  = 0) e (RC004005  = 0) e (RC004006 = 0), allora  warning QuadroRCMessaggi.PresenzaCodiceAssenzaDatiColonneDa2a6 "RC004001"
   - Messaggio: [`QuadroRCMessaggi.PresenzaCodiceAssenzaDatiColonneDa2a6`](#msg-PresenzaCodiceAssenzaDatiColonneDa2a6) → "{0}: Presenza di codice in assenza di dati nelle colonne da 2 a 6"
2. **RC004001-C02** · Errore
   Se =0 E (almeno uno dei campi RC004002, RC004003, RC004004, RC004005, RC004006 compilato) allora errore QuadroRCMessaggi.ObbligatorioSePresenteColonneDa2a6 "RC004001"
   - Messaggio: [`QuadroRCMessaggi.ObbligatorioSePresenteColonneDa2a6`](#msg-ObbligatorioSePresenteColonneDa2a6) → "{0}: Obbligatorio se risulta presente almeno una delle colonne da 2 a 6"

**Note**
Valori ammessi:
- vuoto
- 1 "Se limite dell'importo dei premi di risultato da assoggettare ad agevolazione è pari a 3.000 euro"
- 2 "Se limite dell'importo dei premi di risultato da assoggettare ad agevolazione è pari a 4.000 euro"
- 3 "Se limite dell'importo dei premi di risultato da assoggettare ad agevolazione è pari a 5.000 euro"
- 4 (descrizione da definire)

<a id="RC004002"></a>
### RC004002 · Somme tassazione ordinaria

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `SommeTassazioneOrdinaria`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC004003"></a>
### RC004003 · Somme imposta sostitutiva

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `SommeImpostaSostitutiva`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC004003-C01** · Errore (C)
   (C) Se =0 E caselle 21, 22, 23, 24 del record B non impostate (quindi dichiarazione ordinaria, tardiva o omessa) E RC004004>0 allora errore QuadroRCMessaggi.ObbligatorioSePresenteImportoCol4 "RC004003"
   - Messaggio: [`QuadroRCMessaggi.ObbligatorioSePresenteImportoCol4`](#msg-ObbligatorioSePresenteImportoCol4) → "{0}: Obbligatorio in presenza di importo nella colonna 4"

**Note**
- —

<a id="RC004003A"></a>
### RC004003A ⚠️ · Ritenute imposta sostitutiva da 730

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `RitenuteImpostaSostitutivaDa730`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: vincolato
- **Modificabile**: SI
- **Regole Frontend**: Se RiportaProspetto36 = TRUE o TipoDichiarazione = ordinaria, omessa o tardiva, allora blocca; altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC004003A-C01** · Errore
   Se > 0 e caselle 21, 22, 23, 24 del record B non impostate (quindi dichiarazione ordinaria, tardiva o omessa) , allora errore QuadroRCMessaggi.PresenteSoloSeCorrettivaIntegrativa "RC004004"
   - Messaggio: [`QuadroRCMessaggi.PresenteSoloSeCorrettivaIntegrativa`](#msg-PresenteSoloSeCorrettivaIntegrativa) → "{0}: 'Ritenute imposta sostitutiva da 730': Può essere presente solo se la dichiarazione è Correttiva nei termini, Integrativa a favore, integrativa o integrativa art. 2 co. 8-ter DPR 322/98"

**Note**
- —

<a id="RC004004"></a>
### RC004004 · Ritenute imposta sostitutiva

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RitenuteImpostaSostitutiva`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC004004-C01** · Errore (C)
   (C) Se >0 E caselle 21, 22, 23, 24 del record B non impostate (quindi dichiarazione non correttiva e non integrativa) E RC004003=0 allora errore QuadroRCMessaggi.PresenteSoloSeImportoCol3 "RC004004"
   - Messaggio: [`QuadroRCMessaggi.PresenteSoloSeImportoCol3`](#msg-PresenteSoloSeImportoCol3) → "{0}: Può essere presente solo in presenza di importo nella colonna 3"
2. **RC004004-C02** · Warning
   Se RC004003A > 0 e RC004003A > RC004004, allora warning QuadroRCMessaggi.ImportoMaggioreRitenuteImpostaSostitutiva730 "RC004004"
   - Messaggio: [`QuadroRCMessaggi.ImportoMaggioreRitenuteImpostaSostitutiva730`](#msg-ImportoMaggioreRitenuteImpostaSostitutiva730) → "{0}: L'importo indicato deve essere maggiore o uguale all'importo indicato nel campo 'Ritenute Imposta Sostitutiva da 730'"
3. **RC004004-C03** · Warning
   Se RC004003A > 0, allora warning, QuadroRCMessaggi.ImpostaSostitutiva730IndicareCol4
   - Messaggio: [`QuadroRCMessaggi.ImpostaSostitutiva730IndicareCol4`](#msg-ImpostaSostitutiva730IndicareCol4) → "L'imposta sostitutiva trattenuta nel 730 va indicata in questo campo"

**Note**
- —

<a id="RC004005"></a>
### RC004005 · Benefit

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `Benefit`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC004006"></a>
### RC004006 · Benefit a tassazione ordinaria

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `BenefitTassazioneOrdinaria`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="riga-42"></a>
### (senza codice) · Pulsante aggiungi premio risultato

- **Tipologia campo**: pulsante
- **Campo Applicativo**: —
- **Formato**: —
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: —
- **Modificabile**: —
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="riga-43"></a>
### (senza codice) · Pulsante elimina premio risultato

- **Tipologia campo**: pulsante
- **Campo Applicativo**: —
- **Formato**: —
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: —
- **Modificabile**: —
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC004007"></a>
### RC004007 · Opzione o rettifica - Tass. Ord.

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `CasellaTipoTassazione`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: Campo alternativo a RC004008

**Calcoli**
- —

**Controlli**
1. **RC004007-C01** · Errore
   Se =0 E (RC004002>0 o RC004003>0 o RC004004>0) E RC004008=0 E RC004009=0 allora errore QuadroRCMessaggi.DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisiti "RC004007 e RC004008"
   - Messaggio: [`QuadroRCMessaggi.DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisiti`](#msg-DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisiti) → "{0}: Dato obbligatorio se risulta compilato almento uno degli importi in colonna 2, colonna 3 o colonna 4 e non è stata selezionata la casella 9 (Assenza requisiti)"
2. **RC004007-C02** · Errore
   SE (RC004007>0 o RC004008>0) E (RC004002 + RC004003 + RC004004 + RC004005) = 0 allora errore QuadroRCMessaggi.NonSelezionabileSeNonCompilato  'RC004007 e RC004008" "almeno uno degli importi nelle colonne da 2 a 5'
   - Messaggio: [`QuadroRCMessaggi.NonSelezionabileSeNonCompilato`](#msg-NonSelezionabileSeNonCompilato) → "{0}: Non può essere selezionato se non risulta compilato {1}"

**Note**
- —

<a id="RC004008"></a>
### RC004008 · Opzione o rettifica - Tass. Sost.

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `CasellaTipoTassazione`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: Campo alternativo a RC004007

**Calcoli**
- —

**Controlli**
1. **RC004008-C01** · Errore
   Se =0 E (RC004002>0 o RC004003>0 o RC004004>0) E RC004007=0 E RC004009=0 allora errore QuadroRCMessaggi.DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisiti "RC004007 e RC004008"
   - Messaggio: [`QuadroRCMessaggi.DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisiti`](#msg-DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisiti) → "{0}: Dato obbligatorio se risulta compilato almento uno degli importi in colonna 2, colonna 3 o colonna 4 e non è stata selezionata la casella 9 (Assenza requisiti)"

**Note**
- —

<a id="RC004009"></a>
### RC004009 · Assenza Requisiti

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `CasellaControlloCondizioniImpostaSostitutivaVerificate`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
1. **RC004009-C01** · Warning
   Se = FALSE e RC004008>0 allora warning QuadroRCMessaggi.BarrareSeModificataTassazioneDatorePerNonPossessoRequisiti "RC004009"
   - Messaggio: [`QuadroRCMessaggi.BarrareSeModificataTassazioneDatorePerNonPossessoRequisiti`](#msg-BarrareSeModificataTassazioneDatorePerNonPossessoRequisiti) → "{0}: Barrare la casella se si intende modificare la tassazione agevolata operata dal datore di lavoro perché non si è in possesso dei requisiti previsti ad esempio:                      1) Nell'anno precedente sono stati percepiti redditi di lavoro dipendente di importo superiore a 80.000 Euro;                     2) premio di produzione erogato non in forza di un contratto di secondo livello"
2. **RC004009-C02** · Errore
   Se = TRUE e RC004008 = TRUE, allora errore QuadroRCMessaggi.CampiIncompatibili
   - Messaggio: [`QuadroRCMessaggi.CampiIncompatibili`](#msg-CampiIncompatibili) → "I campi "Assenza requisiti" e "Tassazione sostitutiva" sono tra loro incompatibili"

**Note**
- —

<a id="RC004010"></a>
### RC004010 · Somme assoggettate ad imposta sostitutiva da assoggettare a tassazione ordinaria

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `SommeImpostaSostitutivaAssoggettareTassazioneOrdinaria`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Vedi tab Calcoli_RC4

**Controlli**
- —

**Note**
- —

<a id="RC004011"></a>
### RC004011 · Somme assoggettate a tassazione ordinaria da assoggettare ad imposta sostitutiva

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `SommeTassazioneOrdinariaAssoggettareImpostaSostitutiva`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Vedi tab Calcoli_RC4

**Controlli**
- —

**Note**
- —

<a id="RC004012"></a>
### RC004012 · Imposta sostitutiva a debito

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `ImpostaSostitutivaDebito`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Vedi tab Calcoli_RC4

**Controlli**
- —

**Note**
- —

<a id="RC004013"></a>
### RC004013 · Eccedenza di imposta sostitutiva trattenuta e/o versata

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `EccedenzaImpostaSostitutivaTrattenutaVersata`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Vedi tab Calcoli_RC4

**Controlli**
- —

**Note**
- —

<a id="RC005001"></a>
### RC005001 · Quota esente frontalieri

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `QuotaEsenteFrontalieri`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Calcolare “Totale redditi frontalieri”= somma (importi indicati nella colonna 3 dei righi da RC1 a RC3, per i quali è stato riportato il codice 4 nella colonna 1):
  - se il “Totale redditi frontalieri” ≥ 10000 euro allora RC005001= 10000; - se il “Totale redditi frontalieri” < 10000 euro allora RC005001=“Totale redditi frontalieri”

**Controlli**
- —

**Note**
Non puo' essere superiore a 7.500
PER ANALISI: puo' essere presente se c'è almeno un codice 4 in colonna 1

<a id="RC005002"></a>
### RC005002 · Quota esente dipendente Campione d'Italia

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `QuotaEsenteCampioneDItalia`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- =0 (non gestito)

**Controlli**
- —

**Note**
Casistica non gestita: bloccata da errore bloccante se RC001004=5 (vale anche per RC002004, RC003004 di ogni modulo)

<a id="RC005003"></a>
### RC005003 · Quota esente pensioni

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `QuotaEsentePensioni`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- = minore (1.000 ; somma importi indicati nella colonna 3 da RC1 a RC3, per i quali è stato riportato il codice 7 nella colonna 1 e colonna 4 non vale 5)

**Controlli**
- —

**Note**
PER ANALISI: non viene considerato il paragrafo "CAMPIONE D'ITALIA "

<a id="RC005004"></a>
### RC005004 · Quota esente lavoro sportivo

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `QuotaEsenteLavoroSportivo`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Vedi TAB LavoroSportivo

**Controlli**
- —

**Note**
- —

<a id="RC005005"></a>
### RC005005 · (di cui L.S.U.)

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `SommaDeiRedditiLavoriSocialmenteUtili`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- =somma (RC001003 + RC002003 + RC003003) di tutti i moduli per i quali la colonna 1 da RC001 a RC003 è uguale a 3

**Controlli**
- —

**Note**
- —

<a id="RC005006"></a>
### RC005006 ⚠️ · TOTALE

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `SommaDeiRedditi`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- =somma Se Positivo (RC001003 + RC002003 + RC003003) di tutti i moduli + RC004010 – RC004011  + RC016008 - RC016009 – RC005001 - RC005002 - RC005003 - RC005004 + RC017003 - RC017004 + RC018001 - RC018002 ⚠️

**Controlli**
- —

**Note**
- —

<a id="RC006001"></a>
### RC006001 · Periodo di lavoro - Lavoro dipendente

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `GiorniLavoroDipendente`
- **Formato**: NP
- **Valori ammessi**: Vale da 1 a 365
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- In linea generale vengono calcolati i numeri di giorni in base alle date di Inizio e date Fine inserite ed eventuali righi con Numero giorni. Vengono poi suddivisi i giorni tra lavoro dipendente e pensione in base alle tipologie reddito (PER ACCORDO TRA ANALISI/PRODUZIONE riscrittura analisi 2022, non dettagliati i calcoli)

**Controlli**
1. **RC006001-C01** · Errore
   Se RC006001 > 0 e TipologiaReddito<> 2,3,4, 8,9, allora errore QuadroRCMessaggi.Giorni "lavoro dipendente" "2,3,4,8,9"
   - Messaggio: [`QuadroRCMessaggi.Giorni`](#msg-Giorni) → "Il numero di giorni di {0} può essere presente solo se è presente un reddito nella sezione I per il quale la relativa casella di colonna 1 abbia uno dei seguenti valori: {1}"
2. **RC006001-C02** · Errore
   Se RC006001 + RC006002 > 365 e se RC006001 <> 0 allora Errore QuadroRCMessaggi.TotaleGiorniMaggiore365 "RC006001"
   - Messaggio: [`QuadroRCMessaggi.TotaleGiorniMaggiore365`](#msg-TotaleGiorniMaggiore365) → "{0}: La somma dei giorni di lavoro dipendente e dei giorni di pensione non può essere superiore a 365"

**Note**
Vale da 1 a 365
PER ANALISI: max 365 (anche se anno bisestile) e puo' essere presente solo se è presente un reddito nella sezione I per il quale la relativa casella di colonna 1 assume uno dei seguenti valori: 2, 3, 4

<a id="RC006002"></a>
### RC006002 · Periodo di lavoro - Pensione

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `GiorniPensione`
- **Formato**: NP
- **Valori ammessi**: Vale da 1 a 365
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- In linea generale vengono calcolati i numeri di giorni in base alle date di Inizio e date Fine inserite ed eventuali righi con Numero giorni. Vengono poi suddivisi i giorni tra lavoro dipendente e pensione in base alle tipologie reddito (PER ACCORDO TRA ANALISI/PRODUZIONE riscrittura analisi 2022, non dettagliati i calcoli)

**Controlli**
1. **RC006002-C01** · Errore
   Se RC006002 > 0 e TipologiaReddito non  è = a 1,7 allora errore QuadroRCMessaggi.Giorni "pensione" "1,7'
   - Messaggio: [`QuadroRCMessaggi.Giorni`](#msg-Giorni) → "Il numero di giorni di {0} può essere presente solo se è presente un reddito nella sezione I per il quale la relativa casella di colonna 1 abbia uno dei seguenti valori: {1}"
2. **RC006002-C02** · Errore
   Se RC006001 + RC006002 > 365 e se RC006001 = 0 allore Errore "QuadroRCMessaggi.TotaleGiorniMaggiore365 "RC006002"
   - Messaggio: [`QuadroRCMessaggi.TotaleGiorniMaggiore365`](#msg-TotaleGiorniMaggiore365) → "{0}: La somma dei giorni di lavoro dipendente e dei giorni di pensione non può essere superiore a 365"

**Note**
Vale da 1 a 365
PER ANALISI: max 365 (anche se anno bisestile) e puo' essere presente solo se è presente un reddito nella sezione I per il quale la relativa casella di colonna 1 assume uno dei seguenti valori: 1 o 7

## Sezione II
Altri redditi assimilati a quelli di lavoro dipendente

<a id="RC001003AE"></a>
### RC001003AE · Numero CU Altri redditi

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `NumeroCUAltroRedditoDipendente`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Riportare il riferimento alla CU collegata a RC007002 SOLO SE c'è riporto in RC007002 altrimenti 0

**Controlli**
- —

**Note**
- —

<a id="RC007001"></a>
### RC007001 · Ass. Coniuge

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `CasellaAssegniPeriodiciPercepitiDalConiuge`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC007001-C01** · Errore
   Se = TRUE e RC007002=0 allora errore QuadroRCMessaggi.CondizioneCasellaAssegniPresente
   - Messaggio: [`QuadroRCMessaggi.CondizioneCasellaAssegniPresente`](#msg-CondizioneCasellaAssegniPresente) → "Può essere barrata solo se è presente un importo nella colonna 2 del rigo"

**Note**
Replicare per RC8

<a id="RC007002"></a>
### RC007002 · Redditi (punto 4 , 5 e 480 CU n+1)

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RedditoAssimilatoLavoroDipendente`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
Replicare per RC8

<a id="RC007002A"></a>
### RC007002A ⚠️ · Ritenute IRPEF (punto 21 CU n+1)

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `AltreRitenuteIrpef`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da prospetto
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Se riporto Prospetto CU=FALSE allora manuale.
- Se riporto Prospetto CU=TRUE allora
  se RC001003AE >0 e RC001003AA = RC001003AE e RC001003B = 0 allora riporta RC001003AD in RC007002A per ogni primo rigo con RC007002 >0 della stessa RC001003AE

**Controlli**
1. **RC007002A-C01** · Errore (C)
   (C) Se > 0 E RC007002 = 0 allora errore QuadroRCMessaggi.PresenteSeInseritoReddito
   - Messaggio: [`QuadroRCMessaggi.PresenteSeInseritoReddito`](#msg-PresenteSeInseritoReddito) → "Può essere presente solo se inserito un reddito"
2. **RC007002A-C02** · Gravità non indicata ⚠️
   Calcolare sommaRitenuteAddizionali = RC007002A + RC007002B + RC007002C + RC007002D + RC007002E
3. **RC007002A-C03** · Warning
   Se sommaRitenuteAddizionali > RC007002 allora warning QuadroRCMessaggi.RitenuteEAddizionaliMaggioriDiCampoReddito,
   - Messaggio: [`QuadroRCMessaggi.RitenuteEAddizionaliMaggioriDiCampoReddito`](#msg-RitenuteEAddizionaliMaggioriDiCampoReddito) → "La somma delle ritenute e delle addizionali (acconto e saldo) indicate nel singolo rigo non può risultare superiore al campo reddito del medesimo rigo"
4. **RC007002A-C04** · Warning
   Se sommaRitenuteAddizionali = 0 e RC007002 <> 0  allora warning QuadroRCMessaggi.AssenzaDiRitenute
   - Messaggio: [`QuadroRCMessaggi.AssenzaDiRitenute`](#msg-AssenzaDiRitenute) → "Assenza di ritenute trattenute (acconto e saldo) indicate per il reddito di riferimento"

**Note**
Replicare per RC8

PER ANALISI: ATTENZIONE!!! Controllo confermabile su campo tecnico in linea con errore confermabile su campo da modello in rigo RC10

<a id="RC007002B"></a>
### RC007002B ⚠️ · Ritenute addizionale regionale (punto 22 CU n+1)

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `AltreAddizionaleRegionale`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da prospetto
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Se riporto Prospetto CU=FALSE allora manuale.
- Se riporto Prospetto CU=TRUE allora
  se RC001003AE >0 e RC001003AA = RC001003AE e RC001003F = 0 allora riporta RC001003AF in RC007002B per ogni primo rigo con RC007002 >0 della stessa RC001003AE

**Controlli**
1. **RC007002B-C01** · Errore (C)
   (C) Se > 0 e RC007002 = 0 allora errore QuadroRCMessaggi.PresenteSeInseritoReddito
   - Messaggio: [`QuadroRCMessaggi.PresenteSeInseritoReddito`](#msg-PresenteSeInseritoReddito) → "Può essere presente solo se inserito un reddito"

**Note**
Replicare per RC8

PER ANALISI: ATTENZIONE!!! Controllo confermabile su campo tecnico in linea con errore confermabile su campo da modello in rigo RC10

<a id="RC007002C"></a>
### RC007002C ⚠️ · Ritenute acconto addizionale comunale n (punto 26 CU n+1)

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `AltreAccontoAddizionaleComunale`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da prospetto
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Se riporto Prospetto CU=FALSE allora manuale.
- Se riporto Prospetto CU=TRUE allora
  se RC001003AE >0 e RC001003AA = RC001003AE e RC001003G = 0 allora riporta RC001003AG in RC007002C per ogni primo rigo con RC007002 >0 della stessa RC001003AE

**Controlli**
1. **RC007002C-C01** · Errore (C)
   (C) Se > 0 e RC007002 = 0 allora errore 'QuadroRCMessaggi.PresenteSeInseritoReddito
   - Messaggio: [`QuadroRCMessaggi.PresenteSeInseritoReddito`](#msg-PresenteSeInseritoReddito) → "Può essere presente solo se inserito un reddito"

**Note**
Replicare per RC8

PER ANALISI: ATTENZIONE!!! Controllo confermabile su campo tecnico in linea con errore confermabile su campo da modello in rigo RC10

<a id="RC007002D"></a>
### RC007002D ⚠️ · Ritenute saldo addizionale comunale n (punto 27 CU n+1)

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `AltreSaldoAddizionaleComunale`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da prospetto
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Se riporto Prospetto CU=FALSE allora manuale.
- Se riporto Prospetto CU=TRUE allora
  se RC001003AE >0 e RC001003AA = RC001003AE e RC001003H = 0 allora riporta RC001003AH in RC007002D per ogni primo rigo con RC007002 >0 della stessa RC001003AE

**Controlli**
1. **RC007002D-C01** · Errore (C)
   (C) Se > 0 e RC007002 = 0 allora errore QuadroRCMessaggi.PresenteSeInseritoReddito
   - Messaggio: [`QuadroRCMessaggi.PresenteSeInseritoReddito`](#msg-PresenteSeInseritoReddito) → "Può essere presente solo se inserito un reddito"

**Note**
Replicare per RC8

PER ANALISI: ATTENZIONE!!! Controllo confermabile su campo tecnico in linea con errore confermabile su campo da modello in rigo RC10

<a id="RC007002E"></a>
### RC007002E ⚠️ · Ritenute acconto addizionale comunale n+1 (punto 29 CU n+1)

- **Tipologia campo**: campo tecnico
- **Campo Applicativo**: `AltreRitenuteAccontoAddizionaleComunale`
- **Formato**: VP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da prospetto
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Se riporto Prospetto CU=FALSE allora manuale.
- Se riporto Prospetto CU=TRUE allora
  sSe RC001003AE >0 e RC001003AA = RC001003AE e RC001003I = 0 allora riporta RC001003AI in RC007002E per ogni primo rigo con RC007002 >0 della stessa RC001003AE

**Controlli**
1. **RC007002E-C01** · Errore (C)
   (C) Se > 0 e RC007002 = 0 allora errore 'QuadroRCMessaggi.PresenteSeInseritoReddito
   - Messaggio: [`QuadroRCMessaggi.PresenteSeInseritoReddito`](#msg-PresenteSeInseritoReddito) → "Può essere presente solo se inserito un reddito"

**Note**
Replicare per RC8

PER ANALISI: ATTENZIONE!!! Controllo confermabile su campo tecnico in linea con errore confermabile su campo da modello in rigo RC10

<a id="RC007003"></a>
### RC007003 ⚠️ · Altri dati

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `AltriDati`
- **Formato**: N1
- **Valori ammessi**: Vale 1 o 3 o 5
- **Mono modulo**: —
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
1. **RC007003-C01** · Errore
   Se =5 allora errore QuadroRCMessaggi.CampioneNonGestito
   - Messaggio: [`QuadroRCMessaggi.CampioneNonGestito`](#msg-CampioneNonGestito) → "Attenzione il calcolo con relativi abbattimenti per Campione d'Italia non è attualmente gestito"
2. **RC007003-C02** · Errore
   Se >0 E RC007002=0 allora errore QuadroRCMessaggi.PresenteSeInseritoReddito
   - Messaggio: [`QuadroRCMessaggi.PresenteSeInseritoReddito`](#msg-PresenteSeInseritoReddito) → "Può essere presente solo se inserito un reddito"
3. **RC007003-C03** · Errore (C)
   (C) Se =1 E RC007001=TRUE allora errore QuadroR CMessaggi.ErroreRC7 "RC007003" "RC007001"
   - Messaggio: [`QuadroRCMessaggi.ErroreRC7`](#msg-ErroreRC7) → "{0}: Il codice 1 può essere indicato solo se non è barrata la casella RC007001"

**Note**
Può assumere i seguenti valori:
- vuoto;
- 1 "Attività libero professionista intramuraria";
- 3 "Compensi corrisposti agli addetti alle corse ippiche" (concorrono al reddito per la parte eccedente 15.000 euro, vedi RC009001)
- 5 "Redditi prodotti in euro dai residenti a Campione d'Italia"

<a id="riga-68"></a>
### (senza codice) · Pulsante aggiungi altri redditi

- **Tipologia campo**: pulsante
- **Campo Applicativo**: —
- **Formato**: —
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: —
- **Modificabile**: —
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="riga-69"></a>
### (senza codice) · Pulsante elimina altri redditi

- **Tipologia campo**: pulsante
- **Campo Applicativo**: —
- **Formato**: —
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: —
- **Modificabile**: —
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC009001"></a>
### RC009001 · Reddito esente compensi ippici (quota esente dei compensi agli addetti alle corse ippiche)

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: da definire (proposta: `RedditoEsenteCompensiIppici`); il campo applicativo della scheda eliminata (`SommaDeiRedditiAssimilatiLavoroDipendente`) passa a RC009002
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Totale_Compensi_Ippici = somma RC007002 + RC008002 dei righi con RC007003 = 3 (e RC008003 = 3) di tutti i moduli
- Se Totale_Compensi_Ippici ≥ 15.000 allora RC009001 = 15.000, altrimenti RC009001 = Totale_Compensi_Ippici

**Controlli**
- — (controlli da definire)

**Note**
- Specifiche 2026 p. 352: "se il “Totale Compensi Ippici” è superiore o uguale a 15.000 euro, la colonna 1 del rigo RC9 deve essere uguale a 15.000; - se il “Totale Compensi Ippici” è inferiore a 15.000 euro, la colonna 1 del rigo RC9 deve essere uguale a “Totale Compensi Ippici”."
- Dal 2026 il codice RC009001 ha un altro significato: nel 2025 era il TOTALE dei redditi assimilati, ora il totale è RC009002. ⚠️ Aggiornare i rimandi a RC009001 negli altri quadri (RN e calcoli del reddito complessivo).

<a id="RC009002"></a>
### RC009002 · TOTALE

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `SommaDeiRedditiAssimilatiLavoroDipendente` (ripreso dal RC009001 della v0)
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Somma(RC007002+RC008002) di tutti i moduli - RC009001

**Controlli**
- —

**Note**
- Specifiche tecniche 2026 p. 352: "Deve essere uguale alla somma (RC007002 + RC008002 - RC009001)" (testo ricomposto da più righe).

## Sezione III
Ritenute IRPEF e addizionali regionale e comunale all'IRPEF

<a id="RC010001"></a>
### RC010001 · Ritenute IRPEF (punto 21 CU n+1 e RC4 col.13)

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RitenuteIrpefSubite`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Somma(RC001003B) + Somma(RC007002A) + RC004013 su righi RC001 di tipologia diversa da lavori socialmente utili (= 3) +RC016011

**Controlli**
1. **RC010001-C01** · Errore (C)
   (C) Se (RC010001-RC004013 - RC016011)> (RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli) e RC000000=(0 o 10 o 11 o 12) allora errore QuadroRCMessaggi.ImportoRitenute  "RC010001" "all'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
2. **RC010001-C02** · Errore (C)
   (C) Se (RC010001-RC004013 - RC016011)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*10] e RC000000=(2 o 8 o 14 o 15) allora errore QuadroRCMessaggi.ImportoRitenute  "RC010001" "a dieci volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
3. **RC010001-C03** · Errore (C)
   (C) Se (RC010001-RC004013 - RC016011)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*2] e RC000000=(4 o 9 o 13 o 16) allora errore "QuadroRCMessaggi.ImportoRitenute  "RC010001" "a due volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
4. **RC010001-C04** · Errore (C)
   (C) Se (RC010001-RC004013 - RC016011)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*4] e RC000000=6 allora errore ""QuadroRCMessaggi.ImportoRitenute  "RC010001" "a quattro volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
5. **RC010001-C05** · Errore (C)
   (C) Se (RC010001-RC004013 - RC016011)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)* 2,5] e RC000000= 17 allora errore ""QuadroRCMessaggi.ImportoRitenute  "RC010001" "a 2,5 volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"

**Note**
- —

<a id="RC010002"></a>
### RC010002 · Ritenute addizionale regionale (punto 22 CU n+1)

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `AddizionaleRegionaleAllIrpefTrattenutaDalDatoreLav`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Somma(RC001003F) + Somma(RC007002B) su righi RC001 di tipologia diversa da lavori socialmente utili (= 3)

**Controlli**
1. **RC010002-C01** · Errore (C)
   (C) Se (RC010002)> (RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli) e RC000000=(0 o 10 o 11 o 12) allora errore QuadroRCMessaggi.ImportoRitenute  "RC010002" "all'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
2. **RC010002-C02** · Errore (C)
   (C) Se (RC010002)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*10] e RC000000=(2 o 8 o 14 o 15) allora errore QuadroRCMessaggi.ImportoRitenute  "RC010002" "a dieci volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
3. **RC010002-C03** · Errore (C)
   (C) Se (RC010002)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*2] e RC000000=(4 o 9 o 13 o 16) allora errore "QuadroRCMessaggi.ImportoRitenute  "RC010002" "a due volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
4. **RC010002-C04** · Errore (C)
   (C) Se (RC010002)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*4] e RC000000=6 allora errore ""QuadroRCMessaggi.ImportoRitenute  "RC010002" "a quattro volte l'"8"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
5. **RC010002-C05** · Errore (C)
   (C) Se (RC010002)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*2,5] e RC000000=17 allora errore ""QuadroRCMessaggi.ImportoRitenute  "RC010002" "a 2,5 volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"

**Note**
NOTE PER ANALISI: In controlli NON aggiunto "-RC004013" in quanto da specifiche tecniche è riferito al solo campo RC010001.

<a id="RC010003"></a>
### RC010003 · Ritenute acconto addizionale comunale n (punto 26 CU n+1)

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `AccontoAddizionaleComunaleAllIrpefTrattenutaDalDatore`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- RC010003 = Somma(RC001003G) + Somma(RC007002C) su righi RC001 di tipologia diversa da lavori socialmente utili (= 3)

**Controlli**
1. **RC010003-C01** · Errore (C)
   (C) Se (RC010003)> (RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli) e RC000000=(0 o 10 o 11 o 12) allora errore QuadroRCMessaggi.ImportoRitenute  "RC010003" "all'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
2. **RC010003-C02** · Errore (C)
   (C) Se (RC010003)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*10] e RC000000=(2 o 8 o 14 o 15) allora errore QuadroRCMessaggi.ImportoRitenute  "RC010003" "a dieci volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
3. **RC010003-C03** · Errore (C)
   (C) Se (RC010003)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*2] e RC000000=(4 o 9  o 13 o 16) allora errore QuadroRCMessaggi.ImportoRitenute  "RC010003" "a due volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
4. **RC010003-C04** · Errore (C)
   (C) Se (RC010003)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*4] e RC000000=6 allora errore ""QuadroRCMessaggi.ImportoRitenute  "RC010003" "a quattro volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
5. **RC010003-C05** · Errore (C)
   (C) Se (RC010003)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*2,5] e RC000000=17 allora errore ""QuadroRCMessaggi.ImportoRitenute  "RC010003" "a 2,5 volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"

**Note**
NOTE PER ANALISI: In controlli NON aggiunto "-RC004013" in quanto da specifiche tecniche è riferito al solo campo RC010001.

<a id="RC010004"></a>
### RC010004 · Ritenute saldo addizionale comunale n  (punto 27 CU n+1)

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `SaldoAddizionaleComunaleAllIrpefTrattenutaDalDatore`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- RC010004 = Somma(RC001003H) + Somma(RC007002D) su righi RC001 di tipologia diversa da lavori socialmente utili (= 3)

**Controlli**
1. **RC010004-C01** · Errore (C)
   (C) Se (RC010004)> (RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli) e RC000000=(0 o 10 o 11 o 12) allora errore QuadroRCMessaggi.ImportoRitenute  "RC010004" "all'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
2. **RC010004-C02** · Errore (C)
   (C) Se (RC010004)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*10] e RC000000=(2 o 8 o 14 o 15) allora errore QuadroRCMessaggi.ImportoRitenute  "RC010004" "a dieci volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
3. **RC010004-C03** · Errore (C)
   (C) Se (RC010004)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*2] e RC000000=(4 o 9 o 13 o 16) allora errore QuadroRCMessaggi.ImportoRitenute  "RC010004" "a due volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
4. **RC010004-C04** · Errore (C)
   (C) Se (RC010004)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*4] e RC000000=6 allora errore QuadroRCMessaggi.ImportoRitenute  "RC010004" "a quattro volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
5. **RC010004-C05** · Errore (C)
   (C) Se (RC010004)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*2,5] e RC000000= 17 allora errore QuadroRCMessaggi.ImportoRitenute  "RC010004" "a 2,5 volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"

**Note**
NOTE PER ANALISI: In controlli NON aggiunto "-RC004013" in quanto da specifiche tecniche è riferito al solo campo RC010001.

<a id="RC010005"></a>
### RC010005 · Ritenute acconto addizionale comunale n+1 (punto 29 CU n+1)

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RitenuteAccontoAddizionaleComunaleAllIrpefTrattenuta`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- RC010005 = Somma(RC001003I) + Somma(RC007002E)
  su righi RC001 di tipologia diversa da lavori socialmente utili (= 3)

**Controlli**
1. **RC010005-C01** · Errore (C)
   (C) Se (RC010005)> (RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli) e RC000000=(0 o 10 o 11 o 12) allora errore QuadroRCMessaggi.ImportoRitenute  "RC010005" "all'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
2. **RC010005-C02** · Errore (C)
   (C) Se (RC010005)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*10] e RC000000=(2 o 8 o 14 o 15) allora errore QuadroRCMessaggi.ImportoRitenute  "RC010005" "a dieci volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
3. **RC010005-C03** · Errore (C)
   (C) Se (RC010005)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*2] e RC000000=(4 o 9  o 13 o 16) allora errore "QuadroRCMessaggi.ImportoRitenute  "RC010005" "a due volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
4. **RC010005-C04** · Errore (C)
   (C) Se (RC010005)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*4] e RC000000=6 allora errore QuadroRCMessaggi.ImportoRitenute  "RC010005" "a quattro volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"
5. **RC010005-C05** · Errore (C)
   (C) Se (RC010005)> [(RC001003+RC002003+RC003003+RC007002+RC008002 di tutti i moduli)*2,5] e RC000000=17 allora errore QuadroRCMessaggi.ImportoRitenute  "RC010005" "a 2,5 volte l'"
   - Messaggio: [`QuadroRCMessaggi.ImportoRitenute`](#msg-ImportoRitenute) → "L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8"

**Note**
NOTE PER ANALISI: In controlli NON aggiunto "-RC004013" in quanto da specifiche tecniche è riferito al solo campo RC010001.

<a id="RC010006"></a>
### RC010006 · Ritenuta imposta sostitutiva R.I.T.A.

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RitenutaImpostaSostitutivaRITA`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
1. **RC010006-C01** · Errore
   Se >0 E RC000000<>11 allora errore QuadroRCMessaggi.SePresenteCasiParticolariDeveEssere11 "RC010006"
   - Messaggio: [`QuadroRCMessaggi.SePresenteCasiParticolariDeveEssere11`](#msg-SePresenteCasiParticolariDeveEssere11) → "{0}: Se presente, la casella Casi particolari deve assumere valore 11"
2. **RC010006-C02** · Errore
   (C ) Se > 0 e  non esiste un  rigo da RC1 a RC3 per i quali RC001001 = 2, 8, 9, allora errore QuadroRCMessaggi.SePresenteDeveEssereIndicatoRedLavDip "RC010006"
   - Messaggio: [`QuadroRCMessaggi.SePresenteDeveEssereIndicatoRedLavDip`](#msg-SePresenteDeveEssereIndicatoRedLavDip) → "{0}: Se presente il campo, deve essere indicato almeno un reddito da lavoro dipendente nei righi da RC1 a RC3 con relativa colonna 2 = 2"

**Note**
- —

## Sezione IV
Ritenute per lavori socialmente utili in regime agevolato

<a id="RC011001"></a>
### RC011001 · Ritenute per lavori socialmente utili

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RitenuteLavoriSocialmenteUtiliTrattenuteDalDatoreL`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- =somma di RC001003B (RC002003B, RC003003B) di tutti i righi che hanno RC001001 = 3 (RC002001=3, RC003001=3)

**Controlli**
1. **RC011001-C01** · Errore (C)
   (C) Se >0 e RC005005<= 0 allora errore QuadroRCMessaggi.PresenteSoloSeMaggioreDiZero  "RC011001" "RC005005"
   - Messaggio: [`QuadroRCMessaggi.PresenteSoloSeMaggioreDiZero`](#msg-PresenteSoloSeMaggioreDiZero) → "{0}: Può essere presente solo se {1} è maggiore di 0"

**Note**
- —

<a id="RC012001"></a>
### RC012001 · Importo ritenute addizionale regionale trattenuto

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `AddizionaleRegionaleAllIrpefTrattenutaDalDatoreLav2`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- =somma di RC001003F (RC002003F, RC003003F) di tutti i righi che hanno RC001001 = 3 (RC002001=3, RC003001=3)

**Controlli**
1. **RC012001-C01** · Errore (C)
   (C) Se >0 E RC005005 <= 0 allora errore QuadroRCMessaggi.PresenteSoloSeMaggioreDiZero  "RC012001" "RC005005"
   - Messaggio: [`QuadroRCMessaggi.PresenteSoloSeMaggioreDiZero`](#msg-PresenteSoloSeMaggioreDiZero) → "{0}: Può essere presente solo se {1} è maggiore di 0"

**Note**
- —

## Sezione V
Riduzione Pressione Fiscale (Trattamento integrativo , somma che non concorre alla formazione del reddito complessivo e ulteriore detrazione)

<a id="RC014001"></a>
### RC014001 · Codice

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RiduzionePressioneFiscaleTrattamentoIntegrativo`
- **Formato**: N1
- **Valori ammessi**: Vale 1 o 2
- **Mono modulo**: SI
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da prospetto
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC014001-C01** · Errore
   Se  =(Vuoto o "2") e RC014002 > 0 allora errore QuadroRCMessaggi.TrattamentoErogatoInserireCodice1 "RC014001"
   - Messaggio: [`QuadroRCMessaggi.TrattamentoErogatoInserireCodice1`](#msg-TrattamentoErogatoInserireCodice1) → "{0} In presenza di Trattamento erogato inserire il codice 1"
2. **RC014001-C02** · Errore
   Se >0 e righi da RC1 a RC3 di ogni modulo non compilati o compilati solo con RC001001=(1 o 7) allora errore QuadroRCMessaggi.VuotoOSoloRedditiDaPensione
   - Messaggio: [`QuadroRCMessaggi.VuotoOSoloRedditiDaPensione`](#msg-VuotoOSoloRedditiDaPensione) → "Rigo compilabile solo in presenza di redditi diversi da quelli di pensione"
3. **RC014001-C03** · Errore
   Se =vuoto e in almeno uno dei moduli i campi (RC001001 o RC002001 o RC003001)=(2 o 3 o 4 o 8 o 9) allora errore QuadroRCMessaggi.ObbligatorioRC1a3Cod2o3o4o8o9
   - Messaggio: [`QuadroRCMessaggi.ObbligatorioRC1a3Cod2o3o4o8o9`](#msg-ObbligatorioRC1a3Cod2o3o4o8o9) → "Obbligatorio se in almeno uno dei righi da RC1 a RC3 è presente nella colonna 1 il codice 2 o 3 o 4 o 8 o 9"

**Note**
valori possibili:
- vuoto
- 1 Trattamento integrativo riconosciuto
- 2 Trattamento integrativo non riconosciuto

<a id="RC014002"></a>
### RC014002 ⚠️ · Trattamento erogato

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RiduzionePressioneFiscaleTrattamentoErogato`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: CalcolatriceRC14Col2
- **Modificabile**:
  SI se non abilitato riporto da RC_Calcolatrice20
- **Regole Frontend**: Se Riporta da RC_Calcolatrice20 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC014002-C01** · Warning
   Se > 1200, allora warning MessaggiGenericiPF.NonPuoEssereMaggioreDiP  "1200,00"
   - Messaggio: [`MessaggiGenericiPF.NonPuoEssereMaggioreDiP`](#msg-NonPuoEssereMaggioreDiP) → "Non può essere maggiore di {0}"
3. **RC014002-C03** · Errore
   Se >0 e RC014001=2 allora errore QuadroRCMessaggi.AssenteConCod2
   - Messaggio: [`QuadroRCMessaggi.AssenteConCod2`](#msg-AssenteConCod2) → "Deve essere assente con codice "2" in colonna 1"
4. **RC014002-C04** · Gravità non indicata ⚠️
   Controllo  Metodo_GestioneTipoErrori_DaRiportoCalcolatrici (vedi tab costanti) "RC014002"

**Note**
- —

### RC014003A · Esenzione ricercatori e docenti

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RiduzionePressioneFiscaleEsenzioneRicercatoriDocenti`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: —

<a id="RC014003"></a>
### RC014003 · Esenzione ricercatori e docenti

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RiduzionePressioneFiscaleEsenzioneRicercatoriDocenti`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
1. **RC014003-C01** ⚠️ · Errore
   Se >0 E (RC014001=0 e RC014005 = 0 e RC014006 = 0 e RC014007 = 0) allora errore QuadroRCMessaggi.PresenteSoloSe  "RC014003" "almeno uno dei seguenti campi RC014001, RC014005, RC014006, RC014007"
   Da rivedere: dal 2026 RC014005-RC014007 sono Tipologia, Redditi di lavoro dipendente e Redditi lavoro sportivo dilettantistico (non più dati del bonus)
   - Messaggio: [`QuadroRCMessaggi.PresenteSoloSe`](#msg-PresenteSoloSe) → "{0}: Può essere presente solo se compilato {1}"
2. **RC014003-C02** · Errore
   Se (RC014003+RC014004=0) E (Riporto da Prospetto CU=TRUE) E (esiste almeno una Cu in Prospetto CU con CU462A=TRUE) allora errore QuadroRCMessaggi.ImportiCampo463CompilareManualmente
   - Messaggio: [`QuadroRCMessaggi.ImportiCampo463CompilareManualmente`](#msg-ImportiCampo463CompilareManualmente) → "Presenza in Prospetto CU di importi nel campo 463 rilevanti per la compilazione di RC14 col. 3 o col. 4: verificare e compilare manualmente questi campi"
3. **RC014003-C03** · Warning
   Se (RC014003+RC014004>0) E (Riporto da Prospetto CU=TRUE) E (esiste almeno una Cu in Prospetto CU con CU462A=TRUE) allora warning QuadroRCMessaggi.ImportiCampo463VerificareCodice462
   - Messaggio: [`QuadroRCMessaggi.ImportiCampo463VerificareCodice462`](#msg-ImportiCampo463VerificareCodice462) → "Presenza in Prospetto CU di importi nel campo 463: verificare il codice nel campo 462 delle CU per il riporto MANUALE nei campi RC14 col. 3 o col.4"

**Note**
- —

<a id="RC014004"></a>
### RC014004 · Esenzione impatriati

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RiduzionePressioneFiscaleEsenzioneImpatriati`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
1. **RC014004-C01** ⚠️ · Errore
   Se >0 E (RC014001=0 e RC014005 = 0 e RC014006 = 0 e RC014007 = 0) allora errore QuadroRCMessaggi.PresenteSoloSe  "RC014004" "almeno uno dei seguenti campi RC014001, RC014005, RC014006, RC014007"
   Da rivedere: dal 2026 RC014005-RC014007 sono Tipologia, Redditi di lavoro dipendente e Redditi lavoro sportivo dilettantistico (non più dati del bonus)
   - Messaggio: [`QuadroRCMessaggi.PresenteSoloSe`](#msg-PresenteSoloSe) → "{0}: Può essere presente solo se compilato {1}"
2. **RC014004-C02** · Errore
   Se (RC014003+RC014004=0) E (Riporto da Prospetto CU=TRUE) E (esiste almeno una Cu in Prospetto CU con CU462A=TRUE) allora errore QuadroRCMessaggi.ImportiCampo463CompilareManualmente
   - Messaggio: [`QuadroRCMessaggi.ImportiCampo463CompilareManualmente`](#msg-ImportiCampo463CompilareManualmente) → "Presenza in Prospetto CU di importi nel campo 463 rilevanti per la compilazione di RC14 col. 3 o col. 4: verificare e compilare manualmente questi campi"
3. **RC014004-C03** · Warning
   Se (RC014003+RC014004>0) E (Riporto da Prospetto CU=TRUE) E (esiste almeno una Cu in Prospetto CU con CU462A=TRUE) allora warning QuadroRCMessaggi.ImportiCampo463VerificareCodice462
   - Messaggio: [`QuadroRCMessaggi.ImportiCampo463VerificareCodice462`](#msg-ImportiCampo463VerificareCodice462) → "Presenza in Prospetto CU di importi nel campo 463: verificare il codice nel campo 462 delle CU per il riporto MANUALE nei campi RC14 col. 3 o col.4"

**Note**
- —

<a id="RC014005"></a>
### RC014005 ⚠️ · Tipologia

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: da definire (proposta: `RiduzionePressioneFiscaleTipologia`)
- **Formato**: N1
- **Valori ammessi**: Vale 1 o 2
- **Mono modulo**: SI
- **Origine dati**: CalcolatriceRC14Col5 ⚠️ da verificare: il dato viene dal punto 718 della CU (calcolatrice nel Prospetto CU)
- **Modificabile**: SI se non abilitato riporto da CalcolatriceRC14Col5
- **Regole Frontend**: Se Riporta da CalcolatriceRC14Col5= TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Con più CU non conguagliate: 1 se in almeno una CU il punto 718 vale 1; 2 se in tutte le CU vale 2.

**Controlli**
- — (controlli da definire)

**Note**
- Istruzioni 2026 p. 56: "nella colonna 5 va riportato il codice 1 se in almeno in uno dei modelli di Certificazione Unica è indicato il codice 1 nel punto 718. Nella colonna 1 va invece indicato il codice 2 se in tutti i modelli di Certificazione Unica è indicato il codice 2 nel punto 718" ⚠️ "colonna 1" probabile refuso per colonna 5.
- Le colonne 5, 6, 7 e 8 servono a determinare la somma che non concorre al reddito (comma 4) o l'ulteriore detrazione (comma 6) della legge di bilancio 2025 (istruzioni 2026 p. 56).

<a id="RC014006"></a>
### RC014006 ⚠️ · Redditi di lavoro dipendente

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RiduzionePressioneFiscaleRedditoLavoroDipendente` (nome usato nella v0 da RC014005)
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: CalcolatriceRC14Col6 ⚠️ da verificare: il dato viene dal punto 719 della CU (calcolatrice nel Prospetto CU)
- **Modificabile**: SI se non abilitato riporto da CalcolatriceRC14Col6
- **Regole Frontend**: Se Riporta da CalcolatriceRC14Col6= TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Con più CU non conguagliate: somma dei punti 719.

**Controlli**
3. **RC014006-C03** · Errore (ripreso da RC014006-C01)
   Se >0  e righi da RC1 a RC3 di ogni modulo non compilati o compilati SOLO con RC001001=(1 o 7) allora errore QuadroRCMessaggi.VuotoOSoloRedditiDaPensione
   - Messaggio: [`QuadroRCMessaggi.VuotoOSoloRedditiDaPensione`](#msg-VuotoOSoloRedditiDaPensione) → "Rigo compilabile solo in presenza di redditi diversi da quelli di pensione"
4. **RC014006-C04** · Gravità non indicata ⚠️ (ripreso da RC014005-C02)
   Calcola sommaRedditiLavDip = somma tutti i righi RC001003 di tutti i moduli con RC001001 = 2,3,4,8 e 9
5. **RC014006-C05** · Errore (ripreso da RC014005-C03)
   Se > sommaRedditiLavDip, allora errore MessaggiGenericiPF.NoMaggioreSomma_DiTuttiModuli "RC001003 dei righi da RC1 a RC3 per i quali la col.1 assume uno dei seguenti valori: 2,3,4,8 o 9"
   - Messaggio: [`MessaggiGenericiPF.NoMaggioreSomma_DiTuttiModuli`](#msg-NoMaggioreSomma_DiTuttiModuli) → "Non può essere maggiore della somma di {0} di tutti i moduli presenti"

**Note**
- Istruzioni 2026 p. 56: "Colonna 6 (Redditi di lavoro dipendente) Riportare l'importo indicato nel punto 719 della Certificazione Unica 2026 ove è riportato il reddito di cui all'articolo 49 del Tuir, con esclusione di quelli indicati nel comma 2, lettera a), del medesimo articolo."

<a id="RC014007"></a>
### RC014007 ⚠️ · Redditi lavoro sportivo dilettantistico (art. 49 TUIR)

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: da definire (proposta: `RiduzionePressioneFiscaleRedditoLavoroSportivo`)
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: Prospetto CU (punto 720 della CU) ⚠️
- **Modificabile**: SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale ⚠️

**Calcoli**
- Con più CU non conguagliate: somma dei punti 720.

**Controlli**
- — (controlli da definire)

**Note**
- Istruzioni 2026 p. 56: "Colonna 7 (Redditi Lavoro Sportivo Dilettantistico di cui all'articolo 49 del Tuir) Riportare l'importo indicato nel punto 720 della Certificazione Unica 2026 ove è riportato il reddito di lavoro dipendente di cui all'articolo 49 del Tuir percepiti dai lavoratori sportivi operanti nel settore del dilettantismo."

<a id="RC014008"></a>
### RC014008 ⚠️ · Giorni lavoro dipendente

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: da definire (proposta: `RiduzionePressioneFiscaleGiorniLavoroDipendente`)
- **Formato**: NP
- **Valori ammessi**: Vale da 1 a 365
- **Mono modulo**: SI
- **Origine dati**: Prospetto CU (punto 721 della CU)
- **Modificabile**: SI se non abilitato riporto da prospetto
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Con più CU non conguagliate: somma dei giorni del punto 721, contando una sola volta i periodi contemporanei (istruzioni 2026 p. 56).

**Controlli**
5. **RC014008-C05** ⚠️ · Errore (ripreso da RC014008-C01)
   Se > 0 e RC014006 = 0, allora errore QuadroRCMessaggi.PresenteSoloSe "RC014008" "RC014006"
   - Messaggio: [`QuadroRCMessaggi.PresenteSoloSe`](#msg-PresenteSoloSe) → "{0}: Può essere presente solo se compilato {1}"
   Da confermare: nella v0 il controllo era su RC014005 (redditi), che dal 2026 è la Tipologia; qui è riferito a RC014006 (redditi di lavoro dipendente).
6. **RC014008-C06** · Errore (ripreso da RC014008-C02)
   Se > RC006001, allora errore MessaggiGenericiPF.NonPuoEssereSuperioreA "RC006001"
   - Messaggio: [`MessaggiGenericiPF.NonPuoEssereSuperioreA`](#msg-NonPuoEssereSuperioreA) → "Non può essere superiore a {0}"
7. **RC014008-C07** ⚠️ · Errore (ripreso da RC014008-C03)
   Se = 0 e RC014005 > 0 o RC014006 > 0, allora errore MessaggiGenericiPF.DatoObbligatorioSuRigo "RC014008"
   - Messaggio: [`MessaggiGenericiPF.DatoObbligatorioSuRigo`](#msg-DatoObbligatorioSuRigo) → "{0}: Dato obbligatorio se compilato il rigo"
   Da confermare sui nuovi significati di RC014005 (Tipologia) e RC014006 (Redditi di lavoro dipendente).
8. **RC014008-C08** · Errore (ripreso da RC014008-C04)
   Se > 365, allora errore MessaggiGenericiPF.NonPuoEssereMaggioreDiP "365"
   - Messaggio: [`MessaggiGenericiPF.NonPuoEssereMaggioreDiP`](#msg-NonPuoEssereMaggioreDiP) → "Non può essere maggiore di {0}"

**Note**
- Istruzioni 2026 p. 56: "Colonna 8 (Giorni di lavoro dipendente) Riportare il numero di giorni di lavoro dipendente indicati nel punto 721 per i quali il percipiente ha diritto alla detrazione di cui all'articolo 13, comma 1 del Tuir."

<a id="RC014009"></a>
### RC014009 · Codice (somma che non concorre alla formazione del reddito complessivo)

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: da definire
- **Formato**: N1
- **Valori ammessi**: Vale 1 o 2
- **Mono modulo**: SI
- **Origine dati**: Prospetto CU (punto 724 della CU)
- **Modificabile**: SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Con più CU non conguagliate: 1 se in almeno una CU il punto 724 vale 1; 2 se in tutte le CU vale 2.

**Controlli**
- — (controlli da definire)

**Note**
Valori ammessi (istruzioni 2026 p. 56):
- 1 il datore di lavoro ha riconosciuto la somma che non concorre alla formazione del reddito complessivo e l'ha erogata tutta o in parte
- 2 il datore di lavoro non l'ha riconosciuta ovvero, pur avendola riconosciuta, non l'ha erogata neanche in parte

<a id="RC014010"></a>
### RC014010 ⚠️ · Somma che non concorre al reddito

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: da definire
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: Prospetto CU (punto 725 della CU)
- **Modificabile**: SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Con più CU non conguagliate: somma dei punti 725.

**Controlli**
1. **RC014010-C01** ⚠️ · Errore
   Se > 0 e RC014009 = 2 allora errore (messaggio da definire) — dedotto dalle istruzioni: "il codice 2 … In questo caso non va compilata la colonna 10 del rigo C14"; controllo delle specifiche p. 354 da verificare sul PDF

**Note**
Non va riportato l'importo riconosciuto ma non erogato (punto 726 della CU).

## Sezione VI
Detrazione per comparto sicurezza e difesa

<a id="RC015001"></a>
### RC015001 ⚠️ · Fruita tassazione ordinaria

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `FruitaTassazioneOrdinaria`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: CalcolatriceRC15Col1
- **Modificabile**:
  SI se non abilitato riporto da CalcolatriceRC15Col1
- **Regole Frontend**: Se Riporta da CalcolatriceRC15Col1= TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC015001-C01** ⚠️ · Errore
   Se>0 E RC015001+RC015002+RC015003> 459 allora errore QuadroRCMessaggi.SommaTreCampiNonSuperiore "RC015001" "459" ⚠️
   - Messaggio: [`QuadroRCMessaggi.SommaTreCampiNonSuperiore`](#msg-SommaTreCampiNonSuperiore) → "{0} : La somma degli importi dei tre campi del rigo non può essere superiore a {1}"
2. **RC015001-C02** · Gravità non indicata ⚠️
   Controllo  Metodo_GestioneTipoErrori_DaRiportoCalcolatrici (vedi tab costanti) "RC015001"

**Note**
- —

<a id="RC015002"></a>
### RC015002 ⚠️ · Non fruita tassazione ordinaria

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `NonFruitaTassazioneOrdinaria`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: CalcolatriceRC15Col2
- **Modificabile**:
  SI se non abilitato riporto da RC_Calcolatrice18
- **Regole Frontend**: Se Riporta da RC_Calcolatrice18 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC015002-C01** ⚠️ · Errore
   Se>0 E RC015001+RC015002+RC015003> 459 allora errore QuadroRCMessaggi.SommaTreCampiNonSuperiore "RC015002" "459" ⚠️
   - Messaggio: [`QuadroRCMessaggi.SommaTreCampiNonSuperiore`](#msg-SommaTreCampiNonSuperiore) → "{0} : La somma degli importi dei tre campi del rigo non può essere superiore a {1}"
2. **RC015002-C02** · Gravità non indicata ⚠️
   Controllo  Metodo_GestioneTipoErrori_DaRiportoCalcolatrici (vedi tab costanti) "RC015002"

**Note**
- —

<a id="RC015003"></a>
### RC015003 ⚠️ · Fruita tassazione separata

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `FruitaTassazioneSeparata`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: CalcolatriceRC15Col3
- **Modificabile**:
  SI se non abilitato riporto da RC_Calcolatrice19
- **Regole Frontend**: SeRiporta da RC_Calcolatrice19 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC015003-C01** ⚠️ · Errore
   Se>0 E RC015001+RC015002+RC015003>  459 allora errore QuadroRCMessaggi.SommaTreCampiNonSuperiore "RC015003" "459" ⚠️
   - Messaggio: [`QuadroRCMessaggi.SommaTreCampiNonSuperiore`](#msg-SommaTreCampiNonSuperiore) → "{0} : La somma degli importi dei tre campi del rigo non può essere superiore a {1}"
2. **RC015003-C02** · Gravità non indicata ⚠️
   Controllo  Metodo_GestioneTipoErrori_DaRiportoCalcolatrici (vedi tab costanti) "RC015003"

**Note**
- —

## Sezione VII
Tassazione mance settore turistico alberghiero e di ricezione

<a id="RC016001AA"></a>
### RC016001AA · Numero CU

- **Tipologia campo**: campo nascosto
- **Campo Applicativo**: `NumeroCUTassazioneMance`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Riportare il riferimento alla CU collegata al riporto in RC016001

**Controlli**
- —

**Note**
- —

<a id="RC016001"></a>
### RC016001 · Reddito settore turistico

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RedditoSettoreTuristico`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC016001-C01** · Errore
   Se = 0 e (RC016002 > 0 o RC016003 > 0 o RC016004 > 0), allora errore MessaggiGenericiPF.DatoObbligatorioSuRigo "RC016001"
   - Messaggio: [`MessaggiGenericiPF.DatoObbligatorioSuRigo`](#msg-DatoObbligatorioSuRigo) → "{0}: Dato obbligatorio se compilato il rigo"
2. **RC016001-C02** · Errore
   Se > 0 e non presente alcun rigo con RC001001 = 2, allora errore QuadroRCMessaggi.CompilatoInAssenzaDi "RC016001" "redditi da lavoro dipendente"
   - Messaggio: [`QuadroRCMessaggi.CompilatoInAssenzaDi`](#msg-CompilatoInAssenzaDi) → "{0}: Compilato in assenza di {1}"

**Note**
- —

<a id="RC016002"></a>
### RC016002 · Somme a tassazione ordinaria

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `SommeTassazioneOrdinaria`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC016003"></a>
### RC016003 · Somme a tassazione sostitutiva

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `SommeTassazioneSostitutiva`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC016003-C01** · Errore
   Se = 0 e RC016004 > 0, allora errore QuadroRCMessaggi.ObbligatorioSePresenteImportoCol4 "RC016003"
   - Messaggio: [`QuadroRCMessaggi.ObbligatorioSePresenteImportoCol4`](#msg-ObbligatorioSePresenteImportoCol4) → "{0}: Obbligatorio in presenza di importo nella colonna 4"

**Note**
- —

<a id="RC016004"></a>
### RC016004 · Ritenuta imposta sostitutiva

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RitenutaImpostaSostitutiva`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
1. **RC016004-C01** · Errore
   Se > 0 e RC016003 = 0, allora errore QuadroRCMessaggi.PresenteSoloSeImportoCol3 "RC016004"
   - Messaggio: [`QuadroRCMessaggi.PresenteSoloSeImportoCol3`](#msg-PresenteSoloSeImportoCol3) → "{0}: Può essere presente solo in presenza di importo nella colonna 3"

**Note**
- —

<a id="riga-95"></a>
### (senza codice) · Pulsante aggiungi tassazione mance

- **Tipologia campo**: pulsante
- **Campo Applicativo**: —
- **Formato**: —
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: —
- **Modificabile**: —
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="riga-96"></a>
### (senza codice) · Pulsante elimina tassazione mance

- **Tipologia campo**: pulsante
- **Campo Applicativo**: —
- **Formato**: —
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: —
- **Modificabile**: —
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC016005"></a>
### RC016005 · Casella Tassazione Ordinaria

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `TassazioneManceCasellaTipoTassazione`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: Campo alternativo a RC016006

**Calcoli**
- —

**Controlli**
1. **RC016005-C01** · Errore
   Se =FALSE e  (RC016002>0 o RC016003>0 o RC016004 >0) e RC016006 = FALSE e RC016007=FALSE allora errore QuadroRCMessaggi.DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisitiMance "RC016005 e RC016006"
   - Messaggio: [`QuadroRCMessaggi.DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisitiMance`](#msg-DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisitiMance) → "{0}: Dato obbligatorio se risulta compilato almento uno degli importi in colonna 1, colonna 2, colonna 3 o colonna 4 e non è stata selezionata la casella 7 (Assenza requisiti)"
2. **RC016005-C02** · Errore
   Se (RC016005 = TRUE o RC016006 = TRUE o RC016007 = TRUE) e (RC016001 + RC016002 + RC016003 + RC016004 = 0), allora errore QuadroRCMessaggi.NonSelezionabileSeNonCompilato  "RC016005 e RC016006 e RC016007" "almeno uno degli importi nelle colonne da 1  a 4"
   - Messaggio: [`QuadroRCMessaggi.NonSelezionabileSeNonCompilato`](#msg-NonSelezionabileSeNonCompilato) → "{0}: Non può essere selezionato se non risulta compilato {1}"

**Note**
- —

<a id="RC016006"></a>
### RC016006 · Casella Tassazione Sostitutiva

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `TassazioneManceCasellaTipoTassazione`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: Campo alternativo a RC016005

**Calcoli**
- —

**Controlli**
1. **RC016006-C01** · Errore
   Se =FALSE e  (RC016002>0 o RC016003>0 o RC016004 >0) e RC016005 = FALSE e RC016007=FALSE allora errore QuadroRCMessaggi.DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisitiMance "RC016005 e RC016006"
   - Messaggio: [`QuadroRCMessaggi.DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisitiMance`](#msg-DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisitiMance) → "{0}: Dato obbligatorio se risulta compilato almento uno degli importi in colonna 1, colonna 2, colonna 3 o colonna 4 e non è stata selezionata la casella 7 (Assenza requisiti)"

**Note**
- —

<a id="RC016007"></a>
### RC016007 · Casella Assenza Requisiti

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `TassazioneManceCasellaAssenzaRequisiti`
- **Formato**: CB
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: manuale
- **Modificabile**: SI
- **Regole Frontend**: —

**Calcoli**
- —

**Controlli**
1. **RC016007-C01** · Warning
   Se = FALSE e RC016006 = TRUE allora warning QuadroRCMessaggi.BarrareSeModificataTassazioneDatorePerNonPossessoRequisitiMance "RC016007"
   - Messaggio: [`QuadroRCMessaggi.BarrareSeModificataTassazioneDatorePerNonPossessoRequisitiMance`](#msg-BarrareSeModificataTassazioneDatorePerNonPossessoRequisitiMance) → "{0}: Barrare la casella se si intende modificare la tassazione agevolata operata dal datore di lavoro perché non si è in possesso dei requisiti previsti ad esempio nell'anno precedente sono state percepite somme superiori all'importo di 50.000"
2. **RC016007-C02** · Errore
   Se = TRUE e RC016006 = TRUE, allora errore QuadroRCMessaggi.CampiIncompatibili
   - Messaggio: [`QuadroRCMessaggi.CampiIncompatibili`](#msg-CampiIncompatibili) → "I campi "Assenza requisiti" e "Tassazione sostitutiva" sono tra loro incompatibili"

**Note**
- —

<a id="RC016008"></a>
### RC016008 · Somme assoggettate ad imposta sostitutiva da assoggettare a tassazione ordinaria

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `TassazioneManceSommeImpostaSostitutivaTassOrdinaria`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Vedi TAB Calcoli_RC16

**Controlli**
- —

**Note**
- —

<a id="RC016009"></a>
### RC016009 · Somme assoggettate a tassazione ordinaria da assoggettare ad imposta sostitutiva

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `TassazioneManceSommeTassOrdinariaImpostaSostitutiva`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Vedi TAB Calcoli_RC16

**Controlli**
- —

**Note**
- —

<a id="RC016010"></a>
### RC016010 · Imposta sostitutiva a debito

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `TassazioneManceImpostaSostitutivaDebito`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Vedi TAB Calcoli_RC16

**Controlli**
- —

**Note**
- —

<a id="RC016011"></a>
### RC016011 · Eccedenza di imposta sostitutiva trattenuta e/o versata

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `TassazioneManceEccedenzaImpostaSostitutiva`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Vedi TAB Calcoli_RC16.

**Controlli**
- —

**Note**
- —

## Sezione VIII
Erogazioni in natura

<a id="RC017001"></a>
### RC017001 · Benefit base

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `BenefitBase`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC017002"></a>
### RC017002 · Con figli fiscalmente a carico

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `ConFigliACarico`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: Prospetto CU
- **Modificabile**:
  SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="RC017003"></a>
### RC017003 · Maggiorazione Reddito imponibile

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `MaggiorazioneRedditoImponibile`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Vedi TAB Calcoli_RC17

**Controlli**
- —

**Note**
- —

<a id="RC017004"></a>
### RC017004 · Riduzione Reddito Imponibile

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: `RiduzioneRedditoImponibile`
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Vedi TAB Calcoli_RC17

**Controlli**
- —

**Note**
- —

<a id="riga-108"></a>
### (senza codice) · Pulsante aggiungi Erogazioni in natura

- **Tipologia campo**: pulsante
- **Campo Applicativo**: —
- **Formato**: —
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: —
- **Modificabile**: —
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

<a id="riga-109"></a>
### (senza codice) · Pulsante aggiungi Erogazioni in natura

- **Tipologia campo**: pulsante
- **Campo Applicativo**: —
- **Formato**: —
- **Valori ammessi**: —
- **Mono modulo**: —
- **Origine dati**: —
- **Modificabile**: —
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora bloccato, altrimenti manuale

**Calcoli**
- —

**Controlli**
- —

**Note**
- —

## Sezione IX
Welfare aziendale canoni e spese di manutenzione (esenzione per somme corrisposte ai neoassunti in relazione a fabbricati)

<a id="RC018001"></a>
### RC018001 · Welfare aziendale canoni e spese manutenzione

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: da definire
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: Prospetto CU (punto 476 della CU)
- **Modificabile**: SI se non abilitato riporto da Prospetto CU
- **Regole Frontend**: Se RiportaProspetto36 = TRUE, allora campo bloccato, altrimenti manuale

**Calcoli**
- Con più CU non conguagliate: somma dei punti 476; con una CU che conguaglia le precedenti: solo il punto 476 di quella CU (istruzioni 2026 p. 59).

**Controlli**
- — (controlli da definire)

**Note**
Esenzione per i lavoratori assunti a tempo indeterminato dal 1° gennaio 2025 al 31 dicembre 2025, per i primi due anni dalla data di assunzione, nel limite di 5.000 euro annui (istruzioni 2026 p. 59). Da decidere se il rigo è multimodulo (pulsanti aggiungi/elimina come RC17).

<a id="RC018002"></a>
### RC018002 · Welfare aziendale canoni e spese manutenzione - Quota esente

- **Tipologia campo**: campo ministeriale
- **Campo Applicativo**: da definire
- **Formato**: NP
- **Valori ammessi**: —
- **Mono modulo**: SI
- **Origine dati**: calcolato
- **Modificabile**: NO
- **Regole Frontend**: —

**Calcoli**
- Se RC018001 ≥ 5.000 allora RC018002 = 5.000, altrimenti RC018002 = RC018001 (specifiche 2026 p. 355)

**Controlli**
- —

**Note**
- RC018001 e RC018002 entrano nel calcolo di RC005006 (vedi RC005006, ⚠️).

## Calcoli di supporto

Dai fogli di calcolo dell'Excel, cella per cella (l'indirizzo indica la posizione: colonne diverse della stessa riga sono rami alternativi).

### Foglio Calcoli_RC4 · TASSAZIONE PREMI DI RISULTATO (RIGO RC4)

- `A3`: COSTANTI
- `A4`: Nome
- `B4`: Calcolo
- `A5`: Totale_Somme_TassazioneOrdinaria
- `B5`: Somma RC004002 di tutti i moduli
- `A6`: Totale_Somme_ImpostaSostitutiva
- `B6`: Somma RC004003 di tutti i moduli
- `A7`: Totale_Ritenute_ImpostaSostitutiva
- `B7`: Somma RC004004 di tutti i moduli
- `A8`: Totale_Benefit_Codice_2
- `B8`: Somma RC004005 di tutti i moduli con RC004001 = 2
- `A9`: Totale_Benefit_Codice_1
- `B9`: Somma RC004005 di tutti i moduli con RC004001 = 1
- `A10`: Totale_Benefit_Codice_1_Tass_Ord
- `B10`: Somma RC004006 di tutti i moduli con RC004001 = 1. Se Somma > 3000, riconduci a 3000
- `A11`: Totale_Benefit_Codice_2_Tass_Ord
- `B11`: Somma RC004006 di tutti i moduli con RC004001 = 2. Se Somma > 4000, riconduci a 4000
- `A12` (nuova): Totale_Benefit_Codice_3
- `B12` (nuova): Somma RC004005 di tutti i moduli con RC004001 = 3
- `A13` (nuova): Totale_Benefit_Codice_3_Tass_Ord
- `B13` (nuova): Somma RC004006 di tutti i moduli con RC004001 = 3. Se Somma > 5000, riconduci a 5000
- `A14`: OPZIONE ASSENZA REQUISITI (RC004009 = TRUE)
- `A15`: Incremento_Reddito = Totale_Somme_ImpostaSostitutiva + Totale_Benefit_Codice_1 + Totale_Benefit_Codice_2 + Totale_Benefit_Codice_3
- `A16`: RC004010 = Incremento_Reddito
  RC004013 = Totale_Ritenute_ImpostaSostitutiva
- `A19`: OPZIONE PRESENZA REQUISITI (RC004009 = FALSE)
- `A20` (nuova): Totale_Premio_cod_1 / cod_2 / cod_3 = per ciascun codice di RC004001 (1, 2, 3), somma RC004002 + RC004003 + RC004005 + RC004006 di tutti i righi con quel codice (specifiche 2026 8.1.2.1, p. 66)
- `A21` (nuova): Calcola Limite:
  - Limite_codice_1: se Totale_Premio_cod_1 > 0, allora 3000
  - Limite_codice_2: se 0 < Totale_Premio_cod_2 ≤ 3000, allora 3000; se 3001 ≤ Totale_Premio_cod_2 ≤ 4000, allora Totale_Premio_cod_2; se Totale_Premio_cod_2 > 4000, allora 4000
  - Limite_codice_3, se Totale_Premio_cod_2 = 0: se 0 < Totale_Premio_cod_3 ≤ 3000, allora 3000; se 3001 ≤ Totale_Premio_cod_3 ≤ 5000, allora Totale_Premio_cod_3; se Totale_Premio_cod_3 > 5000, allora 5000
  - Limite_codice_3, se Totale_Premio_cod_2 > 0: se Totale_Premio_cod_3 > 5000, allora 5000; se 4001 ≤ Totale_Premio_cod_3 ≤ 5000, allora Totale_Premio_cod_3; se 0 < Totale_Premio_cod_3 ≤ 4000: con S = Totale_Premio_cod_2 + Totale_Premio_cod_3, se S ≤ 3000 allora 3000, se 3000 < S ≤ 4000 allora S, se S > 4000 allora 4000
  - Limite = il maggiore tra 3000, Limite_codice_1, Limite_codice_2, Limite_codice_3
- `A22` (nuova): Limite_Agevolazione = Limite - Totale_Benefit_Codice_1_Tass_Ord - Totale_Benefit_Codice_2_Tass_Ord - Totale_Benefit_Codice_3_Tass_Ord (se negativo, 0)
  - Se Totale_Benefit_Codice_1 > 3000: Benefit_Codice_1_Eccedente = Totale_Benefit_Codice_1 - 3000 e Totale_Benefit_Codice_1 ricondotto a 3000
  - Se Totale_Benefit_Codice_2 > 4000: Benefit_Codice_2_Eccedente = Totale_Benefit_Codice_2 - 4000 e Totale_Benefit_Codice_2 ricondotto a 4000
  - Se Totale_Benefit_Codice_3 > 5000: Benefit_Codice_3_Eccedente = Totale_Benefit_Codice_3 - 5000 e Totale_Benefit_Codice_3 ricondotto a 5000
  - Totale_Benefit = Totale_Benefit_Codice_1 + Totale_Benefit_Codice_2 + Totale_Benefit_Codice_3
- `A23` (nuova): Capienza_Agevolazione:
  Se Totale_Benefit > Limite_Agevolazione, allora Capienza_Agevolazione = 0 Incremento_Reddito = Totale_Benefit - Limite_Agevolazione + Benefit_Codice_1_Eccedente + Benefit_Codice_2_Eccedente + Benefit_Codice_3_Eccedente RC004010 = Incremento_Reddito
- `B23` (nuova): Capienza_Agevolazione:
  Se Totale_Benefit ≤ Limite_Agevolazione, allora Capienza_Agevolazione = Limite_Agevolazione - Totale_Benefit Incremento_Reddito = Benefit_Codice_1_Eccedente + Benefit_Codice_2_Eccedente + Benefit_Codice_3_Eccedente RC004010 = Incremento_Reddito
- `A25`: OPZIONE TASSAZIONE ORDINARIA (RC004007 = TRUE)
- `B25`: OPZIONE TASSAZIONE SOSTITUTIVA (RC004008 = TRUE)
- `A26`: RC004010 = Totale_Somme_Imposta_Sostitutiva
  Se Totale_Benefit > Limite_Agevolazione, allora RC004010 = Incremento_Reddito + Totale_Somme_Imposta_Sostitutiva RC004013 = Totale_Ritenute_Imposta_Sostitutiva
- `B26`: Totale_Somme_Imposta_Sostitutiva ≤ Capienza_Agevolazione:
  Capienza_Sostitutiva =  Capienza_Agevolazione - Totale_Somme_Imposta_Sostitutiva Importo_Tassazione_Sostitutiva = MIN (Capienza_Sostitutiva, Totale_Somme_Tassazione_Ordinaria) RC004011 = Importo_Tassazione_Sostitutiva
- `C26`: Totale_Somme_Imposta_Sostitutiva > Capienza_Agevolazione:
  RC004010 = Importo_Tassazione_Ordinaria Se Totale_Benefit > Limite_Agevolazione, allora RC004010 = Incremento_Reddito + Totale_Somme_Imposta_Sostitutiva
- `B27`: Base imponibile e Imposta sostitutiva:
  Base_Imponibile_Sostitutiva = Importo_Tassazione_Sostitutiva + Totale_Somme_Imposta_Sostitutiva (ricondurre a Capienza_Agevolazione se risultato è superiore) Imposta_Sostitutiva = Base_Imponibile_Sostitutiva x 0,05 A = Imposta_Sostitutiva - Totale_Ritenute_Imposta_Sostitutiva Se A > 0, riporta in RC004012 Se A < 0, riporta in RC004013
- `C27`: Imposta sostitutiva:
  A = (Capienza_Agevolazione x 0,05) - Totale_Ritenute_Imposta_Sostitutiva Se A > 0, riporta in RC004012 Se A < 0, riporta in RC004013

### Foglio Calcoli_RC16 · TASSAZIONE AGEVOLATA MANCE (RIGO RC16)

- `A3`: COSTANTI
- `A4`: Nome
- `B4`: Calcolo
- `A5`: Totale_Reddito_SettoreTuristico
- `B5`: Somma RC016001 di tutti i moduli
- `A6`: Totale_Somme_TassazioneOrdinaria
- `B6`: Somma RC016002 di tutti i moduli
- `A7`: Totale_Somme_ImpostaSostitutiva
- `B7`: Somma RC016003 di tutti i moduli
- `A8`: Totale_Ritenute_ImpostaSostitutiva
- `B8`: Somma RC016004 di tutti i moduli
- `A9`: Limite_Agevolazione
- `B9`: arrotonda (Totale_Reddito_SettoreTuristico x 0,30)
- `A12`: OPZIONE IMPOSTA SOSTITUTIVA (RC016006 = TRUE)
- `A13`: Tot_ImponibileSostitutiva = Totale_Somme_TassazioneOrdinaria + Totale_Somme_ImpostaSostitutiva
- `A14`: Se Tot_ImponibileSostitutiva ≤ Limite_Agevolazione, allora:
  Base_ImponibileSostitutiva = Tot_ImponibileSostitutiva Decremento_Reddito = Totale_Somme_TassazioneOrdinaria RC016009 = Decremento_Reddito
- `A16`: Se Tot_ImponibileSostitutiva > Limite_Agevolazione, allora:
  Base_ImponibileSostitutiva = Limite_Agevolazione DifferenzialeReddito = Tot_ImponibileSostitutiva - Limite_Agevolazione A = DifferenzialeReddito - Totale_Somme_TassazioneOrdinaria
- `A17`: A ≥ 0:
  IncrementoReddito = A RC016008 = IncrementoReddito
- `B17`: A < 0:
  Decremento_Reddito = MIN [abs(A), Totale_Somme_TassazioneOrdinaria RC016009 = Decremento_Reddito
- `A19`: ImpostaSostitutiva = arrotonda (Base_ImponibileSostitutiva x 0,05)
- `A20`: B = ImpostaSostitutiva - Totale_Ritenute_ImpostaSostitutiva
  Se B ≥ 0, allora riporta B in RC016010 Se B < 0, allora riporta abs(B) in RC016011
- `A23`: OPZIONE TASSAZIONE ORDINARIA (RC016005 = TRUE o RC006007 = TRUE)
- `A24`: Incremento_Reddito = Totale_Somme_ImpostaSostitutiva
  RC016008= Incremento_Reddito RC016011 = Totale_Ritenute_ImpostaSostitutiva

### Foglio Calcoli_RC17 · EROGAZIONI IN NATURA (RC17)

- `A3`: Calcola:
  Limite_Welfare: Se RC017002 = 0, allora Limite_Welfare = 1000, altrimenti se RC017002 > 0, Limite_Welfare = 2000 Totale_Welfare = somma RC017001 + RC017002 di tutti i moduli compilati
- `A5`: Totale_Welfare > Limite_Welfare
- `B5`: Totale_Welfare < =  Limite_Welfare e Limite_Welfare = 1000
- `C5`: Totale_Welfare < =  Limite_Welfare e Limite_Welfare = 2000
- `A6`: Se Limite_Welfare = 1000, allora:
  Incremento_Reddito = somma RC017001 <= 1000
- `B6`: Incremento_Reddito = 0
  Decremento_Reddito = 0
- `C6`: Decremento_Reddito = somma RC017001 > 1000
- `A7`: Se Limite_Welfare = 2000, allora:
  Incremento_Reddito = somma RC017001 <= 1000 + somma RC017002 < = 2000
- `A8`: RC017003 = Incremento_Reddito
- `C8`: RC017004 = Decremento_Reddito

### Foglio LavoroSportivo · LAVORO SPORTIVO

- `A3`: Crea un rigo RC per ogni campo compilato:
- `B3`: Tipologia Reddito RC001001
- `C3`: Indeterminato/Determinato RC001002
- `D3`: Reddito RC001003A
- `A4`: Se CU781 > 0, allora riporta:
- `B4`: 8
- `C4`: 1
- `D4`: CU781
- `A5`: Se CU784 > 0, allora riporta:
- `B5`: 8
- `C5`: 2
- `D5`: CU784
- `A6`: Se CU782 > 0, allora riporta:
- `B6`: 9
- `C6`: 1
- `D6`: CU782
- `A7`: Se CU785 > 0, allora riporta:
- `B7`: 9
- `C7`: 2
- `D7`: CU785
- `A8`: Se CU783 > 0, allora riporta:
- `B8`: 2
- `C8`: 1
- `D8`: CU783
- `A9`: Se CU786 > 0, allora riporta:
- `B9`: 2
- `C9`: 2
- `D9`: CU786
- `A10`: Giorni da lavoro dipendente CU006
- `B10`: Riporta in RC001003AB del primo rigo RC creato da questa CU
- `A15`: QUOTA ESENZIONE LAVORO SPORTIVO
- `A16`:
- `A17`: Calcola:
  C1 = RL021001 + RL021002 C2 = MIN (C1, 10000)
- `A19`: TRATTAMENTO TRIBUTARIO DAL 1/7/2023  SETTORE DILETTANTISTICO
- `A20`: Calcola:
  AgevolazioneSportivi = 15000 Totale_Cod8_QuadroRC = somma tutti i RC001003 con RC001001 = 8 Sportivi_RL = RL029001 + RL029002 Sportivi_RE = RE021004 Totale_Sportivi = Totale_Cod8_QuadroRC + Sportivi_RL + Sportivi_RE
- `A21`: AGEVOLAZIONE QUADRO RC
- `F21`: AGEVOLAZIONE QUADRO RL
- `A22`: Se presente ALMENO un RC001003 con RC001001 = 8, allora calcola:
  Percentuale_Cod8_QuadroRC = Totale_Cod8_QuadroRC / Totale_Sportivi Abbattimento_Cod8_QuadroRC = arrotonda (AgevolazioneSportivi x Percentuale_Cod8_QuadroRC) Abbattimento_LavoroSportivoDilettantistico = MIN (Abbattimento_Cod8_QuadroRC, Totale_Cod8_QuadroRC)
- `F22`: Se RigoRL29 = compilato, allora:
  - Se RE021004 = 0, allora calcola:           Abbattimento_SportiviRL =  AgevolazioneSportivi - Abbattimento_LavoroSportivoDilettantistico - Se RE021004 > 0, allora calcola:           Percentuale_SportiviRL = Sportivi_RL/Totale_Sportivi           Abbattimento_SportiviRL =  AgevolazioneSportivi x Percentuale_SportiviRL Sottrai in RL032001 il ValoreAbbattimentoRL = MIN (Abbattimento_SportiviRL, Sportivi_RL)
- `A23`: Se presente ALMENO un RC001003 con RC001001 = 9, allora calcola:
  Totale_Cod9_QuadroRC = somma tutti i RC001003 con RC001001 = 9 Abbattimento_LavoroSportivoProfessionistico = MIN (15000, Totale_Cod9_QuadroRC)
- `A24`: RC005004 = Abbattimento_LavoroSportivoDilettantistico + Abbattimento_LavoroSportivoProfessionistico
- `F25`: AGEVOLAZIONE QUADRO RE
- `F26`: Se RE021004 = compilato, allora calcola:
  Abbattimento_SportiviRE =  AgevolazioneSportivi - Abbattimento_LavoroSportivoDilettantistico - ValoreAbbattimentoRL Riporta in RE021004A il ValoreAbbattimentoRE = MIN (Abbattimento_SportiviRE, Sportivi_RE)
- `F29`: AGEVOLAZIONE QUADRO LM
- `F30`: In attesa di specifiche tecniche

## Catalogo messaggi

Dai fogli QuadroRCMessaggi e MessaggiGenericiPF dell'Excel, raggruppati per classe.

### QuadroRCMessaggi

| Chiave | Testo | Usato in |
|---|---|---|
| <a id="msg-AddizionaliComunaliNonPreviste"></a>`AddizionaliComunaliNonPreviste` | Addizionali comunali non previste rif. lavori socialmente utili - Verificare il tipo reddito | [RC001003G-C02](#RC001003G) |
| <a id="msg-AssenteConCod2"></a>`AssenteConCod2` | Deve essere assente con codice "2" in colonna 1 | [RC014002-C03](#RC014002) |
| <a id="msg-AssenzaDiRitenute"></a>`AssenzaDiRitenute` | Assenza di ritenute trattenute (acconto e saldo) indicate per il reddito di riferimento | [RC001003B-C04](#RC001003B), [RC007002A-C04](#RC007002A) |
| <a id="msg-BarrareSeModificataTassazioneDatorePerNonPossessoRequisiti"></a>`BarrareSeModificataTassazioneDatorePerNonPossessoRequisiti` | {0}: Barrare la casella se si intende modificare la tassazione agevolata operata dal datore di lavoro perché non si è in possesso dei requisiti previsti ad esempio:                      1) Nell'anno precedente sono stati percepiti redditi di lavoro dipendente di importo superiore a 80.000 Euro;                     2) premio di produzione erogato non in forza di un contratto di secondo livello | [RC004009-C01](#RC004009) |
| <a id="msg-BarrareSeModificataTassazioneDatorePerNonPossessoRequisitiMance"></a>`BarrareSeModificataTassazioneDatorePerNonPossessoRequisitiMance` | {0}: Barrare la casella se si intende modificare la tassazione agevolata operata dal datore di lavoro perché non si è in possesso dei requisiti previsti ad esempio nell'anno precedente sono state percepite somme superiori all'importo di 50.000 | [RC016007-C01](#RC016007) |
| <a id="msg-CampiIncompatibili"></a>`CampiIncompatibili` | I campi "Assenza requisiti" e "Tassazione sostitutiva" sono tra loro incompatibili | [RC004009-C02](#RC004009), [RC016007-C02](#RC016007) |
| <a id="msg-CampioneNonGestito"></a>`CampioneNonGestito` | Attenzione il calcolo con relativi abbattimenti per Campione d'Italia non è attualmente gestito | [RC001004-C03](#RC001004), [RC007003-C01](#RC007003) |
| <a id="msg-CompilareTipologiaReddito"></a>`CompilareTipologiaReddito` | Compilare Tipologia Reddito | [RC001002-C02](#RC001002) |
| <a id="msg-CompilatoInAssenzaDi"></a>`CompilatoInAssenzaDi` | {0}: Compilato in assenza di {1} | [RC016001-C02](#RC016001) |
| <a id="msg-CondizioneCasellaAssegniPresente"></a>`CondizioneCasellaAssegniPresente` | Può essere barrata solo se è presente un importo nella colonna 2 del rigo | [RC007001-C01](#RC007001) |
| <a id="msg-CondizionePresenzaCasiParticolari"></a>`CondizionePresenzaCasiParticolari` | {0}: E' necessario che almeno un rigo di dettaglio da RC1 a RC3 abbia nel campo 1 (Tipologia Reddito) il codice 2, 3 o 4 ovvero che per almeno uno dei righi RC7 o RC8 non sia barrata la casella di colonna 1 (Assegno del coniuge) | [RC000000-C02](#RC000000) |
| <a id="msg-ControlloAltriDati"></a>`ControlloAltriDati` | {0}: può assumere il valore {1} solo se la tipologia di reddito è {2} | [RC001004-C01](#RC001004), [RC001004-C02](#RC001004), [RC001004-C04](#RC001004) |
| <a id="msg-DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisiti"></a>`DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisiti` | {0}: Dato obbligatorio se risulta compilato almento uno degli importi in colonna 2, colonna 3 o colonna 4 e non è stata selezionata la casella 9 (Assenza requisiti) | [RC004007-C01](#RC004007), [RC004008-C01](#RC004008) |
| <a id="msg-DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisitiMance"></a>`DatoObbligatorioSeCompilatoENonSelezionataAssenzaRequisitiMance` | {0}: Dato obbligatorio se risulta compilato almento uno degli importi in colonna 1, colonna 2, colonna 3 o colonna 4 e non è stata selezionata la casella 7 (Assenza requisiti) | [RC016005-C01](#RC016005), [RC016006-C01](#RC016006) |
| <a id="msg-ErroreRC7"></a>`ErroreRC7` | {0}: Il codice 1 può essere indicato solo se non è barrata la casella RC007001 | [RC007003-C03](#RC007003) |
| <a id="msg-Giorni"></a>`Giorni` | Il numero di giorni di {0} può essere presente solo se è presente un reddito nella sezione I per il quale la relativa casella di colonna 1 abbia uno dei seguenti valori: {1} | [RC006001-C01](#RC006001), [RC006002-C01](#RC006002) |
| <a id="msg-ImportiCampo463CompilareManualmente"></a>`ImportiCampo463CompilareManualmente` | Presenza in Prospetto CU di importi nel campo 463 rilevanti per la compilazione di RC14 col. 3 o col. 4: verificare e compilare manualmente questi campi | [RC014003-C02](#RC014003), [RC014004-C02](#RC014004) |
| <a id="msg-ImportiCampo463VerificareCodice462"></a>`ImportiCampo463VerificareCodice462` | Presenza in Prospetto CU di importi nel campo 463: verificare il codice nel campo 462 delle CU per il riporto MANUALE nei campi RC14 col. 3 o col.4 | [RC014003-C03](#RC014003), [RC014004-C03](#RC014004) |
| <a id="msg-ImportoMaggioreRitenuteImpostaSostitutiva730"></a>`ImportoMaggioreRitenuteImpostaSostitutiva730` | {0}: L'importo indicato deve essere maggiore o uguale all'importo indicato nel campo 'Ritenute Imposta Sostitutiva da 730' | [RC004004-C02](#RC004004) |
| <a id="msg-ImportoRitenute"></a>`ImportoRitenute` | L'importo di {0} non può essere superiore {1}ammontare dei redditi esposti nei righi da RC1 a RC3 e nei righi da RC7 a RC8 | [RC010001-C01](#RC010001), [RC010001-C02](#RC010001), [RC010001-C03](#RC010001), [RC010001-C04](#RC010001), [RC010001-C05](#RC010001), [RC010002-C01](#RC010002), [RC010002-C02](#RC010002), [RC010002-C03](#RC010002), [RC010002-C04](#RC010002), [RC010002-C05](#RC010002), [RC010003-C01](#RC010003), [RC010003-C02](#RC010003), [RC010003-C03](#RC010003), [RC010003-C04](#RC010003), [RC010003-C05](#RC010003), [RC010004-C01](#RC010004), [RC010004-C02](#RC010004), [RC010004-C03](#RC010004), [RC010004-C04](#RC010004), [RC010004-C05](#RC010004), [RC010005-C01](#RC010005), [RC010005-C02](#RC010005), [RC010005-C03](#RC010005), [RC010005-C04](#RC010005), [RC010005-C05](#RC010005) |
| <a id="msg-IndetDetObbligatorio"></a>`IndetDetObbligatorio` | Il dato è obbligatorio se la colonna 1 assume i valori 2 o 3 o 4 o 8 o 9 | [RC001002-C01](#RC001002) |
| <a id="msg-InserireRedditoNelRigo"></a>`InserireRedditoNelRigo` | Inserire il reddito relativo nel rigo | [RC001003A-C01](#RC001003A), [RC001003A-C02](#RC001003A) |
| <a id="msg-NonSelezionabileSeNonCompilato"></a>`NonSelezionabileSeNonCompilato` | {0}: Non può essere selezionato se non risulta compilato {1} | [RC004007-C02](#RC004007), [RC016005-C02](#RC016005) |
| <a id="msg-ObbligatorioConCod1"></a>`ObbligatorioConCod1` | Obbligatorio con codice "1" in colonna 1 | [RC014002-C02](#RC014002) |
| <a id="msg-ObbligatorioRC1a3Cod2o3o4o8o9"></a>`ObbligatorioRC1a3Cod2o3o4o8o9` | Obbligatorio se in almeno uno dei righi da RC1 a RC3 è presente nella colonna 1 il codice 2 o 3 o 4 o 8 o 9 | [RC014001-C03](#RC014001) |
| <a id="msg-ObbligatorioSePresenteColonneDa2a6"></a>`ObbligatorioSePresenteColonneDa2a6` | {0}: Obbligatorio se risulta presente almeno una delle colonne da 2 a 6 | [RC004001-C02](#RC004001) |
| <a id="msg-ObbligatorioSePresenteImportoCol4"></a>`ObbligatorioSePresenteImportoCol4` | {0}: Obbligatorio in presenza di importo nella colonna 4 | [RC004003-C01](#RC004003), [RC016003-C01](#RC016003) |
| <a id="msg-PresenteSeInseritoReddito"></a>`PresenteSeInseritoReddito` | Può essere presente solo se inserito un reddito | [RC001003B-C01](#RC001003B), [RC001003F-C01](#RC001003F), [RC001003G-C01](#RC001003G), [RC001003H-C01](#RC001003H), [RC001003I-C01](#RC001003I), [RC007002A-C01](#RC007002A), [RC007002B-C01](#RC007002B), [RC007002C-C01](#RC007002C), [RC007002D-C01](#RC007002D), [RC007002E-C01](#RC007002E), [RC007003-C02](#RC007003) |
| <a id="msg-PresenteSoloSe"></a>`PresenteSoloSe` | {0}: Può essere presente solo se compilato {1} | [RC014003-C01](#RC014003), [RC014004-C01](#RC014004), [RC014008-C05](#RC014008) |
| <a id="msg-PresenteSoloSeCorrettivaIntegrativa"></a>`PresenteSoloSeCorrettivaIntegrativa` | {0}: 'Ritenute imposta sostitutiva da 730': Può essere presente solo se la dichiarazione è Correttiva nei termini, Integrativa a favore, integrativa o integrativa art. 2 co. 8-ter DPR 322/98 | [RC004003A-C01](#RC004003A) |
| <a id="msg-PresenteSoloSeImportoCol3"></a>`PresenteSoloSeImportoCol3` | {0}: Può essere presente solo in presenza di importo nella colonna 3 | [RC004004-C01](#RC004004), [RC016004-C01](#RC016004) |
| <a id="msg-PresenteSoloSeMaggioreDiZero"></a>`PresenteSoloSeMaggioreDiZero` | {0}: Può essere presente solo se {1} è maggiore di 0 | [RC011001-C01](#RC011001), [RC012001-C01](#RC012001) |
| <a id="msg-PresenzaCodiceAssenzaDatiColonneDa2a6"></a>`PresenzaCodiceAssenzaDatiColonneDa2a6` | {0}: Presenza di codice in assenza di dati nelle colonne da 2 a 6 | [RC004001-C01](#RC004001) |
| <a id="msg-PresenzaGiorniInAssenzaAltriCampi"></a>`PresenzaGiorniInAssenzaAltriCampi` | Presenza di giorni lavorativi in assenza degli altri campi del rigo | [RC001003E-C04](#RC001003E) |
| <a id="msg-RC001000"></a>`RC001000` | RC001000 | — |
| <a id="msg-RC004002"></a>`RC004002` | RC004002 | — |
| <a id="msg-RC004003"></a>`RC004003` | RC004003 | — |
| <a id="msg-RC004006"></a>`RC004006` | RC004006 | — |
| <a id="msg-RC004007"></a>`RC004007` | RC004007 | — |
| <a id="msg-RC004011"></a>`RC004011` | RC004011 | — |
| <a id="msg-RC005002"></a>`RC005002` | RC005002 | — |
| <a id="msg-RC005003"></a>`RC005003` | RC005003 | — |
| <a id="msg-RC006001"></a>`RC006001` | RC006001 | — |
| <a id="msg-RC006002"></a>`RC006002` | RC006002 | — |
| <a id="msg-RC009001"></a>`RC009001` | RC009001 | — |
| <a id="msg-RC010001"></a>`RC010001` | RC010001 | — |
| <a id="msg-RC010002"></a>`RC010002` | RC010002 | — |
| <a id="msg-RC010003"></a>`RC010003` | RC010003 | — |
| <a id="msg-RC010004"></a>`RC010004` | RC010004 | — |
| <a id="msg-RC010005"></a>`RC010005` | RC010005 | — |
| <a id="msg-RC011001"></a>`RC011001` | RC011001 | — |
| <a id="msg-RC012001"></a>`RC012001` | RC12001 | — |
| <a id="msg-RC014001"></a>`RC014001` | RC014001 | — |
| <a id="msg-RC015002"></a>`RC015002` | RC015002 | — |
| <a id="msg-Reddito"></a>`Reddito` | reddito | — |
| <a id="msg-RigoRP72CompilatoPresenzaRedditoCodice2QuadroRC"></a>`RigoRP72CompilatoPresenzaRedditoCodice2QuadroRC` | In presenza di valori nel rigo 72 del quadro RP deve essere presente un rigo con codice 2 con almeno un reddito | [RC001001-C02](#RC001001) |
| <a id="msg-RitenuteEAddizionaliMaggioriDiCampoReddito"></a>`RitenuteEAddizionaliMaggioriDiCampoReddito` | La somma delle ritenute e delle addizionali (acconto e saldo) indicate nel singolo rigo non può risultare superiore al campo reddito del medesimo rigo | [RC007002A-C03](#RC007002A) |
| <a id="msg-SePresenteCasiParticolariDeveEssere11"></a>`SePresenteCasiParticolariDeveEssere11` | {0}: Se presente, la casella Casi particolari deve assumere valore 11 | [RC010006-C01](#RC010006) |
| <a id="msg-SePresenteDeveEssereIndicatoRedLavDip"></a>`SePresenteDeveEssereIndicatoRedLavDip` | {0}: Se presente il campo, deve essere indicato almeno un reddito da lavoro dipendente nei righi da RC1 a RC3 con relativa colonna 2 = 2 | [RC010006-C02](#RC010006) |
| <a id="msg-SeValeDeveEsserePresente"></a>`SeValeDeveEsserePresente` | {0}: Se vale {1} deve essere presente {2} | [RC000000-C03](#RC000000) |
| <a id="msg-SommaRitenuteEAddizionaliMaggioriDiReddito"></a>`SommaRitenuteEAddizionaliMaggioriDiReddito` | La somma delle ritenute e delle addizionali (acconto e saldo) indicate nel singolo rigo non può risultare superiore al campo reddito del medesimo rigo | [RC001003B-C03](#RC001003B) |
| <a id="msg-SommaTreCampiNonSuperiore"></a>`SommaTreCampiNonSuperiore` | {0} : La somma degli importi dei tre campi del rigo non può essere superiore a {1} | [RC015001-C01](#RC015001), [RC015002-C01](#RC015002), [RC015003-C01](#RC015003) |
| <a id="msg-TotaleGiorniMaggiore365"></a>`TotaleGiorniMaggiore365` | {0}: La somma dei giorni di lavoro dipendente e dei giorni di pensione non può essere superiore a 365 | [RC006001-C02](#RC006001), [RC006002-C02](#RC006002) |
| <a id="msg-TrattamentoErogatoInserireCodice1"></a>`TrattamentoErogatoInserireCodice1` | {0} In presenza di Trattamento erogato inserire il codice 1 | [RC014001-C01](#RC014001) |
| <a id="msg-UtilizzareDate"></a>`UtilizzareDate` | Utilizzare le date per ogni periodo o per nessuno | [RC001003C-C04](#RC001003C) |
| <a id="msg-VerificareNonSovrapposizione"></a>`VerificareNonSovrapposizione` | Verificare autonomamente la non sovrapposizione dei periodi | [RC001003E-C03](#RC001003E) |
| <a id="msg-VuotoOSoloRedditiDaPensione"></a>`VuotoOSoloRedditiDaPensione` | Rigo compilabile solo in presenza di redditi diversi da quelli di pensione | [RC014001-C02](#RC014001), [RC014006-C03](#RC014006) |
| <a id="msg-BarrataSoloInPresenzaDi"></a>`BarrataSoloInPresenzaDi` | {0}: La casella può essere barrata solo se è compilato {1} | — |
| <a id="msg-ImpostaSostitutiva730IndicareCol4"></a>`ImpostaSostitutiva730IndicareCol4` | L'imposta sostitutiva trattenuta nel 730 va indicata in questo campo | [RC004004-C03](#RC004004) |

### MessaggiGenericiPF

| Chiave | Testo | Usato in |
|---|---|---|
| <a id="msg-CFNoValido"></a>`CFNoValido` | {0}: Codice Fiscale non valido | — |
| <a id="msg-DatoObbligatorioSeCompilata"></a>`DatoObbligatorioSeCompilata` | Dato obbligatorio se compilata casella {0} | [RC001001-C01](#RC001001) |
| <a id="msg-DatoObbligatorioSePresente"></a>`DatoObbligatorioSePresente` | Dato obbligatorio se presente {0} | [RC001003E-C02](#RC001003E) |
| <a id="msg-DatoObbligatorioSuRigo"></a>`DatoObbligatorioSuRigo` | {0}: Dato obbligatorio se compilato il rigo | [RC014008-C07](#RC014008), [RC016001-C01](#RC016001) |
| <a id="msg-NoInferioreDi"></a>`NoInferioreDi` | {0}: Non pu&ograve; essere inferiore di  {1} | [RC001003C-C02](#RC001003C) |
| <a id="msg-NoMinoreDi"></a>`NoMinoreDi` | {0}: Non pu&ograve; essere minore di  {1} | — |
| <a id="msg-NonPuoEssereInferioreDiP"></a>`NonPuoEssereInferioreDiP` | Non può essere inferiore a {0} | [RC001003D-C02](#RC001003D), [RC001003D-C03](#RC001003D) |
| <a id="msg-NonPuoEssereMaggioreDiP"></a>`NonPuoEssereMaggioreDiP` | Non può essere maggiore di {0} | [RC001003E-C01](#RC001003E), [RC014002-C01](#RC014002), [RC014008-C08](#RC014008) |
| <a id="msg-NonPuoEssereSuperioreA"></a>`NonPuoEssereSuperioreA` | Non può essere superiore a {0} | [RC014008-C06](#RC014008) |
| <a id="msg-NonValido"></a>`NonValido` | {0} non valido | [RC000000-C04](#RC000000), [RC000000-C05](#RC000000) |
| <a id="msg-QuadroNonCompilato"></a>`QuadroNonCompilato` | Nessun dato presente, eliminare il quadro. | [RC000000-C01](#RC000000) |
| <a id="msg-ValoreNonAmmesso"></a>`ValoreNonAmmesso` | Valore non ammesso | — |
| <a id="msg-VerificaDati"></a>`VerificaDati` | Verifica dati inseriti/importati | [RC0000000-C01](#RC0000000) |
| <a id="msg-NoMaggioreSomma_DiTuttiModuli"></a>`NoMaggioreSomma_DiTuttiModuli` | Non può essere maggiore della somma di {0} di tutti i moduli presenti | [RC014006-C05](#RC014006) |

## Punti aperti

| # | Campo / ID | Problema rilevato nell'Excel | Proposta |
|---|---|---|---|
| 1 | RC004003A | Origine dati Vincolato senza descrizione del vincolo nella colonna Calcoli | Descrivere il vincolo in Calcoli |
| 3 | RC000000 | Formato `N2` non presente nell'elenco dei formati ammessi | Confermare il formato e aggiungerlo a formati.md con la sua descrizione |
| 4 | RC001003AD, RC001003AK, RC001003AF, RC001003AL, RC001003AG, RC001003AH, RC001003AI, RC001003A, RC001003B, RC001003F, RC001003G, RC001003H, RC001003I, RC007002A, RC007002B, RC007002C, RC007002D, RC007002E | Formato `VP` non presente nell'elenco dei formati ammessi | Confermare il formato e aggiungerlo a formati.md con la sua descrizione |
| 5 | RC001003B-C02, RC007002A-C02, RC014002-C04, RC014005-C02, RC015001-C02, RC015002-C02, RC015003-C02 | Paragrafo della colonna Controlli senza gravità (né errore né warning): di solito è la definizione di un valore di supporto (es. sommaRitenuteAddizionali) usato dal controllo successivo | Confermare; nella prossima versione unirlo al controllo che lo usa o spostarlo in Costanti e condizioni |
| 6 | RC001003B, RC001003C, RC001003D, RC001003E, RC001003F, RC001003G, RC001003H, RC001003I | Campo `RC00103A` citato ma non presente nel quadro | Verificare il codice (possibile refuso) |
| 7 | RC001003C-C01, RC001003D-C01 | Messaggio `MessaggiGenericiPF.NoMaggioreDi` citato nel controllo e assente dal catalogo | Aggiungere la chiave al foglio MessaggiGenericiPF o correggere il riferimento |
| 8 | RC001003C-C03, RC001003D-C04 | Messaggio `MessaggiGenericiPF.ObbligatorioSePresente` citato nel controllo e assente dal catalogo | Aggiungere la chiave al foglio MessaggiGenericiPF o correggere il riferimento |
| 10 | RC007003-C03 | Classe del messaggio scritta `QuadroR CMessaggi` (con uno spazio) invece di `QuadroRCMessaggi` (la chiave esiste in QuadroRCMessaggi) | Correggere il nome della classe in QuadroRCMessaggi |
| 12 | RC014005-C01, RC014005-C03, RC014008-C02, RC014008-C03, RC014008-C04 | Classe del messaggio scritta `MessaggiGenerici` invece di `MessaggiGenericiPF` (la chiave esiste in MessaggiGenericiPF) | Correggere il nome della classe in MessaggiGenericiPF |
| 13 | QuadroRCMessaggi | Messaggi del catalogo mai citati nei controlli del foglio RC: RC001000, RC004002, RC004003, RC004006, RC004007, RC004011, RC005002, RC005003, RC006001, RC006002, RC009001, RC010001, RC010002, RC010003, RC010004, RC010005, RC011001, RC012001, RC014001, RC015002, Reddito | Verificare se sono usati nei fogli di calcolo/prospetto o se vanno eliminati |
| 14 | MessaggiGenericiPF | Messaggi del catalogo mai citati nei controlli del foglio RC: CFNoValido, NoMinoreDi, ValoreNonAmmesso | Verificare se sono usati nei fogli di calcolo/prospetto o se vanno eliminati |
| 15 | foglio RC | Colore della linguetta #92D050 non presente nella Legenda | Indicare lo stato dell'analisi (completo / da analizzare / non definitivo) |
| 17 | RC005006 | La formula 2026 con RC18 è ricavata da istruzioni (p. 51: "+ RC18 col. 1 … - RC18, col 2") e modello (solo "- RC18 col. 2"); nelle specifiche la formula non è leggibile in modo univoco (D14, Media) | Verificare sul PDF delle specifiche 2026 a p. 350 |
| 18 | RC015001-C01, RC015002-C01, RC015003-C01 | Limite 459 ricavato dalla detrazione 2025 di 458,50 euro arrotondata per eccesso, come 611 da 610,50 (D15, Media) | Confermare il criterio di arrotondamento; proposta: limite in Costanti, aggiornato ogni anno |
| 19 | RC014010-C01 | Controllo dedotto dalle istruzioni (col. 10 non compilata se col. 9 = 2), non letto nelle specifiche; messaggio da definire (D11, Media) | Verificare il controllo sul PDF delle specifiche 2026 a p. 354 e scegliere il messaggio |
| 20 | RC009001 | Dal 2026 il totale dei redditi assimilati è RC009002: i rimandi a RC009001 nelle formule di altri quadri vanno aggiornati (specifiche B pp. 136, 139, 164; D17, Media) | Riportare la modifica nelle analisi di RN e dei calcoli del reddito complessivo |
| 21 | RC014005 | Istruzioni 2026 p. 56: "Nella colonna 1 va invece indicato il codice 2 …" probabile refuso per colonna 5 (e colonna 9) (D16, Bassa) | Verificare nelle versioni successive delle istruzioni o nelle FAQ |
| 22 | RC014005, RC014006 | Origine CalcolatriceRC14Col5/Col6: le calcolatrici sono nel Prospetto CU e devono riportare i nuovi punti 718/719 (e 720, 721) della CU | Aggiornare l'analisi del Prospetto CU e delle calcolatrici |
| 23 | RC014003-C01, RC014004-C01, RC014008-C05, RC014008-C07 | I controlli citano RC014005-RC014007: in RC014003-C01 e RC014004-C01 con il significato 2025 (redditi e bonus); RC014008-C05 e C07 sono stati ripresi adattandoli ai nuovi significati, da confermare | Riscrivere o confermare i controlli sui nuovi significati delle colonne 5-8 |
| 24 | RC009001, RC014005, RC014007, RC014008, RC014009, RC014010, RC018001, RC018002 | Campi applicativi da definire (nella scheda c'è una proposta di nome) | Definirli con lo sviluppo |
| 25 | RC018001, RC018002 | Da decidere se il rigo RC18 è multimodulo (pulsanti aggiungi/elimina) e da dove arriva il punto 476 (Prospetto CU) | Decidere con l'analisi del Prospetto CU |
| 26 | RC007002 | Il punto 480 della CU (compensi addetti alle corse ippiche) va riportato dal Prospetto CU nel rigo RC7 con codice 3 in col. 3 | Aggiornare l'analisi del riporto da Prospetto CU a RC |

## Storico versioni

| Versione | Data | Descrizione |
|---|---|---|
| v0 | 2026-12-09 | Import da `PF2025_Quadro RC_ProspettoCU.xlsx` (modificato il 2026-12-09), fogli RC, Calcoli_RC4, Calcoli_RC16, Calcoli_RC17, LavoroSportivo, Costanti, QuadroRCMessaggi, MessaggiGenericiPF |
| v1.0 | 09/12/2026 | Aggiornamento da `differenze/2025def_vs_2026def/RC.md` (documentazione AdE REDDITI PF 2025 → 2026): 9 campi modificati, 5 eliminati e reinseriti come nuovi (stesso codice, altro significato), 5 nuovi; controlli 5 modificati / 8 nuovi / 10 eliminati |
| v1.1 | 09/12/2026 | Nuova versione da `RC_v1.0.md` consolidata (autore: Lucia); modifiche in "Modifiche della versione in corso" |
| v1.2 | 09/12/2026 | Nuova versione da `RC_v1.1.md` consolidata (autore: Daniela); modifiche in "Modifiche della versione in corso" |
