## CiArpeConnect 2.2.6 Beta  Ricezione, waterfall, decoder digitali e traduzione offline per ricevitori SDRplay (Windows 10/11, 64 bit). Novità: menu dei decoder più compatti, frequenza vera nei decoder, CW/USB senza perdere la stazione, profili «Solo ...» nell'analisi FSK; prezzo 47 €.  **Scarica tutti i file qui sotto (Assets) nella stessa cartella e avvia `CiArpeConnect_2.2.6_Beta_Setup.exe`.** Pagina del prodotto e istruzioni: https://ciarpe2.github.io/CiArpeConnect-SDRconnect/ Video di presentazione (in inglese): https://youtu.be/So6AyEoxjWQ · CiArpeConnect e CiArpeSDS in una pagina: https://www.criservizi.it/ciarpe/  - Prova gratuita 14 giorni con tutte le funzioni. - Licenza completa 47 € con PayPal: pulsante **ATTIVA** nel programma, codice inviato per email, nessuna scadenza. - Windows può mostrare "Editore sconosciuto": *Ulteriori informazioni* → *Esegui comunque*.  ### Novità della 2.2.6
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

### Novità della 2.2.1 - **Installazione più leggera**: circa 0,9 GB invece di 4,4 GB (2 file invece di 4). - **Modelli voce e traduzione su richiesta** (circa 4,2 GB): alla prima apertura di TRADUZIONE LIVE o della traduzione nei decoder il programma propone di scaricarli da GitHub (CiArpe) e li verifica file per file. Tutto il resto funziona anche senza. - Chi **aggiorna dalla 2.2.0** conserva i modelli già installati e non scarica niente; la licenza resta valida. - **Finestra principale completa in inglese.** - Colonna sinistra con barra di scorrimento sugli schermi bassi; più spazio alla radio sugli schermi stretti.  ### Novità della 2.2.0 - **Sezione VHF / UHF**: ADS-B 1090 MHz con mappa, AIS 162 MHz, ACARS VHF, VDL Mode 2, RDS delle radio FM   (con attenuazione automatica), DAB+ banda III, sensori 433/868 MHz (RTL_433). - Ascolto FM larga (WFM) e stretta (NFM) senza distorsione. - **RTL-SDR** (RTL2832U, RTL-SDR Blog V3/V4): sperimentale, serve il driver WinUSB installato con Zadig. - Sperimentali in VHF/UHF: voce digitale DMR/D-STAR/YSF/P25/NXDN (DSD-FME), DSC canale 70, radiofari 406 MHz,   radiosonde, APRS, POCSAG/FLEX, Meteor-M LRPT (SatDump). - Un decoder VHF/UHF occupa il ricevitore: la radio principale si ferma e riprende con STOP o CHIUDI.  ### Decoder confermati in ricezione reale HF: CW, RTTY, SITOR-B/NAVTEX, METEOFAX, SSTV, FT4/FT8, HFDL, STANAG 4285, ALE 2G, DSC, DRM, JS8, PSK31, WSPR. VHF/UHF: ADS-B, AIS, ACARS VHF, VDL Mode 2, RDS, DAB+, RTL_433. Sperimentali: PSK63, Olivia, MFSK16/32, ARQ-E/E3 e quelli VHF/UHF elencati sopra.  Codici SHA-256: file `SHA256SUMS.txt` tra gli Assets. Componenti di terze parti e licenze: pulsante INFO del programma e cartella `notices`; sorgenti dei componenti GPL/LGPL nella cartella `corresponding-source` dell'installazione.  ---  ## English  Receiver, waterfall, digital decoders and offline translation for SDRplay radios (Windows 10/11, 64-bit). New: more compact decoder menus, real frequency in the decoders, CW/USB without losing the station, "Only ..." profiles in FSK analysis; price 47 EUR.  **Download all the files below (Assets) into the same folder and run `CiArpeConnect_2.2.6_Beta_Setup.exe`.** Product page: https://ciarpe2.github.io/CiArpeConnect-SDRconnect/ · Video: https://youtu.be/So6AyEoxjWQ  - Free 14-day trial with all features. - Full licence 47 EUR (about US$ 51) via PayPal: **ACTIVATE** button in the program, code emailed to you, never expires. - Windows may show "Unknown publisher": *More info* → *Run anyway*.  ### What's new in 2.2.6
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