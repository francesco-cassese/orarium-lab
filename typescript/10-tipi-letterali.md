# Lezione 10: i tipi letterali

**Data:** 10/12/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezione «Literal Types».

## Teoria

### L'idea in due righe

Oltre ai tipi generali come `string` e `number`, un tipo può essere un valore preciso, per esempio la stringa `"left"`: la pagina li chiama tipi letterali. Messi insieme con `|`, i valori precisi permettono di dire che una funzione accetta solo un certo insieme di valori noti.

### Un tipo può essere un valore preciso

La pagina confronta `let` e `const`:

```ts
let changingString = "Hello World";
changingString = "Olá Mundo";
changingString;
```

Il tipo che mostra la pagina:

```
let changingString: string
```

Una variabile dichiarata con `let` può cambiare valore, quindi può rappresentare qualsiasi stringa: il suo tipo è il generale `string`.

```ts
const constantString = "Hello World";
constantString;
```

Il tipo che mostra la pagina:

```
const constantString: "Hello World"
```

Una `const` può rappresentare una sola stringa, quindi il suo tipo è quella stringa precisa: `"Hello World"`.

### Combinare i valori precisi con `|`

Da soli, i tipi letterali non hanno molto valore. Combinati in un'unione servono a esprimere funzioni che accettano solo un certo insieme di valori noti. Esempio della pagina:

```ts
function printText(s: string, alignment: "left" | "right" | "center") {
  // ...
}
printText("Hello, world", "left");
printText("G'day, mate", "centre");
```

Per l'ultima chiamata la pagina mostra questo messaggio:

```
Argument of type '"centre"' is not assignable to parameter of type '"left" | "right" | "center"'.
```

Qui `"centre"` non è nell'elenco dei valori ammessi, quindi la chiamata dà errore.

### In breve

| | `let` | `const` |
|---|---|---|
| Tipo che mostra la pagina | `string` | `"Hello World"` |
| Perché | può cambiare valore, quindi qualsiasi stringa | può rappresentare una sola stringa |

## Dalla documentazione (parole originali)

Le frasi della pagina [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), con la traduzione sotto ognuna.

### Literal Types

- "In addition to the general types `string` and `number`, we can refer to specific strings and numbers in type positions."

  Traduzione: «Oltre ai tipi generali `string` e `number`, possiamo indicare stringhe e numeri precisi nelle posizioni dei tipi.»

- "Because `changingString` can represent any possible string, that is how TypeScript describes it in the type system"

  Traduzione: «Poiché `changingString` può rappresentare qualsiasi stringa possibile, è così che TypeScript la descrive nel sistema dei tipi.»

- "Because `constantString` can only represent 1 possible string, it has a literal type representation"

  Traduzione: «Poiché `constantString` può rappresentare una sola stringa possibile, ha una rappresentazione di tipo letterale.»

- "By themselves, literal types aren't very valuable:"

  Traduzione: «Da soli, i tipi letterali non hanno molto valore:»

- "But by combining literals into unions, you can express a much more useful concept - for example, functions that only accept a certain set of known values:"

  Traduzione: «Ma combinando i valori letterali in unioni, puoi esprimere un concetto molto più utile, per esempio funzioni che accettano solo un certo insieme di valori noti:»

### Parti della pagina che non ho provato

- "Numeric literal types work the same way:"

  Traduzione: «I tipi letterali numerici funzionano allo stesso modo.»

- "The type `boolean` itself is actually just an alias for the union `true | false`."

  Traduzione: «Il tipo `boolean` stesso è in realtà solo un alias dell'unione `true | false`.»

In questa lezione non ho usato né i tipi letterali numerici né quelli booleani.

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), che ha `strict` acceso.

Prima ho scritto due variabili con lo stesso testo, una con `let` e una con `const`, ognuna seguita dal suo nome su una riga a parte:

```ts
let unitaVariabile = "kg";
unitaVariabile;

const unitaFissa = "kg";
unitaFissa;
```

Passando il mouse su `unitaVariabile`, il Playground mostra:

```
let unitaVariabile: string
```

![Con let il tipo è string](immagini/tipo-di-let.png)

Passando il mouse su `unitaFissa`, il Playground mostra:

```
const unitaFissa: "kg"
```

![Con const il tipo è "kg"](immagini/tipo-di-const.png)

Poi, in un nuovo Playground o dopo aver tolto le righe di prima, ho scritto una funzione che accetta solo tre unità di misura, e due chiamate:

```ts
const descrivi = (unita: "kg" | "g" | "l") => {
  console.log("Unità: " + unita);
};

descrivi("kg");
descrivi("chili");
```

La chiamata `descrivi("kg")` non dà errore. La sottolineatura è sotto `"chili"` nella riga 6. Il messaggio è:

```
Argument of type '"chili"' is not assignable to parameter of type '"kg" | "g" | "l"'.
```

![Errore: "chili" non è uno dei valori ammessi](immagini/errore-valore-non-previsto.png)

## Cosa ho capito

Con `let` il tipo è `string`, perché la variabile può cambiare e quindi può contenere qualsiasi testo. Con `const` il tipo è `"kg"`, cioè il valore preciso, perché non può cambiare. Nella funzione `descrivi` ho scritto un'unione di tre valori precisi, `"kg" | "g" | "l"`: `"kg"` passa, mentre `"chili"` dà errore perché non è in quella lista.

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 9 dicembre 2026).
