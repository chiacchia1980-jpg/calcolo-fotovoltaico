# Calcolo fotovoltaico

App installabile per il cellulare (PWA) che stima la resa di un impianto fotovoltaico in Italia:

- **Impianto:** località (circa 8.000 comuni, GPS o coordinate da Google Maps), moduli, inclinazione, orientamento e perdite.
- **Produzione:** produzione mensile, media mensile e totale annuo.
- **Risparmio:** autoconsumo, batteria, detrazione fiscale, rientro dell'investimento e flusso di cassa a 25 anni.
- **Preventivo:** voci modificabili, IVA e sconto; si scarica, si stampa o si salva in PDF.

La produzione è una stima calcolata con un modello climatico semplificato (scarto tipico ±5–10%). Per un dato certificato confrontala con PVGIS.

## Installazione su Android

Apri l'indirizzo GitHub Pages del repository con Chrome, poi tocca **Installa** nell'app oppure il menu ⋮ e scegli **Installa app**.

## Dati

`comuni.json` contiene `[nome, sigla provincia, lat, lon, ex comune]` ed è ricavato dagli elenchi pubblici dei comuni italiani di opendatasicilia/comuni-italiani (elenco aggiornato) e di MatteoHenryChinaski/Comuni-Italiani-2018-Sql-Json-excel (coordinate).

## Aggiornamenti

Quando modifichi i file, cambia `VERSION` in `sw.js`, così i telefoni scaricano la nuova versione.
