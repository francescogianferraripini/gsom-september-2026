# Specifica slide — PC AI 28: Agentic AI — la preparazione della KB, regole per l'organizzazione dei dati
## Francesco Gianferrari Pini — Corso PC AI

**Sezione 3 — Il dato strutturato, 2/2: dove si interroga**
**Obiettivo di apprendimento**: il partecipante sa leggere uno star schema (fatti, dimensioni, granularità, metriche), sa perché l'analitico denormalizza e storicizza di proposito, riconosce il fanout e sa come si evita, sa che la sicurezza analitica sta nel database e che l'agente deve interrogare con l'identità dell'utente, sa che cosa fa il data management (cambia forma e arricchisce) e qual è il suo antipattern, sa dove Kimball regge e dove no (e che cos'è un data vault), sa collocare gli strumenti su tre scale, e sa quali punti aperti sono il mandato della Data Governance.
**Messaggio chiave (takeaway)**: L'analitico è il dato riscritto per chi fa domande. È il posto dove entra l'agente.
**Budget**: ~32 min, 15 slide (con la 25b) + separatore. Ripartizione: ingresso e nascita 2, star e sue regole 4 (fatti/dimensioni, denormalizzazione, granularità, fanout), sicurezza 1, data management 2, Kimball pregi e limiti 2, tool 2, pagella 1, governance e cerniera 1.
**Stato**: allineata al deck `presentation-28/` (15 set 2026); **caso unico in spina dorsale** deciso il 15 set 2026 dopo la lezione e costruito nel deck lo stesso giorno (slide 1b, `traccia-mini-sec2..7.svg`, 25b, nota della 4; vedi *Impianto*, sez. 1)

### Tabella file → slide

| File | Slide |
|------|-------|
| `slides/slide-div-sec3.html` | Separatore — Sezione 3: Il dato strutturato, 2/2: dove si interroga |
| `slides/slide14-excel-dwh.html` | Slide 14 — Da Excel al data warehouse |
| `slides/slide15-dwh-nasce.html` | Slide 15 — Data warehouse: dove e come nasce |
| `slides/slide16-star.html` | Slide 16 — Fatti e dimensioni: lo star schema |
| `slides/slide17-denormalizzazione.html` | Slide 17 — La denormalizzazione, di proposito |
| `slides/slide18-granularita.html` | Slide 18 — La granularità e le metriche |
| `slides/slide19-fanout.html` | Slide 19 — Join e fanout |
| `slides/slide20-sicurezza.html` | Slide 20 — Sicurezza: tabella, colonna, riga |
| `slides/slide21-data-management.html` | Slide 21 — Il data management come trasformazione di forma |
| `slides/slide22-pipeline-per-report.html` | Slide 22 — L'antipattern: una pipeline per report |
| `slides/slide23-pregi-kimball.html` | Slide 23 — Pregi di Kimball |
| `slides/slide24-limiti-vault.html` | Slide 24 — Limiti di Kimball, e cenni al data vault |
| `slides/slide25-spettro-tool.html` | Slide 25 — Lo spettro dei tool: da Databricks a DuckDB |
| `slides/slide25b-duckdb-sandbox.html` | Slide 25b — Il motore piccolo entra nel sandbox |
| `slides/slide26-pagella-analitico.html` | Slide 26 — La pagella dell'analitico |
| `slides/slide27-governance.html` | Slide 27 — Qualità, completezza, ownership, dipendenze |

---

> **Filo della sezione.** È l'approfondimento della sezione 2, dichiarato nel titolo (2/2) e nella cerniera della Slide 13. Si entra dal foglio Excel (Slide 14), si vede da dove viene il data warehouse (Slide 15, l'ETL), poi il modello di Kimball con le sue quattro regole (fatti e dimensioni, denormalizzazione di proposito, granularità, fanout: 16–19), la sicurezza a tre livelli (20), il data management come trasformazione di forma che arricchisce (21) e il suo antipattern (22), pregi e limiti di Kimball con il data vault (23–24), gli strumenti (25) e il motore piccolo nel sandbox dell'agente (25b), la pagella dell'analitico (26), e infine i punti aperti che sono il mandato della Data Governance, con la cerniera al non strutturato (27). Il separatore porta la traccia della Slide 1b con la riga del conteggio accesa (`SpedFast 407`): la seconda metà della domanda, fatta con una query sul transazionale, è sbagliata per fanout, e si risolve nella 25b. A voce: la risoluzione segue l'ordine delle forme, non delle domande; la prima metà (contratto e policy) torna alla slide 48.
>
> **Slide 14** è quella tolta dalla sezione 2 ("Da Excel al data warehouse"): qui è l'ingresso motivazionale a Kimball.
>
> **La sicurezza** è detta in due posti: nel transazionale sta nell'applicazione, quindi nel tool (Slide 11, aggiornata); nell'analitico sta nel database, a tre livelli (Slide 20). È la ragione per cui l'agente può interrogare l'analitico direttamente, purché con l'identità di chi gli parla.
>
> **Il data vault** (Slide 24): detto a voce che spesso è un formato intermedio, da cui vengono comunque rigenerati i data mart a star schema; il visual è una transizione a due tempi dalla stella al vault.
>
> **Ripresa dal 27** (Slide 25b): il riquadro-payload della slide 20 del 27 (`ordini_08.json`) con DuckDB al posto dello script Python; eyebrow *dall'incontro 27*, che porta anche la 25.
>
> **Slide 27** chiude la sezione e porta la cerniera: se il budget stringe si corre sui quattro punti, ma non si taglia (senza, la cerniera va rimessa sulla 26).
>
> **Esempio Acme in questa sezione**: `fatto_spedizioni`, `fatto_reclami`, `dim_corriere`, `dim_cliente`, `dim_data` (niente `dim_prodotto`: alla granularità spedizione il prodotto non è una dimensione, una spedizione ne contiene più d'uno); SpedFast che passa da `standard` a `espresso` (storicizzazione); i totali del 27 (121 · 44 · 22); l'importo delle spedizioni SpedFast nel fatto (184.300 €; con il fanout ×9 diventa 1.658.700 €); i tre "ritardo medio" (3,8 · 3,2 · 4,1); il responsabile della Lombardia (Marco) per la row level security.
>
> **Codice in questa sezione**: DDL di fatto e dimensione (Slide 16, da saltare se serve), le due query del fanout (Slide 19), il SQL DuckDB nel sandbox (Slide 25b). Sempre con la lettura in italiano a fianco.
>
> **Slide a tempi in questa sezione**: 16 (DDL e stella sovrapposti, due tempi, classe `.swap`), 22 e 23 (tre tempi, con i punti che si accendono al loro tempo), 24 (stella → vault, con il tempo 1 in `fade-out`). **Formato delle tabelle**: le figure 16, 21 e 23 disegnano le tabelle allo stesso modo (riquadro con testata, elenco delle colonne, sigle FK a destra, misure in burgundy con la barretta).

---

## Slide 14 — Da Excel al data warehouse

**Messaggio**: l'analisi, nelle aziende, nasce in un foglio: una tabella sola, che chiunque legge. Il foglio non regge per due ragioni precise, le copie che divergono e il volume; il data warehouse è il foglio che tutti volevano, costruito perché regga.

**Layout**: titolo in alto; i tre punti di testo a sinistra (~40%); visual al centro-destra (~55%); nota in basso.

**Testo**:
- Eyebrow: *SEZIONE 3 · IL DATO STRUTTURATO, 2/2: DOVE SI INTERROGA*
- Titolo: *Da Excel al data warehouse*
- Punti:
  1. **Perché piace**: *una tabella sola, una riga per spedizione, con dentro cliente, corriere, importo, ritardo. Niente join, niente schema da conoscere: si filtra, si fa una pivot, si legge. È la forma in cui una persona vuole il dato.*
  2. **Perché non regge**: *ogni analista se ne fa una copia, e le copie divergono: tre "ritardo medio" diversi nella stessa riunione, nessuno sa quale sia vero. E a un milione di righe il foglio si ferma. Il foglio fallisce su "non ridondante" e su "veritiera".*
  3. **Il data warehouse**: *la stessa tabella larga, tenuta una volta sola, in un database, alimentata dal transazionale e con un responsabile. Kimball ne ha scritto la forma trent'anni fa: una tabella dei fatti e le sue dimensioni. Sembra il foglio; regge un milione di righe e non diverge.*
- Nota in basso: *L'analitico non è "un altro database": è il transazionale riscritto per chi fa domande. Ed è dove entra l'agente, che fa domande.*

**Visual**: `slide14-excel-dwh.svg`.

**Prompt per schema SVG**:
> **A sinistra**, il foglio `spedizioni.xlsx`: una griglia larga con le colonne `cliente · corriere · importo · giorni_ritardo` e alcune righe; dietro, due copie sfalsate etichettate `v2_marco.xlsx` e `FINALE_def.xlsx`. Le tre copie mostrano tre valori di `ritardo medio` diversi (`3,8` · `3,2` · `4,1`), con l'etichetta *tre verità*.
>
> **A destra**, la stessa griglia, una sola, dentro un cilindro etichettato `data warehouse`, con sotto tre righe: `una copia · un responsabile · 1.000.000 di righe`.
>
> Fra i due, una freccia etichettata *lo stesso foglio, costruito perché regga*.
>
> **Elemento focale**: i tre valori diversi a sinistra contro il valore unico (`3,8`) a destra.

## Slide 15 — Data warehouse: dove e come nasce

**Messaggio**: il data warehouse è una derivazione: nasce sugli stessi database relazionali del transazionale, alimentato da processi ETL che leggono i sistemi di record, li trasformano e li caricano in una forma fatta per le domande.

**Layout**: titolo in alto; i tre punti di testo a sinistra (~40%); visual al centro-destra (~55%): il flusso di alimentazione; nota in basso.

**Testo**:
- Titolo: *Data warehouse: dove e come nasce*
- Punti:
  1. **Una derivazione**: *negli anni Novanta i database relazionali erano il solo motore serio, e servivano a scrivere transazioni. Il data warehouse è nato come un modo di usarli al contrario: pochi scriventi, molti lettori, letture su milioni di righe. Stesse tabelle, stesso SQL, un altro mestiere.*
  2. **Alimentato da ETL**: *ogni notte (o ogni ora) un processo estrae dai sistemi di record (ordini, CRM, reclami), trasforma (pulisce, ricompone le join, calcola il ritardo, allinea i nomi) e carica nel data warehouse. Il dato non nasce qui: arriva qui, in un'altra forma. Chi scrive l'ETL decide quella forma.*
  3. **E i motori si sono adattati**: *i database analitici moderni tengono i dati per colonna: sommare gli importi di un milione di righe legge una colonna sola. Da qui gli strumenti della slide 25, che parlano tutti lo stesso SQL.*
- Nota in basso: *Per l'agente conta una cosa: la lingua è la stessa del transazionale, il SQL della slide 10. Cambia il dato che trova dall'altra parte, e quanto è leggibile.*

**Visual**: `slide15-etl.svg`.

**Prompt per schema SVG**:
> Flusso orizzontale da sinistra a destra. **A sinistra** tre cilindri, `ordini (gestionale)` · `CRM` · `reclami (ticketing)`, ognuno con dentro le proprie tabelle normalizzate in miniatura (tre o quattro rettangolini collegati) e l'etichetta `24/7, scritture`. **Al centro** un blocco `ETL` con dentro i tre verbi in verticale, `estrai · trasforma · carica`, e a lato `ogni notte`; sopra il blocco l'etichetta *pulisce, ricompone, calcola, allinea i nomi*. **A destra** un cilindro `data warehouse` con dentro una stella in miniatura (`fatto` al centro, tre `dim` intorno) e l'etichetta `letture, milioni di righe`. Frecce dai tre cilindri all'ETL e dall'ETL al data warehouse.
>
> **Elemento focale**: il blocco ETL, e il cambio di forma dei dati che attraversa: a sinistra tabelle sparse, a destra una stella.

## Slide 16 — Fatti e dimensioni: lo star schema

**Messaggio**: il modello di Kimball ha due tipi di tabella soltanto: i fatti, una riga per evento misurabile, e le dimensioni, una riga per cosa con cui si guarda il fatto. Al centro il fatto, intorno le dimensioni: una stella. È la forma che chi fa domande legge senza conoscere lo schema.

**Layout**: titolo in alto; i tre punti di testo a sinistra (~35%); a destra (~60%) due tempi sullo stesso spazio (classe `.swap`): prima il riquadro DDL a tutta colonna, al click la stella a tutta colonna al suo posto; nota in basso.

**Testo**:
- Titolo: *Fatti e dimensioni: lo star schema*
- Punti:
  1. **Il fatto**: *una riga per evento: una spedizione. Porta le misure (importo, giorni di ritardo) e le chiavi verso le dimensioni. È lunga (milioni di righe) e stretta.*
  2. **Le dimensioni**: *una riga per cosa: un corriere, un cliente, un giorno. Portano gli attributi con cui si filtra e si raggruppa: il nome del corriere, la regione del cliente, il mese. Sono corte e larghe.*
  3. **La stella**: *ogni dimensione si aggancia al fatto con una join sola, sempre uguale. Non serve conoscere lo schema: si parte dal fatto e si esce verso la dimensione che serve. È leggibile da una persona, e da un modello.*
- Riquadro DDL (HTML, monospaziato, lettura a fianco; **da saltare a voce se serve**):
  ```
  CREATE TABLE dim_corriere (
    id_corriere   INT PRIMARY KEY,
    nome          VARCHAR(40),        -- SpedFast
    tipo          VARCHAR(20),        -- espresso / standard
    contratto_dal DATE
  );
  CREATE TABLE fatto_spedizioni (
    id_spedizione   INT PRIMARY KEY,
    id_corriere     INT REFERENCES dim_corriere,   -- una join, sempre questa
    id_cliente      INT REFERENCES dim_cliente,
    id_data         INT REFERENCES dim_data,
    importo         DECIMAL(10,2),    -- misura
    giorni_ritardo  INT,              -- misura, già calcolata
    giorni_lavorativi_ritardo INT     -- stessa cosa, festivi esclusi (torna nella sez. 6)
  );
  ```
- Nota in basso: *Nel transazionale il ritardo era `data_consegna − data_prevista`, da calcolare ogni volta e da sapere. Qui è una colonna: qualcuno l'ha calcolata una volta, per tutti, con una regola sola.*

**Visual**: il riquadro DDL in HTML e `slide16-star.svg`, sovrapposti: al click il DDL esce (`fragment fade-out`) mentre entra la stella (stesso indice), così si vedono grandi tutti e due. La stella è il riferimento del formato di tabelle usato anche nelle figure 21 e 23.

**Prompt per schema SVG**:
> Al centro il rettangolo `fatto_spedizioni` con le sue colonne elencate (le tre chiavi `id_corriere · id_cliente · id_data` e, in evidenza, le due misure `importo · giorni_ritardo`). Intorno, tre rettangoli `dim_corriere` · `dim_cliente` · `dim_data`, ciascuno con tre attributi (es. `nome · tipo · contratto_dal`; `nome · regione · segmento`; `giorno · mese · festivo`). Ogni dimensione è collegata al fatto da una linea sola, etichettata con la chiave.
>
> **Elemento focale**: il fatto al centro e le quattro linee identiche: la lettura da lontano è "una stella".

## Slide 17 — La denormalizzazione, di proposito

**Messaggio**: la dimensione ripete e storicizza di proposito: tiene in una riga sola tutto ciò che si vuole sapere di un corriere, e quando il corriere cambia non sovrascrive, aggiunge una riga. È il contrario della slide 12, e ha ragione per la stessa ragione al contrario: qui il lettore conta più dello scrivente.

**Layout**: titolo in alto; i tre punti di testo a sinistra (~40%); visual al centro-destra (~55%); nota in basso.

**Testo**:
- Titolo: *La denormalizzazione, di proposito*
- Punti:
  1. **La dimensione ripete**: *nel transazionale il corriere, il suo tipo di contratto e la sua sede stavano in tre tabelle. In `dim_corriere` stanno in una riga: chi legge trova tutto con una join. Se l'ETL sbaglia, sbaglia in un posto solo: la ridondanza è controllata, non accidentale.*
  2. **La dimensione storicizza**: *nel transazionale il nuovo indirizzo sovrascrive il vecchio (slide 13: "non tutto è storicizzato"). Qui, quando il cliente cambia regione, la dimensione aggiunge una riga con le date di validità, e le spedizioni di ieri restano agganciate alla regione di ieri. Il passato non si riscrive.*
  3. **Il prezzo, dichiarato anche qui**: *più spazio, e un ETL che deve sapere che cosa ripetere e quando aprire una riga nuova. È il lavoro del data management, slide 21. Si paga una volta, lo incassano tutti i lettori.*
- Nota in basso: *Slide 12 e 17 sono la stessa scelta vista dai due lati: normalizzare ottimizza chi scrive, denormalizzare ottimizza chi legge. Il dato è lo stesso; cambia per chi è tenuto.*

**Visual**: `slide17-dimensione.svg`.

**Prompt per schema SVG**:
> **A sinistra** le tre tabelle transazionali `corrieri`, `contratti`, `sedi`, collegate per chiave, ognuna con la riga di SpedFast. Una freccia `ETL` verso destra. **A destra** la tabella `dim_corriere` con una riga larga per SpedFast che contiene tutti gli attributi delle tre tabelle (`nome · tipo · sede · contratto_dal`); sotto, una seconda riga per SpedFast con `tipo: standard → espresso`, `valido_dal 2026-03-01`, `valido_al` aperto (`—`), mentre la prima riga porta `valido_al 2026-02-28`. Etichetta accanto alle due righe: *due righe, una storia*.
>
> **Elemento focale**: le due righe di SpedFast con le date di validità.

## Slide 18 — La granularità e le metriche

**Messaggio**: la prima decisione di un fatto è la granularità: che cosa rappresenta una riga. Da lì discende tutto: quali metriche si possono sommare, quali domande hanno risposta. E la granularità non si sceglie liberamente: è quella con cui il transazionale scrive.

**Layout**: titolo in alto; i tre punti di testo a sinistra (~40%); visual al centro-destra (~55%); nota in basso.

**Testo**:
- Titolo: *La granularità e le metriche*
- Punti:
  1. **La granularità**: *dice che cosa rappresenta una riga: "una riga è una spedizione". Va decisa prima, perché stabilisce a quali domande la tabella può rispondere: una riga per spedizione basta per i ritardi per corriere; per i colli in ritardo serve una riga per collo; con una riga per ordine non si risponde né all'una né all'altra, perché un ordine può avere due spedizioni.*
  2. **Le metriche additive**: *l'importo si somma su qualsiasi dimensione: per corriere, per mese, per regione. I giorni di ritardo si sommano, ma la media va ricalcolata dai totali, non mediando le medie. Il numero di clienti distinti non si somma affatto. La granularità dice quali somme sono legittime.*
  3. **La granularità viene da monte**: *è la cerniera della slide 13: se il gestionale registra le spedizioni e non i colli, il fatto è la spedizione. Nessun ETL inventa un dettaglio che il sistema di record non ha scritto. Chi vuole una granularità più fine deve cambiare il transazionale, non il data warehouse.*
- Nota in basso: *Per l'agente la granularità è la prima cosa da sapere e l'ultima che gli viene detta: "una riga è una spedizione" vale più di cento descrizioni di colonne. Torna nella sezione 6 e nella 7.*

**Visual**: `slide18-grano.svg`.

**Prompt per schema SVG**:
> Tre righe orizzontali, una per granularità, sotto le intestazioni `LA GRANULARITÀ` · `CHE COSA È UNA RIGA` · `CHE COSA SI PUÒ CHIEDERE`; ciascuna con a sinistra l'etichetta della granularità, al centro una mini-tabella di esempio, a destra tre domande con un segno ✓ o ✗:
> - **`una riga = un ordine`**: mini-tabella con `4471 · SpedFast?` e l'etichetta *due spedizioni, un corriere solo?*; domande: *ritardi per corriere* ✗ · *colli in ritardo* ✗ · *importo per mese* ✓;
> - **`una riga = una spedizione`** (evidenziata: la granularità scelta): ✓ · ✗ · ✓;
> - **`una riga = un collo`**: ✓ · ✓ · ✓, con la nota *solo se il gestionale lo scrive*.
>
> **Elemento focale**: la riga `spedizione`, evidenziata come la granularità scelta, e la nota sulla riga `collo`.

## Slide 19 — Join e fanout

**Messaggio**: il pericolo classico dell'analitico è unire due fatti con granularità diverse: le righe si moltiplicano e i totali raddoppiano senza che nessuno se ne accorga. La query multimetrica giusta aggrega ogni fatto per conto suo e unisce solo i totali.

**Layout**: titolo in alto; i tre punti di testo a sinistra (~35%); a destra (~60%) la mini-figura del fanout sopra e i due riquadri di query sotto, con la lettura a fianco; nota in basso.

**Testo**:
- Titolo: *Join e fanout*
- Punti:
  1. **La domanda**: *"per corriere: importo spedito e numero di reclami". Due fatti, `fatto_spedizioni` e `fatto_reclami`, con granularità diverse: una riga per spedizione, una riga per reclamo.*
  2. **Il fanout**: *se li unisco per corriere prima di aggregare, ogni spedizione si accoppia con ogni reclamo dello stesso corriere: 121 spedizioni × 9 reclami = 1.089 righe, e l'importo di SpedFast esce nove volte più grande. Nessun errore, nessun avviso: un numero sbagliato con l'aria di un numero giusto.*
  3. **La forma giusta**: *aggrega ciascun fatto alla granularità della domanda (per corriere), e unisci i due totali: una subquery per fatto, poi una join fra risultati di una riga per corriere. È la regola: mai una join fra fatti, sempre fra aggregati.*
- I due riquadri (HTML, monospaziato, lettura a fianco; il primo marcato `✗`, il secondo `✓`):
  ```
  -- ✗ fanout: join prima di aggregare
  SELECT c.nome, SUM(s.importo), COUNT(r.id_reclamo)
  FROM   fatto_spedizioni s
  JOIN   fatto_reclami r ON r.id_corriere = s.id_corriere
  JOIN   dim_corriere c  ON c.id_corriere = s.id_corriere
  GROUP BY c.nome;                 -- SpedFast: 1.658.700 € (×9)
  ```
  ```
  -- ✓ una subquery per fatto, join fra totali
  SELECT c.nome, sp.importo, rc.reclami
  FROM   (SELECT id_corriere, SUM(importo) AS importo
          FROM fatto_spedizioni GROUP BY id_corriere) sp
  JOIN   (SELECT id_corriere, COUNT(*) AS reclami
          FROM fatto_reclami GROUP BY id_corriere) rc USING (id_corriere)
  JOIN   dim_corriere c USING (id_corriere);   -- SpedFast: 184.300 € · 9
  ```
- Nota in basso: *È l'errore più frequente di chi scrive SQL, persone e modelli: torna nella sezione 6 come primo modo in cui Text2SQL sbaglia con l'aria di aver ragione. Il semantic linking, che dichiara la granularità di ogni tabella a partire dalla classe, lo impedisce alla radice: sezione 7, slide 56.*

**Visual**: i due riquadri in HTML + `slide19-fanout.svg` (piccolo, sopra i riquadri).

**Prompt per schema SVG**:
> Due pannelli piccoli affiancati. **A sinistra**: tre righe `spedizione` (SpedFast) e tre righe `reclamo` (SpedFast) che si incrociano in nove coppie, disegnate come una griglia 3×3 di linee; etichetta *3 × 3 = 9 righe: l'importo esce 3 volte*. **A destra**: le stesse righe che convergono ciascun gruppo nel proprio totale (`Σ importo` per le spedizioni, `n reclami` per i reclami), e i due totali uniti in una riga sola; etichetta *2 totali, 1 riga*.
>
> **Elemento focale**: la griglia di incroci a sinistra. Il viewBox è ritagliato al contenuto: la figura sta sopra i due riquadri, bassa e larga.

## Slide 20 — Sicurezza: tabella, colonna, riga

**Messaggio**: nel data warehouse la sicurezza si applica a tre livelli, e per un agente la domanda che conta è con quale identità interroga: se con la propria, vede tutto ciò che il data warehouse gli concede; se con quella dell'utente, vede solo ciò che l'utente vedrebbe.

**Layout**: titolo in alto; i tre livelli a sinistra (~40%); visual al centro-destra (~55%); sotto, a tutta larghezza, il blocco per l'agente; nota in basso.

**Testo**:
- Titolo: *Sicurezza: tabella, colonna, riga*
- I tre livelli:
  1. **Tabella**: *chi può leggere `fatto_spedizioni` e chi no. È il permesso più grossolano: o tutto o niente.*
  2. **Colonna**: *chi vede `importo` e chi no; chi vede il nome del cliente e chi solo il suo id. Le colonne sensibili si mascherano, non si tolgono: la query gira, il valore no.*
  3. **Riga**: *il responsabile di zona vede solo le spedizioni della sua regione: la stessa tabella, filtrata per chi la legge. Il filtro lo applica il database, non la query.*
- Il blocco per l'agente — **Con quale identità interroga l'agente?**: *Con un'utenza tecnica sua: semplice, e pericoloso: risponde al magazziniere con i margini che vede il direttore. Con l'identità dell'utente che gli parla: il data warehouse applica le tre regole a lui, e l'agente non può mostrare ciò che l'utente non potrebbe vedere. È la seconda scelta quella giusta, e va fatta nell'harness, dove sta il tool.*
- Nota in basso: *Nel transazionale la sicurezza sta nell'applicazione, quindi nel tool (slide 11): è per questo che l'agente ci entra solo da lì. Nell'analitico sta nel database, a questi tre livelli: è per questo che un agente può interrogarlo direttamente, purché lo faccia con l'identità di chi gli parla. Il tool resta codice dell'harness (il 27), ed è lì che si decide con quali credenziali chiama.*

**Visual**: `slide20-sicurezza.svg`.

**Prompt per schema SVG**:
> La tabella `fatto_spedizioni` disegnata tre volte in fila, una per livello, ciascuna con l'etichetta sopra: (1) **`tabella`**: la tabella intera con un lucchetto sul bordo; (2) **`colonna`**: la stessa tabella con la colonna `importo` oscurata (celle annerite, valori illeggibili); (3) **`riga`**: la stessa tabella con le righe di `Lazio` e `Veneto` attenuate e solo quelle di `Lombardia` accese, etichetta *responsabile Lombardia*.
>
> Sotto, due figure stilizzate di agente: `agente (utenza tecnica)` che vede le tre tabelle piene, con un segno ✗; `agente come Marco (responsabile Lombardia)` che vede la terza versione, con un segno ✓.
>
> **Elemento focale**: la terza tabella e la figura con il ✓.

## Slide 21 — Il data management come trasformazione di forma

**Messaggio**: il data management non registra fatti nuovi: cambia la forma di fatti che esistono già e li arricchisce, con formule (il ritardo calcolato), integrazioni fra fonti (gli ordini del gestionale con i reclami del ticketing sullo stesso corriere), storicizzazioni. Lo fa con pipeline che qualcuno scrive, mantiene e di cui risponde.

**Layout**: titolo in alto; i tre punti di testo a sinistra (~40%); visual al centro-destra (~55%): tre riquadri, dalle fonti ai consumatori; nota in basso.

**Testo**:
- Titolo: *Il data management come trasformazione di forma*
- Punti:
  1. **Che cosa fa**: *prende il dato dove nasce e lo riscrive nella forma di chi lo legge: dal transazionale allo star, dallo star alle tabelle larghe di un report, da un documento a un fatto (sezione 4). E lo arricchisce: calcola ciò che a monte non c'è come colonna (i giorni di ritardo, il margine), integra fonti che non si parlano (il corriere del gestionale e quello del ticketing sono lo stesso SpedFast), aggiunge la storia (slide 17). Non registra fatti nuovi: ne cambia la forma e ne aumenta il valore.*
  2. **Le pipeline**: *ogni trasformazione è codice che gira a orari, dipende da ciò che c'è a monte e alimenta ciò che c'è a valle. Ha un proprietario, dei test, una storia di guasti. È software, e va trattato come software.*
  3. **Le dipendenze**: *`fatto_spedizioni` dipende da `spedizioni` e da `ordini`; il report dei ritardi dipende da `fatto_spedizioni`. Se cambia una colonna a monte, si rompe qualcosa a valle. Sapere che cosa dipende da che cosa (il lineage) è metà del mestiere.*
- Nota in basso: *Chi ha fatto la trasformazione sa che cosa vuol dire "giorni di ritardo": festivi esclusi? dalla data prevista o da quella promessa? Quel sapere è la semantica della piramide, e di solito sta solo nel codice della pipeline. Sezione 7.*

**Visual**: `slide21-lineage.svg`.

**Prompt per schema SVG**:
> **Tre mondi separati, ognuno nel suo riquadro** (fondo appena accennato, bordo chiaro, etichetta sopra): `FONTI · IL TRANSAZIONALE` a sinistra, `DATA WAREHOUSE` al centro, `CONSUMATORI` a destra. Le tabelle sono nel formato della Slide 16 (riquadro con testata, elenco delle colonne, sigle PK/FK a destra).
>
> **Fonti**: `ordini` (`id_ordine` PK · `id_cliente` · `data_ordine`) e `spedizioni` (`id_spedizione` PK · `id_ordine` FK · `data_prevista` · `data_consegna`), legate per chiave; la riga `data_prevista` è in evidenza. Sotto: *…e altre venti, legate per chiave*.
>
> **Fra i primi due riquadri, fuori da entrambi**, il blocco `ETL` con *ricompone · calcola · integra · storicizza*: è il passaggio da un mondo all'altro.
>
> **Data warehouse**: la stella in verticale, `dim_corriere` (`nome · tipo`) sopra, `fatto_spedizioni` (`id_corriere` FK · `id_data` FK · `giorni_ritardo` in burgundy) al centro con l'etichetta `owner: team logistica`, `dim_data` (`giorno · mese`) sotto; join in burgundy.
>
> **Consumatori**, disegnati uno sotto l'altro: il foglio del `report ritardi` con le barre, lo schermo della `dashboard direzione` con riquadri e una linea, l'agente (la sagoma della persona) con la pill `esegui_sql`.
>
> **L'onda**: una linea burgundy parte da `data_prevista`, entra nell'ETL, entra nel fatto, esce dal riquadro del data warehouse e si apre sui tre consumatori. Sotto: *se cambia questa, si rompono questi*.
>
> **Elemento focale**: l'onda che attraversa i confini dei riquadri: la dipendenza scavalca i sistemi, ed è per questo che rompe cose che nessuno sta guardando.

## Slide 22 — L'antipattern: una pipeline per report

**Messaggio**: il modo più comune di rompere il compounding è costruire una pipeline per ogni report, dal transazionale in giù, ognuna con le sue regole. Dieci report, dieci "ritardo medio", nessuno che riusa il lavoro dell'altro: il data warehouse esiste, ma non accumula.

**Layout**: titolo in alto; i tre punti di testo a sinistra (~40%), il primo acceso da subito, il secondo e il terzo che si accendono con il loro tempo; visual al centro-destra (~55%), a **tre tempi**; nota in basso.

**Testo**:
- Titolo: *L'antipattern: una pipeline per report*
- Punti:
  1. **Come nasce**: *arriva la richiesta "voglio il report dei ritardi per regione". Il modo più veloce è una pipeline nuova: dal transazionale, con le sue join, il suo calcolo del ritardo, la sua tabella finale. Funziona in una settimana. La richiesta dopo fa lo stesso.*
  2. **Che cosa produce**: *dieci report, dieci pipeline, dieci definizioni di ritardo (festivi sì, festivi no, dalla data promessa, da quella prevista). Tre "ritardo medio" nella stessa riunione: il foglio Excel della slide 14, rifatto in grande e con più fatica.*
  3. **Che cosa si perde**: *il compounding. Ogni pipeline parte da zero invece di agganciarsi al fatto che esiste; il lavoro dell'undicesima non rende migliori le dieci prima. E per un agente è peggio: dieci tabelle con lo stesso nome e numeri diversi, nessun modo di sapere quale sia quella buona.*
- Nota in basso: *Il pattern giusto è la stella: un fatto, calcolato una volta con una regola sola, e dieci report che lo leggono. La pipeline in più si scrive solo quando manca un fatto, non quando manca un report.*

**Visual**: `slide22-{1,2,3}.svg` (`.visual.stack` + fragment, stesso viewBox, contenuto cumulativo: ogni tempo aggiunge e non sposta nulla).

**Prompt per schema SVG**:
> Tre tempi che raccontano come nasce l'antipattern (chiesto dal docente al posto dei due pannelli affiancati).
> 1. **Arriva la richiesta, nasce la pipeline**: a sinistra un piccolo transazionale (tabelle collegate, etichetta `IL TRANSAZIONALE`); in alto la sagoma di una persona con la richiesta *"voglio il ritardo medio per regione"*; dal transazionale una freccia verso un blocco `ETL` e poi verso un report con le barre, l'etichetta `ritardo medio` e il numero `3,8`; sotto il report, *funziona, in una settimana*.
> 2. **Se ne aggiungono altre**: sotto la richiesta, *poi: per corriere, per mese, per cliente…*; dal transazionale ripartono altre tre pipeline, ognuna con il suo `ETL` e il suo report `ritardo medio`: `3,2` · `4,1` · `3,9`. In fondo: *dieci richieste, dieci pipeline, dieci definizioni di "ritardo"*.
> 3. **La riunione**: tre dei report (`3,8` · `3,2` · `4,1`) si contornano in burgundy e tre frecce convergono in un riquadro `la riunione` con i tre numeri in colonna e *e nessuno sa quale sia*; sotto: *tre "ritardo medio" diversi*.
>
> **Elemento focale**: al tempo 3, i tre numeri diversi nella riunione.

## Slide 23 — Pregi di Kimball

**Messaggio**: il modello di Kimball è durato trent'anni perché ottimizza il lettore: si legge senza conoscere lo schema, parla la lingua del business, e le dimensioni condivise fra i fatti sono il compounding che il transazionale non aveva.

**Layout**: titolo in alto; le quattro righe a sinistra (~50%): la prima accesa da subito, *Nomi di business* e *Dimensioni conformi* al tempo 2, *Metriche definite una volta* al tempo 3; visual a destra (~45%), a **tre tempi**; nota in basso.

**Testo**:
- Titolo: *Pregi di Kimball*
- Le quattro righe:
  1. **Leggibile senza lo schema**: *un fatto al centro, le dimensioni intorno, una join per dimensione, sempre uguale. Chi arriva capisce dove sono le cose in un'ora; un modello lo capisce dalla lista delle tabelle. Gli errori restano possibili, sulla granularità prima di tutto (slide 18 e 19), ma sono molti meno che sui modelli transazionali tipici, e sono sempre gli stessi: si possono prevenire.*
  2. **Nomi di business**: *`dim_corriere.nome`, `fatto_spedizioni.giorni_ritardo`: le colonne si chiamano come le cose di cui si parla in riunione, non `ord_hdr.dlv_dt`. La traduzione l'ha fatta l'ETL, una volta.*
  3. **Dimensioni conformi**: *la stessa `dim_corriere` serve al fatto delle spedizioni e a quello dei reclami. Quando arriva un terzo fatto (le fatture dei corrieri) si aggancia alla dimensione che c'è già: è il compounding, reso struttura.*
  4. **Metriche definite una volta**: *"giorni di ritardo" ha una regola, scritta nell'ETL, uguale per tutti i report. La riunione con tre ritardi medi finisce.*
- Nota in basso: *Misurato con la pagella: ricercabile dal generale al particolare (dal totale per corriere alla singola spedizione), non ridondante dove conta, e compounding per costruzione. È la ragione per cui l'agente entra qui e non nel transazionale.*

**Visual**: `slide23-{1,2,3}.svg` (`.visual.stack` + fragment, stesso viewBox, contenuto cumulativo).

**Prompt per schema SVG**:
> Il compounding che si vede accadere, in tre tempi, con le tabelle nel formato della Slide 16 (chiesto dal docente). Al centro, ferma per tutti e tre i tempi, la fascia `LE DIMENSIONI CONFORMI`: `dim_corriere` (`nome · tipo · contratto_dal`) · `dim_data` (`giorno · mese · festivo`) · `dim_cliente` (`nome · regione · segmento`). I fatti si dispongono intorno, con join ad angolo retto e sigle `FK` a destra:
> 1. `fatto_spedizioni` (`id_corriere` · `id_data` · `id_cliente` · `importo` in burgundy), *una riga = una spedizione*, agganciato alle tre dimensioni;
> 2. arriva `fatto_reclami` (`id_data` · `id_cliente` · `n_reclami`), *una riga = un reclamo*, che riusa le dimensioni che ci sono: *le stesse dimensioni, nessun lavoro in più*;
> 3. arriva `fatto_fatture_corrieri` (`id_corriere` · `id_data` · `importo`), con la pill `nuovo`, e si aggancia anche lui: *si aggancia a ciò che c'è già: è il compounding*.
>
> **Elemento focale**: al tempo 3, il fatto nuovo che si aggancia senza toccare nulla.
>
> ⚠ **Da decidere**: nella figura `fatto_reclami` non ha `id_corriere`, ma il terzo punto dice che `dim_corriere` serve anche al fatto dei reclami, e la query del fanout della Slide 19 unisce i reclami per `id_corriere`. Figura o testo vanno allineati.

## Slide 24 — Limiti di Kimball, e cenni al data vault

> Visual a **due tempi**: la stella della Slide 16 che si apre nel vault. Note del relatore: spesso il vault è un formato intermedio, da cui vengono comunque rigenerati i data mart a star schema.

**Messaggio**: lo star schema è la forma migliore per leggere, non per integrare: quando le fonti sono molte e cambiano, quando serve tutta la storia e non solo quella prevista, il modello che ottimizza il lettore diventa rigido. Il data vault separa l'integrazione dalla lettura, e paga in leggibilità ciò che guadagna in flessibilità.

**Layout**: titolo in alto; i tre punti di testo a sinistra (~35%); visual al centro-destra (~60%), a due tempi; nota in basso.

**Testo**:
- Titolo: *Limiti di Kimball, e cenni al data vault*
- Punti:
  1. **Dove lo star non regge**: *molte fonti che cambiano (un nuovo gestionale, un'acquisizione): ogni cambiamento a monte costringe a rifare l'ETL e a volte il fatto. La storia: la dimensione storicizza gli attributi che qualcuno ha previsto, non tutto. L'integrazione: due sistemi che chiamano "cliente" cose diverse vanno riconciliati prima di arrivare alla stella, e lo star non ha un posto per quel lavoro.*
  2. **Il data vault**: *un modello in tre tipi di tabella: hub (le chiavi di business: il cliente, il corriere), link (le relazioni fra chiavi: questa spedizione, questo corriere), satellite (gli attributi, con la loro storia completa, una tabella per fonte). Si aggiunge una fonte aggiungendo satelliti, senza toccare nulla. Tutto è storicizzato, sempre.*
  3. **Il prezzo**: *nessuno lo legge direttamente: decine di tabelle strette, join ovunque. Il vault sta in mezzo, fra le fonti e le stelle: integra e conserva; poi da lì si costruiscono gli star schema per i lettori. Due forme, due lavori.*
- Nota in basso: *Notate la forma del vault: chiavi, relazioni fra chiavi, attributi. È un grafo scritto in tabelle, e non è un caso: quando la struttura deve evolvere nel tempo, il grafo torna. Sezione 5, e sezione 7 per le ontologie.*

**Visual**: `slide24-star-vault-{1,2}.svg` (`.visual.stack`, stesso viewBox): il tempo 1 esce con `fragment fade-out` mentre entra il tempo 2, sullo stesso indice. Senza, nello stack la stella resta visibile sotto il vault (difetto trovato dal docente).

**Prompt per schema SVG**:
> **Tempo 1**: la stella della Slide 16, identica: `fatto_spedizioni` al centro, `dim_corriere` · `dim_cliente` · `dim_data` intorno, una linea per dimensione.
>
> **Tempo 2**: la stella si apre nel vault, ogni pezzo nel suo posto. Le dimensioni diventano **hub** (cerchi con la sola chiave di business: `hub_corriere`, `hub_cliente`; la data non è un hub, resta sul link); gli attributi che stavano dentro le dimensioni escono in **satellite** appesi a ciascun hub, uno per fonte (`sat_corriere_gestionale`, `sat_corriere_ticketing`, ognuno con `valido_dal / valido_al` e l'etichetta *storia completa, per fonte*); il fatto diventa un **link** (`link_spedizione`) che tiene solo le chiavi degli hub che collega, e le sue misure escono in un satellite del link (`sat_spedizione_misure`). Accanto alle frecce di movimento, le etichette di trasformazione: *dimensione → hub + satelliti* · *fatto → link + satellite*. In un angolo, sbiadita, una stella piccola con l'etichetta *da qui si ricostruiscono le stelle per chi legge*. Nessun'altra traccia della stella dentro il vault: la stella del tempo 1 deve sparire.
>
> **Elemento focale** (tempo 2): i satelliti multipli sullo stesso hub (una fonte in più = un satellite in più, nulla da toccare) e la forma complessiva a grafo.

## Slide 25 — Lo spettro dei tool: da Databricks a DuckDB

> Eyebrow *dall'incontro 27*: la ripresa vera (il riquadro-payload della slide 20 del 27) è nella Slide 25b, nata dallo sdoppiamento di questa slide chiesto dal docente.

**Messaggio**: gli strumenti analitici di oggi parlano tutti lo stesso SQL e leggono per colonna; si distinguono per dove girano e quanto costano, dalla piattaforma condivisa al motore che gira in un processo. Il motore piccolo, e che cosa ci fa l'agente, è la slide dopo.

**Layout**: titolo in alto; la tabella a tutta larghezza, a corpo pieno (`.tbl`, non più `micro`: ora è sola); sotto, un punto solo; nessuna nota in basso.

**Testo**:
- Titolo: *Lo spettro dei tool: da Databricks a DuckDB*
- Tabella (HTML, `.tbl`):

| | **Piattaforma** (Databricks, Snowflake, BigQuery) | **Database analitico** (SQL Server, ClickHouse, Postgres con estensioni) | **Motore in-process** (DuckDB) |
|---|---|---|---|
| Dove gira | nel cloud, condivisa da tutta l'azienda | su un server tuo, o gestito | dentro un programma: un processo, un file |
| Per che cosa | il data warehouse aziendale, le pipeline, la governance | analisi su volumi medi, tempo reale | un export, un file Parquet, una sessione |
| Che cosa serve | un team, un contratto, un budget | un DBA | `pip install`, e niente altro |
| Lo stesso SQL | sì | sì | sì |

- Punto: **Stesso linguaggio, tre scale**: *la query della slide 10 gira su tutti e tre. Cambia chi la ospita, quanto costa, quanti dati regge; non cambia come si fa la domanda.*
- Nessuna nota in basso (tolta su richiesta del docente, con la chiusa *"Due porte, una lingua"*).

**Visual**: la tabella in HTML; nessun SVG.

## Slide 25b — Il motore piccolo entra nel sandbox

> Ripresa della slide 20 del 27 (il riquadro-payload su `ordini_08.json`), eyebrow *dall'incontro 27*. Nata dallo sdoppiamento della Slide 25, numerata con il suffisso per non spostare i riferimenti. Dal 15 set 2026 è anche la **risoluzione della seconda metà della domanda della Slide 1b**: la riga `[user]` è quella clausola, e il conto giusto (121) sta accanto a quello sbagliato (407).

**Messaggio**: nel 27 il modello aveva risposto con quattro righe di Python su un file salvato nel sandbox; con DuckDB nel sandbox scrive SQL sullo stesso file. La lingua del data warehouse, senza il data warehouse, sui dati che l'agente ha davanti. Ed è la seconda metà della domanda della Slide 1b rifatta bene: su un file con una riga per ordine il conto è 121, non 407.

**Layout**: titolo in alto; i tre punti a sinistra (~45%, corpo pieno); il riquadro-payload a destra (~50%, corpo pieno); nessuna nota in basso.

**Testo**:
- Eyebrow: *SEZIONE 3 · DALL'INCONTRO 27 · DALLA SLIDE 1B*
- Titolo: *Il motore piccolo entra nel sandbox*
- Punti:
  1. **Nel 27 era Python**: *alla slide 20 il modello aveva scritto quattro righe di Python su `ordini_08.json`, il file che un tool gli aveva salvato nel sandbox.*
  2. **Con DuckDB è SQL**: *lo stesso file, la stessa domanda, scritta nella lingua del data warehouse. Senza il data warehouse: il motore sta dentro il processo che l'agente sta già usando.*
  3. **Nella slide 1b era 407**: *stessa domanda, sul transazionale, con `righe_ordine` nella join: ogni ordine contava quante righe aveva. Qui una riga è un ordine, e il conto è 121: la granularità della slide 18, il fanout della 19. È la seconda metà della domanda della 1b, rifatta bene; la prima torna alla 48.*
- Riquadro-payload (HTML, idioma del 26/27; le righe `[tool]` in teal, le pill del modello in burgundy; la riga `[user]` è la seconda clausola della Slide 1b):
  ```
  [user]      … E quanti casi così abbiamo avuto ad agosto, per corriere?
  [assistant] → esporta_ordini(mese="2026-08")
  [tool]      salvato in ordini_08.json (12.480 righe): cerca o elabora con bash
  [assistant] → bash("duckdb -c \"SELECT corriere, COUNT(*) AS n
                FROM 'ordini_08.json' WHERE consegna > prevista
                GROUP BY corriere ORDER BY n DESC\"")
  [tool]      SpedFast 121 · Corriere Nord 44 · PostaPro 22
  ```

**Visual**: il riquadro-payload in HTML; nessun SVG.

## Slide 26 — La pagella dell'analitico

> Scambiata con la governance su richiesta del docente: la pagella viene prima, e la cerniera verso la sezione 4 è passata alla Slide 27.

**Messaggio**: lo star schema è, fra i modi di tenere il dato strutturato, il più vicino ai quattro requisiti: ricercabile dal generale al particolare, non ridondante dove conta, compounding per costruzione, veritiero quanto la sua governance, che è la slide dopo.

**Layout**: come la Slide 13: la pagella a sinistra (~45%) con voti e perché, regola del punto di vista sotto; a destra (~50%) la mini-mappa dello spettro con la sola colonna della tabella spuntata; nessun blocco nero (la cerniera sta nella 27).

**Testo**:
- Titolo: *La pagella dell'analitico*
- Pagella (HTML, `.pagella`), voti dal punto di vista di chi fa domande:
  1. **Ricercabile in modo progressivo**: **✓** — *dal totale per corriere alla singola spedizione, scendendo lungo le dimensioni; lo schema si legge senza conoscerlo. Restano gli errori di granularità e di fanout: pochi, e sempre gli stessi.*
  2. **Non ridondante**: **✓** — *ridondante di proposito nelle dimensioni, ma è la ridondanza innocua: il fatto è calcolato una volta, con una regola sola, e le dimensioni sono conformi. La ridondanza che fa danno, la stessa misura ricalcolata in dieci posti, qui non c'è. Torna ✗ appena si cede all'antipattern della slide 22.* (Pieno voto chiesto dal docente.)
  3. **Veritiera**: **~** — *più del transazionale, perché qui si pulisce e si storicizza; ma vale quanto la governance della slide 27: controlli, completezza, un proprietario. Senza, è un numero giusto su dati sbagliati.*
  4. **Compounding**: **✓** — *dimensioni conformi, metriche definite una volta: il terzo fatto si aggancia ai primi due. È il requisito in cui l'analitico batte tutto il resto.*
- Regola sotto la pagella: *Voti dati dal punto di vista di chi fa domande: una persona, o un agente.*

**Visual**: la pagella in HTML + `slide26-spettro-mini.svg`: la mini-mappa dello spettro in versione chiara, con la colonna `tabella` spuntata e le colonne del grafo e del documento spente. Niente etichetta *si accende: sezione 4*: il docente non vuole che la sezione 4 si annunci qui.

## Slide 27 — Qualità, completezza, ownership, dipendenze

> Chiude la sezione e porta la cerniera verso la sezione 4. Se il budget stringe si corre sui quattro punti, ma la slide non si taglia: senza, la cerniera va rimessa sulla 26.

**Messaggio**: il data warehouse eredita quattro problemi che nessuna struttura risolve da sola: la qualità dei dati che arrivano, la completezza di ciò che manca, chi risponde di ogni tabella, e che cosa dipende da che cosa. Tenerli sotto controllo è il mandato della Data Governance; la sezione 7 li riprende come "data as a product". E il dato strutturato, anche governato, copre solo ciò che sta in una cella: il resto è testo.

**Layout**: titolo in alto; le quattro righe a sinistra (~60%, `micro nano`); a destra (~35%), sbiadita, la pagella con la sola riga *veritiera* evidenziata e un `~` a matita, con l'etichetta *è qui che si gioca* (richiama la pagella della Slide 26); nota in basso; sotto la nota, il blocco nero centrato (la cerniera).

**Testo**:
- Titolo: *Qualità, completezza, ownership, dipendenze*
- Le quattro righe:
  1. **Qualità**: *il data warehouse pulisce (slide 13: gli errori vecchi del transazionale si sanano qui), ma pulisce ciò che sa: una data di consegna sbagliata di un giorno passa. Servono controlli scritti (il ritardo non può essere negativo; ogni spedizione ha un corriere) che girino a ogni carico, e qualcuno che guardi quando falliscono.*
  2. **Completezza**: *ciò che manca non si vede: i reclami arrivati per telefono non stanno nel ticketing, quindi non stanno nel fatto. Un numero giusto su un insieme incompleto è un numero sbagliato con l'aria di un numero giusto: la stessa faccia del fanout.*
  3. **Ownership**: *ogni tabella ha bisogno di un nome: chi risponde di `fatto_spedizioni`, chi decide che cosa vuol dire "ritardo", chi avvisa quando cambia. Senza, la definizione la dà chi l'ha usata per ultimo.*
  4. **Dipendenze**: *il lineage della slide 21: se nessuno sa che il tool dell'agente legge `fatto_spedizioni`, la prima modifica alla pipeline lo rompe in silenzio. Le dipendenze vanno dichiarate, non scoperte.*
- Nota in basso: *Questi quattro punti sono il mandato della Data Governance: chi risponde di che cosa, con quali regole, misurato come. Per l'agente sono i quattro modi in cui una risposta esce sbagliata da una query giusta. Trattare ogni tabella come un prodotto, con un proprietario e un contratto, è la sezione 7.*
- Blocco nero centrato (la cerniera): *Il dato strutturato copre ciò che qualcuno ha deciso di mettere in una cella prima di scriverlo. Il contratto con SpedFast, il reclamo del cliente, la policy sui rimborsi non stanno in nessuna cella: sono testo. Come si cerca un fatto dentro un testo, e che cosa cambia per l'agente: sezione 4.*

**Visual**: nessuno; le quattro righe sono la struttura, con la pagella sbiadita a lato.
