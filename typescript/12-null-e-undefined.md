# Lezione 12: null e undefined con strictNullChecks

**Data:** 11/12/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezione «null and undefined».

## Teoria

### I due valori e l'opzione strictNullChecks

> "JavaScript has two primitive values used to signal absent or uninitialized value: null and undefined."

Traduzione: «JavaScript ha due valori primitivi per indicare un valore assente o non inizializzato: null e undefined.»

> "TypeScript has two corresponding types by the same names. How these types behave depends on whether you have the strictNullChecks option on."

Traduzione: «TypeScript ha due tipi corrispondenti con gli stessi nomi. Come si comportano questi tipi dipende dal fatto che l'opzione strictNullChecks sia accesa.»

### Con strictNullChecks acceso

> "With strictNullChecks on, when a value is null or undefined, you will need to test for those values before using methods or properties on that value. Just like checking for undefined before using an optional property, we can use narrowing to check for values that might be null:"

Traduzione: «Con strictNullChecks acceso, quando un valore è null o undefined, devi controllarlo prima di usare metodi o proprietà su quel valore. Come si controlla undefined prima di usare una proprietà opzionale, possiamo usare il restringimento per controllare i valori che potrebbero essere null:»

```ts
function doSomething(x: string | null) {
  if (x === null) {
    // do nothing
  } else {
    console.log("Hello, " + x.toUpperCase());
  }
}
```

### Con strictNullChecks spento

> "With strictNullChecks off, values that might be null or undefined can still be accessed normally, and the values null and undefined can be assigned to a property of any type. This is similar to how languages without null checks (e.g. C#, Java) behave. The lack of checking for these values tends to be a major source of bugs; we always recommend people turn strictNullChecks on if it’s practical to do so in their codebase."

Traduzione: «Con strictNullChecks spento, i valori che potrebbero essere null o undefined si possono comunque usare normalmente, e i valori null e undefined si possono assegnare a una proprietà di qualsiasi tipo. È simile a come si comportano i linguaggi senza controlli sui null (per esempio C#, Java). La mancanza di controllo su questi valori tende a essere una fonte importante di errori; consigliamo sempre di accendere strictNullChecks se è praticabile nel proprio codice.»

Non ho provato strictNullChecks spento: nel Playground ho `strict` acceso e non ho cambiato le opzioni.

### Il suffisso !

> "TypeScript also has a special syntax for removing null and undefined from a type without doing any explicit checking. Writing ! after any expression is effectively a type assertion that the value isn’t null or undefined:"

Traduzione: «TypeScript ha anche una sintassi speciale per togliere null e undefined da un tipo senza fare nessun controllo esplicito. Scrivere ! dopo un'espressione è in pratica un'asserzione di tipo che dice che il valore non è null né undefined:»

```ts
function liveDangerously(x?: number | null) {
  // No error
  console.log(x!.toFixed());
}
```

> "Just like other type assertions, this doesn’t change the runtime behavior of your code, so it’s important to only use ! when you know that the value can’t be null or undefined."

Traduzione: «Come le altre asserzioni di tipo, non cambia il comportamento del codice quando gira, quindi è importante usare ! solo quando si sa che il valore non può essere null o undefined.»

Non l'ho provato.

## Il mio esercizio

Ho usato il [TypeScript Playground](https://www.typescriptlang.org/play) (v6.0.3) con `strict` acceso.

### Passo 1: usare un valore che può essere null senza controllarlo

```ts
function stampaFornitore(fornitore: string | null) {
  console.log(fornitore.toUpperCase());
}
```

Il pannello Errors mostra un errore. La sottolineatura rossa è sotto `fornitore` nella riga 2, prima di `.toUpperCase()`. Il messaggio è:

```
'fornitore' is possibly 'null'.
```

![Errore sul valore che può essere null](immagini/errore-valore-possibilmente-null.png)

### Passo 2: controllare null prima di usarlo

```ts
function stampaFornitore(fornitore: string | null) {
  if (fornitore === null) {
    console.log(fornitore);
  } else {
    console.log(fornitore.toUpperCase());
  }
}
```

Passando il mouse su `fornitore` nella riga 3, nel ramo `if`, il Playground mostra:

```
(parameter) fornitore: null
```

![Nel ramo if, fornitore è null](immagini/tipo-nel-ramo-if-null.png)

Passando il mouse su `fornitore` nella riga 5, nel ramo `else`, il Playground mostra:

```
(parameter) fornitore: string
```

![Nel ramo else, fornitore è string](immagini/tipo-nel-ramo-else-non-null.png)

## Cosa ho capito

Con `string | null` il valore può essere una stringa oppure `null`, e TypeScript non mi lascia usare `toUpperCase` finché non controllo. Con `if (fornitore === null)` il controllo restringe il tipo: nel ramo `if` il valore è `null`, nel ramo `else` è `string`, quindi `toUpperCase` funziona solo lì.

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 9 dicembre 2026).
