# Lezione 2: il tipo che TypeScript ricava da solo

**Data:** 29/11/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezioni «Type Annotations on Variables» e «Literal Types».

## Teoria

### Quando TypeScript ricava il tipo da solo

Dove può, TypeScript ricava il tipo di una variabile dal tipo del valore con cui la inizializzi. Scrivere il tipo è opzionale. La pagina non dice quando conviene scriverlo: dice solo che nella maggior parte dei casi non serve, e che chi comincia dovrebbe usare meno annotazioni di quante pensa.

> "Wherever possible, TypeScript tries to automatically infer the types in your code. For example, the type of a variable is inferred based on the type of its initializer:"

Traduzione: «Ove possibile, TypeScript cerca di dedurre automaticamente i tipi nel tuo codice. Ad esempio, il tipo di una variabile viene dedotto in base al tipo del suo inizializzatore:»

```ts
let myName: string = "Alice";
```

```ts
// No type annotation needed -- 'myName' inferred as type 'string'
let myName = "Alice";
```

> "If you're starting out, try using fewer type annotations than you think - you might be surprised how few you need for TypeScript to fully understand what's going on."

Traduzione: «Se stai iniziando, prova a usare meno annotazioni di tipo di quante pensi: potresti sorprenderti di quante poche ne servano affinché TypeScript capisca appieno cosa sta succedendo.»

### `let` e `const` non ricavano lo stesso tipo

Con `let` il tipo ricavato è quello generale (per esempio `string`). Con `const` è un tipo letterale, cioè il valore preciso (per esempio `"Hello World"`). I commenti dell'esempio della pagina lo spiegano così: la variabile `let` può rappresentare qualsiasi stringa, la `const` una stringa sola.

> "Both var and let allow for changing what is held inside the variable, and const does not. This is reflected in how TypeScript creates types for literals."

Traduzione: «Sia var che let consentono di modificare ciò che è contenuto all'interno della variabile, mentre const non lo consente. Questo si riflette nel modo in cui TypeScript crea i tipi per i valori letterali.»

```ts
let changingString = "Hello World";
changingString = "Olá Mundo";
// Because `changingString` can represent any possible string, that
// is how TypeScript describes it in the type system
changingString;
// let changingString: string

const constantString = "Hello World";
// Because `constantString` can only represent 1 possible string, it
// has a literal type representation
constantString;
// const constantString: "Hello World"
```

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), senza scrivere nessun tipo.

Codice di partenza:

```ts
const titolo = "Pane";
let quantita = 3;
quantita = "tre";
```

Passando il mouse sui nomi, il Playground mostra:

- `const titolo: "Pane"`
- `let quantita: number`

![Tipo di titolo dichiarato con const: "Pane"](immagini/tipo-di-titolo-costante.png)

![Tipo di quantita dichiarata con let: number](immagini/tipo-di-quantita-let.png)

Sulla riga 3 compare l'errore: `Type 'string' is not assignable to type 'number'.` È un messaggio diverso da quello della lezione 1 (`Argument of type …`), perché qui assegno un valore a una variabile invece di passare un argomento a una funzione.

![Errore di assegnazione: stringa assegnata a una variabile number](immagini/errore-assegnazione-stringa-a-numero.png)

Per far sparire l'errore ho cambiato solo la riga 3:

```ts
quantita = 5;
```

## Cosa ho capito

Con `const` il valore non può cambiare, quindi TypeScript sa che l'unico valore possibile è `"Pane"` e usa quel tipo preciso. Con `let` il valore può cambiare, quindi TypeScript tiene il tipo più generale, `number`. Per questo `quantita = "tre"` dà errore: la variabile è stata dedotta come `number` quando le ho assegnato `3`.

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 25 novembre 2026).
