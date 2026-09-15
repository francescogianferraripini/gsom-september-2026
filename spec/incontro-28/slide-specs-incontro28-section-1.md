# Specifica slide — PC AI 28: Agentic AI — la preparazione della KB, regole per l'organizzazione dei dati
## Francesco Gianferrari Pini — Corso PC AI

**Sezione 1 — La conoscenza**
**Obiettivo di apprendimento**: il partecipante sa dire che cosa un agente trova dietro i tool, sa leggere la piramide dati → informazione → conoscenza → intelligenza e che cosa si aggiunge a ogni gradino, sa elencare i quattro requisiti di una conoscenza utile (e sa che sono quattro modi di dire "di qualità"), distingue know-what e know-how, e sa leggere lo spettro strutturato ↔ non strutturato come indice della lezione; ha visto un agente rispondere con sicurezza e male alla domanda che attraversa la lezione (Slide 1b) e sa che ogni sezione spiega una riga di quella traccia.
**Messaggio chiave (takeaway)**: La conoscenza c'è quasi sempre. Il problema è la forma in cui sta.
**Budget**: ~20 min, 9 slide (con la 1b e la 1c) + separatore. Copertina fuori sezione.
**Stato**: allineata al deck `presentation-28/` (15 set 2026); **caso unico in spina dorsale** deciso il 15 set 2026 dopo la lezione e costruito nel deck lo stesso giorno (slide 1b, `traccia-mini-sec2..7.svg`, 25b, nota della 4; vedi *Impianto*, sez. 1)

### Tabella file → slide

| File | Slide |
|------|-------|
| `slides/slide-div-sec1.html` | Separatore — Sezione 1: La conoscenza |
| `slides/slide1-ieri-oggi.html` | Slide 1 — Ieri chi esegue, oggi che cosa sa |
| `slides/slide1b-traccia-sbagliata.html` | Slide 1b — La stessa domanda, con una KB tenuta male |
| `slides/slide1c-dietro-i-tool.html` | Slide 1c — Dietro i tool: che cosa c'è davvero |
| `slides/slide2-formula-kb.html` | Slide 2 — La formula: oggi la KB |
| `slides/slide3-piramide.html` | Slide 3 — Dalla piramide: dati, informazione, conoscenza, intelligenza |
| `slides/slide4-requisiti.html` | Slide 4 — I quattro requisiti di una conoscenza utile |
| `slides/slide5-nome-della-rosa.html` | Slide 5 — Non è un problema dell'AI |
| `slides/slide6-know-what-know-how.html` | Slide 6 — Know-what e know-how |
| `slides/slide7-spettro.html` | Slide 7 — Lo spettro: dal dato strutturato al non strutturato |

---

