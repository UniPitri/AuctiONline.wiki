# 1. Sezione introduttiva
**Project:** AuctiONline

**Team members:**
* Pietro Ferrari (209538, UniPitri)
* Loris Lorenzini (208973, LorisLorenzini)
* Federico Sentineri (209464, FedericoSentineri00)

**Project idea:**
AuctiONline è un servizio web che si occupa di gestire aste. L’applicazione permette agli utenti registrati di partecipare alle aste presenti e di mettere in vendita i propri beni. Il sito mette a disposizione un catalogo contenente i vari prodotti messi all’asta. Selezionando un articolo, l’utente può partecipare alla gara d’asta dedicata e rimanere aggiornato sulla situazione,oltre ad ottenere informazioni di vario genere. L’utente interessato alla vendita di un prodotto ha a disposizione un pagina attraverso la quale inserire l’articolo nel catalogo, definendo le caratteristiche del prodotto e specificando la modalità di asta (busta chiusa o asta "inglese") desiderata.

**Links:**
- GitHub repository: https://github.com/UniPitri/AuctiONline
- Apiary: https://is25.docs.apiary.io/#
- Heroku: https://auctionline-is2.herokuapp.com/

# 2. Sezione generale
**Organizzazione Repository:** La repository sarà suddivisa in due macrocartelle, una dedicata al backend ("app") e una dedicata al frontend ("static"). La cartella static conterrà tutte quei file che saranno esposti dal servizio. Dunque, al suo interno andranno tutte le pagine html, javascript e altre risorse che possono essere visualizzate dagli utenti.

**Strategia di branching:** Per ogni nuova feature dell'app viene creato un nuovo branch dedicato allo sviluppo di quella feature. Ogni membro del team lavora su una determinata feature alla volta ed esegue i commit sul relativo branch. Quando la feature è completa e funzionante viene eseguito un merge col branch master. In questa maniera ci si assicura che il branch master contenga sempre codice pulito e funzionante. Lavorare nel main è permesso esclusivamente per apportare fix minori o aggiustare dimenticanze.

**Product backlog - Milestone #4:** https://docs.google.com/document/d/1wrt5knhx5hRDm4dM0Xp2ufvpmP3uRh0VunGP3M8BljU/edit?usp=sharing

**Produtc backlog - Spreadsheet:** https://docs.google.com/spreadsheets/d/1xNRntMoB34Twm95Axo6KWOY7P-xy3rsSZvKf6YxWNHU/edit?usp=sharing

**Definizione di DONE:** Per noi, una task risulta completata quando il suo funzionamento rispecchia le aspettative definite nel product backlog e nei test cases ad essa riferita, senza comportamenti anomali.

# 3. Sezione Sprint #1
**Goal:** L'obbiettivo dello sprint è quello di riuscire a fare un primo deploy del servizio che permetta di svolgere tutte le funzionalità fondamentali individuate in fase di progettazione dell'applicazione. Si prevede dunque di andare a sviluppare la parte dedicata alla gestione degli account (login, logout e registrazione), la parte dedicata al catalogo, la parte dedicata all'inserimento di una nuova asta, la parte dedicata all'aggiunta di un'asta ai preferiti e la parte dedicata alla formulazione di una nuova offerta.

**Sprint Planning:** https://docs.google.com/spreadsheets/d/19yROzCrEE67aefNpHvmjUYj7d-Z3_r-qT4rQtCjVXJ0/edit?usp=sharing

**Sprint Planning - Osservazioni:** Data l'inesperienza del team rispetto alla metodologia sprint, il team ha deciso durante il primo Sprint Planning di essere molto conservativo nelle stime dell'effort richiesto dalle varie task. Per suddividere in maniera equa il lavoro tra le due fasi di sprint, si è deciso di cercare di andare a sviluppare in ogni sprint un numero di user stories che richiedo assieme circa la metà dell'effort totale previsto durante il planning. Inoltre, è stato deciso che una volta ultimata una task, viene condivisa a tutto il team in modo da perfezionarla o modificarne alcune parti che non sono ritenute corrette. Ogni membro del team è quindi libero di suggerire idee o di proporre modifiche a parti di codice scritte da altri componenti, con lo scopo di migliorare il più possibile il risultato finale.

