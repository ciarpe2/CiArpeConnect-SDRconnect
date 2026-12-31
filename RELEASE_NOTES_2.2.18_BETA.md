## CiArpeConnect 2.2.18 Beta  Ricezione, waterfall, decoder digitali e traduzione offline per ricevitori SDRplay (Windows 10/11, 64 bit). Con la **TV digitale come un decoder** (DVB-T, sperimentale). Novità: **fax meteo automatico corretto**, cascata nuova, STOP SCANSIONE e doppio clic sui segnali; prezzo invariato 47 €.  **Scarica tutti i file qui sotto (Assets) nella stessa cartella e avvia `CiArpeConnect_2.2.18_Beta_Setup.exe`.** Pagina del prodotto e istruzioni: https://ciarpe2.github.io/CiArpeConnect-SDRconnect/ Video di presentazione (in inglese): https://youtu.be/So6AyEoxjWQ · CiArpeConnect e CiArpeSDS in una pagina: https://www.criservizi.it/ciarpe/  - Prova gratuita 14 giorni con tutte le funzioni. - Licenza completa 47 € con PayPal: pulsante **ATTIVA** nel programma, codice inviato per email, nessuna scadenza. - Windows può mostrare "Editore sconosciuto": *Ulteriori informazioni* → *Esegui comunque*.  Video sulla TV: https://youtu.be/3vl1ULt03xg