> **Impianto della lezione (decisioni prese in intervista, 7–8 set 2026 — valgono per tutte le sezioni):**
>
> **Titolo di copertina**: *Agentic AI: dietro i tool, la conoscenza* (in rima con il 27, *Agentic AI: dentro l'harness*).
>
> **Sette sezioni, lungo lo spettro**: 1 La conoscenza · 2 Il dato strutturato, 1/2: dove nasce (relazionale e transazionale) · 3 Il dato strutturato, 2/2: dove si interroga (l'analitico) · 4 Il dato non strutturato: da analisi a search · 5 In mezzo allo spettro: i grafi · 6 Pattern agentici di accesso al dato · 7 Superare i limiti, e il know-how. Budget definitivo (8 set 2026): 7 / 6 / 14 / 9 / 6 / 10 / 8 = **60 slide**, più copertina e sette separatori; ~140 min come il 27. (La slide "Da Excel al data warehouse" è passata dalla sezione 2 alla 3; la sezione 4 ha guadagnato la slide "Dove sta il non strutturato".) Con la 25b (8 set), la 1b e la 1c (15 set): 9 / 6 / 15 / 9 / 6 / 10 / 8 = **63 slide**.
>
> **Il caso unico come spina dorsale (deciso il 15 set 2026, dopo la lezione)**: la lezione tenuta l'8 set spiegava come si struttura la conoscenza prima di far vedere come un agente la usa, e la spiegazione è risultata astratta: il primo agente che legge un dato compariva alla slide 43, dopo circa 95 minuti. Il rimedio è **una traccia sola, sbagliata, in apertura** (Slide 1b): un operatore del servizio clienti chiede all'assistente *«Il cliente Rossi chiede cosa gli spetta per il ritardo dell'ordine 4471. E quanti casi così abbiamo avuto ad agosto, per corriere?»*, e l'agente, con gli stessi tool e lo stesso modello della Slide 48 ma con una conoscenza tenuta male, risponde con sicurezza e sbaglia. È la stessa `[user]` della 48 (parla già un operatore, non Rossi), allungata di una clausola perché la sezione 3 abbia la sua riga. La traccia ha **una riga che funziona e tre errori**, ognuno con la sua sezione: `cerca_ordine("4471")` torna giusto perché davanti al transazionale c'è un tool (sezione 2); `cerca_documenti` atterra sul contratto 2023 (art. 6, 1,5%), perché sulla condivisione ci sono tre copie e nessuno sa quale vale (sezione 4) e nulla lega la 4471 al contratto in vigore (sezione 5); il conteggio di agosto, fatto con una query sul transazionale che unisce `righe_ordine` per avere il valore, gonfia per fanout, 407 invece di 121 (sezione 3); la policy rimborsi non viene trovata, perché l'indice copre solo la cartella dei contratti con i corrieri e la policy clienti sta altrove, e la penale dovuta ad Acme viene data per ciò che spetta al cliente (sezione 6). **La Slide 1c** mostra che cosa c'è dietro i tool con gli stessi quattro numeri, per luogo: prima il DB operativo (1 e 3), poi la condivisione dei documenti (2 e 4). Nessun errore a schermo: tre numeri plausibili e un riferimento preciso. Le regole: (1) **la risoluzione non si anticipa**: la Slide 48 resta com'è e diventa la risoluzione della prima metà della domanda; il conteggio si risolve nella Slide 25b, che diventa la seconda metà rifatta bene; la risoluzione segue l'ordine delle forme, non delle domande, e lo si dice a voce al separatore della 3; (2) **i separatori delle sezioni 2–7 portano la traccia in miniatura al posto dello spettro** (`traccia-mini-secN.svg` al posto di `minimap-secN.svg`): le righe della 1b come sagome, la riga corrente accesa, la didascalia *sei qui · …* che dice quale (2 la `cerca_ordine`, in verde, l'unica giusta; 3 il conteggio `407`; 4 e 5 il contratto 2023, letto dai due lati; 6 la risposta finale con la policy mancante; 7 la parola «ritardo», che nessuna sezione ha definito); lo spettro in miniatura resta nella Slide 7, nelle pagelle (`slideNN-spettro-mini.svg`) e nella chiusura; (3) **la pagella della Slide 4 si legge sulla traccia**: ogni requisito ha il suo errore nella 1b, in una nota in basso; (4) la terza domanda, quella che nessuna search risolve, resta in sezione 6 (Slide 49) e non entra nella 1b; (5) la traccia è costruita, non registrata, e lo si dice: un composto di errori visti nei progetti, ognuno vero.
>
> **La 3 è un approfondimento della 2**, ed è dichiarato nei titoli (1/2 · 2/2) e in una slide-cerniera in chiusura della 2: il transazionale è dove il dato nasce e l'agente lo raggiunge attraverso i tool (il 27: dietro `cerca_ordine` c'è un DB transazionale, ma l'agente parla con l'API); l'analitico è dove il dato si interroga, ed è lì che l'agente entra da solo (Text2SQL funziona su uno star schema con nomi di business e metriche definite, non su duecento tabelle normalizzate). La struttura dell'analitico deriva sempre dal transazionale, soprattutto sulla granularità: la 2 è la premessa obbligata della 3.
>
> **La figura madre è la formula con `KB` esploso verso l'alto nello spettro** (Slide 7): i sei blocchi restano alle coordinate del 26 (contratto scritto nella spec del 26: nient'altro si muove); sopra `KB` si apre una callout con tre fasce (oggetti: tabella · grafo · documento; accesso: si interroga · si percorre · si cerca; pattern agentici: Text2SQL · GraphRAG · RAG/agentic search) e, sopra le fasce, la banda dell'ontologia. Nella Slide 2 la callout c'è già, con i tre blocchi in grigio e senza etichette; nella Slide 7 si accende. Fino al 15 set 2026 ogni separatore delle sezioni 2–7 la riproponeva in miniatura con la zona corrente accesa (2–3 la tabella, 4 il documento, 5 il grafo, 6 la fascia dei pattern, 7 la banda dell'ontologia); dal 15 set i separatori portano la traccia della Slide 1b (vedi *Il caso unico*), e lo spettro in miniatura resta nella Slide 7, nelle pagelle e nella chiusura. Gli estremi dello spettro si chiamano `strutturato` e `non strutturato`: le parole "dato" e "informazione" non si usano per gli estremi, perché la piramide (Slide 3) dà loro un altro significato.
>
> **Il grafo ha due ruoli**, e la lezione li tiene separati: (a) un modo di tenere i dati, il knowledge graph di istanze (Rossi, 4471, SpedFast), che sta **in mezzo** allo spettro ed è la sezione 5; (b) l'ontologia, un grafo di classi e relazioni che non contiene i dati ma ne documenta e arricchisce la semantica, per il dato strutturato come per il non strutturato: è la sezione 7 e nella figura madre sta **sopra** lo spettro, come strato che lo attraversa tutto. Stesso disegno, due livelli: uno parla delle cose, l'altro dei tipi di cose. **Tesi della sezione 5** (perché il grafo sta in mezzo): la struttura non va decisa tutta prima, si crea e si evolve nel tempo, un tipo di nodo o di relazione alla volta; ma ciò che c'è si percorre e si interpreta in modo deterministico e rigoroso, come una tabella.
>
> **La pagella dei requisiti** (Slide 4) è il dispositivo ricorrente: un componente HTML (`.pagella`) a quattro righe — *ricercabile in modo progressivo · non ridondante · veritiera · compounding* — con tre valori (✓ · ~ · ✗), nella stessa posizione in slide, che torna alla fine di ogni blocco: transazionale (sez. 2), analitico Kimball (sez. 3), search sul non strutturato (sez. 4), grafi (sez. 5), pattern agentici (sez. 6), ontologie e data as a product (sez. 7). La pagella della sezione 7 è la prima con quattro spunte. Equivalente della pipeline in miniatura della sezione 5 del 27. I quattro requisiti sono **quattro modi di dire "di qualità"**: il terzo è la qualità del dato in senso stretto, gli altri tre non si misurano sul singolo fatto ma contano altrettanto.
>
> **L'esempio che attraversa la lezione: Acme**, che cresce dal 26 e dal 27 (l'assistente clienti, `cerca_ordine`, l'ordine 4471, i corrieri SpedFast / Corriere Nord / PostaPro, `ordini_08.json`, la domanda della slide 20 del 27 "quanti ordini di agosto sono in ritardo, e per quale corriere?"). Sez. 2: il DB transazionale degli ordini (`clienti`, `ordini`, `righe_ordine`, `prodotti`, `spedizioni`), quello che sta dietro `cerca_ordine`. Sez. 3: il DWH vendite, con il fatto `spedizioni` a granularità spedizione e le dimensioni corriere, cliente, tempo (niente prodotto: una spedizione ne contiene più d'uno). Sez. 4: i documenti: contratti con i corrieri, reclami, policy rimborsi. Sez. 5: il grafo cliente – ordine – spedizione – corriere – contratto – penale. Sez. 6: la stessa domanda della slide 20 del 27 rifatta via Text2SQL; "che cosa prevede il contratto con SpedFast sui ritardi?" via RAG; le due insieme (ritardi di SpedFast + penali del contratto) come caso che chiede grafo o agentic search. Dal 15 set 2026 la domanda che attraversa tutto è quella della Slide 1b (Rossi, la 4471, e i casi di agosto per corriere): le domande delle sezioni sono le sue righe.
>
> **Riprese dal 26 e dal 27**: stessa regola del 27 — citazione letterale della figura (stesso SVG o sua evoluzione con gli stessi elementi nella stessa posizione), eyebrow *dall'incontro 26* / *dall'incontro 27*, la slide dice solo che cosa cambia oggi, mai una rispiegazione. Le riprese decise: (1) formula, 26 slide 3 → Slide 2 (quarto stato) e chiusura; (2) i quattro requisiti, 27 slide 63 → Slide 4; (3) embeddings e prodotto scalare, 26 slide 13 e 16 → semantic search in sez. 4, **estendendo da token embedding a sentence/passage embedding** (simile ma non identico: un modello addestrato apposta a mettere vicine frasi che si rispondono, un vettore per chunk e non per token, la ricerca come prodotto scalare contro milioni di vettori); (4) tool ≠ API e "salva e cerca", 27 slide 18 → Text2SQL e RAG come tool, sez. 6; (5) RAG in due stadi, 27 slide 48 → sez. 6; (6) bash universale con lo script su `ordini_08.json`, 27 slide 20 → DuckDB nel sandbox, sez. 3 o 6; (7) context rot e tool a scalini, 26 slide 44–45 → "dieci chunk nella finestra", sez. 6; (8) la skill `rimborsi-acme` e "know-how, non know-what", 27 slide 26 → Slide 6 e sez. 7; (9) **in sospeso**: le tre domande della memoria più "chi la ripulisce", 27 slide 39 → memoria dell'agente e KB come stesso problema a scale diverse (era la slide-ponte tolta dal 27): entra solo se la formulazione è pulita.
>
> **Codice**: SQL, DDL e Cypher **sì, ma in riquadri corti** (3–6 righe) nell'idioma dei riquadri monospaziati del 26/27, mai a piena slide, sempre con la lettura in italiano a fianco: i `CREATE TABLE` delle cinque tabelle dietro `cerca_ordine`, per tipi, PK e FK (sez. 2: è l'unico riquadro lungo, a font ridotto) e uno per fatto e dimensione (sez. 3), da saltare a voce se il tempo stringe; una `SELECT … JOIN … GROUP BY` sul transazionale (sez. 2); la query star schema con il fanout sbagliato accanto a quella corretta con subquery (sez. 3); una `MATCH` Cypher contro la stessa domanda in SQL con tre self-join (sez. 5); il SQL generato dal Text2SQL, giusto e sbagliato (sez. 6).
>
> **Storia**: una slide sola, in sez. 1, con *Il nome della rosa* (Slide 5) e la pianta del labirinto dell'Aedificium (disegno da Wikimedia Commons, CC BY-SA 4.0, con il credito in didascalia). Dewey, Hoover, Bush, Otlet escono dalle slide; Eulero e Berners-Lee restano in sez. 5 come una riga di apertura. La ricerca verificata sta in `docs/ricerche-28/research-storia-classificazione.md` (per le note del relatore).
>
> **Know-how (sez. 7)**: una slide-placeholder sola (Slide 59), con la ripresa di "know-how, non know-what" dal 27 e lo spazio per una demo dal vivo sul repo Quantyca, se c'è tempo. Niente frontmatter inventati, niente ontologie-per-governance in slide. Seconda demo possibile nella Slide 56: l'ontologia di Quantyca e il suo semantic linking alle tabelle.
>
> **Nessun modello è un silver bullet** (deciso nella sezione 5, Slide 41): il data warehouse per somme e metriche, il documentale ben organizzato per testi e clausole, il grafo per relazioni e percorsi; ciò che converge è il significato (sezione 7), non la forma.
>
> **Chiusura (sez. 7)**: una slide sola, la formula con i sei blocchi accesi, `Harness` esploso nella mappa in miniatura del 27 (tre zone, anelli, fascia di observability) e `KB` esploso nello spettro. Nessun blocco nero, nessun cliffhanger.
>
> **Piramide (Slide 3)**: viene dal deck Quantyca *Information Architecture — Podcast Knowledge Management* (21 maggio 2025; 15 slide, 5 nascoste): piramide DATI → INFORMAZIONE → CONOSCENZA → INTELLIGENZA, a sinistra *contesto · semantica · azioni*, a destra *+ metadati · + relazioni · + algoritmi*, esempio meteo (`31 32 33 …` → tabella Milano luglio 2024 → knowledge graph Food Corp/Weather → bot); tesi "il Data Management non si limita alla gestione dei puri dati; salire di livello rende i dati riutilizzabili". Qui l'esempio è rifatto su Acme; il meteo si cita a voce come origine. Nella slide il gradino della conoscenza è **solo l'ontologia**.
>
> **SVG**: markup diretto (a mano o via `svg-generator`), niente generatori Python di default.
>
> **Riallineamento al deck (15 set 2026)**: dopo la costruzione del deck e i giri di fix con il docente (`docs/fix-incontro-28.md`), la spec è stata riallineata alle slide. Valgono per tutte le sezioni: il lessico dice **granularità**, mai «grano»; la pagella esce alle slide 13, **26**, 36, 42, 52, 58 (la 26 e la 27 si sono scambiate: la pagella dell'analitico viene prima, la governance chiude la sezione 3 con la cerniera); la vecchia slide 25 si è sdoppiata in 25 e **25b** (il motore piccolo nel sandbox); le mini-mappe delle pagelle sono file dedicati in versione chiara, `slideNN-spettro-mini.svg`; le figure con tabelle (9, 16, 21, 23) usano lo stesso formato: riquadro con testata, elenco delle colonne, sigle PK/FK incolonnate a destra, misure in burgundy.

---

## Slide 1 — Ieri chi esegue, oggi che cosa sa

> Ripresa della slide 63 del 27 (*Dietro i tool, la conoscenza*). Stessa struttura della slide 1 del 27: tre righe di ripresa, una riga staccata, la domanda in burgundy, il blocco nero; in più, un quarto punto dall'esperienza nei progetti, chiesto dal docente. Il titolo è in rima con la slide 1 del 27 (*Ieri il modello, oggi chi esegue*): la serie dei tre incontri si legge dai soli titoli.

**Messaggio**: il 26 ha aperto il modello, il 27 l'harness; la domanda lasciata aperta è che cosa l'agente trova quando chiama un tool. Oggi si apre quella porta. E nei progetti il blocco principale all'adozione dell'AI è sui dati: la lezione dice come dovrebbero essere strutturati perché servano agli agenti.

**Layout**: titolo in alto; quattro punti al centro-sinistra (le tre righe di ripresa e il punto sui progetti), allineati come un elenco che si conclude; sotto, staccata, la riga sui sistemi e la domanda in burgundy; il blocco nero centrato in basso (classe `.nota.dark.center`). Nessuna figura. Eyebrow *dall'incontro 27*.

**Testo**:
- Eyebrow: *SEZIONE 1 · DALL'INCONTRO 27*
- Titolo: *Ieri chi esegue, oggi che cosa sa*
- I quattro punti:
  1. **Il 26, il modello**: *sa volere, non sa eseguire. Ciò che sa è compresso nei pesi, fermo al cut-off.*
  2. **Il 27, l'harness**: *prepara la finestra, esegue i tool, governa il contesto, osserva le tracce.*
  3. **La domanda lasciata aperta**: *quando l'agente chiama `cerca_ordine`, o `cerca_documenti`, che cosa trova dall'altra parte?*
  4. **Quello che vediamo nei progetti**: *accanto alle dinamiche organizzative e alle persone, il blocco principale all'adozione dell'AI è sui dati: le aziende sono mediamente indietro nell'organizzarli, e innestare l'AI rende quel gap evidente.*
- Riga staccata: *Quasi tutto ciò che l'agente deve sapere non sta nei suoi pesi: sta nei sistemi dell'organizzazione, in forme fatte per lettori diversi.*
- Domanda (in burgundy): **In che forma sta, e chi ce l'ha messa?**
- Blocco nero centrato: *L'agente legge tutto ciò che trova. Oggi: che cosa trova, e come dovrebbe essere strutturato l'insieme dei dati perché gli serva davvero.*

**Visual**: nessuno. La sequenza "tre righe chiuse, una domanda aperta" è la struttura visiva, come nella slide 1 del 27.

## Slide 1b — La stessa domanda, con una KB tenuta male

> Slide nuova (15 set 2026): apre il caso unico che attraversa la lezione (vedi *Impianto*). Numerata con il suffisso per non spostare i riferimenti. Il riquadro-payload è nell'idioma del 26/27, come la Slide 48, che è la sua risoluzione: stesso `[user]` (allungato), stesso modello, stessi tool.

**Messaggio**: un agente con i tool giusti e la conoscenza tenuta male risponde con sicurezza e sbaglia in tre punti, e nessuno dei tre produce un errore a schermo: produce una risposta plausibile. La lezione è la distanza fra questa traccia e quella della Slide 48; ogni sezione spiega una riga.

**Layout**: titolo in alto; griglia a due colonne (`.trace-grid`): a sinistra il riquadro-payload (corpo `micro`), a destra (324 px) l'etichetta *dove sbaglia · una riga per sezione* e quattro **cartellini** (`.card`) numerati 1–4, uno per riga giudicata: pallino con il numero, verdetto in grassetto (✓ verde per la riga giusta, ✗ burgundy per le tre sbagliate), una riga di perché, la sezione in maiuscoletto. Sulla riga corrispondente della traccia compare lo stesso numero in un pallino sul bordo sinistro (`.badge`), e la riga si tinge (gialla con bordo burgundy per le `[tool]` sbagliate, contorno giallo per la risposta). **Un click per riga**: fragment 1–4 accendono insieme pallino e cartellino, così il docente può chiedere all'aula «dov'è l'errore?» prima di ogni click; il quinto porta il blocco nero centrato (`.nota.dark.center`, a corpo ridotto per stare in slide). Nessuna ripresa: è la prima slide del 28 senza eyebrow di incontro.

**Testo**:
- Eyebrow: *SEZIONE 1*
- Titolo: *La stessa domanda, con una KB tenuta male* (su una riga; «conoscenza» faceva andare il titolo a capo)
- Riquadro-payload (HTML, idioma del 26/27; le righe `[tool]` in teal, le pill del modello in burgundy):
  ```
  [user]      Il cliente Rossi chiede cosa gli spetta per il ritardo dell'ordine 4471.
              E quanti casi così abbiamo avuto ad agosto, per corriere?
  [assistant] → cerca_ordine("4471")
  [tool]      {corriere: "SpedFast", prevista: "08-12", consegna: "08-19"}
  [assistant] → cerca_documenti("penale ritardo SpedFast")
  [tool]      contratto_SpedFast_v3_FINALE.docx · art. 6: "…una penale pari all'1,5% del valore…"
  [assistant] → esegui_sql("SELECT s.corriere, COUNT(*) AS n, SUM(r.importo) AS valore
                FROM spedizioni s JOIN ordini o USING (id_ordine)
                JOIN righe_ordine r USING (id_ordine)
                WHERE o.data_ordine BETWEEN '2026-08-01' AND '2026-08-31'
                AND s.data_consegna > s.data_prevista GROUP BY s.corriere")
  [tool]      SpedFast 407 · Corriere Nord 150 · PostaPro 68
  [assistant] Ordine 4471, 7 giorni di ritardo con SpedFast: al cliente spetta una penale
              dell'1,5% del valore (contratto SpedFast, art. 6). Ad agosto: 407 ritardi
              SpedFast, 150 Corriere Nord, 68 PostaPro.
  ```
- Etichetta della colonna destra: *dove sbaglia · una riga per sezione*
- I quattro cartellini (numero · verdetto · perché · sezione):
  1. sulla riga `[tool]` di `cerca_ordine`: **✓ Giusto** · *Dietro `cerca_ordine` c'è un tool, non il database.* · SEZIONE 2
  2. sulla riga del contratto: **✗ È il contratto 2023** · *Tre copie, nessuno sa quale vale; nulla lega la 4471 al contratto in vigore.* · SEZIONI 4 · 5
  3. sulla riga `SpedFast 407`: **✗ Sono 121, non 407** · *La join su `righe_ordine` moltiplica le righe: fanout.* · SEZIONE 3
  4. sulla risposta: **✗ La penale non è per Rossi** · *Il 2% lo paga SpedFast ad Acme. Ciò che spetta a Rossi è nella policy rimborsi, che il tool non può trovare: sta fuori dall'indice.* · SEZIONE 6
- Riga staccata: tolta dalla slide per spazio (i cartellini la coprivano); si dice a voce prima del blocco nero: *Nessun errore a schermo: tre numeri plausibili e un riferimento preciso. L'operatore risponde a Rossi con questo.*
- Blocco nero centrato: *Il modello è lo stesso della slide 48. I tool sono gli stessi. Ciò che cambia è come è tenuta la conoscenza dietro. Ogni sezione di oggi spiega una riga di questa traccia.*

**Visual**: il riquadro-payload in HTML; nessun SVG in slide. La traccia torna in miniatura sui separatori delle sezioni 2–7 (`traccia-mini-secN.svg`): le stesse righe come sagome, senza testo o con il solo nome del tool, la riga corrente accesa; stesso viewBox per le sei varianti, come per `minimap-secN.svg`.

**Note del relatore**: la traccia è costruita, non registrata: dirlo, e dire che ogni errore è uno visto nei progetti. Non risolverla qui: la promessa è «torna alla slide 48», e il conteggio alla 25b. I numeri: 121 è il totale della slide 10 e della 25b; 407 è 121 moltiplicato per le righe d'ordine (in media tre o quattro prodotti per ordine); 1,5% e art. 6 sono del contratto 2023, contro il 2% e l'art. 7 del 2026 (slide 29, 48); 7 giorni sono 5 lavorativi, e «ritardo» nessuno l'ha definito: torna al separatore della 7.

## Slide 1c — Dietro i tool: che cosa c'è davvero

> Slide nuova (15 set 2026, chiesta dal docente dopo la 1b): la stessa traccia vista da dietro. Gli stessi quattro numeri della 1b, ma in ordine di luogo, non di riga: prima il DB operativo, poi la condivisione dei documenti.

**Messaggio**: i tool sono gli stessi della 48 e il modello anche; ciò che è tenuto male sta dietro. Nel DB operativo l'agente risponde bene solo dove c'è un tool davanti, e sbaglia dove entra da solo; nella condivisione trova tre copie senza data e non può trovare la policy clienti, perché l'indice copre una cartella sola.

**Layout**: titolo in alto; figura protagonista a tutta larghezza (SVG inline, perché i quattro gruppi sono fragment); blocco nero centrato in basso, al quarto click.

**Testo**:
- Eyebrow: *SEZIONE 1*
- Titolo: *Dietro i tool: che cosa c'è davvero*
- Blocco nero (quarto click): *Stessi tool, stesso modello: la differenza sta qui dietro. La lezione è come si tiene questo, perché la traccia esca come nella slide 48.*

**Visual**: SVG inline nella slide (viewBox 1320×520), quattro fragment.

**Prompt per schema SVG**:
> **Due pannelli affiancati**, grigio chiaro con bordo, titolo in alto a sinistra e sottotitolo in grigio.
>
> **Pannello sinistro, `DB operativo` · *cinque tabelle normalizzate, fatte per scrivere***: a destra le cinque tabelle come riquadri monospaziati (`ordini`, `spedizioni`, `righe_ordine`, `clienti`, `prodotti`) collegati da linee di join. A sinistra, in colonna, i due tool: (1) la pill teal `cerca_ordine` con il pallino verde `1`, freccia piena verso `ordini`, sotto *✓ un tool davanti al database · l'adattatore sa quali tabelle unire*; (3) la pill burgundy `esegui_sql` con il pallino `3`, freccia tratteggiata che entra fra le tabelle, un riquadro giallo intorno a `ordini · spedizioni · righe_ordine · clienti`, sotto *✗ il modello entra da solo, con tre join · righe_ordine moltiplica ogni ordine per i suoi prodotti: 407 invece di 121, e nessun errore a schermo*. In fondo al pannello, in grigio: *sezioni 2 e 3: dove il dato nasce, e la forma per chi fa domande*.
>
> **Pannello destro, `Condivisione documenti` · *l'indice copre una cartella sola***: a destra due cartelle. Sopra, piena, `contratti corrieri` con quattro file (`contratto_SpedFast_v2.docx`, `contratto_SpedFast_v3_FINALE.docx`, `contratto_SpedFast_v3_FINALE (1).docx`, `contratto_CorriereNord_2025.docx …`); sotto, tratteggiata e grigia, `policy clienti` con `policy_rimborsi_2026.md` e la scritta *sull'intranet, in un'altra cartella: l'indice non la vede*. A sinistra: (2) la pill burgundy `cerca_documenti` con il pallino `2`, freccia piena verso la cartella dei contratti, il file `v3_FINALE` evidenziato in giallo, sotto *✗ tre copie, nessuna data · quale vale? la search torna il 2023: art. 6, penale dell'1,5%*; (4) il pallino `4` con *✗ la penale non è per Rossi · il 2% lo paga SpedFast ad Acme; ciò che spetta a Rossi è nella policy rimborsi, fuori dall'indice*, e una freccia tratteggiata verso la cartella grigia che finisce in una `×`. In fondo: *sezioni 4, 5 e 6: i documenti, i legami che mancano, i tool e le fonti*.
>
> **Fragment**, nell'ordine dei luoghi: 1, 3, 2, 4 (i numeri restano quelli della 1b). **Elemento focale**: il riquadro giallo fra le tabelle e la cartella tratteggiata.

**Note del relatore**: sequenza per luogo, non per riga. Non risolvere qui: le sezioni 2–6 sono i pannelli, uno alla volta. La cartella tratteggiata è la tesi della slide 28 (il non strutturato sparso, senza indice né proprietario) vista prima del tempo.

## Slide 2 — La formula: oggi la KB

> Ripresa della slide 3 del 26 (e della 62 del 27). Quarto stato della formula lungo il corso: 26 `LLM`; 27 `Harness`, poi `System Prompt`, `Tools`, `Skills`; 28 `KB`. Stessa figura, stesso viewBox per la fila dei blocchi; il canvas cresce solo verso l'alto.

**Messaggio**: cinque termini aperti in due incontri; oggi si apre l'ultimo, e il modo in cui si apre è un'espansione, non una spunta: la KB non è un blocco, è uno spettro.

**Layout**: titolo in alto; diagramma protagonista al centro (~70%); nota in basso. Eyebrow *dall'incontro 26*.

**Testo**:
- Titolo: *La formula: oggi la KB*
- Formula (nel visual): `Agent = LLM + Harness + System Prompt + Tools + KB + Skills`
- Nota in basso: *L'LLM è la CPU, l'harness il sistema operativo, il resto il software installato. Del software abbiamo aperto tre programmi su quattro. Il quarto è quello che gli altri tre consultano: senza, `cerca_ordine` non ha nulla da cercare e la skill `rimborsi-acme` non ha nulla da verificare.*

**Visual**: `slide2-formula-kb.svg` — la figura del 26 alle stesse coordinate, con lo stato dei blocchi cambiato e la callout sopra `KB`.

**Prompt per schema SVG**:
> La figura è quella della slide 3 dell'incontro 26, ripresa senza spostare nulla: blocco `Agent`, segno `=`, sei blocchi in fila separati da `+`, ognuno con la glossa sotto, e le tre graffe *la CPU* / *il sistema operativo* / *il software installato*.
>
> Stato dei blocchi: `LLM` attenuato con un piccolo segno di spunta e l'etichetta *incontro 26*; `Harness`, `System Prompt`, `Tools`, `Skills` attenuati con la spunta e l'etichetta condivisa *incontro 27*; `KB` pieno, in evidenza, unico blocco acceso.
>
> **Sopra `KB`** si apre una callout (un riquadro collegato al blocco da un breve raccordo, come un fumetto che esce dal blocco), larga quanto la fila dei sei blocchi. Dentro, **tre blocchi in fila, in grigio, attenuati, senza etichette**: sono la sagoma dello spettro (strutturato · grafo · non strutturato) che la Slide 7 accenderà. Nessun testo nella callout. Il canvas cresce solo verso l'alto per far posto alla callout; la geometria dei blocchi e delle graffe non cambia.
>
> **Elemento focale**: il blocco `KB` acceso e la callout che ne esce. La lettura da lontano deve essere: cinque fatti, uno acceso, e l'acceso si apre.

## Slide 3 — Dalla piramide: dati, informazione, conoscenza, intelligenza

> Dal deck Quantyca *Information Architecture — Podcast Knowledge Management* (2025), con l'esempio rifatto su Acme. Slide a **quattro tempi** (fragment reveal.js, pattern `.visual.stack` come la torre della slide 19 del 26): a ogni tempo si accende un livello e appare il suo esempio.

**Messaggio**: gli stessi numeri diventano informazione, conoscenza e infine azione aggiungendo ogni volta una cosa precisa: contesto, semantica, azioni. Un agente vive in cima: i tre gradini sotto vanno costruiti, e sono la lezione.

**Layout**: titolo in alto; i quattro punti di testo a sinistra (~35%), uno per tempo, che si accendono con il livello corrispondente; visual al centro-destra (~60%); nessuna nota in basso.

**Testo**:
- Titolo: *Dalla piramide: dati, informazione, conoscenza, intelligenza*
- Punti (uno per tempo):
  1. **Dati**: *numeri e stringhe senza contesto: `3 5 2 0 4 1 3`. Veri, e inutilizzabili.*
  2. **+ contesto → informazione**: *gli stessi numeri con intestazioni, unità e chiavi: giorni di ritardo, per corriere, per settimana. È la tabella: sezioni 2 e 3.*
  3. **+ semantica → conoscenza**: *le relazioni esplicite fra i tipi di cose: il corriere consegna la spedizione, il contratto vincola il corriere, il ritardo attiva la penale. È l'ontologia: il grafo che spiega tabelle e documenti. Sezione 7.*
  4. **+ azioni → intelligenza**: *qualcuno che usa la conoscenza per agire: l'agente, con i suoi tool e i suoi pattern di accesso. Sezione 6.*
- Nessuna nota in basso (tolta su richiesta del docente): il credito al deck Quantyca *Information Architecture* sta nelle note del relatore.

**Visual**: `slide3-piramide-{1..4}.svg` — la piramide in quattro tempi, stesso viewBox.

**Prompt per schema SVG**:
> **A sinistra della figura, la piramide** a quattro livelli, dal basso: `DATI` (base larga) · `INFORMAZIONE` · `CONOSCENZA` · `INTELLIGENZA` (apice). Sul fianco sinistro della piramide tre frecce piegate che salgono da un livello al successivo, ciascuna con l'etichetta di ciò che si aggiunge: `contesto` (dati → informazione) · `semantica` (informazione → conoscenza) · `azioni` (conoscenza → intelligenza). Sul fianco destro, in corrispondenza degli stessi tre passaggi, un piccolo cerchio con `+` e l'etichetta di ciò che lo implementa: `+ metadati` · `+ relazioni` · `+ algoritmi`.
>
> **A destra della piramide, l'esempio Acme**, un elemento allineato a ogni livello, che compare al tempo corrispondente:
> 1. accanto a `DATI`: una striscia di sette celle con i soli numeri `3 · 5 · 2 · 0 · 4 · 1 · 3`;
> 2. accanto a `INFORMAZIONE`: una tabella con intestazione `Ritardi di consegna` e colonne `giorni di ritardo · corriere · settimana · regione`, con sette righe, una per numero della striscia e nello stesso ordine (`3 · 5 · 2 · 0 · 4 · 1 · 3`), con `SpedFast`, `Corriere Nord`, `PostaPro`, settimane `35`–`36`, regioni `Lombardia`, `Lazio`, `Veneto`;
> 3. accanto a `CONOSCENZA`: un grafo di **classi** (ellissi) con relazioni etichettate: `Cliente –ordina→ Ordine`, `Ordine –spedito con→ Spedizione`, `Spedizione –consegnata da→ Corriere`, `Contratto –vincola→ Corriere`, `Spedizione –ha→ Ritardo`, `Ritardo –attiva→ Penale`, `Penale –prevista da→ Contratto`. Nessuna istanza: sono i tipi di cose. Etichetta sotto il grafo: *l'ontologia*;
> 4. accanto a `INTELLIGENZA`: la pill dell'agente (l'idioma del 26 per ciò che il modello genera) con dentro `→ "quanti ordini in ritardo, per corriere, e che cosa prevede il contratto?"` e, in piccolo, l'icona di una persona accanto all'agente.
>
> **Quattro tempi**: al tempo 1 solo `DATI` e la striscia sono pieni, il resto in sagoma attenuata; a ogni tempo si accende il livello successivo con la sua freccia, il suo `+` e il suo esempio; al tempo 4 tutto è acceso.
>
> **Elemento focale**: a ogni tempo, il livello che si accende e la freccia che lo raggiunge. Al tempo 4, la pill dell'agente in cima e i tre gradini pieni sotto di lei.

