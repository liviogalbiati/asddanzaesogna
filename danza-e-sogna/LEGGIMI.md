# Danza e Sogna – anteprima del sito

## Cosa c'è nella cartella
- `index.html`: l'intero sito in un solo file. Si apre con un doppio clic. L'unica risorsa esterna sono i font di Google (senza rete si usano quelli di sistema).
- `LEGGIMI.md`: queste note.

## Prima di pubblicare
- **Togliere `<meta name="robots" content="noindex, nofollow">`** dall'`<head>`, altrimenti i motori di ricerca ignorano il sito.
- Confermare con la scuola gli estratti delle recensioni e aggiornare "5,0 su Google · 12 recensioni" (dato del 2 dicembre 2026).
- Far rileggere le descrizioni dei corsi: sono descrizioni generali delle discipline, non informazioni fornite dalla scuola.
- Controllare l'etichetta "Novità" di Fitness Dance e toglierla quando non è più attuale.
- Pubblicare foto con minori solo con il consenso dei genitori.
- I Google Fonts vengono caricati dai server di Google: dirlo nell'informativa privacy, oppure incorporare i font nel file.

## Segnaposto presenti nel sito
| Segnaposto | Dove |
|---|---|
| `[ETÀ DA CONFERMARE]` | Danzatricità®, Giocodanza, classica, moderna, contemporanea, K-POP, Lezioni private |
| `[GIORNI E ORARI DA CONFERMARE]` | Tutte le card dei corsi tranne Fitness Dance |
| `[DESCRIZIONE DANZATRICITÀ — DA CONFERMARE CON LA SCUOLA]` | Card Danzatricità® |
| `[FOTO DI UNA LEZIONE DI GIOCODANZA]` | Corsi |
| `[ORARIO COMPLETO DELLA STAGIONE 2026/2027 DA INSERIRE]` | Orari |
| `[FOTO DI MARTINA TOSI]` | La scuola |
| `[RUOLO E PERCORSO DI MARTINA — DA CONFERMARE]` | La scuola, team |
| `[ALTRI INSEGNANTI: NOMI E DISCIPLINE]` | La scuola, team |
| `[FOTO DEI SAGGI]` (4 riquadri) | La scuola, galleria |
| `[ORARI DI SEGRETERIA]` | Contatti |
| `[CODICE FISCALE ASD]` | Footer |
| `[LINK INFORMATIVA PRIVACY]` | Footer (e modulo della variante gestita) |
| `[LINK COOKIE POLICY]` | Footer |
| `[ENDPOINT MODULO CONTATTI]` | Solo variante gestita, non visibile ora |

## Logo
Logo preso dalla pagina Facebook della scuola: sostituire con il file originale in alta qualità appena la scuola lo fornisce.

Nel file è incorporato in base64 in due punti: `<symbol id="logo">` (header, hero, footer) e `<link rel="icon">` (icona della scheda).

## Compilare l'orario
In fondo a `index.html`, l'elenco `ORARIO` contiene una riga per lezione:

```js
{ giorno: "Lunedì", inizio: "17:00", fine: "18:00", corso: "Nome corso", gruppo: "Fascia" }
```

(L'esempio mostra solo il formato, non è un orario reale.) Tabella e lista si aggiornano da sole. A orario completo, togliere il riquadro giallo, il testo "Orario da completare" e aggiornare il messaggio `<noscript>`. Gli orari scritti nelle card dei corsi vanno aggiornati a parte.

## Passare alla variante gestita (con modulo)
Tutto è tra `INIZIO BLOCCO CONTATTI` e `FINE BLOCCO CONTATTI`.
1. Copiare il `<form>` che sta dentro `<template id="contatti-gestito">`.
2. Incollarlo al posto del commento `QUI VA IL MODULO`.
3. Eliminare il `<template>`.
4. Sostituire `[ENDPOINT MODULO CONTATTI]` con l'indirizzo reale e `[LINK INFORMATIVA PRIVACY]` con un vero link.
5. Solo allora togliere `disabled` dal pulsante di invio e fare un invio di prova.
