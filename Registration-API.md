# Inbox

**Base URL** : `/api/users/register`

**Autenticazione necessaria**: no

## Aggiunta di un nuovo utente

**URL** : `/api/users/register`

**Metodo** : `POST`

**Codice di success**: `201 Created`

**Contenuto della richiesta**: un documento JSON contenente i dati dell'utente. I campi che devono essere forniti sono i seguenti:

* `e-mail` 
* `username`
* `password`

**Esempio di una richiesta**

`POST /api/users/register`

```
{
    "e-mail": mario.rossi@gmail.com,
    "username": "mario",
    "password": "mario001"
}
```