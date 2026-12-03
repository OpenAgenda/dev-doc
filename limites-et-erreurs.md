# Limites et codes d'erreur

## Limites d'écriture[​](#limites-décriture "Lien direct vers Limites d'écriture")

Les écritures (créations, mises à jour et suppressions) sont comptées **par compte**, toutes clés et tous jetons d'accès confondus.

| Compte                       | Limite                                             |
| ---------------------------- | -------------------------------------------------- |
| Compte validé par OpenAgenda | 3000 écritures par minute                          |
| Compte non encore validé     | 10 écritures par minute et 100 écritures par heure |

Un compte qui vient de créer sa première clé secrète n'est pas encore validé. Pour faire valider votre compte ou relever une limite, écrivez à <support@openagenda.com> en précisant votre usage et le volume attendu.

Une écriture au-delà de la limite n'est pas traitée. L'API répond avec le code `429` et un entête `Retry-After` qui donne le nombre de secondes à attendre avant de réessayer :

```
HTTP/1.1 429 Too Many Requests
Retry-After: 43

{
  "message": "too many writes: an account OpenAgenda has not validated writes at most 10 times a minute and 100 times an hour; contact support@openagenda.com to raise the limit"
}
```

Une requête refusée n'est pas décomptée : attendre le délai indiqué suffit pour reprendre.

## Limites de lecture[​](#limites-de-lecture "Lien direct vers Limites de lecture")

Les lectures sont comptées **par compte**, toutes clés et tous jetons d'accès confondus, et soumises à deux limites :

| Limite    | Valeur                 |
| --------- | ---------------------- |
| Appels    | 1000 appels par minute |
| Volume lu | 500 Mo par jour        |

Le volume lu est la taille cumulée des réponses à vos lectures et recherches d'événements. Une réponse de 300 événements complets pèse bien plus qu'une réponse de 10 identifiants : c'est ce poids qui est compté, pas le nombre d'événements. À titre indicatif, un événement complet pèse environ 6 Ko, soit de l'ordre de 80 000 événements complets par jour.

Un compte qui dépasse l'une de ces limites peut voir ses requêtes refusées avec le code `429`.

Si votre usage demande davantage, écrivez à <support@openagenda.com> en précisant votre usage et le volume attendu.

### Réduire le volume lu[​](#réduire-le-volume-lu "Lien direct vers Réduire le volume lu")

Quatre paramètres réduisent le volume d'une synchronisation. Ils sont détaillés dans [la lecture des événements](https://developers.openagenda.com/evenements/lecture.md#synchroniser-une-base-de-donn%C3%A9es-%C3%A9v%C3%A9nementielle).

| Paramètre             | Effet                                                                                              | Exemple                               |
| --------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------- |
| `includeFields`, `if` | Ne renvoie que les champs listés. À utiliser à la place de `detailed=1` dès la mise en production. | `if[]=uid&if[]=title`                 |
| `updatedAt[gte]`      | Ne renvoie que les événements modifiés depuis une date.                                            | `updatedAt[gte]=2026-12-01T06:00:00Z` |
| `removed`             | Avec `null`, inclut les événements retirés depuis le dernier passage.                              | `removed=null`                        |
| `monolingual`         | Ne renvoie qu'une langue.                                                                          | `monolingual=fr`                      |

## Taille des requêtes[​](#taille-des-requêtes "Lien direct vers Taille des requêtes")

* Un corps de requête en `application/json` est limité à 100 Ko. Au-delà, l'API répond `400` avec le message `request body is too large`.
* Les contraintes sur les images sont détaillées dans [la structure d'un événement](https://developers.openagenda.com/evenements/structure.md#image).

## Durée de validité du jeton d'accès[​](#durée-de-validité-du-jeton-daccès "Lien direct vers Durée de validité du jeton d'accès")

Un jeton d'accès est valide une heure. Voir [Authentification](https://developers.openagenda.com/authentification.md#utilisation-du-token).

## Codes d'erreur[​](#codes-derreur "Lien direct vers Codes d'erreur")

Les réponses en erreur sont au format JSON.

| Code  | Signification                                                                                         | Corps de la réponse                                                      |
| ----- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `400` | Données invalides ou corps de requête illisible                                                       | `errors` : la liste des champs en erreur (voir ci-dessous), ou `message` |
| `401` | Clé secrète invalide à la demande d'un jeton, ou authentification manquante                           | `message`                                                                |
| `403` | Jeton d'accès absent, invalide ou expiré, clé non reconnue, ou droits insuffisants sur l'agenda       | `error` ou `message`                                                     |
| `404` | Agenda, événement, lieu ou route introuvable                                                          | `error` ou `message`                                                     |
| `409` | Opération en conflit avec l'état actuel, par exemple le retrait du dernier administrateur d'un agenda | `message`                                                                |
| `429` | [Limite d'écriture](#limites-d%C3%A9criture) ou [de lecture](#limites-de-lecture) atteinte            | `message`, avec l'entête `Retry-After`                                   |
| `500` | Erreur côté serveur                                                                                   | `message`. Si l'erreur persiste, écrivez à <support@openagenda.com>      |

### Erreurs de validation[​](#erreurs-de-validation "Lien direct vers Erreurs de validation")

Lorsqu'un événement ou un lieu est refusé à la création ou à la mise à jour, la réponse `400` détaille chaque champ en erreur :

```
{
  "errors": [
    {
      "field": "title",
      "code": "required",
      "message": "a string is required",
      "lang": "fr",
      "step": "validation"
    }
  ]
}
```

* `field` : le champ concerné
* `code` : le code de l'erreur, stable, à utiliser dans vos traitements
* `message` : une explication en anglais, destinée au développeur

### Jeton expiré[​](#jeton-expiré "Lien direct vers Jeton expiré")

Une écriture faite avec un jeton expiré reçoit un code `403` :

```
{
  "error": "access token is expired"
}
```

Il suffit alors de [demander un nouveau jeton](https://developers.openagenda.com/authentification.md#obtention-du-token-dacc%C3%A8s) et de rejouer la requête.