**Test cases:** https://docs.google.com/spreadsheets/d/16P3GkUq4Zd1a4wzjPU3BfaicUGjCffyFQGyFHjDZzBw/edit?usp=sharing

**Sprint review:** Come pianificato durante lo Sprint Planning sono state sviluppate tutte le funzionalità fondamentali dell'applicativo. Nel branch master ora è disponibile una versione dell'applicazione che permette di registrarsi e autenticarsi al sistema, vedere gli articoli messi all'asta, inserire una nuova asta ed offrire per un bene. A questo punto, resta la parte gestionale delle gare d'asta, dunque tutta la parte di aggiornamento dello status delle varie aste e la parte della conferma di acquisto di un prodotto alla fine dell'asta dedicata. Visto l'andamento del primo sprint, si prevede di riuscire a sviluppare tutte le funzionalità rimanenti nel product backlog. Per questo motivo, si prevede di riuscire a migliorare la parte front-end dell'applicazione, visto che il focus principale del primo sprint è stato rivolto verso la parte di back-end.

**Product backlog refinement:** Durante la revisione del product backlog non sono emerse molte proposte di modifica. In generale, consideriamo le stime dell'effort e di priorità proposte in precedenza corrette. Tuttavia, è stata individuata la necessità di inserire una nuova user stories riguardante l'assegnazione di un articolo all'utente che ha vinto l'asta, dato che durante la redazione del documento non è stata inserita a causa di una dimenticanza.

**Sprint retrospective:** In generale, riteniamo che lo sprint appena concluso sia stato gestito in modo abbastanza efficiente, permettendoci di terminare lo sprint con tutte le funzionalità previste sviluppate. E' stato molto utile svolgere gli SCRUM meeting giornalieri, dato che ci ha permesso di organizzare il lavoro giorno per giorno e di confrontarci regolarmente con gli altri per ottenre feedback, consigli e aiuti. Tuttavia per il prossimo sprint riteniamo necessario riuscire ad organizzare meglio gli incontri, dato che qualche volta è capitato che i meeting venissero posticipati a causa di ritardi o impegni imprevisti. Nel prossimo sprint è necessario gestire meglio anche il tempo a disposizione. Infatti, il primo sprint è iniziato in ritardo rispetto al previsto a causa di una disorganizzazione iniziale, che ha comportato la perdita di 3 giorni di lavoro, costringendoci a lavorare in tempi più stretti rispetto a quelli previsti. Inoltre, dobbiamo imparare a seguire di più le priorità assegnate alle varie user stories duarnte il lavoro, poichè è capitato alcune volte di focalizzarci prima su task meno prioritarie di altre, andando ad alterare la programmazione che era stata ideata all'inzio dello sprint. Uno dei punti forti dello sprint è stata la collaborazione, che ci ha permesso di superare varie criticità che non sembravano risolvibili facilmente da un singolo, e per tale motivo riteniamo che sia un aspetto fondamentale da mantenere anche in futuro. Per concludere, abbiamo notato alcune criticità nel seguire la strategia di branching prevista, soprattutto all'inizio dello sprint, poichè è risultata essere qualche volta poco flessibile al lavoro in contemporanea su due user stories diverse. Per tale motivo, nel prossimo spint prevediamo di essere più sincronizzati nel lavoro, evitando situazioni in cui una funzionalità con minor priorità sia sviluppata in grande anticipo rispetto ad una più prioritaria.

# 4. Sezione Sprint #2
**Goal:** L'obbiettivo del secondo sprint è quello di fare un deploy del servizio che sia perfettamente funzionante e permetta dunque di svolgere tutte le funzionalità richieste nel product backlog. Inoltre, in base alla velocità dello sviluppo delle funzionalità mancati, è anche previsto anche di apportare miglioramenti estetici all'interfaccia grafica dell'applicazione per renderla più gradevole ed intuitiva. In generale, la volontà è quella di arrivare a fine sprint con un prodotto gradevole e che svolga tutti i compiti previsti in maniera corretta e senza anomalie.

**Sprint Planning:** https://docs.google.com/spreadsheets/d/1zHElOFi2XLHTeGcQmJcOvHBwx4FRXdiTelDxs57dip8/edit?usp=sharing

