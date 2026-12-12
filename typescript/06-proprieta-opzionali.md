# Lezione 6: le proprietà opzionali

**Data:** 30/11/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezione «Object Types», parte sulle proprietà opzionali.

## Teoria

### L'idea in due righe

Un `?` dopo il nome di una proprietà dice che quella proprietà può mancare. Quando la si legge, TypeScript chiede di controllare prima che non sia `undefined`.

### Rendere opzionale una proprietà

Un tipo oggetto può dichiarare che alcune proprietà, o tutte, sono opzionali. Si aggiunge un `?` dopo il nome della proprietà.

L'esempio della pagina:

```ts
function printName(obj: { first: string; last?: string }) {
  // ...
}
// Both OK
printName({ first: "Bob" });
printName({ first: "Alice", last: "Alisson" });
```

Qui `last` può mancare: tutte e due le chiamate vanno bene, come dice il commento `// Both OK`.

### Leggere una proprietà opzionale

Se una proprietà manca, in JavaScript il suo valore è `undefined`. Per questo TypeScript non lascia usare `obj.last.toUpperCase()` direttamente: l'errore è `'obj.last' is possibly 'undefined'.` Prima va controllato che `obj.last` non sia `undefined`, per esempio con un `if`.

```ts
function printName(obj: { first: string; last?: string }) {
  // Error - might crash if 'obj.last' wasn't provided!
  console.log(obj.last.toUpperCase());
  if (obj.last !== undefined) {
    // OK
    console.log(obj.last.toUpperCase());
  }

  // A safe alternative using modern JavaScript syntax:
  console.log(obj.last?.toUpperCase());
}
```

### In breve

| | Cosa dice la pagina |
|---|---|
| Come si rende opzionale una proprietà | con un `?` dopo il nome |
| Valore di una proprietà che manca | `undefined` |
| Prima di usarla | va controllato che non sia `undefined` |

## Dalla documentazione (parole originali)

Le frasi della pagina [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), con la traduzione sotto ognuna.

### Optional Properties

- "Object types can also specify that some or all of their properties are optional. To do this, add a ? after the property name:"

  Traduzione: «I tipi oggetto possono anche specificare che alcune o tutte le loro proprietà sono opzionali. Per farlo, aggiungi un ? dopo il nome della proprietà:»

- "In JavaScript, if you access a property that doesn't exist, you'll get the value undefined rather than a runtime error. Because of this, when you read from an optional property, you'll have to check for undefined before using it."

  Traduzione: «In JavaScript, se accedi a una proprietà che non esiste, ottieni il valore undefined invece di un errore a runtime. Per questo motivo, quando leggi una proprietà opzionale, devi controllare se è undefined prima di usarla.»

### Parti della pagina che non ho provato

L'ultima riga, con `?.`, è l'alternativa che la pagina chiama «sicura». In questa lezione non l'ho usata.

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), che ha `strict` acceso.

Codice di partenza, con `prezzo` opzionale e letto senza controllo:

```ts
const descrivi = (prodotto: { nome: string; prezzo?: number }) => {
  return prodotto.nome + ": " + prodotto.prezzo.toFixed(2);
};

console.log(descrivi({ nome: "Pane" }));
console.log(descrivi({ nome: "Pane", prezzo: 10 }));
```

L'errore è sulla riga 2, sotto `prodotto.prezzo`. Il messaggio è:

```
'prodotto.prezzo' is possibly 'undefined'.
```

![Errore: prodotto.prezzo può essere undefined](immagini/errore-prezzo-forse-undefined.png)

Per far sparire l'errore ho aggiunto un `if` che controlla che `prezzo` non sia `undefined`, e ho fatto restituire il solo nome quando il prezzo manca. Non ho tolto il `?` e non ho cambiato le due chiamate in fondo:

```ts
const descrivi = (prodotto: { nome: string; prezzo?: number }) => {
  if (prodotto.prezzo !== undefined) {
    return prodotto.nome + ": " + prodotto.prezzo.toFixed(2);
  }
  return prodotto.nome;
};

console.log(descrivi({ nome: "Pane" }));
console.log(descrivi({ nome: "Pane", prezzo: 10 }));
```

![Controllo di undefined, nessun errore](immagini/controllo-undefined-nessun-errore.png)

Poi ho premuto «Run» e ho guardato la scheda Logs. La prima chiamata, senza `prezzo`, stampa `Pane`. La seconda, con `prezzo: 10`, stampa `Pane: 10.00`.

## Cosa ho capito

Con il `?` la proprietà `prezzo` può mancare, quindi il suo valore può essere `number` oppure `undefined`. TypeScript chiede il controllo perché `toFixed` su `undefined` farebbe crashare il programma. Ho scritto un `if (prodotto.prezzo !== undefined)` e l'errore è sparito: con `{ nome: "Pane" }` stampa `Pane`, con `prezzo: 10` stampa `Pane: 10.00`.

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 25 novembre 2026).
