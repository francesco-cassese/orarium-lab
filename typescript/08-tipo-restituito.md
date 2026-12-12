# Lezione 8: il tipo restituito da una funzione

**Data:** 10/12/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezione «Return Type Annotations».

## Teoria

### L'idea in due righe

Il tipo restituito dice che tipo di valore restituisce una funzione. Si scrive dopo l'elenco dei parametri, e di solito si può anche non scrivere, perché TypeScript lo ricava da solo.

### Dove si scrive il tipo restituito

Il tipo restituito da una funzione si scrive dopo l'elenco dei parametri.

L'esempio della pagina:

```ts
function getFavoriteNumber(): number {
  return 26;
}
```

Qui `: number` dopo le parentesi dice che la funzione restituisce un numero.

### Di solito non serve

Di solito si può non scriverlo: TypeScript ricava il tipo restituito dalle istruzioni `return` della funzione, come fa per le variabili. Nell'esempio qui sopra l'annotazione non cambia nulla.

### Perché a volte si scrive lo stesso

Alcune basi di codice lo scrivono comunque, per documentazione, per evitare modifiche accidentali o per preferenza personale.

### In breve

| | Cosa dice la pagina |
|---|---|
| Dove si scrive | dopo l'elenco dei parametri |
| Serve sempre? | no: TypeScript ricava il tipo dalle istruzioni `return` |
| Perché a volte si scrive lo stesso | documentazione, evitare modifiche accidentali, preferenza personale |

## Dalla documentazione (parole originali)

Le frasi della pagina [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), con la traduzione sotto ognuna.

### Return Type Annotations

- "You can also add return type annotations. Return type annotations appear after the parameter list:"

  Traduzione: «Puoi anche aggiungere le annotazioni del tipo restituito. Le annotazioni del tipo restituito compaiono dopo l'elenco dei parametri:»

- "Much like variable type annotations, you usually don't need a return type annotation because TypeScript will infer the function's return type based on its return statements."

  Traduzione: «Proprio come le annotazioni di tipo sulle variabili, di solito non serve un'annotazione del tipo restituito, perché TypeScript ricava il tipo restituito dalla funzione in base alle sue istruzioni `return`.»

- "The type annotation in the above example doesn't change anything."

  Traduzione: «L'annotazione di tipo nell'esempio qui sopra non cambia nulla.»

- "Some codebases will explicitly specify a return type for documentation purposes, to prevent accidental changes, or just for personal preference."

  Traduzione: «Alcune basi di codice specificano esplicitamente un tipo restituito per documentazione, per evitare modifiche accidentali, o solo per preferenza personale.»

### Parti della pagina che non ho provato

Subito dopo, la pagina tratta le funzioni che restituiscono una promise.

- "If you want to annotate the return type of a function which returns a promise, you should use the `Promise` type:"

  Traduzione: «Se vuoi annotare il tipo restituito da una funzione che restituisce una promise, devi usare il tipo `Promise`:»

```ts
async function getFavoriteNumber(): Promise<number> {
  return 26;
}
```

In questa lezione non ho usato `Promise`.

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), che ha `strict` acceso.

Codice di partenza, una funzione che somma i prezzi, senza il tipo restituito:

```ts
const totale = (prezzi: number[]) => {
  let somma = 0;

  for(const prezzo of prezzi) {
    somma += prezzo;
  }

  return somma;
};
```

Passando il mouse su `totale`, il Playground mostra il tipo che ha ricavato da solo:

```
const totale: (prezzi: number[]) => number
```

![Il tipo restituito da totale è number, ricavato da TypeScript](immagini/tipo-restituito-ricavato.png)

Poi ho aggiunto `: number` dopo l'elenco dei parametri:

```ts
const totale = (prezzi: number[]): number => {
```

Non cambia niente: il mouse su `totale` mostra lo stesso tipo e non compare nessun errore.

Poi, tenendo `: number`, ho aggiunto prima del ciclo un `return` che restituisce un testo:

```ts
const totale = (prezzi: number[]): number => {
  let somma = 0;

  if (prezzi.length === 0) {
    return "nessun prezzo";
  }

  for(const prezzo of prezzi) {
    somma += prezzo;
  }

  return somma;
};
```

La sottolineatura è sotto `return` nella riga 5, dentro la funzione. Il messaggio è:

```
Type 'string' is not assignable to type 'number'.
```

![Errore: la funzione dichiara number ma restituisce un testo](immagini/errore-return-sbagliato-con-tipo.png)

Infine ho tolto `: number` e ho lasciato il `return "nessun prezzo"`. Passando il mouse su `totale`, il Playground mostra:

```
const totale: (prezzi: number[]) => number | "nessun prezzo"
```

![Il tipo restituito da totale ora comprende anche "nessun prezzo"](immagini/tipo-restituito-senza-annotazione.png)

Ho aggiunto la chiamata:

```ts
console.log(totale([10, 5, 3]).toFixed(2));
```

La sottolineatura è sotto `toFixed` nella riga 14, nella chiamata. Il messaggio è:

```
Property 'toFixed' does not exist on type 'number | "nessun prezzo"'.
  Property 'toFixed' does not exist on type '"nessun prezzo"'.
```

![Errore: toFixed non esiste su un tipo che comprende anche "nessun prezzo"](immagini/errore-nella-chiamata-senza-tipo.png)

## Cosa ho capito

Con `: number` ho dichiarato che `totale` restituisce un `number`, quindi TypeScript controlla ogni `return` dentro la funzione, e il `return` di un testo dà errore lì. Senza `: number` TypeScript ricava il tipo dai `return` che ci sono, cioè `number | "nessun prezzo"`, e non trova nessun errore dentro la funzione: l'errore compare solo dove uso il risultato con `.toFixed(2)`, nella chiamata.

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 9 dicembre 2026).
