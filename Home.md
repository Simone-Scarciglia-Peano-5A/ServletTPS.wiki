# SERVLET
## _Cosa sono le Servlet?_
La _**Servlet**_ è un particolare programma, scritto in **Java**, avente lo scopo di **estendere** le funzionalità del server web. Quando il server web riceve una richiesta che fa riferimento a una Servlet, **invoca** l’esecuzione di un metodo particolare della Servlet stessa con lo scopo di _**soddisfare la richiesta**_. 

In generale, il **risultato** dell’esecuzione di una Servlet **è** una _**pagina web**_, costruita dinamicamente, che viene restituita al browser. Le Servlet consentono di trattare i dati acquisiti tramite i form _HTML_ e possono essere utilizzate per **accedere** ai **database** **condivisi** che si **trovano sul server**.

## _Come funziona la Servlet?_
La _**Servlet**_ funziona in questa maniera:
1. Un _client_ **invia** una richiesta (_request_) per una Servlet ad un Web Application Server;
2. Se si tratta di una prima richiesta, allora il server _istanzia_ e **carica** la Servlet;
3. Si attiva un **thread** che gestisce la comunicazione tra il _client_ e la _Servlet_;
4. Il server **invia** alla Servlet la _richiesta_ che gli è arrivata dal _client_;
5. La Servlet costruisce e imposta la risposta (_response_) e la **inoltra** al _server_;
6. Il server **invia** la **risposta** al _client_.

## _HTTPServletRequest_
Un oggetto **HttpServletRequest** estende **ServletRequest**, viene passato da _service()_ e contiene la richiesta del client: permette di ottenere i parametri inviati dal client, il riferimento alla sessione utente e il flusso dei dati inviati dal client oltre che riconoscere l’utente autenticato.
I metodi più utilizzati su questi oggetti sono:
* **getRequestURI()**, che restituisce l’_URI_ richiesto;
* **getMethod()**, che fornisce il metodo _HTTP_ utilizzato per ri-inoltrare la richiesta;
* **getParameter(String)**, che consente di accedere per nome ai parametri contenuti nella query
string del client;
* **getInputStream()** e **getReader()**, che permettono di creare gli stream di input e la possibilità quindi di ricevere i dati della richiesta _HTTP_.

## _HTTPServletRequest_
Un oggetto **HttpServletResponse** estende **ServletResponse**, viene passato da _service()_ e contiene la risposta per il client: permette di inviare dati al client in formato HTML oppure come flusso binario, di inviare codici di errore e codici di controllo nell’intestazione della response HTTP per controllare il comportamento del browser.
I metodi per creare gli stream di output sono:
* **getOutputStream()**, che serve per l’invio di dati in forma binaria;
* **getWriter()**, che serve per l’invio attraverso il canale _System.out_.