## Slide 4 — I quattro requisiti di una conoscenza utile

> Ripresa della riga in burgundy della slide 63 del 27 (i quattro requisiti, anticipati). Qui nasce la **pagella**, il dispositivo ricorrente della lezione.

**Messaggio**: una conoscenza serve, a una persona come a un agente, se ha quattro proprietà, e sono quattro modi di dire "di qualità"; sono i criteri con cui giudicheremo ogni modo di tenere i dati, da qui alla fine.

**Layout**: titolo in alto; sottotitolo sotto il titolo; le quattro righe a sinistra (~60%); a destra (~35%) la pagella in HTML, vuota; nota in basso (dal 15 set 2026). Eyebrow *dall'incontro 27*.

**Testo**:
- Titolo: *I quattro requisiti di una conoscenza utile*
- Sottotitolo: *Quattro modi di dire "di qualità". Il terzo è quello che si intende di solito; gli altri tre non si misurano sul singolo fatto, ma contano altrettanto.*
- Le quattro righe:
  1. **Ricercabile in modo progressivo**: *qualità dell'accesso: si arriva a ciò che serve per passi, dal generale al particolare, senza leggere tutto. L'agente ha una finestra limitata: trova il contratto SpedFast, poi la clausola sui ritardi, poi la penale, non l'archivio intero.*
  2. **Non ridondante**: *qualità della struttura: un fatto sta in un posto solo. Se il ritardo di una spedizione è calcolato in tre report con tre regole, un agente ne trova tre valori diversi e non sa quale sia vero.*
  3. **Veritiera**: *la qualità del dato in senso stretto: accurata, completa, aggiornata, con un responsabile. Un listino del 2024 senza data è una risposta sbagliata pronta per essere data.*
  4. **Compounding**: *qualità nel tempo: ogni aggiunta rende più utile ciò che c'era già, perché si aggancia a ciò che esiste invece di rifarlo. Il contrario: un'altra pipeline, un altro report, un'altra copia.*
