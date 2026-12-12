# Lezione 14: migrare un piccolo file da JavaScript a TypeScript

**Data:** 11/12/2026
**Fonte:** [Migrating from JavaScript](https://www.typescriptlang.org/docs/handbook/migrating-from-javascript.html), TypeScript Handbook, sezioni «Moving to TypeScript Files» e «Weeding out Errors».

## Teoria

### L'idea in due righe

Migrare un file da JavaScript a TypeScript comincia rinominandolo. Dopo la rinomina TypeScript può segnalare degli errori: la pagina dice di esaminarli uno per uno, e di decidere quanto essere severi.

### Rinominare il file

Il primo passo è rinominare uno dei file `.js` in `.ts`. Se il file usa JSX, bisogna rinominarlo in `.tsx`.

### Gli errori dopo la rinomina

Aprendo il file in un editor con il supporto per TypeScript, o eseguendo `tsc --pretty`, si possono vedere sottolineature rosse su certe righe. La pagina dice di pensarle come le sottolineature rosse di un editor come Microsoft Word: TypeScript traduce comunque il codice, proprio come Word lascia comunque stampare i documenti.

### La manopola della severità

Se questo comportamento sembra troppo permissivo, si può irrigidire. La pagina dice che TypeScript ha «una manopola per la severità», che si può alzare quanto si vuole. Due esempi della pagina:

- `noEmitOnError`: serve a non far compilare TypeScript in JavaScript quando ci sono errori.
- `noImplicitAny`: serve a non far ricavare in silenzio `any` per un tipo senza che lo si dica esplicitamente. Secondo la pagina conviene attivarlo prima di cominciare a modificare i file.

### Eliminare gli errori

Dopo la conversione è normale ricevere messaggi di errore. La cosa importante, dice la pagina, è esaminarli uno per uno e decidere come gestirli. Spesso saranno bug veri, ma a volte bisogna spiegare a TypeScript un po' meglio cosa si sta cercando di fare.

### In breve

| Cosa | Come, secondo la pagina |
|---|---|
| Primo passo | rinominare `.js` in `.ts` (`.tsx` se il file usa JSX) |
| Errori dopo la rinomina | sottolineature rosse, ma TypeScript traduce comunque il codice |
| Essere più severi | `noEmitOnError`, `noImplicitAny` |
| Cosa fare con gli errori | esaminarli uno per uno |
| Nell'esercizio | passo 1: errore `TS7006` sul parametro `unit`; passo 2: con `: string` nessun errore |

## Dalla documentazione (parole originali)

Le frasi della pagina [Migrating from JavaScript](https://www.typescriptlang.org/docs/handbook/migrating-from-javascript.html), con la traduzione sotto ognuna.

### Moving to TypeScript Files

- "At this point, you’re probably ready to start using TypeScript files. The first step is to rename one of your .js files to .ts. If your file uses JSX, you’ll need to rename it to .tsx."

  Traduzione: «A questo punto probabilmente sei pronto a cominciare a usare file TypeScript. Il primo passo è rinominare uno dei tuoi file .js in .ts. Se il file usa JSX, bisogna rinominarlo in .tsx.»

- "Of course, that might not feel right. If you open that file in an editor with TypeScript support (or if you run tsc --pretty), you might see red squiggles on certain lines. You should think of these the same way you’d think of red squiggles in an editor like Microsoft Word. TypeScript will still translate your code, just like Word will still let you print your documents."

  Traduzione: «Certo, potrebbe non sembrare giusto. Se apri quel file in un editor con supporto per TypeScript (o se esegui tsc --pretty), potresti vedere sottolineature rosse su certe righe. Va pensato come alle sottolineature rosse di un editor come Microsoft Word. TypeScript tradurrà comunque il tuo codice, proprio come Word ti lascia comunque stampare i documenti.»

- "If that sounds too lax for you, you can tighten that behavior up. If, for instance, you don’t want TypeScript to compile to JavaScript in the face of errors, you can use the noEmitOnError option. In that sense, TypeScript has a dial on its strictness, and you can turn that knob up as high as you want."

  Traduzione: «Se ti sembra troppo permissivo, puoi irrigidire quel comportamento. Se, per esempio, non vuoi che TypeScript compili in JavaScript in presenza di errori, puoi usare l'opzione noEmitOnError. In questo senso TypeScript ha una manopola per la severità, e puoi alzarla quanto vuoi.»

- "If you plan on using the stricter settings that are available, it’s best to turn them on now (see Getting Stricter Checks below). For instance, if you never want TypeScript to silently infer any for a type without you explicitly saying so, you can use noImplicitAny before you start modifying your files. While it might feel somewhat overwhelming, the long-term gains become apparent much more quickly."

  Traduzione: «Se pensi di usare le impostazioni più severe disponibili, conviene attivarle subito (vedi Getting Stricter Checks più sotto). Per esempio, se non vuoi mai che TypeScript ricavi in silenzio any per un tipo senza che tu lo dica esplicitamente, puoi usare noImplicitAny prima di cominciare a modificare i file. Può sembrare un po' schiacciante, ma i vantaggi a lungo termine si vedono molto più in fretta.»

### Weeding out Errors

- "Like we mentioned, it’s not unexpected to get error messages after conversion. The important thing is to actually go one by one through these and decide how to deal with the errors. Often these will be legitimate bugs, but sometimes you’ll have to explain what you’re trying to do a little better to TypeScript."

  Traduzione: «Come dicevamo, non è inatteso ricevere messaggi di errore dopo la conversione. La cosa importante è esaminarli uno per uno e decidere come gestirli. Spesso saranno bug veri, ma a volte dovrai spiegare a TypeScript un po' meglio cosa stai cercando di fare.»

## Il mio esercizio

Ho preso `formatUnit.js` di Orarium, una funzione di una riga, e ne ho fatto una copia chiamata `formatUnit.ts` in una cartella di prova fuori da Orarium e da questo repository. Orarium non l'ho modificato. Ho usato TypeScript 7.0.2, installato nella cartella di prova con `pnpm add -D typescript`. Non c'è nessun file `tsconfig.json`, e per non scrivere file `.js` ho aggiunto `--noEmit` a ogni controllo (questa scelta non viene dalla pagina).

Il file copiato è questo:

```ts
/**
 * @param {string} unit Codice dell'unità come arriva dall'API: g, kg, ml, l, pc.
 * @returns {string} L'unità da mostrare: «pz» per i pezzi, gli altri codici restano uguali.
 */
function formatUnit(unit) {
  return unit === 'pc' ? 'pz' : unit
}

export default formatUnit
```

### Passo 1: rinominare e controllare

Ho lanciato il controllo sul file appena rinominato:

```
pnpm exec tsc --noEmit --pretty formatUnit.ts
```

Risultato:

```
formatUnit.ts:5:21 - error TS7006: Parameter 'unit' implicitly has an 'any' type.

5 function formatUnit(unit) {
                      ~~~~

Found 1 error in formatUnit.ts:5
```

C'è un solo errore, sul parametro `unit`, anche se il commento sopra la funzione dice `@param {string}`. Non ho verificato quale opzione produce questo errore: non avendo un `tsconfig.json`, non so dire da quale impostazione venga.

### Passo 2: scrivere i tipi

Ho cambiato la riga della funzione in:

```ts
function formatUnit(unit: string): string {
```

Ho rifatto lo stesso controllo e non ha stampato niente. Poi ho guardato il codice d'uscita:

```
$LASTEXITCODE
0
```

Quindi con `: string` sul parametro e sul ritorno si passa da 1 errore a nessuno.

### Passo 3: i codici come tipo letterale

Questo passo non viene dalla pagina: l'ho aggiunto io per collegare la lezione 10 (tipi letterali). Il commento dice che i codici sono solo `g, kg, ml, l, pc`, ma `string` accetta qualsiasi testo. Ho messo in cima al file un tipo con solo quei cinque codici e l'ho usato sul parametro, lasciando `string` come tipo restituito:

```ts
type Unit = 'g' | 'kg' | 'ml' | 'l' | 'pc'

function formatUnit(unit: Unit): string {
```

Il controllo non ha stampato niente. Poi ho aggiunto in fondo al file una chiamata con un refuso, `formatUnit('kgg')`, e ho rifatto il controllo:

```
formatUnit.ts:13:12 - error TS2345: Argument of type '"kgg"' is not assignable to parameter of type 'Unit'.

13 formatUnit('kgg')
              ~~~~~

Found 1 error in formatUnit.ts:13
```

Con `string` la stessa chiamata non avrebbe dato errore: non l'ho provato, lo deduco dal passo 2, dove il parametro era `string`.

### Cosa non ho verificato

- Non ho provato `noImplicitAny` o `noEmitOnError` nominandoli in un `tsconfig.json`.
- Non ho scritto `'pz'` nel tipo restituito: è rimasto `string`.
- Non ho migrato il file dentro Orarium e non ho controllato l'uso di `formatUnit` in `IngredientList.jsx`.

## Cosa ho capito

Quando ho rinominato `formatUnit.js` in `formatUnit.ts`, TypeScript ha segnalato che il parametro `unit` non ha un tipo, anche se il commento JSDoc diceva `@param {string}`: perché non l'ha usato non l'ho verificato. Con `: string` sul parametro e sul ritorno l'errore è sparito, perché il tipo non viene più dedotto come `any`. Con `Unit` il parametro accetta solo i cinque codici: `'kgg'` dà errore, mentre con `string` non l'ho provato, lo deduco. Il tipo restituito è rimasto `string`.

## Fonti

- [Migrating from JavaScript](https://www.typescriptlang.org/docs/handbook/migrating-from-javascript.html), TypeScript Handbook (ultimo aggiornamento indicato: 9 dicembre 2026).
