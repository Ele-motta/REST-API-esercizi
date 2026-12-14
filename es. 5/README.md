# REST API – Prenotazioni Cinema

## Descrizione
Il progetto consiste nella realizzazione di una REST API per gestire le prenotazioni di un cinema multisala.

L'API permette di visualizzare i film e le proiezioni, aggiungere e annullare proiezioni, prenotare posti e gestire le prenotazioni degli utenti.

## Funzionalità
- Visualizzare i film e le proiezioni.
- Aggiungere e annullare proiezioni.
- Prenotare posti.
- Visualizzare le prenotazioni.
- Annullare prenotazioni.

## Regole
- Non è possibile prenotare posti già occupati.
- Non è possibile prenotare proiezioni annullate.
- Le prenotazioni possono essere annullate solo almeno un'ora prima dell'inizio della proiezione.
- Non sono consentite prenotazioni duplicate.

## Risorse

Le principali risorse dell'API sono:

- **Films (`/films`):** contiene le informazioni sui film.
- **Screenings (`/screenings`):** contiene le informazioni sulle proiezioni, compresa la sala.
- **Prenotazioni (`/prenotazioni`):** contiene le informazioni sulle prenotazioni degli utenti.

La sala non viene gestita come risorsa separata perché la consegna non richiede operazioni specifiche sulle sale. Viene quindi considerata un attributo della proiezione.

Il numero di posti liberi (`postiLiberi`) viene calcolato automaticamente dal server e restituito al client nel body della risposta.

# PARTE A – Gestione di film e proiezioni

## GET – Visualizzazione delle risorse

- `GET /films` → visualizza tutti i film.
- `GET /screenings?film={idFilm}&date={data}` → visualizza le proiezioni di un determinato film in una data specifica.
- `GET /screenings/{id}` → visualizza una singola proiezione.

## Tabella degli endpoint

| Metodo | Endpoint (URL) | SuccessCode | ErrorCodes |
|:---:|:---|:---:|:---:|
| GET | `/films` | 200 | 404 |
| GET | `/screenings?film={idFilm}&date={data}` | 200 | 404 / 422 |
| GET | `/screenings/{id}` | 200 | 404 |
| POST | `/screenings` | 201 + Location Header | 400 / 422 |
| PATCH | `/screenings/{id}` | 200 | 404 / 422 |
| POST | `/screenings/{id}/prenotazioni` | 201 + Location Header | 400 / 404 / 409 / 422 |

# PARTE B – Gestione delle prenotazioni

Le prenotazioni permettono agli utenti di riservare uno o più posti per una determinata proiezione.

## GET – Visualizzazione delle prenotazioni

- `GET /screenings/{id}/prenotazioni` → visualizza tutte le prenotazioni di una proiezione.
- `GET /users/{id}/prenotazioni` → visualizza tutte le prenotazioni di un utente.
- `GET /prenotazioni/{id}` → visualizza una singola prenotazione.

## POST – Creazione di una prenotazione

- `POST /screenings/{id}/prenotazioni` → crea una nuova prenotazione per una determinata proiezione.

Prima di creare la prenotazione, il server controlla:
1. Che la proiezione esista.
2. Che la proiezione non sia stata annullata.
3. Che i posti richiesti siano liberi.
4. Che non esista già una prenotazione duplicata.

Se tutti i controlli vengono superati, la prenotazione viene creata.

## DELETE – Annullamento di una prenotazione

- `DELETE /prenotazioni/{id}` → annulla una prenotazione.

Una prenotazione può essere annullata solo almeno un'ora prima dell'inizio della proiezione. Se manca meno di un'ora, il server restituisce un errore `409 Conflict`.

## Tabella degli endpoint

| Metodo | Endpoint (URL) | SuccessCode | ErrorCodes |
|:---:|:---|:---:|:---:|
| GET | `/screenings/{id}/prenotazioni` | 200 | 404 |
| GET | `/users/{id}/prenotazioni` | 200 | 404 |
| GET | `/prenotazioni/{id}` | 200 | 404 |
| POST | `/screenings/{id}/prenotazioni` | 201 + Location Header | 400 / 404 / 409 / 422 |
| DELETE | `/prenotazioni/{id}` | 204 | 404 / 409 / 422 |

# PARTE C – Controlli del server e codici HTTP

Il server deve controllare che tutte le operazioni rispettino le regole del sistema.

| Operazione | Controllo del server | Codice HTTP |
|:---|:---|:---:|
| Visualizzare un film inesistente | Il film non esiste | 404 |
| Cercare con parametri non validi | Data o ID non validi | 422 |
| Aggiungere una proiezione | Dati mancanti o non validi | 400 / 422 |
| Modificare una proiezione inesistente | La proiezione non esiste | 404 |
| Prenotare posti occupati | I posti sono già prenotati | 409 |
| Prenotare una proiezione annullata | La proiezione non è disponibile | 409 |
| Creare una prenotazione duplicata | La prenotazione esiste già | 409 |
| Annullare una prenotazione troppo tardi | Manca meno di un'ora all'inizio | 409 |

## Codici HTTP utilizzati

| Codice | Significato |
|:---:|:---|
| 200 | Operazione completata correttamente |
| 201 | Risorsa creata correttamente |
| 204 | Operazione completata senza contenuto nella risposta |
| 400 | Richiesta non valida |
| 404 | Risorsa non trovata |
| 409 | Conflitto con una regola del sistema |
| 422 | Dati ricevuti non validi |

# Obiettivo finale

L'obiettivo del progetto è realizzare una REST API semplice ed efficace per gestire un cinema multisala.

Il sistema permette di gestire film, proiezioni e prenotazioni, controllando automaticamente la disponibilità dei posti ed evitando prenotazioni duplicate, prenotazioni su proiezioni annullate e annullamenti fuori tempo.