- Nota in basso: *Sulla traccia della slide 1b: ricercabile in modo progressivo, la search ha trovato un contratto SpedFast e non c'era un passo successivo da fare per arrivare a quello giusto; non ridondante, tre copie dello stesso contratto; veritiera, il 2023 in vigore per nessuno; compounding, nulla che leghi la 4471 al suo contratto e alla sua policy, e ogni tool cerca da capo.*
- Pagella (HTML, classe `.pagella`), con sopra l'etichetta *la pagella · torna alla fine di ogni blocco*: quattro righe con l'etichetta breve — *ricercabile in modo progressivo* · *non ridondante* · *veritiera* · *compounding* — e una casella vuota ciascuna. Legenda in piccolo sotto: `✓ sì · ~ in parte · ✗ no`.

**Visual**: nessun SVG. La pagella in HTML è il componente che torna alla fine di ogni blocco (sez. 2, 3, 4, 5, 6, 7) con le caselle riempite; qui è vuota.

## Slide 5 — Non è un problema dell'AI

> L'unica slide storica della lezione. La ricerca di supporto (Dewey, Hoover, Bush, Otlet, Eulero, Berners-Lee) sta in `docs/ricerche-28/research-storia-classificazione.md`, per le note del relatore.

**Messaggio**: organizzare la conoscenza perché si trovi è un problema vecchio di secoli; l'AI non l'ha creato, l'ha reso evidente, perché un agente legge tutto e fallisce dove una persona si arrangiava.

