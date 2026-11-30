# Lezione 3: il tipo di un parametro che è un oggetto

**Data:** 29/11/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezione «Object Types».

## Teoria

### Il tipo oggetto

Un tipo oggetto si definisce elencando le proprietà dell'oggetto e il tipo di ciascuna. Si può usare per annotare un parametro di funzione.

> "To define an object type, we simply list its properties and their types."

Traduzione: «Per definire un tipo oggetto, elenchiamo semplicemente le sue proprietà e i loro tipi.»

### Come si separano le proprietà

> "You can use , or ; to separate the properties, and the last separator is optional either way."

Traduzione: «Puoi usare , oppure ; per separare le proprietà, e l'ultimo separatore è facoltativo in entrambi i casi.»

### L'esempio della pagina

> "For example, here's a function that takes a point-like object:"

Traduzione: «Ad esempio, ecco una funzione che accetta un oggetto simile a un punto:»

```ts
// The parameter's type annotation is an object type
function printCoord(pt: { x: number; y: number }) {
  console.log("The coordinate's x value is " + pt.x);
  console.log("The coordinate's y value is " + pt.y);
}
printCoord({ x: 3, y: 7 });
```

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), che ha `strict` acceso.

Codice di partenza, con un oggetto a cui manca una proprietà:

```ts
const descrivi = (prodotto: { nome: string; prezzo: number }) => {
  return prodotto.nome + ": " + prodotto.prezzo;
};

console.log(descrivi({ nome: "Pane" }));
```

L'errore è sulla riga 5, sotto l'oggetto passato alla funzione. Il messaggio è:

```
Argument of type '{ nome: string; }' is not assignable to parameter of type '{ nome: string; prezzo: number; }'.
  Property 'prezzo' is missing in type '{ nome: string; }' but required in type '{ nome: string; prezzo: number; }'.
```

![Errore: manca la proprietà prezzo nell'oggetto passato a descrivi](immagini/errore-proprieta-mancante.png)

Non manca un parametro: la funzione ne ha uno solo, `prodotto`. Manca una proprietà dell'oggetto passato, `prezzo`.

Per far sparire l'errore ho cambiato solo la riga 5, aggiungendo la proprietà mancante con un numero:

```ts
console.log(descrivi({ nome: "Pane", prezzo: 10 }));
```

Poi ho passato il prezzo come testo tra virgolette:

```ts
console.log(descrivi({ nome: "Pane", prezzo: "10" }));
```

La sottolineatura è comparsa sotto `prezzo` e il messaggio è `Type 'string' is not assignable to type 'number'.` È lo stesso messaggio della lezione 2, ma qui riguarda una proprietà dentro l'oggetto.

![Errore: prezzo passato come testo invece che come numero](immagini/errore-prezzo-come-testo.png)

## Cosa ho capito

TypeScript si accorge che la funzione deve ricevere un oggetto con due proprietà, per questo mi dava errore quando gli passavo solo `nome: "Pane"`: mi diceva che non trovava l'altra proprietà, `prezzo`. Ho aggiunto la proprietà mancante `prezzo: 10` all'oggetto passato a `descrivi`, cioè `{ nome: "Pane", prezzo: 10 }`. Con `prezzo: "10"` la sottolineatura compare sotto `prezzo` con il messaggio `Type 'string' is not assignable to type 'number'.`

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 25 novembre 2026).
