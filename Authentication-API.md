Il sistema di autenticazione si basa sullo standard JWT (Json Web Token) (https://jwt.io/introduction). Quando l'utente fa il login l'applicazione salva nello storage locale del browser due token:
* *access token*
* *refresh token*

Ciascun token ha una scadenza (questo dato è codificato all'interno del token stesso, insieme ad altre informazioni utili come l'ID dell'utente). L'*access token* ha una validità molto breve (5 minuti) e viene utilizzato per identificare ed autorizzare l'utente all'interno del sistema. Il *refresh token* ha una validità più lunga (10 giorni) e permette all'utente di generare un nuovo access token qualora quest'ultimo fosse scaduto evitando che l'utente debba effettuare il login molto frequentemente. Quando entrambi i token sono scaduti, l'utente deve effettuare nuovamente il login.

Il sistema di autenticazione implementato prevede 3 end-point descritti di seguito.

## Token
Questo end-point viene utilizzato per la generazione di un *access token* e di un *refresh token* a partire dalle credenziali (*e-mail* e *password*) fornite dall'utente, ovvero quando avviene il processo di login.

**URL** : `/api/token/`

**Metodo** : `POST`

**Codice di success** : `200 OK`

**Contenuto della richiesta**: un documento JSON contenente i seguenti campi:
* `email` 
* `password`

**Contenuto della risposta** : un *access token* e un *refresh token*

**Esempio**

`POST /api/token/`

```json
HTTP 200 OK

[
    {
        "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjIwODM3NTU2LCJqdGkiOiJiNDZmOTZlOGI4MTc0YmJlODIwZDBiYjJhNzk0YTdjMiIsInVzZXJfaWQiOjF9.32oPpJ3gg-RIMZ6Lypm2wdT2MhT0vX2IE1BU92nS6vE",
        "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTYyMDgzNzU1NiwianRpIjoiZmIzM2VjYTVhYTNhNDcwNmE5NDY4NWU4YzUzMDE4NWUiLCJ1c2VyX2lkIjoxfQ.Dc-aZvyvRyHPJtnJSeAIyqO1fyqYJlxrvCG7HGALx_U"
    }
]
```

## Refresh token
Questo end-point viene utilizzato per la generazione di un nuovo *access token* a partire da un *refresh token* in possesso dell'utente. Questo processo avviene automaticamente quando l'utente ha memorizzato nel suo storage locale un *refresh token* (ancora valido), ma l'*access token* è scaduto.

**URL** : `/api/token/refresh/`

**Metodo** : `POST`

**Codice di success** : `200 OK`

**Contenuto della richiesta**: un documento JSON contenente il campo:
* `refresh`: un *refresh token* che l'utente ha ottenuto effettuando un login 

**Contenuto della risposta** : un *access token* che l'utente potrà utilizzare per autenticarsi all'interno del sistema

**Esempio**

`POST /api/token/refresh`

```json
HTTP 200 OK

[
    {
        "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjIwODM3NTU2LCJqdGkiOiJiNDZmOTZlOGI4MTc0YmJlODIwZDBiYjJhNzk0YTdjMiIsInVzZXJfaWQiOjF9.32oPpJ3gg-RIMZ6Lypm2wdT2MhT0vX2IE1BU92nS6vE"
    }
]
```

## Blacklist

Questo end-point viene utilizzato quando l'utente effettua il logout. In questo caso l'*access token* e il *refresh token* contenuti nello storage locale dell'utente vengono eliminati e il *refresh token* precedentemente in possesso dell'utente viene memorizzato in una *blacklist* in modo tale che nuovi tentativi di generare *access token* con questo *refresh token* siano vietati. A questo punto l'utente è costretto ad effettuare nuovamente il login.

**URL** : `/api/user/logout/blacklist/`

**Metodo** : `POST`

**Codice di success** : `200 OK`

**Contenuto della richiesta**: un documento JSON contenente il campo:
* `refresh_token`: un *refresh token* che si desidera rendere inutilizzabile per generare nuovi *access token*