**Layout**: titolo in alto; i tre punti di testo a sinistra (~45%); a destra (~50%) l'immagine della pianta del labirinto, con la didascalia sotto; nessuna nota in basso.

**Testo**:
- Titolo: *Non è un problema dell'AI*
- Punti:
  1. **La biblioteca dell'abbazia**: *tutto il sapere del mondo c'è, in una torre. Ma è un labirinto, e la mappa è nella testa del bibliotecario: i libri si trovano solo chiedendo a lui, e lui decide che cosa si può leggere.*
  2. **Che cosa manca**: *non i libri. Manca un ordine che chiunque possa percorrere: la conoscenza c'è, ma non è ricercabile, e muore con chi la custodisce.*
  3. **L'AI l'ha reso evidente**: *finché a cercare era una persona, si arrangiava: chiedeva al collega, sapeva quale report era quello buono. Un agente non ha il collega: legge ciò che trova, tutto, e con lo stesso peso. Ogni disordine che una persona aggirava diventa una risposta sbagliata.*
- Didascalia dell'immagine: *La pianta del labirinto dell'Aedificium. Ogni stanza porta una lettera; lette in fila, le lettere compongono il nome della regione da cui vengono i libri (HIBERNIA, YSPANIA, LEONES…): dentro il labirinto c'è già l'abbozzo di un'organizzazione, per provenienza. Non basta, ma è un inizio.* In coda, più piccolo, il credito: *Disegno da Wikimedia Commons, CC BY-SA 4.0; il labirinto è quello di Il nome della rosa, Umberto Eco, Bompiani.*

