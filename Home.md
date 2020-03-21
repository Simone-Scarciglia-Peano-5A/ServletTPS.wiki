# SERVLET
## _Cosa sono le Servlet?_
La _**Servlet**_ è un particolare programma, scritto in **Java**, avente lo scopo di **estendere** le funzionalità del server web. Quando il server web riceve una richiesta che fa riferimento a una Servlet, **invoca** l’esecuzione di un metodo particolare della Servlet stessa con lo scopo di _**soddisfare la richiesta**_. 

In generale, il **risultato** dell’esecuzione di una Servlet **è** una _**pagina web**_, costruita dinamicamente, che viene restituita al browser. Le Servlet consentono di trattare i dati acquisiti tramite i form _HTML_ e possono essere utilizzate per **accedere** ai **database** **condivisi** che si **trovano sul server**.

## _Come funziona la Servlet?_
La _**Servlet**_ funziona in questa maniera:
* Un **client** invia una richiesta (_request_) per una Servlet ad un web application server;
* Se si tratta della prima richiesta, il server _istanzia_ e carica la Servlet in questione avviando un **thread** che gestisca la comunicazione con la stessa Servlet. Nel caso, invece, in cui la Servlet sia già stata caricata in precedenza allora verrà creato un ulteriore _thread_ che sarà associato al nuovo client;
* Il server invia alla Servlet la richiesta che gli è arrivata dal client;
* La Servlet **costruisce** ed **imposta** la risposta (_response_) e la **inoltra** al server;
* Infine il server invia la risposta al client.