### 📡 Cerchiamo conferme dal vivo
Ricevi **POCSAG/FLEX, radiosonde (RS41, DFM, M10, M20), DSC VHF canale 70 (156,525 MHz NFM), APRS (144,800 MHz NFM), voce digitale (DMR, D-STAR, YSF), radiofari di prova a 406 MHz o Meteor LRPT**? Mandaci una schermata del decoder con frequenza e modo, ricevitore, antenna e zona indicativa, **anche se il decoder non legge nulla**: ciarpeservizio@gmail.com. Copri il testo dei messaggi privati (POCSAG).
### Novità della 2.2.18
- **Fax meteo**: il riconoscimento automatico, che nella 2.2.17 non partiva per un componente mancante, funziona di nuovo. Se non fosse disponibile la finestra lo dice.
- **Cascata nuova**: blu, azzurro e bianco, con il fondo scuro uniforme. In IMPOSTAZIONI > Aspetto della cascata scegli fra cinque scale di colore; cambiano anche lo spettro e le tracce dell'analizzatore. Se l'avevi regolata a mano, le tue regolazioni restano: per il fondo nuovo premi «Torna all'aspetto di partenza».
- **STOP SCANSIONE** in alto mentre una scansione è in corso, e **doppio clic** su un segnale, nello spettro o nella cascata, per sintonizzarlo e portarlo al centro.
- **FT8/FT4**: nominativo e paese sono della stazione che trasmette, non di quella chiamata; RR73 non è più preso per un locatore.
- **AUTO PULIZIA** mantiene la pulizia della voce quando il segnale cala per qualche secondo. Vale solo per l'ascolto: decoder e registrazioni non cambiano. Con fruscio forte le voci molto deboli possono uscire più basse.
- **AGGIORNA DB**: se una fonte non risponde restano i suoi dati precedenti e le altre si aggiornano (DB PARZIALE).
- **Registrazioni**: si chiudono con un avviso se il disco è pieno o la radio si ferma. Se l'uscita audio sparisce il programma prova a riaprirla e lo segnala.
- **Altre correzioni**: un piccolo ritocco di frequenza non cancella più fax e SSTV; le memorie richiamano anche il filtro; W. BLANKER, WSPR, elenco DAB+, giorni di trasmissione AOKI ed EiBi; Esc ferma davvero ADS-B, AIS, DAB+ e TV.
- **Frequenze scritte a mano**: da 1000 in su, senza unità, sono kHz anche con i decimali (7100.5 = 7.100.500 Hz). Per i MHz aggiungi m: 1296.2m.
- **In inglese**: tradotte le scritte rimaste nelle finestre HFDL, WEFAX, FT8/FT4 e RTTY. L'analizzatore di segnali ne ha ancora diverse in italiano.
- **RSP1B in diretto (sempre SPERIMENTALE)**: un utente ha ricevuto dal vivo anche HFDL, RTTY, FT8 e FT4. La RSP1A non è ancora confermata; la TV non le usa.
- La **TV digitale** (DVB-T, sperimentale) e la trascrizione aerei sperimentale restano come nella 2.2.17. Prezzo invariato, 47 €; le licenze già attive restano valide.
- Difetti noti: tolta una possibile causa di chiusura improvvisa del programma, ma non sappiamo se sia quella segnalata con la RSP1B; se succede anche a te, mandaci `%LOCALAPPDATA%\CiArpeConnect\logs\program_crashes.log` a ciarpeservizio@gmail.com. Resta aperta una segnalazione di distorsione negli acuti del DAB+.
- Le novità di questa versione sono provate sul PC, con registrazioni e un ricevitore simulato, non ancora con un ricevitore vero.
### Novità della 2.2.17
- **DAB+**: aggancia anche con il ricevitore un po' fuori sintonia o con echi forti, e la finestra dice cosa manca (segnale debole, sintonia, blocco).
- **Controllo della prova e della licenza**: corretta una possibile caduta del programma.
- **Diario delle cadute**: se il programma si chiude da solo, un piccolo file sul tuo PC annota il punto (`%LOCALAPPDATA%\CiArpeConnect\logs\program_crashes.log`). Non viene inviato; può contenere il nome utente di Windows.
- **AIS**: uscita dei dati NMEA 0183 via TCP verso altri programmi, spenta finché non la attivi.
- **SDRconnect su un altro PC**: indirizzo e porta si scrivono in Audio Engine.
- **In inglese**: tradotte le scritte rimaste nelle finestre ACARS, VDL2, DSC, 406, DAB+ e TV.
- **RSP1B in diretto (sempre SPERIMENTALE)**: un utente ha ricevuto dal vivo anche il DAB+ e l'ACARS digitale (VDL2). La RSP1A non è ancora confermata; la TV non le usa.
- La **TV digitale** (DVB-T, sperimentale) e la trascrizione aerei sperimentale restano come nella 2.2.16, a parte le traduzioni. Prezzo invariato, 47 €; le licenze già attive restano valide.
- Difetto noto: su un PC con RSP1B il programma si è chiuso da solo una volta mentre lavorava un decoder. Non conosciamo ancora la causa: se succede anche a te, mandaci il diario delle cadute a ciarpeservizio@gmail.com.
- Le novità di questa versione sono provate sul PC, con registrazioni e un ricevitore simulato, non ancora con un ricevitore vero.
### Novità della 2.2.16
- **Pannello principale più chiaro**: mentre lavora un decoder VHF/UHF (ACARS, VDL2, DSC, 406, ADS-B, AIS, DAB+, TV) mostra la frequenza del decoder e a quale frequenza e modo torna la radio con STOP.
- **Sensori 433 MHz**: lo zoom della cascata funziona di nuovo.
- **NAVTEX**: non compare più l'indicazione di una stazione che non c'entra.
- **ACARS e VDL2**: via i quadratini nei messaggi delle stazioni di terra.
- **In inglese**: tradotte le finestre ADS-B e AIS e le scritte rimaste in NAVTEX. Resta qualche scritta in italiano nella finestra ACARS e in una voce dell'antenna.
- **RSP1B in diretto (sempre SPERIMENTALE)**: un utente conferma dal vivo radio FM, 40 metri in LSB, NAVTEX, ADS-B, ACARS e AIS. La RSP1A non è ancora confermata; la TV non le usa.
- La **TV digitale** (DVB-T, sperimentale) e la trascrizione aerei sperimentale restano come nella 2.2.15. Prezzo invariato, 47 €; le licenze già attive restano valide.
- Le novità di questa versione sono provate sul PC, non ancora con un ricevitore vero.
### Novità della 2.2.15
- **Corretta una chiusura del programma** che capitava se il disco o Windows rispondevano in ritardo durante il controllo della prova o della licenza. Poteva succedere anche con la licenza attiva: se usi la 2.2.14, aggiorna.
- Se il programma si blocca, un piccolo registro sul tuo PC annota quando e per quanto (solo orari, durate e nomi di funzioni interne). Non viene inviato.
- **Frequenza diretta**: i tasti MHz e kHz funzionano anche con il tastierino aperto e l'unità in uso si illumina.
- **RSP1A e RSP1B collegate direttamente, senza SDRconnect – SPERIMENTALE.** Un utente con una RSP1B ha confermato dal vivo radio FM, 40 metri in LSB, NAVTEX e ADS-B. Il resto è provato solo con un ricevitore simulato e la RSP1A non è ancora confermata. La TV non le usa.
- L'ingresso diretto ora si chiama «SDRplay diretto (RSPdx, RSP1A/1B)»; con una sola antenna i tasti A/B/C sono grigi. Con gli altri modelli SDRplay il programma spiega come usare SDRconnect, compreso il server WebSocket.
- **In inglese**: tradotti il messaggio della prova, la finestra di attivazione, l'analizzatore e gli elenchi delle frequenze. Resta qualche scritta in italiano.
- La **TV digitale** (DVB-T, sperimentale) e la trascrizione aerei sperimentale restano come nella 2.2.14. Prezzo invariato, 47 €; le licenze già attive restano valide.
- Difetto noto: nella finestra dei sensori 433 MHz lo zoom della cascata non risponde.
### Novità della 2.2.14
- **Riconosce anche segnali deboli**: SSTV, SITOR, RTTY (anche fuori sintonia), meteofax, STANAG 4285 e MIL-STD-188-110A. Riconoscere non vuol dire decodificare: con un segnale debole il testo o l'immagine possono uscire incompleti o non uscire, e la finestra lo dice.
- **Scheda dei segnali FSK sconosciuti**: mostra le misure (velocità, shift, durata) e dice se li hai già incontrati. L'elenco resta sul tuo PC.
- **T-600 della marina russa** riconosciuto per nome: è sempre cifrato, quindi non esce testo.
- **Frequenze**: elenchi della stagione giusta, scelti da soli; stazioni numeriche, guardie costiere, VOLMET e fax con il modo giusto (USB invece di AM); AM e DRM non più scambiati.
- **HFDL e DSC**: la frequenza scelta va subito al ricevitore e la manopola non si sposta più da sola.
- **Meteofax e SITOR**: centratura corretta quando sintonizzi sul centro del segnale. **RTTY**: il tasto Utility 75/850 si applica sempre.
- L'analizzatore ascolta un audio suo, senza il guadagno veloce; un segnale FSK viene scambiato meno facilmente per un meteofax.
- **ARQ-E e ARQ-E3** non sono più nei menu, perché quasi nessuno li trasmette: se l'analizzatore ne trova uno, il decoder si apre ancora.
- La **TV digitale** (DVB-T, sperimentale) e la trascrizione aerei sperimentale restano come nella 2.2.13. Prezzo invariato, 47 €; le licenze già attive restano valide.
- Limiti: queste novità sono provate sul PC, non ancora confermate dal vivo; i segnali deboli solo su registrazioni con disturbo simulato.
### Novità della 2.2.13
- **TV digitale: gli MP4 si sentono** anche con il lettore di Windows (prima restavano muti) e si creano anche da registrazioni disturbate. I filmati MP4 già creati con la 2.2.12 non si correggono da soli: in genere si sentono con altri lettori, per esempio VLC.
- **Trascrizione aerei – SPERIMENTALE, di nuovo disponibile**: nel riquadro sopra la mappa dei voli. È spenta: premi Attiva per scaricare il modello (137 MB). Capisce **solo l'inglese e può sbagliare** parole, numeri e sigle. Conosce più compagnie, anche nordamericane, ma su traffico americano vero non è ancora stata provata. Il modello non è nostro: è SkyControl di srinath-exe, su base NVIDIA, licenza CC BY 4.0 (crediti nel punto 13 di INFO).
- **Traduzione dei bollettini del mare** più corretta; le **tabelle meteo in codice** (vento, forza, onde) vengono spiegate anche con la lingua su AUTO.
- **Telescrivente**: casella accanto alla traduzione, il testo esce una lettera alla volta; spenta all'inizio. Il testo resta sempre sull'ultima riga.
- **Sintonia dal display**: rotella del mouse su una cifra, oppure doppio clic e scrivi la frequenza. Data e ora in alto a sinistra.
- La correzione automatica della frequenza non sposta più la manopola se stai già ascoltando un altro segnale.
- **Guardiano** (IMPOSTAZIONI): se lo accendi scrive sul tuo PC un diario dei problemi di ricezione; non cambia nulla e non invia nulla. Spento all'inizio.
- Limiti: l'audio degli MP4 è stato ascoltato nel lettore di Windows; i bollettini del mare sono provati dal vivo in RTTY, dall'inglese all'italiano, con la lingua scelta a mano. Tabelle in codice, telescrivente, sintonia dal display e guardiano sono provati sul PC, non ancora a lungo dal vivo.
### Novità della 2.2.12
- **TV digitale come un decoder** (DVB-T, sperimentale): resta come nella 2.2.11.
- **La radio parte da sola** all'apertura del programma (si toglie in AUDIO ENGINE). **Nuova grafica**; tasto **RADIO DAB** sotto le bandierine.
- **Scansione banda**: AVVIA MEMORIE cerca su tutte le tue memorie VHF/UHF; SALTA SENZA VOCE passa oltre se nessuno parla.
- **VICINO A TE**: passaggi di ISS e Meteor-M, segnali HF ricevuti nella tua zona, nomi di torri e aeroporti sulla banda aerea, avvisi per aerei in emergenza ed elicotteri vicini.
- **Importa lista**: memorie da CSV, CHIRP, RadioReference, SDR# e altre.
- **RF GAIN separato** per HF e VHF/UHF, avviso **SATURO**, squelch che non chiude più le stazioni che trasmettono di continuo.
- Corretta la radio che si spegneva passando da VHF a UHF con guadagno basso. Preferenze salvate anche in una copia di riserva.
- **In anteprima**: il programma riconosce e legge in anteprima STANAG 4285 (velocità trovata da sola), MIL-STD-188-110A e SITOR-A / AMTOR ARQ. Provati con registrazioni e segnali simulati, **non ancora dal vivo**. Il testo si legge solo se è in chiaro: quasi tutto il traffico militare è cifrato, e il programma lo dice.
- **Licenza d'uso** mostrata durante l'installazione: uso personale, non professionale né commerciale. Chi ha già comprato mantiene le condizioni di allora. Prezzo invariato, 47 €.
- Limiti: avvio automatico e cambio VHF-UHF provati con un RSPdx vero; scansione memorie, RF GAIN separato, squelch, SATURO, VICINO A TE e nuova grafica provati con test automatici.
### Novità della 2.2.11
- **Radio FM senza distorsione**, con **nome della stazione, tipo di programma e testo RDS sul display**. I filtri FM e DAB dell'RSPdx si tolgono da soli quando ascolti quelle bande.
- **Decoder VHF/UHF**: AVVIA in un secondo decoder ferma il primo e nessun decoder resta acceso di nascosto; stesso volume in cuffia con la finestra RDS aperta.
- **Alla riapertura** la radio ritrova anche filtro, zoom della cascata e riduzione del rumore.
- POCSAG, radiosonde, DSC canale 70 e voce digitale leggono segnali più deboli e sopportano meglio il canale accanto occupato: **provato solo con segnali simulati, non dal vivo**.
- **Corretto l'avvio di PSK31/63, Olivia, MFSK** e degli altri modi ricevuti con fldigi, che su Windows con la virgola decimale (italiano, tedesco, francese…) si fermava con «could not convert string to float».
- **Traduzione nei decoder di testo**: parte subito, anche parola per parola; le parole con caratteri mancanti [?] restano come ricevute.
- **CW** con stazioni deboli: il tono non salta più sul rumore nelle pause e compaiono meno lettere false. **Riconoscimento dei segnali**: più ARQ-E e CW riconosciuti, meno falsi fax e falsi CW. Menu Profilo della finestra RTTY/FSK più corto.
- Limiti: la qualità della radio FM è misurata su segnali di prova e su una registrazione vera; la decodifica PSK31/Olivia/MFSK dopo la correzione non è ancora stata vista dal vivo; traduzione, CW e riconoscimento sono provati con registrazioni e test automatici. L'analisi FSK riconosce e legge in anteprima, non è un decoder.
- La 2.2.10 non è stata pubblicata: le sue novità sono comprese qui.
### Novità della 2.2.9
- **Traduzione della voce anche in inglese**: in TRADUZIONE LIVE, «Traduci in» Italiano o Inglese, dalle 16 lingue della finestra (provata con vere registrazioni in spagnolo; giapponese, coreano e cinese sono le più deboli).
- **Manopola corretta da sola** per le stazioni digitali in elenco (RTTY, fax, NAVTEX…): centri il segnale a occhio e il programma porta la frequenza al valore giusto; si spegne e si annulla dal menu delle impostazioni.
- **Cascata più fluida e spettro più alto**; **nomi delle emittenti in onda** (elenco EiBi) sullo spettro: il nome compare passando con il mouse.
- **Ctrl+Z / Ctrl+Y** per tornare alla frequenza precedente o successiva; **tasti banda**: con il tasto destro salvi sul tasto la frequenza attuale; le **finestre ricordano** dimensione e posizione.
- Limiti: Ctrl+Z/Y, tasti banda e memoria delle finestre sono provati solo con test automatici; la traduzione in inglese non ancora su una stazione in onda. L'analisi FSK riconosce e legge in anteprima, non è un decoder.
### Novità della 2.2.8 – TV digitale come un decoder
- **Barra come un decoder**: a ogni cambio canale, e con OK, compaiono per 10 secondi numero e nome del canale, programma in onda con avanzamento, programma successivo e orologio (durata regolabile da 3 a 30 s con «Barra s»).
- **Guida dei programmi** (pulsante GUIDA): i programmi della giornata per ogni canale, letti dal segnale e salvati per i multiplex già visti.
- **Registrazione programmata dalla guida**: parte 1 minuto prima e si ferma 2 minuti dopo la fine, anche senza aprire la finestra TV, purché CiArpeConnect sia acceso.
- **Registrazioni in MP4** senza ricodifica.
- Al posto dello schermo nero compare il **motivo**: nessun segnale, segnale debole (con consigli su antenna e LNA), canale senza video.
- Nessun logo dei canali (il segnale non lo trasmette): la barra mostra numero e nome.
- Limiti: la TV resta sperimentale e serve un PC veloce. Le registrazioni programmate funzionano solo con CiArpeConnect acceso e il PC non in sospensione, un solo ricevitore e nessuna registrazione sovrapposta. Non ancora provati dal vivo: l'avviso con un segnale davvero debole, la guida sul Mux B DVB-T2 e una registrazione lunga.
### Novità della 2.2.7
- **TV digitale più fluida, come un televisore**: le immagini escono a ritmo fisso (50 al secondo per i programmi normali) e il video segue l'audio, così labbra e voce restano insieme. I canali HEVC (Mux B) si vedono se in Windows c'è l'estensione Microsoft «HEVC Video Extensions». Sotto il video una riga mostra immagini al secondo, pause e immagini saltate.
- **RSPdx**: il filtro onde medie/FM viene confermato 2 secondi dopo l'avvio, così non si sentono più radio commerciali «fantasma» fuori dalla loro banda.
- La finestra **«Aerei e decoder»** si apre sempre piccola, mai a schermo intero.
- **Fax meteo**: per una stazione fax in USB il pannello scrive «manopola giusta per fax USB» invece di uno scarto in kHz che sembrava un errore.
- Limiti: la TV resta **sperimentale** e serve un PC veloce (provata dal vivo il 21/12); quando un canale non si vede di solito è la ricezione; a schermo intero il monitor passa per un momento a 50 Hz e poi torna com'era. Il filtro onde medie ha avuto una sola verifica dal vivo; la finestra piccola è provata con test automatici. 
### Novità della 2.2.6
- Finestre dei decoder più strette e menu **DECODER HF** più compatto (4 colonne); tolti dai menu i modi non più in onda (PACTOR-I, JT9, Throb, THOR, DominoEX).
- L'intestazione dei decoder mostra la **frequenza vera** del ricevitore e la segue mentre il decoder lavora.
- **CW**: passando da USB a CW (e ritorno) con i tasti di modo la sintonia si sposta di 700 Hz, così la stazione sentita in USB resta nel filtro CW da 500 Hz.
- **JS8**: JS8Call parte ridotto a icona e non chiede più le impostazioni (provato sulla copia di sviluppo, non ancora dal vivo nel programma installato). WSPR-2 e JS8 validati dal vivo il 17/12.
- Finestra principale: tolta la riga REC/STOP sotto l'orologio (REC resta sul tastierino), tasto CABLE sotto le bandierine.
- **Analisi FSK**: profili «Solo ...» per restare su un sistema (DSC e selcall CCIR 493, packet AX.25, F06) e avviso di trasmettitore a riposo; i sistemi non più in onda (ARQ-M2/M4, ARQ-N, ARQ6, SWED-ARQ, POL-ARQ, SI-FEC) non vengono più proposti nella ricerca automatica. L'analisi FSK **riconosce e legge in anteprima: non è un decoder**. Lo stato «non più in onda» viene da sigidwiki, non verificato da noi.
- **Prezzo**: licenza completa **47 €** (prima 39). Le licenze già attive restano valide.
### Novità della 2.2.5
- **TV digitale DVB-T2 - SPERIMENTALE, in prova**: per ora solo la configurazione del **Rai Mux B (UHF 40)**; le altre trasmissioni DVB-T2 vengono indicate come non supportate, con il motivo.
  - Serve un **PC molto veloce**: sul PC di sviluppo (4 thread) circa 3 trame su 4 vengono saltate e immagine e audio vanno a scatti (la finestra TV lo segnala). Non è ancora stato provato su un PC più potente.
  - Video **HEVC** tramite il decoder di Windows: serve l'estensione Microsoft **«HEVC Video Extensions»**; senza, si sente solo l'audio, con un avviso. CiArpeConnect non contiene un decoder HEVC.
  - Prove dal vivo DVB-T2 solo brevi. Il DVB-T resta come nella 2.2.4 (PC recente con 4 core o più, buon segnale).
