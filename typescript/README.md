# TypeScript

Esercizi su TypeScript, dal più semplice all'avanzato.

## Cosa voglio capire

- Cos'è TypeScript rispetto a JavaScript e cosa fa il controllo dei tipi prima che il programma giri.
- Come si scrivono i tipi dei parametri e degli oggetti, e come si dà loro un nome con `type` e `interface`.
- Quando TypeScript riesce a dedurre il tipo da solo e quando serve scriverlo.
- Cosa vuol dire che una proprietà è opzionale e perché TypeScript chiede di controllare `undefined`, e come si scrive il tipo di un array. Voglio capire cosa succede con e senza `: number` nel tipo restituito di una funzione, e dove compare l'errore. Voglio capire anche cosa accetta un parametro di tipo `number | string`, perché `true` dà errore e perché `toFixed` non si può usare dentro la funzione.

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
