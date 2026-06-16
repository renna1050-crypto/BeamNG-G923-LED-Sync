🏎️ BeamNG.drive G923 LED Sync Pro
Un'applicazione leggera, intelligente e completamente invisibile per sincronizzare i LED RPM del volante Logitech G923 (e compatibili) con la telemetria di BeamNG.drive.

A differenza di altri script basilari, questo tool è stato progettato per risolvere i glitch del motore fisico di BeamNG, calibrare la potenza marcia per marcia e funzionare in totale autonomia in background.

✨ Caratteristiche Principali
🎨 Interfaccia Moderna: Design pulito in stile Frutiger Aero realizzato con CustomTkinter.

🌍 Multilingua: Supporto integrato per Italiano, Inglese, Spagnolo, Francese e Tedesco.

🕵️ Modalità Sentinella: L'app si avvia in modo invisibile, spia i processi di Windows e si attiva automaticamente solo quando avvii BeamNG. Quando chiudi il gioco, si nasconde di nuovo consumando zero risorse.

🚀 Avvio con Windows: Si integra nel registro di sistema per avviarsi silenziosamente all'accensione del PC.

⚙️ One-File Executable: Nessuna installazione o libreria richiesta. Il programma racchiude già la DLL ufficiale Logitech al suo interno in un singolo file .exe plug-and-play.

🛠️ Cosa abbiamo migliorato (Anti-Glitch & Fix Fisici)
Il motore fisico di BeamNG a volte invia dati "sporchi" (es. picchi di 40.000 RPM quando si inchioda ad altissima velocità o si fanno incidenti). Questa app include scudi logici avanzati:

🛡️ Scudo Anti-Spike: Ignora i salti di giri irreali (es. +4000 RPM in 1 millisecondo) dovuti a crash fisici, blocchi delle ruote o cambi in retromarcia ad alta velocità.

⚡ Fix Auto Elettriche: Le auto elettriche hanno picchi di coppia istantanei e assenza di marce che rompono i calcolatori normali. Il sistema si adatta automaticamente e si auto-resetta ogni volta che l'auto si ferma.

📊 Banda di Potenza Realistica (Marcia per Marcia): Invece di usare un limite globale del motore, il tool apprende dinamicamente il limite minimo e massimo per ogni singola marcia. In questo modo, i LED scalano in modo perfetto e progressivo anche nelle marce più alte!

🚗 Rilevamento Cambio Veicolo: Rileva istantaneamente l'ID univoco del veicolo (premendo TAB o spawnando nuove auto) e azzera la calibrazione dei LED senza bisogno di toccare l'app.

👻 Fix Segnali Fantasma: Se il gioco viene messo in pausa o crasha, il programma taglia istantaneamente la corrente ai LED del volante, evitando che rimangano bloccati sull'ultimo valore RPM.

🎮 Come si usa
Scarica l'eseguibile dalla sezione Releases.

Aprilo (ti chiederà la lingua solo la primissima volta).

Attiva le spunte Modalità Sentinella e Avvio col PC.

Clicca su "Connetti" (o lascia fare alla Sentinella).

Chiudi la finestra con la "X" (l'app si nasconderà in background).

Avvia BeamNG.drive e divertiti!

Nota per la calibrazione in gioco: Appena prendi un'auto nuova, dai una bella sgasata o tira un paio di marce. Il programma imparerà istantaneamente il limite del motore e adatterà i LED di conseguenza. Se fai un incidente assurdo e i LED si sballano, ti basta fermare l'auto completamente: il programma si ricalibrerà da solo!

💻 Requisiti
Windows 10/11

Volante Logitech con LED RPM (G29, G920, G923)

BeamNG.drive con telemetria OutGauge attiva (di default è sulla porta 4444).