- Numeri di canale doppi gestiti come in un televisore (i doppioni da 850 in su); la TV conta anche i buchi di campioni della radio.
- **Analisi FSK**: l'analizzatore indica la **codifica riconosciuta** dai parametri misurati e ne mostra un'anteprima (per esempio ITA2/ASCII sincroni, ARQ-E3, ARQ-M2/M4, SITOR-A, POL-ARQ, SI-FEC, ARQ-N). È un riconoscimento con anteprima, **non un nuovo decoder**, e **non è validato**: provato solo su registrazioni pubbliche e segnali sintetici, mai dal vivo.
- Catalogo delle frequenze aggiornato. Modelli voce e traduzione invariati (release models-20261204).
### Novità della 2.2.4
- **TV digitale DVB-T - SPERIMENTALE**: lista dei canali a numeri come un televisore, telecomando, schermo intero, registrazione. Si apre dal logo TV accanto alle bandierine della lingua o dalla sezione VHF/UHF.
  - Solo DVB-T: il **DVB-T2 non è incluso** (per esempio Rai Mux B).
  - Il video **HEVC/UHD non è riprodotto**: di quei canali si sente solo l'audio.
  - Serve un **PC recente (4 core o più)** e un **buon segnale** (MER sopra 20 dB): su PC a 2 core o con segnale debole immagine e audio si interrompono.
