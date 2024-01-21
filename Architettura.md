![Architecture](https://github.com/damix55/weekplanner/raw/main/images/Architecture.png)

L'applicazione è suddivisa in tre componenti: frontend, backend e database. Ciascuna componente integra un servizio, rispettivamente **React**, **Django** e **MySQL**. Ciascun servizio è racchiuso all'interno di un container **Docker**.

Per l'integrazione e la gestione di questi container è stato utilizzato **Docker Compose**. Tutti i container sono connessi alla rete `net` di tipo bridge per poter comunicare tra di loro.

Quando l'applicazione viene avviata (tramite `docker-compose up`) vengono inizializzati i tre container: innanzitutto viene avviato il container di MySQL, poi quello di Django e infine quello di ReactJS. Il container di Django si connette sulla porta esposta dal database per aspettare l'inizializzazione di quest'ultimo (tramite lo script `wait-for-it.sh`) prima di avviare effettivamente Django.

## Frontend 
Il **Frontend** è implementato utilizzando il framework *React*. Questa componente comunica con il backend per accedere ai dati da visualizzare. Le librerie che sono state utilizzate si trovano all'interno del file `frontend/package.json`.

Il servizio è raggiungibile sulla porta 3000 del localhost. Tutti i file relativi al frontend sono contenuti nella folder "frontend".
## Backend 
Per il **Backend** viene utilizzato il framework *Django*. Le principali librerie utilizzate sono le seguenti:
- *django-rest-framework* per la creazione di una REST API dalla quale è possibile svolgere operazioni CRUD.
- *djangorestframework-simplejwt* per la creazione di API per il sistema di autenticazione.
- *django-cors-headers* per l'aggiunta di Cross-Origin Resource Sharing (CORS) headers alle risposte HTTP. Questo consente di avere richieste "in-browser" da altre origini. 
  Django è in ascolto sulla porta 8000. Tutti i file relativi al frontend sono contenuti nella folder "frontend".
- *mysqlclient* per la connessione al database.
## Database
Viene utilizzato il database *MySQL*. In particolare montato un volume nella cartella `var/lib/mysql` che garantisce la persistenza dei dati. MySQL è in ascolto sulla porta 3306.

