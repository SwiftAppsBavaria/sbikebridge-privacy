# Informativa sulla privacy di sBikeBridge

Ultimo aggiornamento: 2026-12-09

## In sintesi

sBikeBridge funziona sul tuo Mac. Non ci sono account, né connessione al cloud, né servizi di analisi, né pubblicità. Le tue uscite, i tuoi percorsi e le tue impostazioni restano sul tuo Mac. L’app si collega a Internet solo per tre cose: la visualizzazione della mappa con Mappe di Apple, il caricamento dei dati di elevazione e — solo se lo attivi — la ricerca di luoghi di Apple per i nomi dei percorsi. Con mappe offline tue e senza dati di elevazione da Internet, nulla lascia il tuo Mac. Tutto questo è descritto qui sotto.

## Quali dati elabora l’app

- **Uscite dal tuo ciclocomputer.** Quando il tuo dispositivo Garmin o Bryton compare come disco tramite USB e gli hai dato l’accesso una volta nella finestra di dialogo di apertura, l’app legge le registrazioni (percorso, tempi, quota, frequenza cardiaca, cadenza, potenza) e le copia nella tua libreria delle uscite.
- **File che importi** (FIT, GPX, TCX e altri) e **foto** che associ a un’uscita. L’app non accede a nessun file senza una tua selezione; macOS lo impone tramite l’App Sandbox.
- **Dati GPS per le foto.** Quando assegni a delle foto la posizione di un’uscita, l’app scrive posizione, quota e ora GPS in copie delle foto; negli originali, solo se lo scegli tu.
- **Ciò che inserisci in «Il mio profilo» e «Le mie bici»** (per esempio peso, anno di nascita, bici). Serve solo per l’analisi sul tuo Mac, come la potenza stimata.

## Cosa salva l’app sul tuo Mac

- **La libreria delle uscite** nella cartella che hai scelto per essa: le uscite, le loro note, parole chiave e allegati, le tue bici, i confronti e i percorsi noti riconosciuti. Finché la libreria è aperta, contiene inoltre un piccolo file di blocco con il nome del tuo computer, affinché due computer non scrivano contemporaneamente nella stessa libreria.
- **Impostazioni, backup delle impostazioni dei dispositivi e cache** nel contenitore protetto dell’app. Le cache (percorsi semplificati per il confronto e la ricerca) possono essere ricreate in qualsiasi momento.
- **Dati di elevazione**, se li carichi, nella cartella che hai scelto per essi.
- **Il permesso di macOS per riaprire la tua libreria, le tue mappe e i tuoi dispositivi al prossimo avvio.** Vengono salvati i percorsi delle cartelle, non i contenuti.

Tutto questo viene rimosso quando elimini l’app, il suo contenitore e la tua libreria.

## Connessioni a Internet

**Visualizzazione della mappa con Mappe di Apple.** Con Mappe di Apple come origine della mappa, l’app carica le tessere della mappa per la zona che stai guardando. Apple riceve la richiesta per quella zona, non la tua uscita nel suo insieme né alcuna informazione su quali percorsi fai. Se nelle impostazioni scegli **mappe offline** tue, nessuna mappa viene caricata da Internet.

**Dati di elevazione.** Per la correzione della quota e per le foto collocate accanto alla traccia, l’app può usare un modello di elevazione. Carica le parti mancanti dai «Terrain Tiles», liberamente utilizzabili, su Amazon Web Services. Viene trasmesso solo il nome di una tessera — un quadrato di 1° × 1°, circa 100 × 100 km —, non i luoghi delle tue uscite o delle tue foto. I dati vengono caricati solo se hai scelto una cartella per il modello di elevazione, e in tal caso
- quando assegni dati GPS alle foto e nella correzione della quota di un’uscita, ogni volta dopo avertelo chiesto,
- in «Impostazioni» › «Mappa», premendo un pulsante,
- senza chiedertelo solo se hai attivato la correzione della quota durante l’importazione e, insieme a essa, «Carica automaticamente le tessere mancanti».

Da quel momento il modello di elevazione funziona senza Internet.

**Suggerimenti di nomi per i percorsi.** In «Impostazioni» › «Generali» scegli da dove provengono i nomi dei tuoi percorsi noti: solo a mano, dalle mappe offline (entrambi senza Internet) oppure dalle mappe offline e, al di fuori di esse, dalla ricerca di luoghi di Apple. Solo con la terza scelta l’app invia ad Apple **singoli punti** di un percorso senza nome — il punto di inversione e, se necessario, partenza, arrivo e punto più alto — e riceve in cambio nomi di luoghi. Tracce, tempi e altri dati non vengono trasmessi; ogni suggerimento viene applicato solo dopo la tua conferma. Se le mappe offline sono scelte come origine della mappa, l’app non interpella mai Apple.

A Mappe di Apple e alla ricerca di luoghi si applica l’informativa sulla privacy di Apple; secondo Apple, tali richieste non sono associate al tuo ID Apple (Apple ID). Ai dati di elevazione si applica l’informativa sulla privacy di Amazon Web Services. Come per qualsiasi connessione a Internet, il servizio interessato vede l’indirizzo IP della tua connessione.

## Autorizzazioni

- **File e cartelle che selezioni**: libreria, importazioni, foto, mappe, dati di elevazione e il tuo ciclocomputer come disco. L’app non ha accesso ad altri file.
- **Accesso alla rete (in uscita)**: solo per le connessioni descritte sopra. L’app non contatta altri indirizzi e non segnala nulla.

## Nessuna condivisione, nessuna analisi

Non ci sono pubblicità, servizi di analisi, rapporti sugli arresti anomali inviati a terzi né account. L’app non condivide le tue uscite con nessuno; solo quando esporti tu stesso viene creato un file di cui disponi tu.

## Contatti

Andreas Heiligtag · support@swiftappsbavaria.com
