# 1. Sessione introduttiva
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
Organizzazione Repository: La repository sarà suddivisa in due macrocartelle, una dedicata al backend ("app") e una dedicata al frontend ("static"). La cartella static conterrà tutte quei file che saranno esposti dal servizio. Dunque, al suo interno andranno tutte le pagine html, javascript e altre risorse che possono essere visualizzate dagli utenti.

Strategia di branching: Per ogni nuova feature dell'app viene creato un nuovo branch dedicato allo sviluppo di quella feature. Ogni membro del team lavora su una determinata feature alla volta ed esegue i commit sul relativo branch. Quando la feature è completa e funzionante viene eseguito un merge col branch master. In questa maniera ci si assicura che il branch master contenga sempre codice pulito e funzionante. Lavorare nel main è permesso esclusivamente per apportare fix minori o aggiustare dimenticanze.

Product backlog - Milestone #4: https://docs.google.com/document/d/1wrt5knhx5hRDm4dM0Xp2ufvpmP3uRh0VunGP3M8BljU/edit?usp=sharing

Produtc backlog - Spreadsheet: https://docs.google.com/spreadsheets/d/1xNRntMoB34Twm95Axo6KWOY7P-xy3rsSZvKf6YxWNHU/edit?usp=sharing

Definizione di DONE: Per noi, una task risulta completata quando il suo funzionamento rispecchia le aspettative definite nel product backlog e nei test cases ad essa riferita, senza comportamenti anomali.

# 3. Sezione Sprint #1