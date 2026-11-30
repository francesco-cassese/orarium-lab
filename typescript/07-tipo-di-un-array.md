# Lezione 7: il tipo di un array

**Data:** 30/11/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezione «Arrays».

## Teoria

### Come si scrive il tipo di un array

Il tipo di un array si scrive con il tipo degli elementi seguito da `[]`. La pagina non ha blocchi di codice in questa sezione, solo esempi nel testo.

> "To specify the type of an array like `[1, 2, 3]`, you can use the syntax `number[]`; this syntax works for any type (e.g. `string[]` is an array of strings, and so on)."

Traduzione: «Per specificare il tipo di un array come `[1, 2, 3]`, puoi usare la sintassi `number[]`; questa sintassi funziona per qualsiasi tipo (per esempio `string[]` è un array di stringhe, e così via).»

### Altre cose che dice la pagina

> "You may also see this written as `Array<number>`, which means the same thing."

Traduzione: «Potresti anche trovarlo scritto come `Array<number>`, che significa la stessa cosa.»

> "We'll learn more about the syntax `T<U>` when we cover generics."

Traduzione: «Impareremo di più sulla sintassi `T<U>` quando tratteremo i generics.»

> "Note that `[number]` is a different thing; refer to the section on Tuples."

Traduzione: «Nota che `[number]` è una cosa diversa; vedi la sezione sulle Tuple.»

In questa lezione non ho usato né `Array<number>` né `[number]`.

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), che ha `strict` acceso.

Codice di partenza, un array di numeri senza nessun tipo scritto, a cui provo ad aggiungere un testo:

```ts
const prezzi = [10, 5, 3];
prezzi.push("due");
```

Passando il mouse su `prezzi`, il Playground mostra il tipo che ha ricavato da solo:

```
const prezzi: number[]
```

![Il tipo di prezzi è number[]](immagini/tipo-di-prezzi-array.png)

La sottolineatura è sotto `"due"` nella riga 2. Il messaggio è:

```
Argument of type 'string' is not assignable to parameter of type 'number'.
```

![Errore: un testo non si può aggiungere a un array di numeri](immagini/errore-aggiungere-testo-a-numeri.png)

Poi ho scritto una funzione `totale` che riceve un array di prezzi e restituisce la somma, con il tipo `number[]` scritto sul parametro. Non ci sono errori:

```ts
const totale = (prezzi: number[]) => {
  let somma = 0;

  for(const prezzo of prezzi) {
    somma += prezzo;
  }

  return somma;
};

console.log(totale([10, 5, 3]));
```

Con «Run» e la scheda Logs, la chiamata stampa `18`.

Infine ho cambiato nella chiamata uno dei numeri in un testo:

```ts
console.log(totale([10, "cinque", 3]));
```

La sottolineatura è solo sotto `"cinque"`. Il messaggio è:

```
Type 'string' is not assignable to type 'number'.
```

![Errore: un elemento dell'array è un testo invece di un numero](immagini/errore-array-con-testo.png)

## Cosa ho capito

`number[]` vuol dire un array che contiene solo numeri. Quando ho aggiunto `"due"` a `prezzi`, TypeScript ha segnalato l'errore, perché `prezzi` era già `number[]`: l'aveva ricavato dai numeri che c'erano. Nella funzione `totale` l'errore è comparso solo sul testo `"cinque"`, non su tutto l'array, quindi TypeScript controlla ogni elemento. Ho scritto `number[]` sul parametro `prezzi`.

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 25 novembre 2026).
