L'elemento principale dell'applicazione è il Task. Ne esistono di 3 tipi:
* **CalendarTask**: Task contenente un campo data per essere associato ad un particolare giorno del calendario. Questo è un task attivo e viene visualizzato nella calendario settimanale.
* **InboxTask**: Task non ancora associato ad una data e per questo verrà visualizzato nell'apposita sezione **Inbox**.
* **DeletedTask**: Task eliminato, contiene un campo *deletion_date* per identificare il giorno in cui è stato cancellato. Verrà visualizzato nella sezione **Trash**.

Ad un singolo utente possono essere associati molteplici task dei differenti tipi. Ciascuno dei task verrà visualizzato nell'apposita sezione, in base alla tipologia.

![Schema_Logico](https://github.com/damix55/weekplanner/raw/main/images/SchemaLogico.png)