- **Frontale in stile SDS200** con manopola di sintonia (nuovo aspetto predefinito; quello classico resta in Impostazioni > Interfaccia).
- **Filtri audio più ripidi** in USB, LSB, AM e CW con RSPdx diretto.
- Il controllo automatico del volume in cuffia non tiene più bassi i segnali continui; l'MP3 registra quello che si sente.
- Il decoder **CW** lascia una portante fissa e passa alla stazione che trasmette in Morse.
- **Analisi FSK**: prova le varianti note (come per Pinneberg), si ferma dopo un tempo massimo con un rapporto finale e, se il segnale sembra cifrato, apre RTTY con l'avviso rosso «CIFRATO». Avviso rosso «PROBABILMENTE CIFRATO» anche in STANAG, SITOR-B, ARQ-E e PACTOR.
- Bandierine italiano/inglese accanto al meteo; la finestra «Aerei e decoder» si apre solo a richiesta e si chiude con il suo decoder.
- Inoltre: luogo del trasmettitore nelle informazioni del segnale, lingua della traduzione dei decoder a scelta, avviso per FT4/FT8 in LSB, pannelli che non saltano più, cursore più visibile sulla cascata, invito ADSBItalia nella finestra ADS-B, segnali non decodificabili indicati come tali.
- Non ancora provati dal vivo sul programma installato: la TV (provata su registrazione), i nuovi filtri, il volume automatico, il nuovo aggancio CW e gli avvisi «cifrato».
- Modelli voce e traduzione invariati (release models-20261204).
### Novità della 2.2.3
- **Analisi del segnale più prudente**: non scambia più per RTTY, CW o fax i segnali che ci somigliano (HNG-FEC, SELCAL, voce, MIL-STD-110A, SSTV, FSK a più canali).
- Quando la struttura di un segnale si vede ma la prova non è ancora completa, il programma scrive **«Probabile: X»** invece di confermarlo; da questa indicazione si aprono solo il decoder CW e quello fax.
- Il segnale di prova RTTY del DWD (RYRY) non è più scambiato per HNG-FEC e, se non è troppo debole, compare come «Probabile: RTTY».
- Fax riconosciuto meglio nel rumore.
- Limiti noti: un RTTY debole (circa 8-11 dB) viene indicato come «Probabile» solo in parte dei casi; il riconoscimento di fax e NAVTEX è stato provato su registrazioni, non ancora su segnali in onda dal vivo.
- Modelli voce e traduzione invariati (release models-20261204).
### Novità della 2.2.2
- **AGC di ascolto per le cuffie** (menu «AGC ascolto (cuffie)»): parole e segnali arrivano in cuffia a un livello più regolare, senza il fruscio che sale nelle pause; decoder e registrazioni ricevono l'audio come prima.
- **Nuovo aspetto «Grafite e Ambra»** (come CiArpeSDS) con waterfall color ambra; la colonna con orologio, MP3, modo/AGC, pulizia e sintonia ora sta accanto allo S-meter.
- **Traduzioni dei decoder più affidabili** (termini dei bollettini, direzioni del vento, lingua scelta a mano) e finestre dei decoder in inglese.
- **RTTY**: il riconoscimento automatico trova meglio i segnali deboli o con evanescenza e scarta più falsi riconoscimenti.
- Registro dei tempi di avvio (`startup_timing.log`) per capire dove l'avvio rallenta.
- I modelli voce e traduzione restano quelli della release models-20261204: chi li ha già non scarica niente.

