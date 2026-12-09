# Panoramica Team Medicaweb

Strumento interno di Medicaweb per organizzare il lavoro del team: bacheche personali (giornata di oggi e calendario della settimana), calendari social dei clienti, attività in anticipo sui mesi successivi, branding, richieste extra, revisioni, tag e messaggi.

## Dove vive oggi

La pagina è pubblicata come artifact su claude.ai e il team la usa da lì:
https://claude.ai/artifact/FK5TKRikww39nu51DHFC1M

Questo repository è la **copia del codice**: serve come copia di sicurezza, per avere lo storico delle modifiche e come base per la futura migrazione su Supabase e Netlify (Team Workspace, `team.medicaweb.it`).

Il codice da solo non funziona fuori da claude.ai: usa i servizi dell'ambiente degli artifact (`claude.use(...)`):

| Servizio | A cosa serve |
| --- | --- |
| `db` | Tutti i dati (15 raccolte: social, anticipi, branding, richieste, discussioni, modifiche, bacheca, shooting, tempi, scarti, utenti, progetti, proposte, log, config) |
| `user` | Chi è collegato e i suoi permessi |
| `mcp` (Slack) | Avvisi Slack quando si assegna un'attività o si tagga qualcuno |
| `assets` | File caricati nelle discussioni |

## Cosa contiene

- `index.html`: la pagina intera (struttura, stile e logica in un solo file).

**Nessun dato** di clienti o del team è salvato qui: i dati restano nel database dell'artifact.

## Come si aggiorna

Ogni modifica alla Panoramica viene pubblicata sull'artifact e poi salvata anche qui, con un messaggio che spiega cosa è cambiato. Per tornare a una versione precedente si parte dallo storico dei commit.

Il repository è privato: contiene la logica di lavoro interna di Medicaweb.
