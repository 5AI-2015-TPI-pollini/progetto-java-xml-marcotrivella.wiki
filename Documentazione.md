# ## 1. Scopo:
Ricavare dal servizio di Geocoding di Google le informazioni relative ad un luogo (latitudine, longitudine) e il meteo del luogo stesso tramite un servizio di providing OpenWeatherMap.

##2. Architettura e Design:
Il software è sviluppato in Java e diviso in una parte grafica, rappresentante l'output per l'utente finale, e il codice sorgente diviso in classi e metodi.

## 3. Documentazione Tecnica:
Nel software sono presenti varie classi ognuna con un obiettivo ben preciso:
* La classe ProxyAuthentication connette il programma al proxy della rete in modo tale da garantirne l'accesso.
* La classe Connessione fornisce un collegamento tra il programma e il sito web di Geocoding di Google. L'utente passerà a questa classe il luogo da cercare mentre questa ritornerà come valore il documento XML ottenuto dal sito di Geocoding con tutti i risultati trovati (Più luoghi hanno lo stesso nome) e verrà salvato su un documento XML locale.
* Tramite la classe XPath si possono ottenere le informazioni richieste dall'utente dal documento XML locale sfruttando il fatto che esso è ordinato gerarchicamente.

## 4. Documentazione Utente
Nella prima schermata l'utente dovrà inserire il nome e la password per accedere alle rete tramite proxy. Nella successiva schermata è richiesto l'inserimento della località da cui si desidera ottenere informazioni. Nella schermata finale vengono riprodotti i risultati della ricerca dove l'utente sceglierà il risultato desiderato.

## 5. Documentazione Marketing
Scarica questo progetto!