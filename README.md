# OpenVinyl — Releases

Player musicale tattile per Android ispirato ai vinili fisici: scaffale 3D interattivo, libreria locale ad alta qualità, streaming integrato, testi sincronizzati e statistiche personali offline.

> **Nota per gli aggiornamenti:** questo repository pubblico ospita esclusivamente il changelog ufficiale e i pacchetti APK firmati. Per installare o aggiornare manualmente, scarica l'APK dalla sezione [**Releases**](../../releases/latest).

---

## Changelog & Storico Versioni

## v5.0.8 — Menu Compatti, Da Ascoltare, Ricerca Playlist & DLNA Media3
- Menu azioni e long-press v5.0 compattati e uniformati con card 50/50 e icone univoche
- Nuova scheda Da ascoltare (quarantena per dischi e brani) con import da testo ALBUM:/BRANO:, preview e flusso Tieni/Scarta
- Nuova barra di ricerca live inline dentro le playlist (full-width sotto ai pulsanti azione)
- Trasmissione Wi-Fi DLNA integrata con Media3: notifica attiva con barra live, volume da tasti fisici del telefono, riproduzione continua in background e fix blocco buffering su scrub Denon

## v5.0.7 — Versioni Alternative, Esplora Generi, Aggiungi da Testo & Guida Rapida
- Nuova azione Cerca versioni alternative (live, tour, remastered, acustiche) con preview senza Autoplay e sostituzione in-place in Playlist e Coda
- Nuova azione Aggiungi da testo dentro le playlist esistenti con deduplica automatica
- Esplora 10 dischi essenziali per genere accessibile da Ricerca e dalla schermata di benvenuto
- Nuova Guida rapida a 5 schede con apertura automatica solo al primo avvio per nuovi utenti
- Fine-tuning classificazione generi (cantautorato italiano, Pop/R&B, Lo-Fi) preservando sempre i generi personalizzati

## v5.0.6 — Trasmissione Wi-Fi DLNA, Scanner QR Continuo, Coda Download & Fix Crash Testi
- Trasmissione audio Wi-Fi LAN nativa UPnP/DLNA per Denon AVR-X2600H (file locali lossless, bypass Opus -> M4A proxy, chunk anti-throttle, Range on-demand e permesso Android 17/18 ACCESS_LOCAL_NETWORK)
- Scanner QR continuo multi-parte con CameraX e ML Kit (permesso fotocamera solo contestuale)
- Coda download interattiva con drag & drop, rimozione singoli brani e accesso rapido da Home e pillola attiva
- Vinili trasparenti traslucidi, aure playlist guidate dai generi reali e Modalita modifica ordine/rimozione nelle playlist
- Selettore cache streaming (256 MB / 512 MB / 1 GB, default 512 MB), peso libreria locale in sola lettura, link GitHub, card benvenuto e tasto Condividi per brani e album
- Risolto crash P0 ArrayIndexOutOfBoundsException nei testi sincronizzati al rientro in foreground e back zero-flash al Player Espanso

## v5.0.5 — Nuove Aure Playlist, QR Code Multi-Parte & Morphing Player
- Nuove aure procedurali OKLCH per le playlist derivate dai colori e generi reali dei brani, con 5 forme distinte (inclusi Orizzonte, Eclissi e Doppia Scia)
- Nuova azione Rigenera aura nelle playlist sincronizzata tra Libreria, Dettaglio e Accesso Rapido
- Condivisione e importazione playlist tramite QR Code multi-parte OVP1 senza permesso fotocamera
- Animazione morphing geometrica a 120Hz Spinner <-> Play <-> Pausa sul pad del Player
- Timeout probe anti-403 ottimizzato a 2.5s per fail-fast pulito sui brani bloccati

## v5.0.4 — Resilienza Streaming YTM, Fix Concorrenza Playlist & Apertura Album
- Catena streaming YouTube Music multi-tier con profilo ANDROID_VR 1.61.48, propagazione esatta User-Agent e probe anti-403
- Eliminato il flash della schermata sottostante all'apertura di album online non salvati
- Risolte race condition TOCTOU e duplicati intra-batch nell'aggiunta di brani alle playlist (con nuova suite di stress test)

