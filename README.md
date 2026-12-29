# Chiesa Evangelica Neapolis

[**Visita il sito**](https://ceneapolis.it/) · [Sermoni](https://ceneapolis.it/#sermoni) · [Attività](https://ceneapolis.it/#attivita) · [Contatti e indicazioni](https://ceneapolis.it/#contatti)

Il sito della Chiesa Evangelica Neapolis di Napoli raccoglie in un’unica pagina le informazioni per partecipare agli incontri, la storia della comunità e gli ultimi messaggi pubblicati su YouTube.

Il frontend è scritto in **HTML, CSS e JavaScript**. Il sito è pubblicato su **GitHub Pages** con dominio personalizzato e non richiede una fase di build.

## Scelte di sviluppo

- **Video aggiornati.** La sezione Sermoni recupera gli ultimi tre video del canale YouTube. Se il caricamento fallisce, resta visibile una selezione di video definita nel progetto.
- **Mappa su richiesta.** La mappa viene caricata quando il visitatore si avvicina alla sezione o la apre esplicitamente. Chi consulta solo gli orari o i sermoni evita così di scaricarla all’avvio.
- **Contenuti separati dall’interfaccia.** Testi e collegamenti sono raccolti in un file dedicato, così è possibile aggiornarli senza modificare i componenti.

## Avvio in locale

Con Git e Python 3 installati, esegui nel terminale

```sh
git clone https://github.com/NunzioMerone/neapolis.git
cd neapolis
python3 -m http.server 8000 --bind 127.0.0.1
```

Apri [la pagina locale](http://127.0.0.1:8000/) e usa `Ctrl+C` nel terminale per arrestare il server.

## Struttura del progetto

| File | Funzione |
| --- | --- |
| [`index.html`](index.html) | Pagina di ingresso |
| [`assets/js/content.js`](assets/js/content.js) | Testi, collegamenti e dati delle sezioni |
| [`assets/js/components.js`](assets/js/components.js) | Componenti che generano il contenuto HTML |
| [`assets/js/main.js`](assets/js/main.js) | Navigazione, animazioni, video e mappa |
| [`assets/css/styles.css`](assets/css/styles.css) | Stili e layout responsive |
| [`CNAME`](CNAME) | Dominio personalizzato per GitHub Pages |

## Verifiche prima della pubblicazione

- Prova il menu su schermo stretto e controlla che i collegamenti portino alla sezione corretta.
- Blocca la richiesta del feed video negli strumenti di sviluppo del browser e verifica che la selezione di riserva resti disponibile.
- Ricarica la pagina dall’inizio e controlla nella scheda Rete che la mappa venga richiesta solo quando serve.
