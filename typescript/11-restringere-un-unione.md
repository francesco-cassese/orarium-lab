# Lezione 11: restringere un'unione con typeof

**Data:** 11/12/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezione «Working with Union Types».

## Teoria

### L'idea in due righe

Con un valore di tipo unione TypeScript permette solo ciò che è valido per ogni membro. Per usare un metodo che esiste solo su un membro, si restringe l'unione con il codice, per esempio con `typeof`: dentro il controllo TypeScript capisce quale membro è.

### Il problema e la soluzione

Nella lezione 9 un metodo che esiste solo su `string` dava errore su un valore `number | string`. La pagina indica la soluzione.

La soluzione è restringere l'unione con il codice, come in JavaScript senza annotazioni di tipo. Il restringimento avviene quando TypeScript riesce a dedurre un tipo più specifico per un valore in base alla struttura del codice.

### Il controllo con typeof

TypeScript sa che solo un valore `string` avrà un `typeof` uguale a `"string"`. Esempio della pagina:

```ts
function printId(id: number | string) {
  if (typeof id === "string") {
    // In this branch, id is of type 'string'
    console.log(id.toUpperCase());
  } else {
    // Here, id is of type 'number'
    console.log(id);
  }
}
```

I commenti nel codice sono quelli della pagina: nel ramo `if` il tipo di `id` è `string`, nel ramo `else` è `number`.

### In breve

| | Tipo di `id` |
|---|---|
| Nel ramo `if` (`typeof id === "string"`) | `string` |
| Nel ramo `else` | `number` |

## Dalla documentazione (parole originali)

Le frasi della pagina [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), con la traduzione sotto ognuna.

### Working with Union Types

- "The solution is to narrow the union with code, the same as you would in JavaScript without type annotations. Narrowing occurs when TypeScript can deduce a more specific type for a value based on the structure of the code."

  Traduzione: «La soluzione è restringere l'unione con il codice, come faresti in JavaScript senza annotazioni di tipo. Il restringimento avviene quando TypeScript riesce a dedurre un tipo più specifico per un valore in base alla struttura del codice.»

- "For example, TypeScript knows that only a `string` value will have a `typeof` value `"string"`:"

  Traduzione: «Per esempio, TypeScript sa che solo un valore `string` avrà un valore di `typeof` uguale a `"string"`:»

### Parti della pagina che non ho provato

- "Another example is to use a function like `Array.isArray`:"

  Traduzione: «Un altro esempio è usare una funzione come `Array.isArray`:»

- "Notice that in the `else` branch, we don't need to do anything special - if `x` wasn't a `string[]`, then it must have been a `string`."

  Traduzione: «Nota che nel ramo `else` non serve fare niente di speciale: se `x` non era un `string[]`, allora doveva essere un `string`.»

In questa lezione non ho usato `Array.isArray`.

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), che ha `strict` acceso.

Ho scritto una funzione che accetta un prezzo come numero o come testo e controlla il tipo con `typeof`:

```ts
const formatta = (prezzo: number | string) => {
  if (typeof prezzo === "string") {
    return prezzo.toUpperCase();
  } else {
    return prezzo.toFixed(2);
  }
};
```

Il pannello Errors non mostra errori.

Passando il mouse su `prezzo` nella riga 3, dopo `return`, il Playground mostra:

```
(parameter) prezzo: string
```

![Dentro l'if, prezzo è string](immagini/tipo-dentro-if.png)

Passando il mouse su `prezzo` nella riga 5, dopo `return`, il Playground mostra:

```
(parameter) prezzo: number
```

![Nel ramo else, prezzo è number](immagini/tipo-nel-else.png)

Poi, nel ramo `else`, ho provato a usare il metodo dei testi:

```ts
const formatta = (prezzo: number | string) => {
  if (typeof prezzo === "string") {
    return prezzo.toUpperCase();
  } else {
    return prezzo.toUpperCase();
  }
};
```

La sottolineatura è sotto `toUpperCase` nella riga 5, nel ramo `else`. Il messaggio è:

```
Property 'toUpperCase' does not exist on type 'number'.
```

![Errore: nel ramo else prezzo è number e toUpperCase non esiste](immagini/errore-nel-else.png)

## Cosa ho capito

Con `if (typeof prezzo === "string")` TypeScript capisce che dentro l'`if` il valore è un `string`, e nel ramo `else` è un `number`. Per questo `toUpperCase` funziona nel primo ramo e dà errore nel secondo: lì `prezzo` è solo `number`.

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 9 dicembre 2026).