### Novità della 2.2.1 - **Installazione più leggera**: circa 0,9 GB invece di 4,4 GB (2 file invece di 4). - **Modelli voce e traduzione su richiesta** (circa 4,2 GB): alla prima apertura di TRADUZIONE LIVE o della traduzione nei decoder il programma propone di scaricarli da GitHub (CiArpe) e li verifica file per file. Tutto il resto funziona anche senza. - Chi **aggiorna dalla 2.2.0** conserva i modelli già installati e non scarica niente; la licenza resta valida. - **Finestra principale completa in inglese.** - Colonna sinistra con barra di scorrimento sugli schermi bassi; più spazio alla radio sugli schermi stretti.  ### Novità della 2.2.0 - **Sezione VHF / UHF**: ADS-B 1090 MHz con mappa, AIS 162 MHz, ACARS VHF, VDL Mode 2, RDS delle radio FM   (con attenuazione automatica), DAB+ banda III, sensori 433/868 MHz (RTL_433). - Ascolto FM larga (WFM) e stretta (NFM) senza distorsione. - **RTL-SDR** (RTL2832U, RTL-SDR Blog V3/V4): sperimentale, serve il driver WinUSB installato con Zadig. - Sperimentali in VHF/UHF: voce digitale DMR/D-STAR/YSF/P25/NXDN (DSD-FME), DSC canale 70, radiofari 406 MHz,   radiosonde, APRS, POCSAG/FLEX, Meteor-M LRPT (SatDump). - Un decoder VHF/UHF occupa il ricevitore: la radio principale si ferma e riprende con STOP o CHIUDI.  ### Decoder confermati in ricezione reale HF: CW, RTTY, SITOR-B/NAVTEX, METEOFAX, SSTV, FT4/FT8, HFDL, STANAG 4285, ALE 2G, DSC, DRM, JS8, PSK31, WSPR. VHF/UHF: ADS-B, AIS, ACARS VHF, VDL Mode 2, RDS, DAB+, RTL_433. Sperimentali: PSK63, Olivia, MFSK16/32, ARQ-E/E3 e quelli VHF/UHF elencati sopra.  Codici SHA-256: file `SHA256SUMS.txt` tra gli Assets. Componenti di terze parti e licenze: pulsante INFO del programma e cartella `notices`; sorgenti dei componenti GPL/LGPL nella cartella `corresponding-source` dell'installazione.  ---  ## English  Receiver, waterfall, digital decoders and offline translation for SDRplay radios (Windows 10/11, 64-bit). With **digital TV like a set-top box** (DVB-T, experimental). New: **better DAB+ lock**, AIS data output to other programs, SDRconnect on another PC; price unchanged, 47 EUR.  **Download all the files below (Assets) into the same folder and run `CiArpeConnect_2.2.18_Beta_Setup.exe`.** Product page: https://ciarpe2.github.io/CiArpeConnect-SDRconnect/ · Video: https://youtu.be/So6AyEoxjWQ  - Free 14-day trial with all features. - Full licence 47 EUR (about US$ 51) via PayPal: **ACTIVATE** button in the program, code emailed to you, never expires. - Windows may show "Unknown publisher": *More info* → *Run anyway*.  TV video: https://youtu.be/3dH3xe8g_jk

