# Confronto offerte luce con Power BI

Report Power BI che confronta le offerte luce del mercato libero con la propria fornitura, usando gli open data del [Portale Offerte](https://www.ilportaleofferte.it) di ARERA e Acquirente Unico.

Risponde a tre domande:

- Quanto posso risparmiare rispetto all'offerta che ho oggi?
- Quali offerte sono davvero confrontabili e quali vanno lette a mano?
- A quale prezzo dell'energia all'ingrosso (PUN) conviene il prezzo fisso?

> **I consumi e la fornitura attuale nel repository sono valori di esempio.** Vanno sostituiti con i propri.

## Pagine

| Pagina | Contenuto |
|---|---|
| Panoramica | Costo attuale, migliore offerta, risparmio e le 10 offerte meno care |
| Classifica | Tutte le offerte con costo, risparmio, verifica e link |
| Scenario PUN | Migliore fissa, migliore variabile e offerta attuale al variare del PUN |
| Metodo | Fonte, calcolo e limiti |

## Come usarlo

Serve Power BI Desktop per Windows, in una versione recente.

- **Per vedere subito il report:** aprire `pbix/ARERA_ENERGIA.pbix`. Contiene i dati dell'8 dicembre 2026.
- **Per lavorare sul progetto:** aprire `pbip/ARERA_ENERGIA.pbip` e premere **Aggiorna**. Il progetto non contiene dati, quindi all'inizio è vuoto.

Se Power BI chiede le credenziali per il sito del Portale Offerte, scegliere l'accesso **Anonimo**.

### Inserire i propri dati

In **Trasforma dati**, aprire l'**Editor avanzato** di queste due query:

| Query | Cosa inserire | Valori di esempio |
|---|---|---|
| `profilo` | kWh annui per fascia | F1 800, F2 900, F3 1.000 |
| `OffertaAttuale` | Quota fissa in €/anno e prezzi in €/kWh | 120 €; F1 0,14, F2 0,15, F3 0,13 |

Nel codice i decimali si scrivono con il punto. I prezzi si trovano nella bolletta o nelle condizioni economiche del contratto.

### Cambiare zona

Il report considera le offerte attivabili a Roma. Per un'altra zona, nella query `dimOfferta` sostituire i codici `"12"`, `"058"` e `"058091"` con i codici ISTAT di regione, provincia e comune. La colonna si chiama `Disponibile_Roma`: conviene lasciare il nome, perché è usato nei filtri, e aggiornare i testi nelle pagine.

## Calcolo

```text
Costo annuo = quota fissa
            + componenti del venditore (€/kWh) × kWh della fascia
            + PUN × 1,10 × kWh annui        (solo offerte variabili)
```

Il fattore 1,10 rappresenta le perdite di rete. Il PUN è uno scenario scelto nel report, uguale per tutte le fasce.

### Verifica delle offerte

La misura `Verifica Offerta` esclude dai KPI le offerte che falserebbero il confronto. Restano visibili nella pagina Classifica.

| Esito | Significato |
|---|---|
| OK | Usata nei KPI |
| Riservata | Nome o descrizione citano convenzioni, partner, Guardia di Finanza o over 65 |
| Solo non residenti | Non attivabile da clienti residenti |
| Prezzo anomalo | Una componente supera 1 €/kWh |
| Quota fissa a zero | Nessun costo fisso dichiarato |
| Prezzi multipli | Più prezzi per la stessa componente e fascia, ad esempio a scaglioni |
| Unità non gestita | Una componente usa un'unità diversa da €/anno e €/kWh |
| Senza prezzi | Nessuna componente di prezzo |

## Modello

```mermaid
erDiagram
    dimOfferta ||--o{ factComponenti : COD_OFFERTA
    dimOfferta {
        string COD_OFFERTA
        string NOME_OFFERTA
        string Prezzo
    }
    factComponenti {
        string COD_OFFERTA
        string FASCIA_COMPONENTE
        double PREZZO
        string UNITA_MISURA
    }
```

`profilo`, `OffertaAttuale` e `PUN` non hanno relazioni: sono parametri letti dalle misure.

## Limiti

- Il costo riguarda la sola quota vendita: mancano rete, oneri di sistema, accise, IVA e canone TV.
- Sconti, bonus e tetti di prezzo non sono calcolati.
- La query esclude le componenti con `TIPOLOGIA` = `02`, interpretate come opzionali. L'esclusione vale dal primo aggiornamento: i dati già presenti nel `.pbix` sono precedenti.
- La colonna delle condizioni limitanti va sempre controllata sul sito del venditore.

Il report è un esercizio di analisi, non una consulenza. Prima di firmare, leggere la scheda sintetica dell'offerta.

## Contribuire senza pubblicare dati personali

- Modificare il progetto in `pbip/`, non il file `.pbix`: Power BI Desktop scrive il nome utente di Windows dentro ogni `.pbix` che salva.
- Prima di ogni commit controllare che `profilo` e `OffertaAttuale` contengano i valori di esempio.
- Non inserire percorsi locali nelle query.

## Dati e licenza

I dati provengono dagli open data del Portale Offerte e restano soggetti alle condizioni d'uso della fonte. Il progetto non è affiliato ad ARERA o Acquirente Unico.

Il codice è distribuito con licenza [MIT](LICENSE).
