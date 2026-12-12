# Lezione 13: strict nel tsconfig

**Data:** 11/12/2026
**Fonte:** [TSConfig Reference](https://www.typescriptlang.org/tsconfig/), TypeScript, sezioni «Strict» e «Strict Null Checks».

## Teoria

### L'idea in due righe

`strict` è un'opzione del `tsconfig.json`, il file con le impostazioni di TypeScript. Accende in una volta tutta una famiglia di controlli sui tipi, e `strictNullChecks` è una delle opzioni di questa famiglia.

### L'opzione strict

Accendere `strict` equivale ad accendere tutte le opzioni della famiglia strict. Poi si possono spegnere i singoli controlli, secondo necessità. La pagina avverte anche che le versioni future di TypeScript potrebbero aggiungere altri controlli più severi sotto `strict`, quindi un aggiornamento di TypeScript potrebbe far comparire nuovi errori di tipo nel programma.

### L'opzione strictNullChecks

Con `strictNullChecks` spento (`false`), `null` e `undefined` sono di fatto ignorati dal linguaggio, e la pagina dice che questo può portare a errori inattesi quando il programma gira. Con `strictNullChecks` acceso (`true`), `null` e `undefined` hanno tipi propri e distinti, e si ottiene un errore di tipo se si prova a usarli dove ci si aspetta un valore concreto.

La pagina porta anche un esempio con `users.find`, che non ho provato:

```ts
declare const loggedInUsername: string;

const users = [
  { name: "Oby", age: 12 },
  { name: "Heera", age: 32 },
];

const loggedInUser = users.find((u) => u.name === loggedInUsername);
console.log(loggedInUser.age);
```

Con `strictNullChecks` acceso, dice la pagina, compare un errore perché non c'è nessuna garanzia che `loggedInUser` esista prima di usarlo.

### In breve

| | strictNullChecks spento | strictNullChecks acceso |
|---|---|---|
| `null` e `undefined` | ignorati dal linguaggio | tipi propri e distinti |
| Usare un valore che può essere `null` senza controllarlo | nessun errore (passo 1 dell'esercizio) | errore (lezione 12, passo 1) |

## Dalla documentazione (parole originali)

Le frasi della pagina [TSConfig Reference](https://www.typescriptlang.org/tsconfig/), con la traduzione sotto ognuna.

### Strict

- "The strict flag enables a wide range of type checking behavior that results in stronger guarantees of program correctness. Turning this on is equivalent to enabling all of the strict mode family options, which are outlined below. You can then turn off individual strict mode family checks as needed."

  Traduzione: «L'opzione strict attiva un'ampia serie di controlli sui tipi che danno garanzie più forti sulla correttezza del programma. Accenderla equivale ad attivare tutte le opzioni della famiglia strict, elencate qui sotto. Poi si possono spegnere i singoli controlli della famiglia strict secondo necessità.»

- "Future versions of TypeScript may introduce additional stricter checking under this flag, so upgrades of TypeScript might result in new type errors in your program. When appropriate and possible, a corresponding flag will be added to disable that behavior."

  Traduzione: «Le versioni future di TypeScript potrebbero introdurre altri controlli più severi sotto questa opzione, quindi gli aggiornamenti di TypeScript potrebbero causare nuovi errori di tipo nel programma. Quando è opportuno e possibile, verrà aggiunta un'opzione corrispondente per disattivare quel comportamento.»

Accanto all'opzione la pagina indica «Recommended» e «Default: true». Nella voce «Related» elenca queste opzioni: `alwaysStrict`, `strictNullChecks`, `strictBindCallApply`, `strictBuiltinIteratorReturn`, `strictFunctionTypes`, `strictPropertyInitialization`, `noImplicitAny`, `noImplicitThis`, `useUnknownInCatchVariables`.

### Strict Null Checks

- "When strictNullChecks is false, null and undefined are effectively ignored by the language. This can lead to unexpected errors at runtime."

  Traduzione: «Quando strictNullChecks è false, null e undefined sono di fatto ignorati dal linguaggio. Questo può portare a errori inattesi quando il programma gira.»

- "When strictNullChecks is true, null and undefined have their own distinct types and you’ll get a type error if you try to use them where a concrete value is expected."

  Traduzione: «Quando strictNullChecks è true, null e undefined hanno tipi propri e distinti, e si ottiene un errore di tipo se si prova a usarli dove ci si aspetta un valore concreto.»

Per strictNullChecks la pagina indica «Recommended» e «Default: true if strict; false otherwise.», cioè vero se `strict` è acceso e falso altrimenti.

- "Setting strictNullChecks to true will raise an error that you have not made a guarantee that the loggedInUser exists before trying to use it."

  Traduzione: «Impostare strictNullChecks a true farà comparire un errore, perché non hai garantito che loggedInUser esista prima di usarlo.»

## Il mio esercizio

Ho usato il [TypeScript Playground](https://www.typescriptlang.org/play) (v6.0.3), dove `strict` è acceso. Per accendere e spegnere le opzioni ho usato il menu «TS Config» del Playground. Non ho provato un file `tsconfig.json` vero.

### Passo 1: spegnere strictNullChecks

Ho riscritto il codice del passo 1 della lezione 12:

```ts
function stampaFornitore(fornitore: string | null) {
  console.log(fornitore.toUpperCase());
}
```

Poi ho aperto il menu «TS Config» e ho spento `strictNullChecks`.

Il pannello Errors mostra «No errors». Nel codice non c'è nessuna sottolineatura rossa, nemmeno sotto `fornitore` nella riga 2.

![Errori con strictNullChecks spento](immagini/strictnullchecks-spento-errori.png)

Nel menu «TS Config», nella sezione «Type Checking», la casella di `strictNullChecks` è vuota. Le caselle di `strict`, `noImplicitAny`, `strictFunctionTypes` e `strictBindCallApply` sono spuntate.

![Il menu TS Config con strictNullChecks spento](immagini/strictnullchecks-spento-menu.png)

### Passo 2: il tipo con strictNullChecks spento

Passando il mouse su `fornitore` nel parametro, alla riga 1, il Playground mostra:

```
(parameter) fornitore: string
```

Nel codice il tipo scritto resta `string | null`.

![Tipo di fornitore con strictNullChecks spento](immagini/strictnullchecks-spento-tipo.png)

Alla fine ho riacceso `strictNullChecks`.

## Cosa ho capito

Con `strictNullChecks` spento il codice `fornitore.toUpperCase()` non dà nessun errore, e il mouse mostra `fornitore: string`: il `null` viene ignorato, anche se nel codice ho scritto `string | null`. Con `strictNullChecks` acceso l'errore torna, perché `null` è un tipo a parte e TypeScript me lo fa controllare. `strict` è una famiglia di opzioni: accendendo `strict` accendo anche `strictNullChecks`, e posso spegnerlo da solo nel menu.

## Fonti

- [TSConfig Reference](https://www.typescriptlang.org/tsconfig/), TypeScript. Il testo che ho usato non riporta una data di aggiornamento.