## v5.0.3 — Performance 120Hz & Batteria, ReplayGain, Wear OS 2 Pagine & Drag Coda
- Audit e ottimizzazioni 120Hz e batteria: stop polling e FFT a schermo spento, shader AGSL per-nodo, zero I/O sul Main Thread
- Audit e fix end-to-end ReplayGain (FLAC, MP3 RVA2/TXXX, Ogg/Opus, M4A, reset su YTM e Sleep Timer)
- Drag & Drop Coda e Playlist riscritto con Reorderable (fluido, auto-scroll ai bordi e zero salti al rilascio)
- App Wear OS rifatta a 2 pagine (Riproduzione con overlay Coda + Libreria a 4 categorie), corona volume corretta e fix lag + ProfileInstaller
- Android Auto allineato alla modalita offline e Widget Launcher multi-taglia aggiornato
- Ultimi dischi solo da avvio diretto album, icona locali e MB nelle playlist ibride, barra download aggiornamenti
- Condividi verso OpenVinyl (Spotify, YouTube, Shazam, testo), esportazione testuale libreria/playlist e importazione playlist da testo
- Toggle Spettro LED spostato nelle Impostazioni e interruttore Equalizzatore ripulito nell'overlay Audio

## v5.0.2 — Offline Visibile, Download Sequenziali, Gestore Download & Backend YTM
- Modalita offline: brani YT non scaricati visibili ma oscurati e saltati al play
- Coda download sequenziale FIFO con stato parziale onesto, rimozione parziale e pulizia su rimozione scaffale
- Nuovo Gestore download in Impostazioni con coda attiva, falliti e spazio in MB
- Backend YTM irrobustito: chiavi cache v2 per codec/itag, fix re-buffering e caricamento discografia artista
- Ricerca rifinita, tap singolo in playlist online e click Album dal Player per brani da ricerca
- Shuffle/Repeat sincronizzati su notifica, Android Auto e Wear OS, piu fallback copertine locali da YTM
- Nuovo widget Home Ultimi brani, soglia Ultimi dischi, stop flash v4.0 e aggiornamenti v5.0 (disattivati su Debug)

## v5.0.1 — Hotfix Navigazione, Playlist & Pagina Album
- Impedito il ritorno alla UI v4.0 premendo Indietro dalla Home
- Risolti i duplicati nelle playlist con feedback istantaneo e azione Svuota playlist
- Player e Pagina Album rifiniti: Artista/Album su riga singola, Scarica in top bar e icone uniformate
- Preview dei singoli brani consigliati in playlist senza Autoplay e back stack Album/Artista sistemato
- Rimosso il cuoricino duplicato in Libreria e aggiunto download/rimozione per singolo brano

## v5.0.0 — OpenVinyl 5.0 — Nuovo Design & Identità
- Nuova architettura grafica a due piani fissi con Barra di Contesto LED e vetro satinato su Dark AMOLED e Warm Paper.
- Nuova Home modulare a widget quadrati personalizzabili con Drag & Drop e resize elastico.
- Sistema procedurale Aure & Sfere per Generi, Mix, Playlist, Mi piace e Calendario mensile della Cronologia.
- Nuove schermate Ricerca, Libreria a contatori, Pagina Artista/Genere, Dettaglio Album/Playlist/Mix, Impostazioni a due livelli e Righello Voti.
- Mischia coda reale in Mix, miglioramenti playback YouTube Music, ascolti globali e backup/Android Auto preservati.

## v4.0.0 — YouTube Music & Motore Unico Media3
- Nuovo motore streaming YouTube Music integrato nativamente in Media3 con buffer automatico da 256 MB (zero login Google, zero pubblicita, zero rate-limit).
- Scaffale, coda drag-and-drop e playlist 100% ibridi: mescola liberamente file locali e brani YouTube Music con Equalizzatore, ReplayGain, Sleep Timer, Testi sincronizzati e Widget.
- Radio Continua online (/next), Home Per te arricchita, Android Auto esteso agli album e playlist online.
- Migrazione automatica dei vecchi album verso YouTube Music e importazione playlist da link YouTube Music, link pubblico Spotify o CSV Exportify.
- Rilevamento automatico anno di prima uscita originale via MusicBrainz e cold start ultra-rapido.