**Visual**: la pianta del labirinto dell'Aedificium, `assets/images/uploads/labyrinthus-aedificium.svg`, scaricata da Wikimedia Commons (`File:Labyrinthus_Aedificium.svg`, CC BY-SA 4.0, attribuzione richiesta: il credito sta nella didascalia); nessun SVG disegnato. La scheda di Commons attribuisce il disegno a Eco e Bompiani: per l'aula va bene, se il deck circola fuori dall'aula la licenza va riverificata.

## Slide 6 — Know-what e know-how

> Ripresa del punto 3 della slide 26 del 27 (*Know-how, non know-what*), che rimandava a oggi.

**Messaggio**: nella formula ci sono due termini per la conoscenza, e non è un caso: la KB dice come stanno le cose, la skill dice come si fa. Oggi quasi tutto il tempo va al primo; il secondo chiude la lezione.

**Layout**: titolo in alto; due colonne che occupano il corpo (~60%), con a lato di ciascuna, sbiadito, il blocco della formula corrispondente (`KB`, `Skills`); una riga sotto le colonne; nota in basso. Eyebrow *dall'incontro 27*.

**Testo**:
- Titolo: *Know-what e know-how*
- Colonna 1 — **Know-what: la KB**: *ciò che l'organizzazione sa: quanti ordini, quali clienti, che cosa dice il contratto con SpedFast. Sta in tabelle, documenti, grafi; l'agente lo raggiunge con i tool. È ricercabile: la domanda è in che forma.*
- Colonna 2 — **Know-how: le skill**: *ciò che l'organizzazione sa fare: come si gestisce un rimborso, come si scrive il report della settimana. Sta in procedure scritte da chi il lavoro lo sa fare; l'agente lo carica a richiesta (il 27: `rimborsi-acme`). È eseguibile: la domanda è chi lo scrive.*
- Riga sotto le colonne: *La skill del 27 chiamava `cerca_ordine` e `crea_rimborso`: il know-how usa il know-what. Senza il primo, il secondo non ha su che cosa lavorare.*
- Nota in basso: *Oggi: sezioni 2–6 sul know-what, la 7 sul know-how e su ciò che li lega.*