### 📡 Live reports wanted
Do you receive **POCSAG/FLEX, radiosondes (RS41, DFM, M10, M20), DSC VHF channel 70 (156.525 MHz NFM), APRS (144.800 MHz NFM), digital voice (DMR, D-STAR, YSF), 406 MHz test beacons or Meteor LRPT**? Please send us a screenshot of the decoder with frequency and mode, receiver, antenna and rough area, **even if the decoder reads nothing**: ciarpeservizio@gmail.com. Please hide the text of private messages (POCSAG).
### What's new in 2.2.18
- **Weather fax**: automatic recognition, which did not start in 2.2.17 because a component was missing, works again. If it were not available, the window says so.
- **New waterfall**: blue, light blue and white, with an even dark background. In SETTINGS > Waterfall look you can choose among five colour scales; the spectrum and the analyzer traces follow. If you had adjusted it by hand, your adjustments stay: for the new background press "Back to the starting look".
- **STOP SCAN** at the top while a scan is running, and **double click** on a signal, in the spectrum or in the waterfall, to tune it and centre it.
- **FT8/FT4**: call and country are those of the transmitting station, not of the called one; RR73 is no longer taken for a locator.
- **AUTO CLEAN** keeps the voice clean when the signal drops for a few seconds. It only affects listening: decoders and recordings do not change. Under strong hiss very weak voices may come out quieter.
- **UPDATE DB**: if a source does not answer, its previous data stay and the others are updated (DB PARTIAL).
- **Recordings**: they close with a notice if the disk is full or the radio stops. If the audio output disappears, the program tries to open it again and says so.
- **Other fixes**: a small frequency touch-up no longer clears fax and SSTV pictures; memories recall their filter too; W. BLANKER, WSPR, DAB+ list, AOKI and EiBi broadcast days; Esc really stops ADS-B, AIS, DAB+ and TV.
- **Frequencies typed by hand**: from 1000 up, without a unit, they are kHz even with decimals (7100.5 = 7,100,500 Hz). For MHz add m: 1296.2m.
- **In English**: the remaining texts in the HFDL, WEFAX, FT8/FT4 and RTTY windows are now translated. The signal analyzer still has several in Italian.
- **RSP1B used directly (still EXPERIMENTAL)**: one user has also received HFDL, RTTY, FT8 and FT4 on the air. The RSP1A is not confirmed yet; TV does not use them.
- **Digital TV** (DVB-T, experimental) and the experimental aircraft transcription are unchanged from 2.2.17. Price unchanged, 47 EUR; active licences stay valid.
- Known problems: a possible cause of the program closing by itself has been removed, but we don't know if it is the one reported with an RSP1B; if it happens to you, please send `%LOCALAPPDATA%\CiArpeConnect\logs\program_crashes.log` to ciarpeservizio@gmail.com. A report of distortion in the DAB+ treble is still open.
- The changes in this version were tested on a PC, with recordings and a simulated receiver, not yet with a real one.
### What's new in 2.2.17
- **DAB+**: it now locks with a slightly mistuned receiver or strong echoes too, and the window says what is missing (weak signal, tuning, block).
- **Trial and licence check**: a possible crash of the program is fixed.
- **Crash log**: if the program closes by itself, a small file on your PC records where (`%LOCALAPPDATA%\CiArpeConnect\logs\program_crashes.log`). It is not sent anywhere; it may contain your Windows user name.
- **AIS**: NMEA 0183 data output over TCP to other programs, off until you turn it on.
- **SDRconnect on another PC**: address and port can be set in Audio Engine.
- **In English**: the remaining texts in the ACARS, VDL2, DSC, 406, DAB+ and TV windows are now translated.
- **RSP1B used directly (still EXPERIMENTAL)**: one user has also received DAB+ and digital ACARS (VDL2) on the air. The RSP1A is not confirmed yet; TV does not use them.
- **Digital TV** (DVB-T, experimental) and the experimental aircraft transcription are unchanged from 2.2.16, apart from the translations. Price unchanged, 47 EUR; active licences stay valid.
- Known problem: on one PC with an RSP1B the program closed by itself once while a decoder was running. We don't know the cause yet: if it happens to you, please send the crash log to ciarpeservizio@gmail.com.
- The changes in this version were tested on a PC, with recordings and a simulated receiver, not yet with a real one.
### What's new in 2.2.16
- **Clearer main panel**: while a VHF/UHF decoder is running (ACARS, VDL2, DSC, 406, ADS-B, AIS, DAB+, TV) it shows the decoder frequency, and the frequency and mode the radio returns to at STOP.
- **433 MHz sensors**: the waterfall zoom works again.
- **NAVTEX**: an unrelated station is no longer suggested.
- **ACARS and VDL2**: no more little squares in the ground station messages.
- **In English**: the ADS-B and AIS windows and the remaining NAVTEX texts are now translated. A few labels are still in Italian in the ACARS window and in one antenna entry.
- **RSP1B used directly (still EXPERIMENTAL)**: one user confirms on the air broadcast FM, 40 metres in LSB, NAVTEX, ADS-B, ACARS and AIS. The RSP1A is not confirmed yet; TV does not use them.
- **Digital TV** (DVB-T, experimental) and the experimental aircraft transcription are unchanged from 2.2.15. Price unchanged, 47 EUR; active licences stay valid.
- The changes in this version were tested on a PC, not yet with a real receiver.
### What's new in 2.2.15
- **Fixed: the program could close by itself** when the disk or Windows answered late during the check of the trial or of the licence. It could happen with an active licence too: if you use 2.2.14, please update.
- If the program freezes, a small log on your PC notes when and for how long (only times, durations and names of internal functions). It is not sent anywhere.
- **Direct frequency**: the MHz and kHz buttons also work with the keypad open, and the unit in use lights up.
- **RSP1A and RSP1B connected directly, without SDRconnect – EXPERIMENTAL.** One user with an RSP1B confirmed broadcast FM, 40 metres in LSB, NAVTEX and ADS-B on the air. The rest was tested with a simulated receiver only, and the RSP1A is not confirmed yet. TV does not use them.
- The direct input is now called "SDRplay diretto (RSPdx, RSP1A/1B)"; with a single antenna input the A/B/C buttons are greyed out. With other SDRplay models the program explains how to use SDRconnect, including its WebSocket server.
- **In English**: the trial message, the activation window, the analyzer and the frequency lists are now translated. A few labels are still in Italian.
- **Digital TV** (DVB-T, experimental) and the experimental aircraft transcription are unchanged from 2.2.14. Price unchanged, 47 EUR; active licences stay valid.
- Known problem: in the 433 MHz sensor window the waterfall zoom does not respond.
### What's new in 2.2.14
- **Weak signals are recognised too**: SSTV, SITOR, RTTY (off tune as well), weather fax, STANAG 4285 and MIL-STD-188-110A. Recognising is not decoding: with a weak signal the text or the picture may be incomplete or missing, and the window says so.
- **Card for unknown FSK signals**: it shows the measurements (speed, shift, duration) and says if you met them before. The list stays on your PC.
- **Russian Navy T-600** recognised by name: it is always encrypted, so there is no text.
- **Frequencies**: lists of the right season, chosen automatically; numbers stations, coast guards, VOLMET and fax with the right mode (USB instead of AM); AM and DRM no longer swapped.
- **HFDL and DSC**: the frequency you choose goes to the receiver at once and the dial no longer moves by itself.
- **Weather fax and SITOR**: correct centring when you tune to the centre of the signal. **RTTY**: the Utility 75/850 button always applies.
- The analyzer listens to its own audio, without fast gain; an FSK signal is less easily mistaken for a weather fax.
- **ARQ-E and ARQ-E3** are no longer in the menus, because hardly anyone transmits them: if the analyzer finds one, the decoder still opens.
- **Digital TV** (DVB-T, experimental) and the experimental aircraft transcription are unchanged from 2.2.13. Price unchanged, 47 EUR; active licences stay valid.
- Limits: these changes were tested on the PC and are not yet confirmed on the air; weak signals only on recordings with simulated interference.
### What's new in 2.2.13
- **Digital TV: MP4 recordings now have sound** in the Windows player too (they were silent) and are created from disturbed recordings as well. MP4 files already made with 2.2.12 are not repaired: they usually play with sound in other players such as VLC.
- **Aircraft transcription – EXPERIMENTAL, available again**: in the box above the flight map. It is off: activate it there to download the model (137 MB). It understands **English only and can get words, numbers and callsigns wrong**. It knows more airlines, North American ones included, but it has not been tried on real American traffic yet. The model is not ours: it is SkyControl by srinath-exe, based on NVIDIA, licence CC BY 4.0 (credits in INFO, section 13).
- **Better translation of marine bulletins**; **coded weather tables** (wind, force, waves) are explained even with the language on AUTO.
- **Teleprinter**: box next to the translation, the text comes out one letter at a time; off at first. The text always stays on the last line.
- **Tuning on the display**: mouse wheel on a digit, or double click and type the frequency. Date and time at the top left.
- The automatic frequency correction no longer moves the dial while you are already listening to another signal.
- **Guardian** (SETTINGS): when you switch it on, it writes on your PC a diary of reception problems; it changes nothing and sends nothing. Off at first.
- Limits: the MP4 sound was checked in the Windows player; marine bulletins were tested live on RTTY, English to Italian, with the language chosen by hand. Coded tables, teleprinter, tuning on the display and guardian were tested on the PC, not yet for long on the air.
### What's new in 2.2.12
- **Digital TV as a decoder** (DVB-T, experimental): unchanged from 2.2.11.
- **The radio starts by itself** when the program opens (switch it off in AUDIO ENGINE). **New look**; **DAB RADIO** button below the flags.
- **Band scan** can search all your VHF/UHF memories and move on when nobody speaks.
- **NEAR YOU**: ISS and Meteor-M passes, HF signals received in your area, names of towers and airports on the air band, alerts for aircraft in emergency and helicopters nearby.
- **List import**: memories from CSV, CHIRP, RadioReference, SDR# and others.
- **Separate RF GAIN** for HF and VHF/UHF, **OVERLOAD** warning, squelch that no longer closes stations transmitting all the time.
- Fixed the radio that stopped when going from VHF to UHF with low gain. Settings are also saved in a spare copy.
- **Preview**: the program recognises and reads in preview STANAG 4285 (automatic speed), MIL-STD-188-110A and SITOR-A / AMTOR ARQ. Tested with recordings and simulated signals, **not yet on the air**. Text is readable only when it is in the clear: almost all military traffic is encrypted, and the program says so.
- **Licence agreement** shown during setup: personal use only, not professional or commercial. Existing customers keep the terms of their purchase. Price unchanged, 47 EUR.
- Limits: automatic start and the VHF-UHF change were tested with a real RSPdx; memory scan, separate RF GAIN, squelch, OVERLOAD, NEAR YOU and the new look with automatic tests.
### What's new in 2.2.11
- **Broadcast FM without distortion**, with **station name, programme type and RDS text on the display**. The RSPdx FM and DAB notches are removed automatically while you listen to those bands.
- **VHF/UHF decoders**: START in a second decoder stops the first and no decoder stays on out of sight; same headphone volume with the RDS window open.
- **When you reopen the program** the radio also recovers filter, waterfall zoom and noise reduction.
- POCSAG, radiosondes, DSC channel 70 and digital voice read weaker signals and cope better with a busy neighbour channel: **tested with simulated signals only, not on the air**.
- **Fixed the start of PSK31/63, Olivia, MFSK** and the other modes received with fldigi, which stopped with "could not convert string to float" on Windows with a decimal comma (Italian, German, French…).
- **Translation in the text decoders** starts at once, word by word if needed; words with missing characters [?] stay as received.
- **CW** with weak stations: the tone no longer jumps to the noise in the pauses and fewer false letters appear. **Signal recognition**: more ARQ-E and CW recognised, fewer false fax and false CW. Shorter Profile menu in the RTTY/FSK window.
- Limits: FM quality was measured on test signals and one real recording; PSK31/Olivia/MFSK decoding after the fix has not been seen live yet; translation, CW and recognition were tested with recordings and automatic tests. FSK analysis recognises and previews, it is not a decoder.
- 2.2.10 was not published: its changes are included here.
### What's new in 2.2.9
- **Voice translation into English** too: in LIVE TRANSLATION, "Translate into" Italian or English, from the 16 languages of the window (tried with real Spanish recordings; Japanese, Korean and Chinese are the weakest).
- **Automatic dial correction** for listed digital stations (RTTY, fax, NAVTEX…): centre the signal by eye and the program moves the frequency to the right value; switch it off or undo it from the settings menu.
- **Smoother waterfall and taller spectrum**; **names of stations on air** (EiBi list) on the spectrum: the name appears when you hover with the mouse.
- **Ctrl+Z / Ctrl+Y** go back to the previous or next frequency; **band buttons**: right-click to save the current frequency on the button; **windows remember** their size and position.
- Limits: Ctrl+Z/Y, band buttons and window memory are covered by automatic tests only; English translation not yet tried on a live station. FSK analysis recognises and previews, it is not a decoder.
### What's new in 2.2.8 – digital TV like a set-top box
- **Set-top-box style bar**: on every channel change, and with OK, the channel number and name, the programme on air with its progress, the next programme and a clock appear for 10 seconds (3 to 30 s with "Bar s").
- **Programme guide** (GUIDE button): the day's programmes for every channel, read from the signal and kept for multiplexes already received.
- **Scheduled recording from the guide**: it starts 1 minute early and stops 2 minutes after the end, even without opening the TV window, as long as CiArpeConnect is running.
- **MP4 recordings** without re-encoding.
- Instead of a black screen the **reason** is shown: no signal, weak signal (with antenna and LNA advice), channel without video.
- No channel logos (they are not in the signal): the bar shows number and name.
- Limits: TV is still experimental and needs a fast PC. Scheduled recordings work only while CiArpeConnect runs and the PC is awake, one tuner, no overlapping recordings. Not yet tried live: the warning with a really weak signal, the guide on Mux B DVB-T2 and a long recording.
### What's new in 2.2.7
- **Smoother digital TV, like a television set**: pictures are shown at a steady rate (50 per second for normal programmes) and the video follows the audio, so lips and voice stay together. HEVC channels (Mux B) show a picture when the Microsoft "HEVC Video Extensions" are installed in Windows. A line under the video shows pictures per second, pauses and skipped pictures.
- **RSPdx**: the medium-wave/FM filter is confirmed 2 seconds after start, so no more "ghost" broadcast stations outside their band.
- The **"Aircraft and decoders"** window always opens small, never full screen.
- **Weather fax**: for a fax station received in USB the panel says "dial right for USB fax" instead of a kHz offset that looked like an error.
- Limits: TV is still **experimental** and needs a fast PC (tried live on 21/12); a channel that does not show is usually a reception issue; in full screen the monitor briefly switches to 50 Hz and then back. The MW filter fix had one live check; the small window is covered by automatic tests. 
### What's new in 2.2.6
- Narrower decoder windows and a more compact **HF DECODER** menu (4 columns); modes no longer on the air removed from the menus (PACTOR-I, JT9, Throb, THOR, DominoEX).
- The decoder header shows the receiver's **real frequency** and follows it while the decoder runs.
- **CW**: switching USB to CW (and back) with the mode keys moves the dial by 700 Hz, so the station heard in USB stays inside the 500 Hz CW filter.
- **JS8**: JS8Call starts minimised and no longer asks for its settings (tested on the development copy, not yet live in the installed program). WSPR-2 and JS8 validated live on 17/12.
- Main window: the REC/STOP line under the clock is gone (REC stays on the keypad), the CABLE key sits under the flags.
- **FSK analysis**: "Only ..." profiles to stay on one system (DSC and CCIR 493 selcall, AX.25 packet, F06) and an idle-transmitter notice; systems no longer on the air (ARQ-M2/M4, ARQ-N, ARQ6, SWED-ARQ, POL-ARQ, SI-FEC) are no longer offered by the automatic search. FSK analysis **recognises and previews: it is not a decoder**. The "no longer on the air" status comes from sigidwiki, not verified by us.
- **Price**: full licence **47 EUR** (was 39), about US$ 51. Licences already active stay valid.
### What's new in 2.2.5
- **Digital TV DVB-T2 - EXPERIMENTAL, on trial**: for now only the **Rai Mux B configuration (UHF 40)**; other DVB-T2 transmissions are reported as not supported, with the reason.
  - It needs a **very fast PC**: on the development PC (4 threads) about 3 frames out of 4 are skipped and picture and sound stutter (the TV window says so). Not yet tried on a faster PC.
  - **HEVC** video through the Windows decoder: it needs Microsoft **"HEVC Video Extensions"**; without it you get sound only, with a warning. CiArpeConnect contains no HEVC decoder.
  - Live DVB-T2 tests were short only. DVB-T is as in 2.2.4 (recent PC with 4+ cores, good signal).
