# Lezione 17: le asserzioni di tipo

**Data:** 12/12/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezione «Type Assertions».

## Teoria

### L'idea in due righe

Un'asserzione di tipo (`as Tipo`) dice a TypeScript: «fidati, questo valore ha questo tipo». TypeScript lo accetta, ma non controlla che sia vero: l'asserzione sparisce quando il codice viene compilato.

### Quando serve

A volte chi scrive il codice sa qualcosa sul tipo di un valore che TypeScript non può sapere. L'esempio della pagina: `document.getElementById` restituisce per TypeScript una specie di `HTMLElement`, ma chi scrive può sapere che nella pagina quell'elemento è sempre un `HTMLCanvasElement`. In questo caso si può usare un'asserzione per indicare un tipo più preciso:

```ts
const myCanvas = document.getElementById("main_canvas") as HTMLCanvasElement;
```

### Come si scrive

Si scrive `as` seguito dal tipo, dopo il valore. La pagina dice che esiste anche una sintassi equivalente con le parentesi angolari, che non si può usare nei file `.tsx`:

```ts
const myCanvas = <HTMLCanvasElement>document.getElementById("main_canvas");
```

### Cosa fa e cosa non fa

L'asserzione cambia il tipo che TypeScript vede, ma non cambia il comportamento del codice quando gira. Il compilatore la toglie, e a runtime non c'è nessun controllo: se il valore in realtà non ha quel tipo, non compaiono eccezioni né `null` a segnalarlo. Nell'esercizio si vede che l'errore arriva solo quando il codice usa il valore.

### Le conversioni impossibili

TypeScript permette un'asserzione solo se il tipo di arrivo è più preciso o meno preciso di quello di partenza. Questa regola impedisce conversioni «impossibili», come quella della pagina:

```ts
const x = "hello" as number;
```

L'errore dice che i due tipi non si sovrappongono abbastanza:

```
Conversion of type 'string' to type 'number' may be a mistake because neither type sufficiently overlaps with the other. If this was intentional, convert the expression to 'unknown' first.
```

Se la regola è troppo prudente e blocca una conversione che potrebbe essere valida, la pagina indica di usare due asserzioni: prima verso `any` (o `unknown`), poi verso il tipo voluto. Anche così l'asserzione non controlla niente a runtime.

```ts
const a = expr as any as T;
```

### In breve

| | Cosa dice la pagina |
|---|---|
| Che cos'è | un modo per indicare a TypeScript il tipo di un valore |
| Come si scrive | `valore as Tipo`, oppure `<Tipo>valore` (non nei file `.tsx`) |
| Controlla qualcosa a runtime? | no: viene rimossa dal compilatore |
| Quali conversioni permette | verso un tipo più preciso o meno preciso |
| Per le conversioni impossibili | prima `any` (o `unknown`), poi il tipo voluto |

## Dalla documentazione (parole originali)

Le frasi della pagina [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), con la traduzione sotto ognuna.

### Type Assertions

- "Sometimes you will have information about the type of a value that TypeScript can't know about."

  Traduzione: «A volte avrai informazioni sul tipo di un valore che TypeScript non può conoscere.»

- "In this situation, you can use a type assertion to specify a more specific type:"

  Traduzione: «In questa situazione puoi usare un'asserzione di tipo per indicare un tipo più specifico:»

- "Like a type annotation, type assertions are removed by the compiler and won't affect the runtime behavior of your code."

  Traduzione: «Come un'annotazione di tipo, le asserzioni di tipo vengono rimosse dal compilatore e non influenzano il comportamento del tuo codice a runtime.»

- "Reminder: Because type assertions are removed at compile-time, there is no runtime checking associated with a type assertion. There won't be an exception or null generated if the type assertion is wrong."

  Traduzione: «Promemoria: poiché le asserzioni di tipo vengono rimosse in fase di compilazione, non c'è nessun controllo a runtime associato a un'asserzione di tipo. Non verrà generata nessuna eccezione né `null` se l'asserzione di tipo è sbagliata.»

- "TypeScript only allows type assertions which convert to a more specific or less specific version of a type. This rule prevents “impossible” coercions like:"

  Traduzione: «TypeScript permette solo le asserzioni di tipo che convertono verso una versione più specifica o meno specifica di un tipo. Questa regola impedisce conversioni «impossibili» come:»

- "Sometimes this rule can be too conservative and will disallow more complex coercions that might be valid. If this happens, you can use two assertions, first to any (or unknown, which we'll introduce later), then to the desired type:"

  Traduzione: «A volte questa regola può essere troppo prudente e vietare conversioni più complesse che potrebbero essere valide. In questo caso puoi usare due asserzioni, prima verso `any` (oppure `unknown`, che presenteremo più avanti), poi verso il tipo desiderato:»

