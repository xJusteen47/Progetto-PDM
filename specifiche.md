Obiettivo dell'applicazione:

Si tratta di un'applicazione rivolta ai giocatori del gioco di carte collezionabili "Yu-Gi-oh!" che permette di cercare carte all'interno del database, mostrare le informazioni, e mantenere localmente una lista delle carte possedute.

Cosa può fare l'utente:

E' possibile cercare nel database remoto le carte per nome, applicando filtri in base alle statistiche delle carte (tipo di carta, punti di attacco, difesa, etc...), visualizzarne i dettagli e aggiungere o rimuovere le carte dalla lista delle "Carte possedute". Deve anche essere possibile visualizzare solo la lista delle carte possedute, e aprire la pagina relativa sul sito di YGOPRODECK (fornitore dell'API) per ulteriori informazioni.

Struttura dell'app:

1. Ricerca carte: schermata in cui è possibile ricercare le carte, applicare i filtri, aggiungere o rimuovere le carte dalla lista delle "Carte possedute" ed aprire la schermata di visualizzazione dettagliata.

2. Visualizzazione dettagliata: schermata in cui è possibile osservare tutti i principali dettagli relativi alla carta, oltre che cliccare su un bottone che permetta di raggiungere la pagina relativa sul sito di YGOPRODECK.

3. Carte possedute: lista delle carte possedute. E' possibile ricercare le carte per nome e aprire la schermata di visualizzazione dettagliata.

MockUp visuale:

![alt text](MockUp.jpg)

Scenari di test:

Verificare che le carte nella lista delle "Carte possedute" non possano essere in numero negativo o nullo quando si tenta di passare da 1 a 0 carte.
Verificare che la ricerca per nome funzioni anche ponendo uno spazio vuoto all'inizio del nome della carta, ossia la ricerca deve avvenire come se lo spazio vuoto non sia presente.
Verificare che l'utente non possa adoperare filtri in contraddizione l'uno con l'altro. E.g. cercare carte che sono sia Magia che Mostro (Una carta non puo' essere entrambi allo stesso luogo).
Verificare che i filtri applicati non vengano eliminati quando si gira lo schermo.