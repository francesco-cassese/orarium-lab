# Lezione 15: i generics

**Data:** 11/12/2026
**Fonte:** [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html), TypeScript Handbook, sezioni «Hello World of Generics» e «Working with Generic Type Variables».

## Teoria

### L'idea in due righe

Un generic è una funzione che lavora con tanti tipi diversi senza perdere l'informazione su quale tipo sta usando. Funziona con una variabile di tipo: un segnaposto per un tipo, scritto tra `<` e `>`, come `<Type>`.

### Con any si perde il tipo

Senza i generics ci sono due strade. La prima è dare alla funzione un tipo preciso. Esempio della pagina:

```ts
function identity(arg: number): number {
  return arg;
}
```

La seconda è usare `any`. Esempio della pagina:

```ts
function identity(arg: any): any {
  return arg;
}
```

Con `any` la funzione accetta qualsiasi tipo, ma quando restituisce il valore si perde l'informazione su quale fosse il tipo. Se si passa un numero, l'unica informazione è che potrebbe tornare un tipo qualsiasi.

### Una variabile per i tipi

La pagina propone un modo per catturare il tipo dell'argomento e usarlo anche per indicare che cosa viene restituito: una variabile di tipo, cioè una variabile che lavora sui tipi invece che sui valori. Esempio della pagina:

```ts
function identity<Type>(arg: Type): Type {
  return arg;
}
```

`Type` cattura il tipo fornito da chi usa la funzione (per esempio `number`) e viene usato di nuovo come tipo restituito. Quindi lo stesso tipo è usato per l'argomento e per il valore restituito.

### Come si chiama la funzione

La pagina mostra due modi di chiamarla. Nel primo si scrive il tipo a mano tra `<` e `>`:

```ts
let output = identity<string>("myString");
```