**Sprint Planning - Osservazioni:** Durante la discussione si è deciso di congelare la nuova aggiunta del product backlog. Infatti, nel momento dedicato all'individuazione delle varie task è emerso come le funzionalità previste dalla nuova user stories fossero già implictamente previste e gestite in altre user stories individuate all'inizio del progetto. Nello Sprint Planning è stato ribadito che in caso si riesca a concludere le varie task in anticipo con la programmazione prevista, il team si focalizzerà sul migliorare la parte di frontend dell'applicazione. A differenza del precedente Sprint Planning, si è deciso di essere meno conservativi rispetto alle stime dell'effort richiesto dalla varie task. Tuttavia, essendo che in questo nuovo sprint la parte di test richiesta prevede un test automatizzato attraveso l'utilizzo di Jest e GitHub Actions si è deciso di incrementare l'effort previsto per le varie task di test poichè sono framework e tecnologie nuove a tutto il team. Visto i buoni risulati ottenuti nello sprint precedente, si è deciso di continuare a promuovere i momenti di condivisione e confronto quando una task viene ultimata, permettendo a tutti di dare feedback e proporre migliorie. Per concludere, si è deciso di risolvere il problema riguardo l'organizzazione degli SCRUM meeting, evidenziato nella sezione "Sprint retrospective" dello sprint precedente, identificando un orario comune per tutti i giorni della settimana ed evitando dunque che si crei confusione a causa di orari che variano di giorno in giorno.

**Test cases:** https://docs.google.com/spreadsheets/d/16P3GkUq4Zd1a4wzjPU3BfaicUGjCffyFQGyFHjDZzBw/edit?usp=sharing

**Sprint review:** Come da Sprint Planning il team è riuscito a produrre e a deployare una prima versione del servizio in linea con le specifiche espresse nel Product Backlog ad inizio progetto. La versione sviluppata si comporta come da previsioni nella sua interezza e necessita esclusivamente di miglioramenti grafici per abbellirne l'aspetto, eliminare imperfezioni e migliorare anche la responsiveness rispetto i dispositivi mobili.

**Product backlog refinement:** In linea con quanto emerso nello Sprint Planning dello Sprint #2, è stato deciso di rimuovere la user stories, proposta al termine dello Sprint #1, dedicata all'assegnamento del vincitore di un'asta poichè già implicitamente gestita dal sistema. Durante lo Sprint #2, il team ha deciso anche di modificare l'importanza dell'user stories numero 7 "Utente vede pagina dettaglio asta". Infatti, inizialmente la priorità che era stata assegnata era molto bassa (la seconda più bassa del Product Backlog), tuttavia durante lo sviluppo ci siamo resi conto di come questa user stories fosse fondamentale per sviluppare in maniera più efficiente alcune delle user stories previste durante lo sprint. Per questo motivo, la sua priorità è stata incrementata da 13 a 11 e la priorità delle user stories coinvolte nell'aumento di importanza di "Utente vede pagina dettaglio asta" è stata diminuita di uno.

**Sprint retrospective:** Riteniamo che lo sprint appena concluso sia stato gestito in maniera efficiente, 
permettendoci di terminare lo sprint con tutte le funzionalità previste sviluppate. E' stato molto utile svolgere gli SCRUM meeting giornalieri, dato che ci ha permesso di organizzare il lavoro giorno per giorno e di confrontarci regolarmente con gli altri per ottenre feedback, consigli e aiuti. Tuttavia per il prossimo sprint riteniamo necessario riuscire ad organizzare meglio gli incontri, dato che qualche volta è capitato che i meeting venissero posticipati a causa di ritardi o impegni imprevisti. Nel prossimo sprint è necessario gestire meglio anche il tempo a disposizione. Infatti, il primo sprint è iniziato in ritardo rispetto al previsto a causa di una disorganizzazione iniziale, che ha comportato la perdita di 3 giorni di lavoro, costringendoci a lavorare in tempi più stretti rispetto a quelli previsti. Inoltre, dobbiamo imparare a seguire di più le priorità assegnate alle varie user stories duarnte il lavoro, poichè è capitato alcune volte di focalizzarci prima su task meno prioritarie di altre, andando ad alterare la programmazione che era stata ideata all'inzio dello sprint. Uno dei punti forti dello sprint è stata la collaborazione, che ci ha permesso di superare varie criticità che non sembravano risolvibili facilmente da un singolo, e per tale motivo riteniamo che sia un aspetto fondamentale da mantenere anche in futuro. Per concludere, abbiamo notato alcune criticità nel seguire la strategia di branching prevista, soprattutto all'inizio dello sprint, poichè è risultata essere qualche volta poco flessibile al lavoro in contemporanea su due user stories diverse. Per tale motivo, nel prossimo spint prevediamo di essere più sincronizzati nel lavoro, evitando situazioni in cui una funzionalità con minor priorità sia sviluppata in grande anticipo rispetto ad una più prioritaria.