- Duplicate channel numbers handled like a TV set (duplicates from 850 up); the TV also counts sample gaps from the radio.
- **FSK analysis**: the analyser shows the **coding recognised** from the measured parameters with a preview (e.g. synchronous ITA2/ASCII, ARQ-E3, ARQ-M2/M4, SITOR-A, POL-ARQ, SI-FEC, ARQ-N). This is recognition with a preview, **not new decoders**, and it is **not validated**: tested only on public recordings and synthetic signals, never live.
- Frequency catalogue updated. Voice and translation models unchanged (release models-20261204).
### What's new in 2.2.4
- **Digital TV DVB-T - EXPERIMENTAL**: channel list by number like a TV set, remote control, full screen, recording. It opens from the TV logo beside the language flags or from the VHF/UHF section.
  - DVB-T only: **DVB-T2 is not included** (e.g. Rai Mux B).
  - **HEVC/UHD video is not played**: those channels give sound only.
  - It needs a **recent PC (4+ cores)** and a **good signal** (MER above 20 dB): on 2-core PCs or with a weak signal, picture and sound break up.
- **SDS200-style front panel** with a tuning knob (new default look; the classic one stays in Settings > Interface).
- **Sharper audio filters** for USB, LSB, AM and CW with the direct RSPdx.
- The headphone automatic volume control no longer keeps continuous signals too low; the MP3 records what you hear.
- The **CW** decoder leaves a steady carrier for the station keying Morse.
- **FSK analysis**: tries the known variants (as for Pinneberg), stops after a time limit with a final report and, when the signal looks encrypted, opens RTTY with a red "ENCRYPTED" banner. Red "PROBABLY ENCRYPTED" banner also in STANAG, SITOR-B, ARQ-E and PACTOR.
- Italian/English flags beside the weather; the "Aircraft and decoders" window opens only on request and closes with its decoder.
- Plus: transmitter site in the signal information, decoder translation language of your choice, FT4/FT8 hint in LSB, panels that no longer jump, a more visible cursor on the waterfall, ADSBItalia invitation in the ADS-B window, undecodable signals reported as such.
- Not yet tested live on the installed program: the TV (tested on a recording), the new filters, the automatic volume, the new CW lock and the "encrypted" banners.
- Voice and translation models unchanged (release models-20261204).
### What's new in 2.2.3
- **More careful signal analysis**: look-alike signals (HNG-FEC, SELCAL, voice, MIL-STD-110A, SSTV, multi-channel FSK) are no longer mistaken for RTTY, CW or fax.
- When a signal's structure is seen but not yet proven, the program shows **"Probable: X"** instead of confirming it; only the CW and fax decoders can be opened from that indication.
- The DWD RTTY test pattern (RYRY) is no longer taken for HNG-FEC and, unless it is too weak, shows as "Probable: RTTY".
- Better fax recognition in noise.
- Known limits: weak RTTY (about 8-11 dB) is shown as "Probable" only part of the time; fax and NAVTEX recognition was tested on recordings, not yet on live off-air signals.
- Voice and translation models unchanged (release models-20261204).
### What's new in 2.2.2
- **Listening AGC for the headphones** (menu "Listening AGC (headphones)"): speech and signals reach the headphones at a steadier level, without the noise rising in the pauses; decoders and recordings get the same audio as before.
- **New "Graphite and Amber" look** (as in CiArpeSDS) with an amber waterfall; the column with clock, MP3, mode/AGC, cleaning and tuning now sits next to the S-meter.
- **More reliable decoder translations** (bulletin terms, wind directions, hand-picked language) and decoder windows in English.
- **RTTY**: automatic recognition finds weak or fading signals better and rejects more false recognitions.
- Startup times written to a log (`startup_timing.log`) to show where startup slows down.
- Voice and translation models are unchanged (release models-20261204): if you already have them, nothing is downloaded.