## v3.0.1 — Wrapped a Storie & Share PNG
- Nuovo Wrapped a 6 storie orizzontali con sfondo mesh dinamico, barra di avanzamento e legenda delle fasce orarie.
- Condivisione del Wrapped come immagine PNG 1080x1920 pronta per storie e chat.
- Corrette proporzioni del vinile, contrasto dei titoli e gestione memoria delle copertine condivise.

## v3.0.0 — OpenVinyl Ovunque
- Widget Home Screen in stile Plastic con vinile colorato OKLab, sfumatura ambientale e feedback Ripple sui controlli
- Supporto nativo Android Auto tramite Media3 con tab Recenti, Album, Artisti e Generi, copertine offline e ricerca vocale locale
- Avvio Home ottimizzato senza flash di libreria vuota né salti di layout, con allineamento stabile di Album per te
- Nuovo Wrapped editoriale a scorrimento verticale con sfondo dinamico dalle copertine e condivisione nativa

## v2.11.0 — Colori Personalizzati, Autoplay Locale & Per Te
- Nuovo Custom Color Picker mobile-first (2D + Hue + campioni copertina + #HEX con copia) per vinili e bordi cover.
- Autoplay simile gapless per la libreria locale con toggle dedicato in Coda e Impostazioni.
- Nuova sezione Per te compatta in Home con Brani al volo stile radio e Album consigliati.
- Motore multi-genere v2 non distruttivo con barra di progresso nel ricalcolo.

## v2.10.0 — Impostazioni Plastic, Statistiche Wrapped & Multi-Genere
- Restyling completo delle Impostazioni in stile Plastic a 2 livelli con controlli rapidi.
- Nuova 4a tab Statistiche con Panoramica, Wrapped scorrevole e Diario con Heatmap calendario.
- Equalizzatore contestuale integrato direttamente nel Player per i brani locali.
- Supporto Multi-genere sugli album e lettura anno originale (ORIGINALYEAR) dai file locali.

## v2.9.2 — Aggiornamenti in-app
- Controllo automatico degli aggiornamenti da GitHub Releases con cronologia cumulativa delle novità (Major, Minor e Patch).
- Download diretto e installazione guidata dall'app, con canale opzionale Dev / Beta attivabile nelle Impostazioni.
- Rispetta completamente la Modalità Offline senza alcuna chiamata di rete indesiderata.

## v2.9.1 — Colori Percettivi OKLab & Backup Blindato
- Nuovo motore cromatico percettivo (OKLab / OKLCH) per un ordinamento per colore e dorsi 3D molto più fedeli alle copertine.
- Selettore rapido a 5 swatch estratti nel tab Info di ogni album, con override personalizzato salvato nei backup e ritorno rapido su Automatico.
- Backup Obsidian blindato: un solo auto-backup al giorno (ultimi 7 giorni conservati), snapshot manuali mai eliminati e protezione automatica anti-svuotamento.
- Migliorato lo zoom full-screen della copertina anche dallo Scaffale 3D in orizzontale.

## v2.9.0 — Ordinamento Avanzato, Zoom Copertine & Export Obsidian
- Ordinamento avanzato indipendente per Artisti e Generi (Alfabetico, Numero di album, Più ascoltati, Media voti, Ascoltati di recente) con sottotitoli dinamici.
- Ordinamento collezione per Colore dominante in 2D e Scaffale 3D, barra indice rapida scrollabile e fix del micro-flash durante la rotazione 3D.
- Esportazione di note, voti e tracklist in veri file Markdown (.md) pronti per Obsidian e apertura copertina full-screen con pinch-to-zoom.
- Nuova schermata dedicata per sincronizzare i testi, fix dell'equalizzatore locale, auto-aggancio a Spotify già in riproduzione e pulizia immediata della notifica locale.

## v2.8.0 — Scala Voti /10, Mood & Statistiche Offline
- Nuova scala voti in decimi con mezzi voti (0.5 → 10.0) e ghiera a vinile dedicata per album e singoli brani.
- Tag Mood liberi sugli album con filtri in collezione e Mix automatici per atmosfera.
- Diario completo degli ascolti con switch Album / Brani e pagina Statistiche & "Wrapped" personale 100% offline.

## v2.7.2 — Rifinitura Scaffale 3D & Performance
- Corretta la centratura perfetta del vinile attivo nello Scaffale 3D orizzontale.
- Migliorata la fluidità generale di navigazione e ricerca.

## v2.7.1 — Fluidità 120Hz & Scaffale Magnetico
- Risolti i rallentamenti durante la digitazione nella ricerca e dopo la sincronizzazione Spotify.
- Aggiunta la "calamita" fisica sui divisori nello Scaffale 3D quando le etichette diventano orizzontali.
- Migliorata la leggibilità dei testi colorati anche in tema chiaro (Warm Paper).
- Sistemato il riordino drag-and-drop nella coda locale e il layout dell'equalizzatore.

## v2.7.0 — Audiofilia & Voti ai Brani
- Aggiunto ReplayGain (Album / Traccia), riproduzione Gapless sui file locali e Sleep Timer con fade-out (inclusa chiusura a fine brano o fine album).
- Introdotto il voto a mezze stelle per i singoli brani e il mix automatico "Le tue migliori".
- Inserito il ripristino automatico dell'ultima sessione locale ("Riprendi da dove eri").
- Aggiunto Equalizzatore integrato e riposizionati i controlli dello Scaffale 3D ai 4 angoli.

## v2.6.0 — Mix Intelligenti & Schede Mosaico
- Nuovo layout a schede con copertine a mosaico 2×2 per Mix, Playlist e Cartelle.
- Aggiunti i brani Top 25–30 per artista, i Daily Mix affini, il Mix del momento e la Radio da artista.
- Migliorata la precisione del riconoscimento automatico dei generi musicali.

## v2.5.0 — Statistiche di Ascolto & Mix Automatici
- Introdotto il tracciamento locale degli ascolti e la sezione Brani principali nella Pagina Artista.
- Aggiunti i primi mix automatici ("Essenziali" per artista e "Mix per te" in Home).

## v2.4.0 — Ricerca Unificata & Brani Singoli
- Nuova ricerca a due schede (Libreria e Spotify) con avvio diretto e swipe per mettere in coda i brani.
- Scorrimento orizzontale continuo tra album adiacenti nella scheda Dettaglio.
- Divisori rotanti nello Scaffale 3D e sincronizzazione bidirezionale nella rimozione degli album.

## v2.3.0 — Pagine Genere & Ordinamento Avanzato
- Introdotta la Pagina Genere dedicata con banner sfumato, artisti collegati e Scaffale 3D filtrato.
- Aggiunto ordinamento crescente/decrescente e nuovo pannello filtri scalabile per decadi e artisti.
- Stop immediato della riproduzione locale alla chiusura dell'app dai recenti.

## v2.2.0 — Testi Sincronizzati & Modalità Offline
- Testi sincronizzati riga per riga (da file `.lrc` locali e LRCLIB) con anteprima live nel Player, tap-to-seek e tinta dinamica dalla copertina.
- Introdotta la "Modalità Completamente Offline" per azzerare qualsiasi traffico di rete esterno.
- Ritratti artista unificati tra Home e Pagina Artista.

## v2.1.0 — Scaffale Unificato & Pagina Artista
- Nuova modalità Unificata per fondere su un unico scaffale album locali e album Spotify senza doppioni.
- Aggiunta la Pagina Artista dedicata con discografia completa e Scaffale 3D filtrato.
- Risoluzione automatica dei generi musicali e modifica manuale nelle info album.

## v2.0.0 — Integrazione Spotify & Backup Multipli
- Collegamento account Spotify (OAuth PKCE) con controllo riproduzione, gestione playlist, Cuore e selettore dispositivi Connect.
- Rilevamento automatico della cartella `Music/OpenVinyl` e rotazione automatica degli ultimi 10 backup JSON.

## v1.1.0 — Tema Chiaro "Warm Paper"
- Aggiunta la modalità chiara in tono carta calda, affiancata al nero AMOLED e al tema di sistema.

## v1.0.0 — Prima Release
- Rullo 3D verticale, Scaffale 3D orizzontale con pinch-to-spread e giroscopio, vinile interattivo da estrarre per riprodurre e Mini-Player con transizione fluida verso il Player.