Nel secondo, che la pagina dice essere forse il più comune, il tipo lo imposta il compilatore da solo in base al valore passato (la pagina lo chiama «inferenza dell'argomento di tipo»):

```ts
let output = identity("myString");
```

### Usare la variabile dentro la funzione

Dentro la funzione si può usare solo ciò che vale per qualsiasi tipo. Se si prova a leggere `.length` di `arg`, il compilatore dà un errore, perché `Type` sta al posto di qualsiasi tipo e chi usa la funzione potrebbe aver passato un numero, che non ha `.length`. Esempio della pagina:

```ts
function loggingIdentity<Type>(arg: Type): Type {
  console.log(arg.length);
  return arg;
}
```

Per far funzionare la funzione su array di `Type`, la pagina scrive `Type[]` al posto di `Type`, e gli array hanno `.length`:

```ts
function loggingIdentity<Type>(arg: Type[]): Type[] {
  console.log(arg.length);
  return arg;
}
```

### In breve

| | `any` | variabile di tipo `<Type>` |
|---|---|---|
| Cosa accetta la funzione | qualsiasi tipo | qualsiasi tipo |
| Cosa si sa del valore restituito | niente: potrebbe essere un tipo qualsiasi | ha lo stesso tipo dell'argomento |
| Nell'esercizio | passo 1 | passi 2, 3 e 4 |

## Dalla documentazione (parole originali)

Le frasi della pagina [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html), con la traduzione sotto ognuna.

### Hello World of Generics

- "While using any is certainly generic in that it will cause the function to accept any and all types for the type of arg, we actually are losing the information about what that type was when the function returns. If we passed in a number, the only information we have is that any type could be returned."

  Traduzione: «Usare any è certamente generico, perché fa accettare alla funzione qualsiasi tipo per arg, ma in realtà perdiamo l'informazione su quale fosse quel tipo quando la funzione restituisce il valore. Se passiamo un numero, l'unica informazione che abbiamo è che potrebbe essere restituito un tipo qualsiasi.»

- "Instead, we need a way of capturing the type of the argument in such a way that we can also use it to denote what is being returned. Here, we will use a type variable, a special kind of variable that works on types rather than values."

  Traduzione: «Ci serve invece un modo per catturare il tipo dell'argomento in modo da poterlo usare anche per indicare che cosa viene restituito. Qui useremo una variabile di tipo, un tipo speciale di variabile che lavora sui tipi invece che sui valori.»

- "We’ve now added a type variable Type to the identity function. This Type allows us to capture the type the user provides (e.g. number), so that we can use that information later. Here, we use Type again as the return type. On inspection, we can now see the same type is used for the argument and the return type. This allows us to traffic that type information in one side of the function and out the other."

  Traduzione: «Ora abbiamo aggiunto alla funzione identity una variabile di tipo, Type. Questo Type ci permette di catturare il tipo fornito da chi usa la funzione (per esempio number), così da poter usare quell'informazione più avanti. Qui usiamo di nuovo Type come tipo restituito. Guardando bene, ora si vede che lo stesso tipo è usato per l'argomento e per il valore restituito. Questo ci permette di far passare l'informazione sul tipo da un lato della funzione e farla uscire dall'altro.»

- "The second way is also perhaps the most common. Here we use type argument inference — that is, we want the compiler to set the value of Type for us automatically based on the type of the argument we pass in:"

  Traduzione: «Il secondo modo è anche forse il più comune. Qui usiamo l'inferenza dell'argomento di tipo, cioè vogliamo che il compilatore imposti per noi il valore di Type automaticamente in base al tipo dell'argomento che passiamo.»

Nel primo modo, che la pagina mostra subito prima, il tipo si scrive a mano tra le parentesi angolari, come in `identity<string>("myString")`.

### Working with Generic Type Variables

- "When we do, the compiler will give us an error that we’re using the .length member of arg, but nowhere have we said that arg has this member. Remember, we said earlier that these type variables stand in for any and all types, so someone using this function could have passed in a number instead, which does not have a .length member."

  Traduzione: «Quando lo facciamo, il compilatore ci dà un errore perché usiamo il membro .length di arg, ma da nessuna parte abbiamo detto che arg ha questo membro. Ricordiamo che, come abbiamo detto prima, queste variabili di tipo stanno al posto di qualsiasi tipo, quindi chi usa la funzione potrebbe aver passato invece un numero, che non ha un membro .length.»

- "You can read the type of loggingIdentity as “the generic function loggingIdentity takes a type parameter Type, and an argument arg which is an array of Types, and returns an array of Types.” If we passed in an array of numbers, we’d get an array of numbers back out, as Type would bind to number."

  Traduzione: «Il tipo di loggingIdentity si può leggere così: "la funzione generica loggingIdentity prende un parametro di tipo Type e un argomento arg che è un array di Type, e restituisce un array di Type". Se passassimo un array di numeri, riavremmo indietro un array di numeri, perché Type si legherebbe a number.»

### Parti della pagina che non ho provato

La pagina continua con parti che non ho provato. Sulle classi dice:

- "In addition to generic interfaces, we can also create generic classes. Note that it is not possible to create generic enums and namespaces."

  Traduzione: «Oltre alle interfacce generiche, possiamo creare anche classi generiche. Si noti che non è possibile creare enum e namespace generici.»

Sui vincoli, cioè sul modo di chiedere che il tipo abbia almeno una certa proprietà:

- "As long as the type has this member, we’ll allow it, but it’s required to have at least this member. To do so, we must list our requirement as a constraint on what Type can be."

  Traduzione: «Finché il tipo ha questo membro lo permettiamo, ma è obbligato ad avere almeno questo membro. Per farlo dobbiamo indicare il nostro requisito come un vincolo su ciò che Type può essere.»

Sulle annotazioni di varianza, l'ultima sezione:

- "This is an advanced feature for solving a very specific problem, and should only be used in situations where you’ve identified a reason to use it"

  Traduzione: «Questa è una funzione avanzata per risolvere un problema molto specifico, e dovrebbe essere usata solo nelle situazioni in cui si è individuato un motivo per usarla.»

## Il mio esercizio

Ho usato il [TypeScript Playground](https://www.typescriptlang.org/play) (v6.0.3), dove `strict` è acceso. Ho riscritto gli esempi della pagina con una stringa del mio progetto, `"farina"`. In due passi il pannello Errors non è nell'inquadratura: lì scrivo solo il tipo mostrato dal mouse.

### Passo 1: any

```ts
function identity(arg: any): any {
  return arg;
}

const risultato = identity("farina");
```

Passando il mouse su `risultato`, alla riga 5, il Playground mostra:

```
const risultato: any
```

![Il tipo di risultato con any](immagini/generics-any.png)

### Passo 2: la variabile di tipo

Ho sostituito la funzione con la versione generica:

```ts
function identity<Type>(arg: Type): Type {
  return arg;
}

const risultato = identity("farina");
```

Il mouse su `risultato` mostra:

```
const risultato: "farina"
```

Non è il `string` che mi aspettavo dalla pagina: la pagina scrive il suo esempio con `let`, mentre io avevo scritto `const`.

![Il tipo ricavato con const](immagini/generics-tipo-ricavato.png)

Ho cambiato la riga 5 in `let risultato = identity("farina");` e il mouse mostra:

```
let risultato: string
```

![Il tipo ricavato con let](immagini/generics-tipo-let.png)

Con `const` compare il valore preciso, con `let` compare `string`, come nella lezione 10. La pagina non spiega questa differenza, e non l'ho cercata altrove.

### Passo 3: il tipo scritto a mano e sbagliato

Sotto il codice del passo 2 ho aggiunto una riga, alla 7:

```ts
const sbagliato = identity<number>("farina");
```

Compare una sottolineatura rossa sotto `"farina"`, e il pannello Errors mostra un errore:

```
Argument of type 'string' is not assignable to parameter of type 'number'.
```

![Il tipo number scritto a mano con una stringa](immagini/generics-tipo-sbagliato.png)

### Passo 4: .length e gli array

Ho scritto la funzione della pagina che legge `.length` su un `Type` qualsiasi:

```ts
function loggingIdentity<Type>(arg: Type): Type {
  console.log(arg.length);
  return arg;
}
```

Compare una sottolineatura rossa sotto `length`, alla riga 2, e il pannello Errors mostra un errore:

```
Property 'length' does not exist on type 'Type'.
```

![Errore su length con un Type qualsiasi](immagini/generics-length-errore.png)

Poi ho scritto la versione per gli array e l'ho chiamata con `[1, 2, 3]`:

```ts
function loggingIdentity<Type>(arg: Type[]): Type[] {
  console.log(arg.length);
  return arg;
}

const elenco = loggingIdentity([1, 2, 3]);
```

Il mouse su `elenco` mostra:

```
const elenco: number[]
```

Nella stessa inquadratura il pannello Errors mostra «No errors».

![Il tipo di elenco e il pannello Errors senza errori](immagini/generics-array.png)

### Cosa non ho verificato

- Non ho provato le interfacce e le classi generiche, i vincoli con `extends`, i valori di default dei parametri di tipo e le annotazioni di varianza.
- Non ho usato i generics dentro Orarium.
- Per `any` e per `Type` senza `[]` non ho mostrato il pannello Errors nei passi 1 e 2.

## Cosa ho capito

Con `any` il risultato è `any`: TypeScript non sa più che il valore era una stringa. Con `<Type>` il tipo che passo entra nella funzione e torna indietro, quindi `identity("farina")` mi dà un tipo legato a `"farina"` o a `string`. `<Type>` dopo il nome della funzione dichiara questa variabile di tipo. `arg.length` dava errore perché `Type` può essere qualsiasi tipo, anche un `number`, che non ha `length`. Con `Type[]` il parametro è un array, e gli array hanno `length`: così `.length` non dà più errore e `elenco` diventa `number[]`.

## Fonti

- [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html), TypeScript Handbook (ultimo aggiornamento indicato: 9 dicembre 2026).