### Parti della pagina che non ho provato

- "For example, if you're using document.getElementById, TypeScript only knows that this will return some kind of HTMLElement, but you might know that your page will always have an HTMLCanvasElement with a given ID."

  Traduzione: «Per esempio, se usi `document.getElementById`, TypeScript sa solo che restituirà una specie di `HTMLElement`, ma tu potresti sapere che la tua pagina avrà sempre un `HTMLCanvasElement` con un certo ID.»

- "You can also use the angle-bracket syntax (except if the code is in a .tsx file), which is equivalent:"

  Traduzione: «Puoi anche usare la sintassi con le parentesi angolari (tranne se il codice è in un file `.tsx`), che è equivalente:»

In questa lezione non ho usato né `document.getElementById` né la sintassi con le parentesi angolari, e nella doppia asserzione ho usato `any`, non `unknown`.

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), che ha `strict` acceso.

### Un valore che TypeScript non conosce

Codice di partenza:

```ts
const testo = '{"nome":"Farina","prezzo":2.5}';
const dati = JSON.parse(testo);
dati.nome.toUpperCase();
dati.cose();
```

Passando il mouse su `dati`, il Playground mostra `const dati: any`. La scheda Errors dice «No errors», anche se nel testo non c'è nessun campo `cose`.

![Il tipo di dati è any e la scheda Errors dice «No errors»](immagini/asserzione-dati-any-nessun-errore.png)

Con `any`, TypeScript non ha segnalato niente. Il problema è comparso solo premendo «Run», con il codice dei passi di questa lezione nell'editor. Nella scheda Logs è comparso:

```
[ERR]: "Executed JavaScript Failed:"
[ERR]: dati.cose is not a function
```

### Dare il tipo con `as`

Sotto il codice precedente ho aggiunto un tipo e un'asserzione:

```ts
type Ingrediente = { nome: string; prezzo: number };
const ingrediente = JSON.parse(testo) as Ingrediente;
ingrediente.cose;
```

Passando il mouse su `ingrediente`, il Playground mostra `const ingrediente: Ingrediente`. Passando il mouse sul nome `Ingrediente` nella riga del `type`, mostra `type Ingrediente = { nome: string; prezzo: number; }`.

![Il tipo di ingrediente è Ingrediente](immagini/asserzione-tipo-ingrediente.png)

Sulla riga `ingrediente.cose;` compare un errore:

```
Property 'cose' does not exist on type 'Ingrediente'.
```

![Errore: la proprietà cose non esiste sul tipo Ingrediente](immagini/asserzione-errore-proprieta-inesistente.png)

Le righe con `dati` non hanno cambiato risultato: nessun errore.

### L'asserzione non controlla niente

Ho aggiunto un testo senza il campo `prezzo`, con la stessa asserzione:

```ts
const incompleto = JSON.parse('{"nome":"Farina"}') as Ingrediente;
console.log(incompleto.prezzo.toFixed(2));
```

Sulle due righe non è comparso nessun errore: la scheda Errors mostra ancora solo quello di `cose`.

![Nessun errore sulle righe con incompleto](immagini/asserzione-valore-incompleto-nessun-errore.png)

Poi ho messo `//` davanti alla riga `dati.cose();` perché l'esecuzione arrivasse fino a queste righe, e ho premuto «Run». Nella scheda Logs è comparso:

```
[ERR]: "Executed JavaScript Failed:"
[ERR]: Cannot read properties of undefined (reading 'toFixed')
```

TypeScript non aveva segnalato niente: l'errore è comparso solo quando il codice è girato, perché `prezzo` non c'era.

### Le conversioni impossibili

Ho cancellato tutto il codice e ho scritto le due righe della pagina:

```ts
const x = "hello" as number;
const y = "hello" as any as number;
```

La sottolineatura è solo sulla prima riga. Il messaggio è:

```
Conversion of type 'string' to type 'number' may be a mistake because neither type sufficiently overlaps with the other. If this was intentional, convert the expression to 'unknown' first.
```

La seconda riga, passando prima da `any`, non ha dato errori.

![Errore: conversione impossibile da string a number](immagini/asserzione-conversione-impossibile.png)

## Cosa ho capito

- Ho capito che con `as` faccio credere a TypeScript che un valore sia di un certo tipo. Lui non controlla e si fida di me. Con `JSON.parse` il tipo era `any` e non mi ha detto niente su `dati.cose`. Quando ho messo `as Ingrediente` l'errore è comparso subito.
- Non mi è chiaro quando conviene usare `as any as number`. Ho visto che passare da `any` fa sparire l'errore, ma la pagina non fa un esempio di un caso reale in cui serve davvero.

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 9 dicembre 2026).