# 5. Sezione finale
**Diagramma infrastrutturale del deploy finale:**

![172189993-1ef2b49d-297f-4849-b723-e41019cb3b86](https://user-images.githubusercontent.com/38316088/172317861-886a866b-1ffb-4438-b464-67667dbe085c.png)

Come da immagine, durante lo svolgimento del progetto si è deciso di seguire l'infrastruttura proposta ad inizio corso. Per la parte di **Web Front-end** si è utilizzato per la maggiore il framework Bootsrap. Il **Web Service** è stato sviluppato con Node.js e per la parte di **persistent layer** è stato utilizzato MongoDB. Come da richiesta, la fase implementativa è stata portata a termine seguendo la **metodologia Agile SCRUM**.

**CI/CD:**

Testing --> Jest

Continuous Integration --> GitHub Actions

Continuous Deployment --> Heroku

**Stack tecnologico utilizzato:**

Database: 
* MongoDB

Sviluppo API:
* Node.js
* Express
* Multer
* Mongoose
* Bcrypt

Documentazione:
* OpenAPI 3.0

Frontend:
* Bootstrap
* Toastr

**Conclusioni:** Nel complesso siamo soddisfatti dello sviluppo del progetto e del risultato finale ottenuto. Il team, nonostante qualche problema organizzativo iniziale e di sintonia, è riuscito a lavorare bene e a produrre un prima release in linea con quelle che erano le aspettative iniziali, soprattutto grazie ad un quotidiano e costante confronto che più volte ha permesso di superare le criticità emerse durante i due sprint. Visto che già in passato abbiamo avuto la possibilità di lavorare assieme, possiamo dire che l'introduzione della metodologia agile ha sicuramente migliorato la qualità del lavoro svolto, fornendoci un schedule di lavoro decisamente più strutturata rispetto al passato che ci ha permesso di organizzare meglio il lavoro giornaliero da svolgere.

Nonostante i background e le capacità differenti di ognuno di noi, tutti noi riteniamo che il progetto è stato utile anche a farci conoscere e approfondire le diverse tecnologie e metodologie adoperate durante lo sviluppo del servizio. Infatti, l'intera esperienza del lavoro di gruppo è stata molto formativa, permettendoci: di apprendere al meglio quello che è il mondo Git e di integrarlo ad uno sviluppo agile; di imparare ad implementare delle API seguendo lo standard REST; e di approfondire lo sviluppo Front-end mediante l'utilizzo di vari Framework come Bootstrap o Toastr.

Ovviamente, dato i tempi molto stretti e il fatto che tutto il team si appresti a laurearsi, durante le quattro settimane di lavoro non è stato possibile dedicare tutto il tempo al progetto. Per tale motivo, sono diverse le migliorie che si potrebbero apportare alla versione 1.0.0 dell'applicazione. Pertanto, per un ipotetico Sprint #3 prevediamo di migliorare la UI, ripulendola e prestando anche più attenzione alla responsiveness con i dispositivi mobili, di spostare su un servizio cloud esterno le foto dei prodotti caricati sulla piattaforma e di realizzare feature aggiuntive da aggiungere al sistema, come ad esempio il filtro testuale o la possibilità di gestire il proprio profilo utente. 

# 6. Note aggiuntive

**Versioning API:** Dato che la prima release dell'applicazione è coincisa solamente con la fine del secondo sprint, è stato deciso di considerare tutte le API come v1, nonostante le varie modifiche apportate durante le quattro settimane di lavoro. Dato che ora è disponibile la versione 1.0.0 del servizio, in un ipotetico nuovo sprint in caso di modifiche le API assumerebbero la versione numero 2.