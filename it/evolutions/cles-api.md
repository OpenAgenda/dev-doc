# Diritti delle chiavi API

**Periodo: settembre 2026 - rilasciato**

Le chiavi associate agli account utente si gestiscono ora dalla [sezione API](https://openagenda.com/settings/apiKey) delle impostazioni. È possibile:

1. definire una data di scadenza per una determinata chiave;
2. definire le operazioni autorizzate, in lettura o in scrittura.

## Le chiavi pubbliche leggono solo i contenuti pubblicati[​](#le-chiavi-pubbliche-leggono-solo-i-contenuti-pubblicati "Link diretto a Le chiavi pubbliche leggono solo i contenuti pubblicati")

Una chiave pubblica (prefisso `oa_pk_`) legge come un visitatore non autenticato: vede solo gli eventi pubblicati delle agende pubbliche, qualunque sia il ruolo del suo account. Può quindi essere inserita in una pagina web.

Per leggere eventi non pubblicati (da controllare, rifiutati) occorre una chiave segreta (prefisso `oa_sk_`), da conservare lato server. Con una chiave pubblica, il filtro `state` viene ignorato e vengono restituiti solo gli eventi pubblicati.

## Chiavi esistenti[​](#chiavi-esistenti "Link diretto a Chiavi esistenti")

Le chiavi riprese dal vecchio sistema (senza prefisso) mantengono il loro comportamento: una chiave pubblica senza prefisso legge sempre con i diritti del suo account. Per un utilizzo in una pagina web, generare una chiave pubblica `oa_pk_`.

Vedere [Autenticazione](https://developers.openagenda.com/it/it/authentification.md) per l'utilizzo delle chiavi.
