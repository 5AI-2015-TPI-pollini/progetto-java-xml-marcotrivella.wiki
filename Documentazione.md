## Requisiti tecnici
* NetBeans 8.0.2
* Linguaggio: Java
* Interfaccia: Java-swing
* Funzioni esterne: Geocoding e OpenWeather
* API: XPath, parser

## Istruzioni 
Aprire il progetto tramite NetBeans ed eseguirlo. Nella prima schermata è richiesto, se necessario, l'inserimento del proxy di rete altrimenti utilizzare l'apposita voce e continuare senza l'inserimento. Nella schermata seguente verrà richiesto di inserire il nome, anche approssimato, del luogo di cui si richiedono le caratteristiche. Latitudine, longitudine, temperatura attuale, temperatura minima, temperatura massima e condizione del cielo sono le informazioni ricavabili dal programma. Una volta inserito il nome desiderato compariranno i luoghi con il relativo nominativo e l'utente dovrà scegliere il risultato desiderato cliccandoci sopra. A questo punto compariranno le relative informazioni legate al posto e, tramite il bottone indietro, si può tornare alla schermata di ricerca del posto.

# Strumenti e librerie utilizzati

## Geocoding
Geocoding è un sito fornito da Google che effettua un servizio di ricerca e descrizione di una città o paese. I dati ricavati sono nel formato tipico dell'xml e tramite l'uso della libreria XPath si possono ottenere le informazioni desiderate.

## OpenWeather
OpenWeather è un servizio di providing che provvede alla fornitura di un documento xml contenente i dati relativi al tempo atmosferico e alle temperature di un determinato posto. Tramite l'XPath si possono ottenere le informazioni desiderate.

## XPath
E' un'API o libreria di sistema che sfruttando l'organizzazione gerarchica del formato del documento xml permette tramite l'uso del carattere "/" lo spostamento tra i nodi dell'albero mentre tramite alcune funzioni come "text()" permette l'interpretazione dei dati contenuti nei tag.

## Parser
Un parser XML è una libreria di sistema che modifica il documento xml in modo da ottenere una struttura utilizzabile dall'XPath per la ricerca di informazioni.