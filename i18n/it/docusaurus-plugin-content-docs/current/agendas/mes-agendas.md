---
title: Elencare le agende dell'account autenticato
description: Un account può essere membro di una o più agende. Questa rotta permette di elencarle
sidebar_position: 6
---

# Elencare le agende di cui l'account è membro

```bash
GET /v2/me/agendas
```

Consultare le agende di cui l'utente autenticato è membro

## In breve

* È richiesta un'[autenticazione](/authentification) in lettura o tramite token di accesso.

## Navigazione

| Chiave         | Tipo     | Descrizione                                                                                                   |
|----------------|----------|---------------------------------------------------------------------------------------------------------------|
| after          | intero | Chiave da fornire per recuperare l'insieme successivo. Viene indicata nella risposta dell'ultima chiamata ricevuta |
| limit          | intero   | Definisce il numero di item recuperati per chiamata. Valore predefinito: **20**. Valore massimo possibile: **100** |

## Risposta

| Chiave         | Tipo            | Descrizione                                                                       |
|----------------|-----------------|-----------------------------------------------------------------------------------|
| total          | intero          | Il numero totale di membri                                                        |
| items          | oggetto[]       | L'elenco delle coppie agenda/membro                                               |
| after          | intero          | Valore da inserire nella chiamata successiva per recuperare il segmento successivo |

Per ogni item dell'elenco fornito, sono indicate le informazioni seguenti:

| Chiave                | Tipo            | Descrizione                                           |
|-----------------------|-----------------|-------------------------------------------------------|
| uid                   | intero          | Identificativo dell'agenda                            |
| title                 | testo           | Titolo dell'agenda                                    |
| slug                  | testo           | Codice URL dell'agenda                                |
| member.userUid        | intero          | Identificativo del membro                             |
| member.name           | testo           | Nome utente o nome                                    |
| member.email          | e-mail          | E-mail del membro                                     |
| member.phone          | telefono        | Numero di telefono                                    |
| member.organization   | testo           | Organismo rappresentato                               |
| member.role           | testo           | Ruolo del membro: administrator, moderator, contributor |