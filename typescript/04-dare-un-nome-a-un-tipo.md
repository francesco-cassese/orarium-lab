# Lezione 4: dare un nome a un tipo

**Data:** 30/11/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezione «Type Aliases».

## Teoria

### L'idea in due righe

Un type alias è un nome per un tipo. Si scrive il tipo una volta sola e poi si usa il nome dove serve.

### Perché dare un nome a un tipo

I tipi oggetto e i tipi unione si possono scrivere direttamente nelle annotazioni. È comodo, ma capita di volere lo stesso tipo in più punti e di riferirsi a esso con un nome solo.

Se lo stesso tipo oggetto compare in due funzioni, con un nome si scrive una volta sola.

### Cos'è un type alias

Si scrive con la parola `type`, il nome, il segno `=` e il tipo. L'esempio della pagina:

```ts
type Point = {
  x: number;
  y: number;
};

// Exactly the same as the earlier example
function printCoord(pt: Point) {
  console.log("The coordinate's x value is " + pt.x);
  console.log("The coordinate's y value is " + pt.y);
}

printCoord({ x: 100, y: 100 });
```

La funzione usa il nome `Point` al posto del tipo scritto per esteso. Il commento nel codice della pagina dice che è «esattamente uguale» all'esempio precedente.

### Un nome per qualsiasi tipo

Un type alias può dare un nome anche a un tipo che non è un oggetto. Per esempio, `ID` qui sotto è un nome per «un numero oppure un testo»:

```ts
type ID = number | string;
```

### In breve

| | Cosa dice la pagina |
|---|---|
| Cos'è un type alias | un nome per qualsiasi tipo |
| Come si scrive | `type Nome = tipo` |
| A cosa si può dare un nome | a un tipo oggetto, a un tipo unione, a qualsiasi tipo |

## Dalla documentazione (parole originali)

Le frasi della pagina [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), con la traduzione sotto ognuna.

### Type Aliases

- "We've been using object types and union types by writing them directly in type annotations. This is convenient, but it's common to want to use the same type more than once and refer to it by a single name."

  Traduzione: «Abbiamo usato tipi oggetto e tipi unione scrivendoli direttamente nelle annotazioni di tipo. Questo è comodo, ma è comune voler usare lo stesso tipo più di una volta e riferirsi a esso con un nome unico.»

- "A type alias is exactly that - a name for any type. The syntax for a type alias is:"

  Traduzione: «Un type alias è esattamente questo: un nome per qualsiasi tipo. La sintassi di un type alias è:»

- "You can actually use a type alias to give a name to any type at all, not just an object type. For example, a type alias can name a union type:"

  Traduzione: «In realtà puoi usare un type alias per dare un nome a qualsiasi tipo, non solo a un tipo oggetto. Ad esempio, un type alias può dare un nome a un tipo unione:»

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), che ha `strict` acceso.

Codice di partenza, con il tipo oggetto scritto per esteso in due funzioni. Non dava errori:

```ts
const descrivi = (prodotto: { nome: string; prezzo: number }) => {
  return prodotto.nome + ": " + prodotto.prezzo;
};

const aggiungiIva = (prodotto: { nome: string; prezzo: number }) => {
  return prodotto.prezzo * 1.1;
};

console.log(descrivi({ nome: "Pane", prezzo: 10 }));
console.log(aggiungiIva({ nome: "Pane", prezzo: 10 }));
```

Il tipo `{ nome: string; prezzo: number }` era scritto due volte. Ho dato un nome al tipo con un `type` sopra le funzioni e ho usato il nome nei due parametri (ho chiamato il parametro `p`). Anche così non ci sono errori:

```ts
type Prodotto = {nome: string; prezzo: number};

const descrivi = (p: Prodotto) => {
  return p.nome + ": " + p.prezzo;
};

const aggiungiIva = (p: Prodotto) => {
  return p.prezzo * 1.1;
};

console.log(descrivi({ nome: "Pane", prezzo: 10 }));
console.log(aggiungiIva({ nome: "Pane", prezzo: 10 }));
```

![Nessun errore con il tipo Prodotto](immagini/tipo-con-nome-nessun-errore.png)

Poi ho tolto `prezzo` dall'oggetto passato nell'ultima riga:

```ts
console.log(aggiungiIva({ nome: "Pane" }));
```

L'errore è quello della lezione 3, ma con il nome del tipo al posto del tipo scritto per esteso:

```
Argument of type '{ nome: string; }' is not assignable to parameter of type 'Prodotto'.
  Property 'prezzo' is missing in type '{ nome: string; }' but required in type 'Prodotto'.
```

![Errore: il messaggio mostra il nome Prodotto invece del tipo scritto per esteso](immagini/errore-con-nome-del-tipo.png)

## Cosa ho capito

Nel messaggio d'errore, al posto del tipo scritto per esteso compare il nome `Prodotto`, quindi il messaggio è più corto e si capisce subito quale tipo la funzione si aspetta. Ho scritto `type Prodotto = {nome: string; prezzo: number};` sopra le funzioni e ho usato `Prodotto` come tipo del parametro `p` in entrambe.

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 25 novembre 2026).