**Visual**: nessuno. Le due colonne sono la struttura; i due blocchi della formula a lato sono HTML (o ritagli dell'SVG della Slide 2), non una figura nuova.

## Slide 7 — Lo spettro: dal dato strutturato al non strutturato

> La **figura madre** della lezione: la callout grigia della Slide 2 si accende. I separatori delle sezioni 2–7 la riprendono in miniatura con la zona corrente accesa.

**Messaggio**: il know-what sta su uno spettro, dal dato strutturato al non strutturato, con i grafi in mezzo; a ogni punto dello spettro corrisponde un modo di accedere e un pattern agentico; sopra tutto, l'ontologia. È l'indice della lezione.

**Layout**: titolo in alto; la figura occupa quasi tutta la slide (~80%), come la mappa dell'harness nella slide 4 del 27; didascalia in basso.

**Testo**:
- Titolo: *Lo spettro: dal dato strutturato al non strutturato*
- Didascalia (corta, in slide): *A un capo il dato strutturato: la struttura è decisa prima di scrivere, il fatto sta in una cella, si interroga. All'altro il non strutturato: la struttura non c'è, il fatto va estratto dal testo, si cerca. In mezzo il grafo: la struttura si evolve nel tempo, un tipo di nodo alla volta, ma ciò che c'è si percorre in modo rigoroso, come una tabella. Sopra tutto l'ontologia: non tiene i dati, ne spiega il significato.*
- La didascalia per esteso sta nelle note del relatore: *…In mezzo il grafo, e sta in mezzo per una ragione precisa: la struttura non va decisa tutta prima, si crea e si evolve nel tempo, un tipo di nodo o di relazione alla volta; ma ciò che c'è si percorre e si interpreta in modo deterministico e rigoroso, come una tabella. Sopra tutto, l'ontologia: non tiene i dati, ne spiega il significato, da un capo all'altro.*

**Visual**: `slide7-spettro.svg` — la formula della Slide 2 con la callout accesa.

**Prompt per schema SVG**:
> **Nella metà inferiore**, la formula della Slide 2 (stessa geometria della slide 3 del 26): tutti i blocchi attenuati tranne `KB`, acceso. Da `KB` esce verso l'alto la stessa callout della Slide 2, ora piena.
>
> **Dentro la callout, tre fasce orizzontali**, allineate su tre colonne:
> - fascia **oggetti** (in alto): tre blocchi in fila, `Dato strutturato: la tabella` · `Grafo: le relazioni` · `Dato non strutturato: il documento`; sotto i tre blocchi, una freccia bidirezionale a tutta larghezza con agli estremi le sole parole `strutturato` (a sinistra) e `non strutturato` (a destra);
> - fascia **accesso** (in mezzo): sotto ciascun blocco il verbo, `si interroga (query)` · `si percorre (traversal)` · `si cerca (search)`;
> - fascia **pattern agentici** (in basso): sotto ciascun verbo il pattern, `Text2SQL` · `GraphRAG` · `RAG · agentic search`.
>
> **Sopra le tre fasce**, dentro la callout, una banda sottile a tutta larghezza etichettata `Ontologia: il significato, da un capo all'altro`, disegnata come un piccolo grafo di classi steso in orizzontale (poche ellissi collegate da archi etichettati, es. `Corriere –consegna→ Spedizione`), che tocca tutte e tre le colonne e non appartiene a nessuna.
>
> Le parole "dato" e "informazione" non compaiono come etichette degli estremi. Nessun numero di sezione dentro la figura.
>
> **Elemento focale**: la fascia degli oggetti con la freccia `strutturato ↔ non strutturato`. Secondo elemento: la banda dell'ontologia sopra, che attraversa tutto.

> **Mini-mappe dei separatori** (`minimap-secN.svg`, da fare in fase di deck): silhouette di questa figura con la zona corrente accesa: sez. 2 e 3 la colonna della tabella (la 3 con uno zoom sul blocco), sez. 4 la colonna del documento, sez. 5 la colonna del grafo, sez. 6 la fascia dei pattern agentici, sez. 7 la banda dell'ontologia.
