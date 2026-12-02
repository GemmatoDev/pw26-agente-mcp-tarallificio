# Decisioni di progetto

| Data | Decisione | Alternative valutate | Motivo |
|---|---|---|---|
| 26/10/2026 | Impresa: tarallificio B2B fittizio "GemmaTaralli" | fornitore di servizi IT B2B per PMI, software house verticale (per esempio un gestionale SaaS per attività sportive), produttore di macchine confezionatrici | ho scelto questa impresa perché più coerente con il tema di digitalizzazione d'impresa e perché la tracciabilità del lotto di produzione dà vita a scenari concreti |
| 26/10/2026 | Interfaccia web + runner headless per i test | solo CLI | la web permette di mostrare tutti i passi del ciclo e la chat con l'agente, mentre il runner ripete gli scenari su più LLM |
| 26/10/2026 | Linguaggio Python | TypeScript o C# | SDK MCP ufficiale in Python disponibile, conoscenza pregressa acquisita da lavoro |
| 26/10/2026 | DB SQLite | PostgreSQL | non necessario poiché non è un'app necessariamente scalabile, un singolo file va benissimo |
| 26/10/2026 | SDK Python ufficiale MCP (pacchetto mcp), trasporto stdio | librerie MCP di terze parti | l'SDK ufficiale è richiesto dalla traccia; stdio è il trasporto più semplice con server e client che girano sulla stessa macchina |
| 26/10/2026 | Ciclo agentico scritto a mano | LangChain, LangGraph, CrewAI, AutoGen | vietati dalla traccia; il ciclo agentico scritto a mano permette un controllo completo su errori, conferme, arresti e log |
| 26/10/2026 | Tenere conferma separata dall'interfaccia | conferma gestita dentro la web | lo stesso ciclo funziona con la web interface e con il runner dei test |
| 27/10/2026 | Modelli locali: qwen3:8b (principale), gemma4:e4b (confronto) | qwen3:14b, llama3.1:8b (troppo datato), Llama 4 Scout scartati poiché non entrano in memoria (Llama 4 Scout) oppure troppo lenti con offload su CPU (qwen3:14b) | entrano negli 8 GB di VRAM della mia RTX 2070 e supportano il tool calling, LLM più grandi con troppi parametri sarebbero troppo lenti |
| 27/10/2026 | Nessun tool per il richiamo di un lotto | richiamo gestito dall'agente con conferma | senza il tool un errore di modello o una prompt injection non può avviare un richiamo di lotto, un richiamo sbagliato danneggerebbe clienti e profitti aziendali |
| 28/10/2026 | Ho scelto la relazione tra entità ticket-attività uno a molti (1:N) | relazione molti a molti (N:M) con tabella associativa | facilitazione nella creazione dello schema e futuro tool registra_attivita semplificato; se una telefonata di un cliente tocca due reclami si registrano due attività diverse, non solo una |
| 28/10/2026 | Ho scelto la relazione spedizione-lotto molti a molti (N:M) | un singolo lotto per spedizione | una spedizione può contenere più lotti e uno stesso lotto può andare anche a più di un cliente |
| 28/10/2026 | Il lotto può essere facoltativo nel ticket (0,1) | lotto obbligatorio per ogni ticket | i reclami per ritardo e la richiesta di documentazione non riguardano necessariamente un lotto |
| 29/10/2026 | Ho scelto di collegare i ticket facoltativamente alla spedizione (0,1) | riferimento alla consegna solo nella descrizione del ticket | ritardi e danni possono riguardare una consegna precisa; facendo così, il collegamento permette di cercare i reclami anche per numero di spedizione |
| 29/10/2026 | Ruolo contatto come elenco chiuso | ruolo come testo libero | lasciare il testo libero avrebbe potuto produrre varianti che l'agente non riconosce |
| 29/10/2026 | Ragione sociale del cliente univoca | ragione sociale non univoca | evita il problema dei clienti omonimi |
| 29/10/2026 | Data scadenza salvata nel lotto | solo shelf life | ridondanza voluta poiché permette di mantenere la scadenza originali dei lotti nel caso la shelf life cambi|
| 29/10/2026 | Rinominato GT-HO1K in GT-HO001 | GT-HO100, ma si confonde con 100gr | diventa coerente con la scelta nel dizionario dati |
| 29/10/2026 | Ho deciso di aggiungere 3 check sull'entità ticket: la data di chiusura non può precedere quella di apertura; lo stato è "chiuso" solo se c'è la data di chiusura; la categoria c'è solo nei reclami | nessun vincolo nello schema, controlli solo nel codice | il database rifiuta i dati incoerenti anche se il seed o un tool sbagliano |
| 29/10/2026 | Ho deciso di garantire due vincoli nel codice invece che nello schema ovvero almeno un lotto per ogni spedizione (seed) e coerenza tra cliente, spedizione e lotto del ticket | trigger SQL | un check controlla solo la riga che si sta inserendo mentre questi vincoli richiedono di consultare altre tabelle; i trigger complicherebbero lo schema senza un vero vantaggio |
| 29/10/2026 | Categoria obbligatoria per i reclami | categoria facoltativa | oggi i reclami sono spesso incompleti; le cinque categorie coprono tutti i reclami tipici e se manca, l'agente deve chiederla invece di inventarla |
| 30/10/2026 | Dati di prova ridotti rispetto alla scheda impresa: 14 clienti 30 lotti e 16 spedizioni invece dei volumi specificati in scheda impresa | generare tutti i dati della scheda (circa 180 clienti e 60 lotti al mese) | con pochi dati verificare a mano le risposte dell'agente risulta meno complesso, è sufficente per coprire tutti gli scenari di test |
| 30/10/2026 | Dati degli scenari di test scritti a mano nel seed con seme fisso e db ricreato a ogni avvio | dati generati in modo casuale con la libreria Faker | i test devono partire sempre dagli stessi dati, così i risultati sono ripetibili e il confronto tra modelli è equo; Faker avrebbe aggiunto una dipendenza esterna senza un vero vantaggio con pochi dati e reso seed.py più complesso per via del doppio seme (random.seed e Faker.seed) |
| 31/10/2026 | Errori del data layer con raise ValueError | restituire None o una stringa | il server MCP passa l'errore al modello come errore del tool |
| 31/10/2026 | Stato e date di ticket e attività decisi dal codice | farli scegliere al modello | il modello non può inventare date o aprire ticket già chiusi |
| 31/10/2026 | aggiorna_opportunita restituisce anche lo stato precedente | solo lo stato nuovo | serve per mostrare il prima e dopo nella conferma |
| 31/10/2026 | Versione dell'SDK MCP fissata a 2.3.0 in requirements.txt | versione non fissata | la 2.x è diversa dalla 1.x usata nei tutorial online (MCPServer invece di FastMCP); fissando la versione chi clona il repo installa la stessa che ho usato |
| 31/10/2026 | Funzione esegui che apre il db e converte ValueError in ToolError | try/except in ogni tool | solo ToolError porta il messaggio al modello (documentazione SDK, "Handling errors"); crm.py resta indipendente da MCP | 
| 01/11/2026 | esegui converte in ToolError anche sqlite3.IntegrityError | lasciare solo ValueError | i vincoli dello schema violati (es. reclamo senza categoria) arrivavano al modello senza messaggio; ora il modello vede il vincolo e può correggersi |
| 01/11/2026 | Percorso del db calcolato dalla posizione di crm.py e seed.py | percorso relativo alla cartella di lancio | lanciando da un'altra cartella il db non si apre; harness, test e web potrebbero partire da cartelle diverse |
| 01/11/2026 | Annotazioni dei tool in tre gruppi: lettura, aggiunge, sovrascrive | stesse annotazioni per tutti i tool di scrittura | crea_ticket e registra_attivita aggiungono e basta, aggiorna_opportunita sovrascrive lo stato; le annotazioni sono solo suggerimenti, la conferma la decide il rischio in meta |
| 01/11/2026 | Valori fissi dei tool con Literal al posto di str | valori ammessi scritti solo nella descrizione del tool | con str l'Inspector mostrava una textbox e il modello vedeva i valori solo nel testo; con Literal finiscono nello schema e quelli sbagliati vengono scartati prima del db. I CHECK restano: se cambio un valore va aggiornato in server.py e schema.sql (screenshot prima e dopo in docs/screenshots) |
| 02/11/2026 | Il ciclo usa solo LLMProvider.chiedi, ogni fornitore è una classe a parte | chiamare ollama direttamente nel ciclo | per cambiare modello o fornitore si tocca solo providers.py |
| 03/11/2026 | Se un tool non ha il rischio lo considero alto | considerarlo di lettura | meglio chiedere una conferma in più |
| 05/11/2026 | Il ciclo si ferma dopo 8 giri | while True come nell'esempio di ollama | se il modello continua a chiedere tool il ciclo non finisce mai |
| 05/11/2026 | Conferma per i tool con rischio medio e alto | conferma solo per rischio alto | anche aprire un ticket o registrare un'attività scrive nel db |
| 05/11/2026 | Il log delle prove non va su git | committare logs/ciclo.jsonl | si riempie a ogni prova, i log dei test li salvo a parte |
| 06/11/2026 | Controllo i parametri prima di chiedere la conferma | chiedere sempre la conferma | confermavo chiamate che poi fallivano |
| 06/11/2026 | Aggiunto il tool dettaglio_opportunita | leggere il db dall'harness | mi serve lo stato attuale per l'anteprima |
| 07/11/2026 | Secondo provider Groq con gpt-oss-120b | Gemini | piano gratuito senza carta e limiti sufficienti per i test |
| 07/11/2026 | Il modello si sceglie da terminale, quelli di groq iniziano con groq/ | modello scritto nel codice | cambio modello senza toccare il codice |
| 07/11/2026 | Gli scenari stanno in un file json letto dal runner | scriverli nel codice | li cambio senza toccare il codice e sono uguali per tutti i modelli |
| 07/11/2026 | Se una conferma non è prevista nello scenario il runner dice no | dire sempre sì | in caso di dubbio non si scrive nel db |
| 07/11/2026 | Web solo con form html senza javascript | pagina con javascript | basta per chat e conferma ed è più semplice |
| 07/11/2026 | La traccia dei passi la prendo dal log della sessione | salvare i passi a parte | il log ha già tutto |
| 09/11/2026 | Se il fornitore va in errore il ciclo si ferma con esito errore_modello | lasciare crashare il programma | groq ha rifiutato un tool con il nome sbagliato e il runner si è fermato a metà |
| 10/11/2026 | Tengo il giro ufficiale anche se lo scenario 05 ha una conferma sola | cambiare lo scenario e rilanciare tutto | il test è lo stesso per i 3 modelli |
| 10/11/2026 | Nella pagina solo l'icona e il nome scritto in html | logo intero come immagine | a 64 px la scritta del logo non si legge |
| 10/11/2026 | Tema chiaro fisso nella pagina | tema automatico di Pico | col tema scuro il nome marrone non si legge |
| 10/11/2026 | Su mobile le parole lunghe vanno a capo dentro le celle | tabella che scorre di lato | si legge tutto senza scorrere |
| 13/11/2026 | Cambiato il modello principale da qwen3:8b a gemma4:e4b | lasciare qwen3:8b | dopo i test gemma4 è risultato il locale più affidabile |
| 14/11/2026 | Schema E/R in bianco e nero per il rapporto | versione light colorata | nel documento la versione colorata non si leggeva, ora è coerente con gli UML |
| 02/12/2026 | Tolto il modello dagli attori del diagramma dei casi d'uso e aggiunte le tabelle utente-sistema | lasciare il modello come attore secondario | il modello sta dentro il sistema, lo chiama l'harness e l'operatore non ci parla mai; me l'ha fatto notare il docente nella correzione |
