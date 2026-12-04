## CiArpeConnect 2.2.1 Beta

Ricezione, waterfall, decoder digitali e traduzione offline per ricevitori SDRplay (Windows 10/11, 64 bit).
Novità: sezione **VHF / UHF** e supporto sperimentale alle chiavette **RTL-SDR**.

**Scarica tutti i file qui sotto (Assets) nella stessa cartella e avvia `CiArpeConnect_2.2.1_Beta_Setup.exe`.**
Pagina del prodotto e istruzioni: https://ciarpe2.github.io/CiArpeConnect-SDRconnect/
Video di presentazione (in inglese): https://youtu.be/YB4zjcv9KR4 · CiArpeConnect e CiArpeSDS in una pagina: https://www.criservizi.it/ciarpe/

- Prova gratuita 14 giorni con tutte le funzioni.
- Licenza completa 39 € con PayPal: pulsante **ATTIVA** nel programma, codice inviato per email, nessuna scadenza.
- Windows può mostrare "Editore sconosciuto": *Ulteriori informazioni* → *Esegui comunque*.

### Novità della 2.2.1
- **Installazione più leggera**: circa 0,9 GB invece di 4,4 GB (2 file invece di 4).
- **Modelli voce e traduzione su richiesta** (circa 4,2 GB): alla prima apertura di TRADUZIONE LIVE o della traduzione nei decoder il programma propone di scaricarli da GitHub (CiArpe) e li verifica file per file. Tutto il resto funziona anche senza.
- Chi **aggiorna dalla 2.2.0** conserva i modelli già installati e non scarica niente; la licenza resta valida.
- **Finestra principale completa in inglese.**
- Colonna sinistra con barra di scorrimento sugli schermi bassi; più spazio alla radio sugli schermi stretti.

### Novità della 2.2.0
- **Sezione VHF / UHF**: ADS-B 1090 MHz con mappa, AIS 162 MHz, ACARS VHF, VDL Mode 2, RDS delle radio FM
  (con attenuazione automatica), DAB+ banda III, sensori 433/868 MHz (RTL_433).
- Ascolto FM larga (WFM) e stretta (NFM) senza distorsione.
- **RTL-SDR** (RTL2832U, RTL-SDR Blog V3/V4): sperimentale, serve il driver WinUSB installato con Zadig.
- Sperimentali in VHF/UHF: voce digitale DMR/D-STAR/YSF/P25/NXDN (DSD-FME), DSC canale 70, radiofari 406 MHz,
  radiosonde, APRS, POCSAG/FLEX, Meteor-M LRPT (SatDump).
- Un decoder VHF/UHF occupa il ricevitore: la radio principale si ferma e riprende con STOP o CHIUDI.

### Decoder confermati in ricezione reale
HF: CW, RTTY, SITOR-B/NAVTEX, METEOFAX, SSTV, FT4/FT8, HFDL, STANAG 4285, ALE 2G, DSC, DRM, JS8, PSK31, WSPR.
VHF/UHF: ADS-B, AIS, ACARS VHF, VDL Mode 2, RDS, DAB+, RTL_433.
Sperimentali: PSK63, Olivia, MFSK16/32, ARQ-E/E3 e quelli VHF/UHF elencati sopra.

Codici SHA-256: file `SHA256SUMS.txt` tra gli Assets.
Componenti di terze parti e licenze: pulsante INFO del programma e cartella `notices`;
sorgenti dei componenti GPL/LGPL nella cartella `corresponding-source` dell'installazione.

---

## English

Receiver, waterfall, digital decoders and offline translation for SDRplay radios (Windows 10/11, 64-bit).
New: a **VHF / UHF** section and experimental **RTL-SDR** dongle support.

**Download all the files below (Assets) into the same folder and run `CiArpeConnect_2.2.1_Beta_Setup.exe`.**
Product page: https://ciarpe2.github.io/CiArpeConnect-SDRconnect/ · Video: https://youtu.be/YB4zjcv9KR4

- Free 14-day trial with all features.
- Full licence 39 EUR via PayPal: **ACTIVATE** button in the program, code emailed to you, never expires.
- Windows may show "Unknown publisher": *More info* → *Run anyway*.

### What's new in 2.2.1
- **Lighter installer**: about 0.9 GB instead of 4.4 GB (2 files instead of 4).
- **Voice and translation models on demand** (about 4.2 GB): the first time you open LIVE TRANSLATION or decoder translation, the program offers to download them from GitHub (CiArpe) and verifies every file. Everything else works without them.
- **Upgrading from 2.2.0** keeps the models already installed, nothing to download; your licence stays valid.
- **Main window fully in English.**
- Left column scrolls on short screens; more room for the radio on narrow screens.

### What's new in 2.2.0
- **VHF / UHF section**: ADS-B 1090 MHz with map, AIS 162 MHz, ACARS VHF, VDL Mode 2, FM RDS (with automatic
  attenuation), DAB+ band III, 433/868 MHz sensors (RTL_433).
- Clean wide FM (WFM) and narrow FM (NFM) listening.
- **RTL-SDR** (RTL2832U, RTL-SDR Blog V3/V4): experimental, needs the WinUSB driver installed with Zadig.
- Experimental on VHF/UHF: DMR/D-STAR/YSF/P25/NXDN digital voice (DSD-FME), DSC channel 70, 406 MHz beacons,
  radiosondes, APRS, POCSAG/FLEX, Meteor-M LRPT (SatDump).
- A VHF/UHF decoder takes over the receiver: the main radio pauses and resumes with STOP or CLOSE.

### Decoders confirmed on real signals
HF: CW, RTTY, SITOR-B/NAVTEX, WEFAX, SSTV, FT4/FT8, HFDL, STANAG 4285, ALE 2G, DSC, DRM, JS8, PSK31, WSPR.
VHF/UHF: ADS-B, AIS, ACARS VHF, VDL Mode 2, RDS, DAB+, RTL_433.
Experimental: PSK63, Olivia, MFSK16/32, ARQ-E/E3 and the VHF/UHF ones listed above.

SHA-256 codes: `SHA256SUMS.txt` in the Assets. Third-party components and licences: INFO button and the `notices`
folder; GPL/LGPL source code in the `corresponding-source` folder of the installation.

