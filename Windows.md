In questa sezione affrontiamo quella che è la configurazione del proprio sistema operativo Windows per lo sviluppo in PHP.

A [questo link](#) è disponibile un video in cui configuro un sistema Windows seguendo questa guida.

Gli strumenti che utilizzeremo sono **XAMPP** per fornire il server web, la base di dati e phpMyAdmin e **Visual Studio Code** come editor di codice sorgente per creare gli script.

## Installazione di Visual Studio Code

### Donwload dell'eseguibile e installazione
Partiamo con l'installazione di Visual Studio Code; per fare ciò ci rechiamo alla [pagina di download](https://code.visualstudio.com/) e premiamo la voce di scaricamento.

Una volta scaricato il file di installazione procediamo a installarlo e ad aprire Visual Studio Code mediante il collegamento che è stato creato nel menù Start.

### Configurazione
Una volta aperto VS Code procediamo a scegliere un tema tramite l'apposita finestra di prima configurazione (oppure tramite la rotella delle impostazioni in basso a sinistra).

Una volta fatto ciò premiamo sulla sinistra l'ultima voce del menù (corrispondente alle estensioni) e cerchiamo _Italian Language Pack_; lo installiamo e quando ci viene chiesto riavviamo VS Code tramite il collegamento posto nella notifica che comparirà al termine dell'installazione in basso a destra.

## Installazione di XAMPP

### Donwload dell'eseguibile e installazione
Ci rechiamo sulla [pagina di download](https://www.apachefriends.org/it/download.html) di XAMPP e selezioniamo il download per Windows con la versione più recente di PHP (è il download più in basso dei 3-4 che compaiono).

Una volta scaricato eseguiamo l'installer e installiamo il programma.

### Configurazione e uso
Una volta scaricato e installato XAMPP potremo avviarne il pannello di configurazione tramite il menù start. Questo conterrà varie voci fra cui il server e la base di dati; prima di programmare assicuriamoci che queste due voci siano contrassegnate come avviate.

Sempre sotto la voce _Server_ sarà presente una voce di configurazione contenente la cartella del server; procediamo a creare un collegamento alla stessa e lo collochiamo sul Desktop, o comunque, in una posizione comoda per essere trovata quando decidiamo di programmare.

Per programmare basterà dunque aprire con VS Code mediante il tasto destro del mouse il collegamento appena creato.

Per raggiungere il server locale ed eseguire gli script PHP ci possiamo recare su `http://localhost`.
Per raggiungere phpMyAdmin (gestore della base di dati) ci possiamo recare su `http://localhost/phpmyadmin`.

**Attenzione:** dobbiamo obbligatoriamente usare il protocollo **http** e non **https** perché non abbiamo configurato un certificato TLS sul server; inserire **https** prima di localhost ci porterà a una pagina del browser che ci segnala che non è stato possibile impostare una connessione sicura.

**Attenzione:** nel momento in cui volessimo salvare gli script PHP conviene o creare delle sottocartelle oppure spostare gli script in un'altra cartella.