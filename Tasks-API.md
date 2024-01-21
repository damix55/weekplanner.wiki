# Inbox

**Base URL** : `/api/{user-id}/inbox`

**Autenticazione necessaria**: si

## Lista task

**URL** : `/`

**Metodo** : `GET`

**Codice di success**: `200 OK`

**Contenuto della risposta**: lista di tutti i task facenti parte del calendario (quindi i task che non contengono una data) dell'utente con `user-id`, in formato JSON.

Per ciascun task sono forniti i seguenti campi:

* `id`: identificativo univoco del task.

* `title`: titolo del task.

* `description`: descrizione del task.

* `priority`: priorità del task. Viene definita da un numero compreso da 0 a 3 che corrisponde agli stati di None, Low, Medium e High.

* `completed`: booleano che definisce se un task è stato completato o meno.

* `user_id`: identificativo univoco dell'utente a cui appartiene il task.

  

**Esempio**

`GET /api/1/inbox/`

```json
HTTP 200 OK

[
    {
        "id": 10,
        "title": "Fare la spesa",
        "description": "Comprare il latte",
        "priority": 2,
        "completed": false,
        "user_id": 1
    },
    {
        "id": 11,
        "title": "Cambiare le lenzuola",
        "description": "Le lenzuola pulite sono nell'armadio",
        "priority": 1,
        "completed": true,
        "user_id": 1
    }
]
```



## Dettagli di un task

**URL** : `/{task-id}/`

**Metodo** : `GET`

**Codice di success**: `200 OK`

**Contenuto della risposta**: un documento JSON rappresentante il task appartenente all'inbox e avente come id `task-id`.

Il contenuto del documento corrisponde a quanto descritto nella sezione [Lista task](#lista-task).

**Esempio**

`GET /api/1/inbox/10/`

```json
HTTP 200 OK

{
    "id": 10,
    "title": "Fare la spesa",
    "description": "Comprare il latte",
    "priority": 2,
    "completed": false,
    "user_id": 1
}
```



## Aggiunta di un task

**URL** : `/`

**Metodo** : `POST`

**Codice di success**: `201 Created`

**Contenuto della richiesta**: un documento JSON rappresentante il task che si vuole aggiungere all'inbox. I campi che è possibile fornire sono:

* `title` 
* `description`  (*facoltativo*)
* `priority`  (*facoltativo*)
* `completed`  (*facoltativo*)

Il contenuto del documento corrisponde a quanto descritto nella sezione [Lista task](#lista-task).

**Contenuto della risposta**: un documento JSON rappresentante il task aggiunto

**Esempio**

`POST /api/1/inbox`

```json
HTTP 201 Created

{
    "title": "Cambiare le lenzuola",
    "description": "Le lenzuola pulite sono nell'armadio",
    "priority": 1,
    "completed": true,
    "user_id": 1
}
```



## Modifica di un task

**URL** : `/`

**Metodo** : `PUT`

**Codice di success**: `200 OK`

**Contenuto della richiesta**: un documento JSON rappresentante il task che si vuole modificare. I campi che è possibile fornire per la modifica sono:

* `title` 
* `description`  
* `priority`  
* `completed`

Il contenuto del documento corrisponde a quanto descritto nella sezione [Lista task](#lista-task).

**Contenuto della risposta**: un documento JSON rappresentante il task modificato

**Esempio**

`PUT /api/1/inbox/1`

```json
HTTP 200 OK

{
    "id": 1,
    "title": "Cambiare le lenzuola",
    "description": "Le lenzuola pulite sono nell'armadio",
    "priority": 1,
    "completed": true,
    "user_id": 1
}
```



# Calendar

**Base URL** : `/api/{user-id}/calendar`

**Autenticazione necessaria**: si

Le API relative a *calendar* corrispondo a quelle descritte in [Inbox](#inbox) con l'aggiunta del campo `date`.

Questo campo è rappresentato nel formato `YYYY-MM-DD` ed è obbligatorio durante la creazione di un nuovo task.

# Ripetizione di un task

**URL** : `/api/{user-id}/repeat`

**Autenticazione necessaria**: si

**Metodo** : `POST`

**Codice di success**: `201 Created`

**Contenuto della richiesta**: un documento JSON che indica quale task, ogni quanto e fino a quando va ripetuto. I campi che è possibile fornire sono:

* `task_id`: identificativo del task che si vuole ripetere.
* `every`: ogni quanti giorni si vuole ripetere il task.
* `until`: fino a che giorno si vuole ripetere il task (da esprimere in formato `YYYY-MM-DD`).

**Contenuto della risposta**: lista degli id delle ripetizioni create del task selezionato.

**Esempio**

`PUT /api/1/repeat`

```json
HTTP 201 Created

[
  15,
  16,
  17,
  18,
  19
]
```