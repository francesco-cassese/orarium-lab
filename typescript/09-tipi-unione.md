# Lezione 9: i tipi unione

**Data:** 10/12/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezioni «Defining a Union Type» e «Working with Union Types».

## Teoria

### L'idea in due righe

Un tipo unione è un tipo formato da due o più altri tipi: un valore di quel tipo può essere uno qualsiasi dei suoi membri. Con un valore di tipo unione TypeScript permette un'operazione solo se è valida per ogni membro.

### Cos'è un tipo unione

Un tipo unione si forma da due o più altri tipi.

L'esempio della pagina, una funzione che accetta numeri o testi:

```ts
function printId(id: number | string) {
  console.log("Your ID is: " + id);
}
// OK
printId(101);
// OK
printId("202");
// Error
printId({ myID: 22342 });
```

Qui `id` può essere un numero o un testo: le prime due chiamate vanno bene, la terza, con un oggetto, dà errore.

Per l'ultima chiamata la pagina mostra questo messaggio:

```
Argument of type '{ myID: number; }' is not assignable to parameter of type 'string | number'.
```

### Cosa si può fare con un valore di tipo unione

TypeScript permette un'operazione solo se è valida per ogni membro dell'unione. Per esempio, con l'unione `string | number` non si possono usare i metodi che esistono solo su `string`:

```ts
function printId(id: number | string) {
  console.log(id.toUpperCase());
}
```

Il messaggio della pagina:

```
Property 'toUpperCase' does not exist on type 'string | number'.
  Property 'toUpperCase' does not exist on type 'number'.
```

### In breve

| | Cosa dice la pagina |
|---|---|
| Cos'è un tipo unione | un tipo formato da due o più altri tipi, che sono i suoi membri |
| Cosa si può fare con un valore di tipo unione | solo ciò che è valido per ogni membro |
| Esempio dell'errore | `toUpperCase` esiste su `string` ma non su `number` |

## Dalla documentazione (parole originali)

Le frasi della pagina [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), con la traduzione sotto ognuna.

### Defining a Union Type

- "A union type is a type formed from two or more other types, representing values that may be any one of those types. We refer to each of these types as the union's members."

  Traduzione: «Un tipo unione è un tipo formato da due o più altri tipi, e rappresenta valori che possono essere uno qualsiasi di quei tipi. Chiamiamo membri dell'unione ciascuno di questi tipi.»

### Working with Union Types

- "TypeScript will only allow an operation if it is valid for every member of the union. For example, if you have the union `string | number`, you can't use methods that are only available on `string`:"

  Traduzione: «TypeScript permette un'operazione solo se è valida per ogni membro dell'unione. Per esempio, se hai l'unione `string | number`, non puoi usare i metodi che esistono solo su `string`:»

### Parti della pagina che non ho provato

- "The solution is to narrow the union with code, the same as you would in JavaScript without type annotations."

  Traduzione: «La soluzione è restringere l'unione con il codice, come faresti in JavaScript senza annotazioni di tipo.»

In questa lezione non ho usato il restringimento.

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), che ha `strict` acceso.

Codice di partenza, una funzione che accetta un prezzo come numero o come testo:

```ts
const mostra = (prezzo: number | string) => {
  console.log("Prezzo: " + prezzo);
};

mostra(10);
mostra("dieci euro");
```

Passando il mouse su `mostra`, il Playground mostra:

```
const mostra: (prezzo: number | string) => void
```

Le due chiamate, con un numero e con un testo, non danno nessun errore.

![Il parametro prezzo ha il tipo number | string](immagini/tipo-unione-nel-parametro.png)

Poi ho aggiunto una chiamata con un valore che non è né un numero né un testo:

```ts
mostra(true);
```

La sottolineatura è sotto `true` nella riga 7, nella chiamata. Il messaggio è:

```
Argument of type 'boolean' is not assignable to parameter of type 'string | number'.
```

![Errore: un boolean non è né un numero né un testo](immagini/errore-valore-fuori-unione.png)

Infine ho tolto la chiamata con `true` e, dentro la funzione, prima del `console.log`, ho provato a usare un metodo che esiste solo sui numeri:

```ts
prezzo.toFixed(2);
```

La sottolineatura è sotto `toFixed` nella riga 2, dentro la funzione. Il messaggio è:

```
Property 'toFixed' does not exist on type 'string | number'.
  Property 'toFixed' does not exist on type 'string'.
```

![Errore: toFixed non esiste su string, quindi non si può usare su number | string](immagini/errore-metodo-non-di-tutti-i-membri.png)

## Cosa ho capito

Con `number | string` il parametro accetta un numero oppure un testo, e `true` dà errore perché non è né l'uno né l'altro. Dentro la funzione TypeScript mi lascia usare solo quello che esiste su tutti e due i tipi: `toFixed` esiste sui numeri ma non sui testi, quindi l'errore compare sulla riga dove lo uso.

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 9 dicembre 2026).
