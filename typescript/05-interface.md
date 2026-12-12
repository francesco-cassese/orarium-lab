# Lezione 5: interface

**Data:** 30/11/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezione «Interfaces».

## Teoria

### L'idea in due righe

`interface` è un altro modo per dare un nome a un tipo oggetto. La differenza con `type` è che un'interfaccia si può riaprire per aggiungere campi, un `type` no.

### Un altro modo per dare un nome a un tipo oggetto

Si scrive con la parola `interface`, il nome e le proprietà tra parentesi graffe, senza il segno `=`:

```ts
interface Point {
  x: number;
  y: number;
}

function printCoord(pt: Point) {
  console.log("The coordinate's x value is " + pt.x);
  console.log("The coordinate's y value is " + pt.y);
}

printCoord({ x: 100, y: 100 });
```

### Type e interface: somiglianze e differenza

Sono molto simili: quasi tutto quello che fa un'interfaccia lo fa anche un `type`. La differenza principale è che un `type` non si può riaprire per aggiungere proprietà, mentre un'interfaccia sì.

### Aggiungere campi a un interface, non a un type

La pagina confronta i due in una tabella. Nella colonna dell'interface c'è la riga «Adding new fields to an existing interface» («Aggiungere nuovi campi a un'interfaccia esistente»):

```ts
interface Window {
  title: string;
}
interface Window {
  ts: TypeScriptAPI;
}
const src = 'const a = "Hello World"';
window.ts.transpileModule(src, {});
```

Nella colonna del type c'è la riga «A type cannot be changed after being created» («Un type non può essere modificato dopo essere stato creato»):

```ts
type Window = {
  title: string;
}
type Window = {
  ts: TypeScriptAPI;
}
// Error: Duplicate identifier 'Window'.
```

Con `interface` due dichiarazioni con lo stesso nome si uniscono in un tipo solo. Con `type` la seconda dichiarazione dà l'errore `Duplicate identifier 'Window'.`

### Come scegliere

Per la maggior parte dei casi si può scegliere per preferenza personale. Come regola pratica la pagina suggerisce di usare `interface` finché non servono funzionalità di `type`.

### In breve

| | Cosa dice la pagina |
|---|---|
| Come si scrive | `interface Nome { … }`, senza `=` |
| Aggiungere campi dopo | si può con `interface`, non con `type` |
| Come scegliere | `interface` finché non servono funzionalità di `type` |

## Dalla documentazione (parole originali)

Le frasi della pagina [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), con la traduzione sotto ognuna.

### Interfaces

- "An interface declaration is another way to name an object type:"

  Traduzione: «Una dichiarazione di interfaccia è un altro modo per dare un nome a un tipo oggetto:»

### Differences Between Type Aliases and Interfaces

- "Type aliases and interfaces are very similar, and in many cases you can choose between them freely. Almost all features of an interface are available in type, the key distinction is that a type cannot be re-opened to add new properties vs an interface which is always extendable."

  Traduzione: «I type alias e le interfacce sono molto simili e in molti casi puoi scegliere liberamente tra i due. Quasi tutte le funzionalità di un'interfaccia sono disponibili in type; la distinzione fondamentale è che un type non può essere riaperto per aggiungere nuove proprietà, mentre un'interfaccia è sempre estendibile.»

- "For the most part, you can choose based on personal preference, and TypeScript will tell you if it needs something to be the other kind of declaration. If you would like a heuristic, use interface until you need to use features from type."

  Traduzione: «Per la maggior parte dei casi, puoi scegliere in base alle preferenze personali, e TypeScript ti dirà se ha bisogno che qualcosa sia l'altro tipo di dichiarazione. Se vuoi un'euristica, usa interface finché non hai bisogno di funzionalità di type.»

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), che ha `strict` acceso.

Codice di partenza, con un `type`. Non dava errori:

```ts
type Prodotto = { nome: string; prezzo: number };

const descrivi = (p: Prodotto) => {
  return p.nome + ": " + p.prezzo;
};

console.log(descrivi({ nome: "Pane", prezzo: 10 }));
```

Ho riscritto il `type` come `interface`, senza il segno `=`. Anche così non ci sono errori:

```ts
interface Prodotto {
  nome: string;
  prezzo: number
}

const descrivi = (p: Prodotto) => {
  return p.nome + ": " + p.prezzo;
};

console.log(descrivi({ nome: "Pane", prezzo: 10 }));
```

Poi ho tolto `prezzo` dall'oggetto passato nell'ultima riga. Il messaggio è uguale a quello della lezione 4, con il nome `Prodotto`:

```
Argument of type '{ nome: string; }' is not assignable to parameter of type 'Prodotto'.
  Property 'prezzo' is missing in type '{ nome: string; }' but required in type 'Prodotto'.
```

### Lo stesso nome due volte con `type`

Ho tornato al `type` e ho aggiunto una seconda dichiarazione con lo stesso nome:

```ts
type Prodotto = { nome: string; prezzo: number };
type Prodotto = { scadenza: string };

const descrivi = (p: Prodotto) => {
  return p.nome + ": " + p.prezzo;
};
```

Le sottolineature sono comparse sotto tutti e due i `Prodotto`, con un messaggio sul nome duplicato (`Duplicate identifier 'Prodotto'.`).

![Errore: due type con lo stesso nome Prodotto, sottolineati entrambi](immagini/errore-nome-duplicato-con-type.png)

### Lo stesso nome due volte con `interface`

Ho trasformato tutte e due le dichiarazioni in `interface` e ho aggiunto una variabile di tipo `Prodotto` con solo `nome` e `prezzo`:

```ts
interface Prodotto {
  nome: string;
  prezzo: number
}

interface Prodotto {
  scadenza: string
}

const descrivi = (p: Prodotto) => {
  return p.nome + ": " + p.prezzo;
};

const p: Prodotto = { nome: "Cacao", prezzo: 5 };
```

Il messaggio sul nome duplicato non è comparso. È comparso un altro errore:

```
Property 'scadenza' is missing in type '{ nome: string; prezzo: number; }' but required in type 'Prodotto'.
```

![Errore: con interface manca scadenza nell'oggetto passato come Prodotto](immagini/errore-scadenza-con-interface.png)

Quindi le due dichiarazioni sono state unite in un tipo solo, con `nome`, `prezzo` e `scadenza`.

## Cosa ho capito

Con `type`, se scrivo due volte lo stesso nome ottengo l'errore `Duplicate identifier`. Con `interface`, invece, le due dichiarazioni si uniscono in un tipo solo: `Prodotto` ha `nome`, `prezzo` e `scadenza`, e l'oggetto `{ nome: "Cacao", prezzo: 5 }` dava errore perché non aveva `scadenza`.

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 25 novembre 2026).