### What's new in 2.2.1 - **Lighter installer**: about 0.9 GB instead of 4.4 GB (2 files instead of 4). - **Voice and translation models on demand** (about 4.2 GB): the first time you open LIVE TRANSLATION or decoder translation, the program offers to download them from GitHub (CiArpe) and verifies every file. Everything else works without them. - **Upgrading from 2.2.0** keeps the models already installed, nothing to download; your licence stays valid. - **Main window fully in English.** - Left column scrolls on short screens; more room for the radio on narrow screens.  ### What's new in 2.2.0 - **VHF / UHF section**: ADS-B 1090 MHz with map, AIS 162 MHz, ACARS VHF, VDL Mode 2, FM RDS (with automatic   attenuation), DAB+ band III, 433/868 MHz sensors (RTL_433). - Clean wide FM (WFM) and narrow FM (NFM) listening. - **RTL-SDR** (RTL2832U, RTL-SDR Blog V3/V4): experimental, needs the WinUSB driver installed with Zadig. - Experimental on VHF/UHF: DMR/D-STAR/YSF/P25/NXDN digital voice (DSD-FME), DSC channel 70, 406 MHz beacons,   radiosondes, APRS, POCSAG/FLEX, Meteor-M LRPT (SatDump). - A VHF/UHF decoder takes over the receiver: the main radio pauses and resumes with STOP or CLOSE.  ### Decoders confirmed on real signals HF: CW, RTTY, SITOR-B/NAVTEX, WEFAX, SSTV, FT4/FT8, HFDL, STANAG 4285, ALE 2G, DSC, DRM, JS8, PSK31, WSPR. VHF/UHF: ADS-B, AIS, ACARS VHF, VDL Mode 2, RDS, DAB+, RTL_433. Experimental: PSK63, Olivia, MFSK16/32, ARQ-E/E3 and the VHF/UHF ones listed above.  SHA-256 codes: `SHA256SUMS.txt` in the Assets. Third-party components and licences: INFO button and the `notices` folder; GPL/LGPL source code in the `corresponding-source` folder of the installation.  

