# TypeScript

Esercizi su TypeScript, dal più semplice all'avanzato.

## Cosa voglio capire

- Cos'è TypeScript rispetto a JavaScript e cosa fa il controllo dei tipi prima che il programma giri.
- Come si scrivono i tipi dei parametri e degli oggetti, e come si dà loro un nome con `type` e `interface`.
- Quando TypeScript riesce a dedurre il tipo da solo e quando serve scriverlo.
- Cosa vuol dire che una proprietà è opzionale e perché TypeScript chiede di controllare `undefined`.
- Come si scrive il tipo di un array.
- Cosa cambia scrivendo il tipo restituito di una funzione.
- Come si scrive un tipo che accetta più tipi.
- Come un tipo può essere un valore preciso.
- Come restringere un'unione con `typeof`.
- Come TypeScript tratta `null` e `undefined` con `strictNullChecks`.
- Cosa fa l'opzione `strict` nel tsconfig.
- Come si migra un piccolo file da JavaScript a TypeScript.
- Cosa sono i generics e come si scrive una funzione con una variabile di tipo.
- Come si tipano le props di un componente React e `useState`.
- Cosa fa un'asserzione di tipo (`as`) e cosa non controlla.
- Cosa vuol dire `unknown` e in cosa è diverso da `any`.

## Perché mi serve

- **Per Orarium:** il progetto è scritto in JavaScript e descrive i tipi nei commenti JSDoc. La migrazione a TypeScript è già decisa (D-006), prima del Livello 2. Voglio capire cosa cambia prima di farla.
- **Per il lavoro:** TypeScript segnala molti errori prima che il codice giri. Mi serve per leggere e scrivere codice tipato in qualsiasi progetto, non solo in Orarium.

## Indice delle lezioni

- [x] [01 - I tipi dei parametri](01-tipi-dei-parametri.md)
- [x] [02 - Il tipo che TypeScript ricava da solo](02-tipo-ricavato-da-solo.md)
- [x] [03 - Il tipo di un oggetto](03-tipo-di-un-oggetto.md)
- [x] [04 - Dare un nome a un tipo](04-dare-un-nome-a-un-tipo.md)
- [x] [05 - interface](05-interface.md)
- [x] [06 - Proprietà opzionali](06-proprieta-opzionali.md)
- [x] [07 - Tipo di un array](07-tipo-di-un-array.md)
- [x] [08 - Il tipo restituito da una funzione](08-tipo-restituito.md)
- [x] [09 - I tipi unione](09-tipi-unione.md)
- [x] [10 - I tipi letterali](10-tipi-letterali.md)
- [x] [11 - Restringere un'unione con typeof](11-restringere-un-unione.md)
- [x] [12 - null e undefined con strictNullChecks](12-null-e-undefined.md)
- [x] [13 - strict nel tsconfig](13-strict-nel-tsconfig.md)
- [x] [14 - Migrare un piccolo file da JavaScript](14-migrare-un-file.md)
- [x] [15 - I generics](15-generics.md)
- [x] [16 - Le props e useState di React](16-props-e-usestate.md)
- [x] [17 - Le asserzioni di tipo](17-asserzioni-di-tipo.md)
- [x] [18 - Il tipo unknown](18-il-tipo-unknown.md)
