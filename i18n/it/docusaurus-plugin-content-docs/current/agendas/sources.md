---
sidebar_position: 4
---

# Elencare le sorgenti di un'agenda

```bash
GET /v2/agendas/{agendaUID}/sources
```
Recuperare le informazioni principali delle agende sorgente di un'agenda

## In breve

* `agendaUID` è l'identificativo univoco dell'agenda in cui sono referenziate le sorgenti.
* È richiesta un'[autenticazione](/authentification) in lettura o tramite token di accesso.
* L'utente autenticato deve essere amministratore dell'agenda.

## Navigazione

| Chiave         | Tipo     | Descrizione                                                                                                        |
|----------------|----------|--------------------------------------------------------------------------------------------------------------------|
| after          | intero[] | Chiave da fornire per recuperare l'insieme successivo. Viene indicata nella risposta dell'ultima chiamata ricevuta |
| size           | intero   | Definisce il numero di eventi recuperati per chiamata. Valore predefinito: **20**. Valore massimo possibile: **100** |

## Contenuto

| Chiave         | Tipo            | Descrizione                                                                    |
|----------------|-----------------|--------------------------------------------------------------------------------|
| detailed       | booleano(0\|1)  | Se uguale a 1, restituisce la totalità dei dati pubblici legati a ogni sorgente |

## Risposta

| Chiave         | Tipo            | Descrizione                                                                       |
|----------------|-----------------|-----------------------------------------------------------------------------------|
| sources        | oggetto[]       | Segmento di sorgenti dell'agenda                                                  |
| after          | intero          | Valore da inserire nella chiamata successiva per recuperare il segmento di sorgenti successivo |

Ogni sorgente presenta i valori seguenti:

| Chiave         | Tipo            | Descrizione                                                                       |
|----------------|-----------------|-----------------------------------------------------------------------------------|
| id             | intero          | Identificativo della sorgente                                                     |
| rules          | oggetto[]       | Regole di aggregazione associate alla sorgente                                    |
| agenda         | oggetto         | Dati pubblici dell'agenda sorgente