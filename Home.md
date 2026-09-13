# Benvenuti nella wiki di Adventure!

Adventure è un semplice gioco rpg in cui si gioca
nei panni di un cavaliere invincibile che deve sconfiggere tutti i nemici che incontra.
___

## Funzionalità implementate
### Interfaccia grafica
Appena si lancia il gioco parte l'intefaccia responsabile a mostrare le opzioni di menù.
Cliccando su 'Nuova Partita' si fa partire il gioco.
Cliccando su 'Esci' il gioco si chiude sia l'interfaccia che il programma.
### Collisioni
Ho implementato un sistema di collisioni che evita che il protagonista passi attraverso dei blocchi solidi.
### Nemici
Quando il gioco parte si avvicineranno nemici al giocatore, una volta uccisi ne appariranno altri, da posizioni casuali.

## Responsabilità
Il progetto è stato diviso in diversi package: entita,gui,tile e userInput.
___
Nel sottopackage entita ho inserito tutte le classi che sono direttamente responsabili delle entita sullo schermo:
* Entita è una classe astratta responsabile di definire le entita, se in futuro si volessero aggiungere altre entita basta estendere questa classe;
* Nemico è la classe responsabile per il comportamento dei nemici e per la stampa a schermo della loro spirte;
* Giocatore è la classe responsabile per i comportamentti del giocatore, le sue animazioni e dell'aggiornamento dei nemici morti
* GestoreEntita è la classe responsabile della gestione delle entita presenti, le inizializza e si assicura sia che ci siano sempre sufficenti nemici a schermo sia che l'aggiornamento dei dei dati delle entita e la stampa a schermo delle sprite di tutte le entita presenti, e visibili, avvenga correttamente.

***

Nel sottopackage gui ho inserito tutte le classi che sono responsabili dello schermo:
* Finestra è la super classe delle finestre, se in futuro si volesse aggiungere un'altra finestra basta estendere questa classe
* FinestraMenu è la finestra responsabile per la finestra con i pulsanti 'Nuova Partita', 'Continua' e 'Esci'
* PannelloGioco è dove viene mostrato il gioco e dove si trova il loop del gioco

***
Nel sottopackage tile ho inserito le classi responsabili per i blocchi dello sfondo:
* Tile è la classe che definisce le caratteristiche e le proprietà dei blocchi dello sfondo
* GestoreTile è la classe responsabile per la stampa a schermo dello sfondo

***
La classe ControlloCollisioni è responsabile per Il controllo delle collisioni tra le entita che la usano e i blocchi che hanno le collisioni attive.
___
Per questo tipo di gioco è stata scelta come persistenza il salvataggio dei dati in un file.
Il gioco salva Soltanto il numero di nemici uccisi.

***
## Uso dell'intelligenza artificiale 
Per questo progetto non è stato utilizzato nessuno strumento di intelligenza artificiale.

