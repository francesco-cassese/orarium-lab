# Lezione 16: le props e useState di React con TypeScript

**Data:** 12/12/2026
**Fonte:** [Using TypeScript](https://react.dev/learn/typescript), documentazione di React (versione 19.3), sezioni «Adding TypeScript to an existing React project», «TypeScript with React Components» e «useState».

## Teoria

### L'idea in due righe

Un componente React riceve dei valori da fuori, le **props**, e può tenere dei valori suoi che cambiano, lo **stato**. TypeScript può controllare i tipi di entrambi mentre si scrive il codice, senza far partire l'app.

### Cosa serve per cominciare

- I tipi di React non sono dentro TypeScript: stanno nel pacchetto `@types/react`. Sono le definizioni di tipo di React, cioè dicono a TypeScript quali funzioni ha React e che valori accettano.
- Un file che contiene JSX deve finire in `.tsx`, non in `.ts`. JSX è il codice che sembra HTML dentro JavaScript, come `<li>{name}</li>`.
- Nel `tsconfig.json`, il file con le impostazioni di TypeScript, l'opzione `jsx` deve avere un valore valido, e `lib` deve includere `dom` (se `lib` non c'è, `dom` è già incluso).

Il comando della pagina per installare i tipi:

```
pnpm install --save-dev @types/react @types/react-dom
```

### Props = i valori che si passano al componente

Le props sono i valori che si scrivono nel tag, come `title="I'm a button"` in `<MyButton title="I'm a button" />`. Il componente li riceve e TypeScript permette di dire che tipo deve avere ognuno.

**Analogia (mia, non della documentazione): i parametri di una funzione.**
Quando si chiama una funzione si passano dei valori, e si può dare un tipo a ogni parametro. Con le props è lo stesso: ogni prop ha il suo tipo e TypeScript controlla il valore che si passa.
Dove l'analogia si ferma: le props non si passano tra parentesi, ma come attributi del tag (`title="…"`).

Il primo modo, quello più semplice, scrive il tipo nella riga (esempio della pagina):

```tsx
function MyButton({ title }: { title: string }) {
  return (
    <button>{title}</button>
  );
}

export default function MyApp() {
  return (
    <div>
      <h1>Welcome to my app</h1>
      <MyButton title="I'm a button" />
    </div>
  );
}
```

`{ title }` prende il valore della prop. Dopo i due punti, `{ title: string }` dice che `title` deve essere un testo. Se si passa un numero, TypeScript segnala l'errore prima di far partire l'app.

Quando i campi diventano alcuni, la pagina propone di dare un nome all'elenco con un'`interface` o con un `type`. Nell'esempio della pagina l'elenco si chiama `MyButtonProps`, ha un campo in più, `disabled`, e sopra ogni campo c'è un commento con `/** … */`:

```tsx
interface MyButtonProps {
  /** The text to display inside the button */
  title: string;
  /** Whether the button can be interacted with */
  disabled: boolean;
}

function MyButton({ title, disabled }: MyButtonProps) {
  return (
    <button disabled={disabled}>{title}</button>
  );
}

export default function MyApp() {
  return (
    <div>
      <h1>Welcome to my app</h1>
      <MyButton title="I'm a disabled button" disabled={true}/>
    </div>
  );
}
```

Qui, invece di scrivere i tipi nella riga, si scrive solo il nome `MyButtonProps` dopo i due punti. Ogni riga dell'elenco è un campo con il suo tipo.

### useState = un valore che il componente ricorda

`useState` è una funzione di React, che la pagina chiama «Hook». Tiene un valore dentro il componente, lo stato, e dà anche la funzione per cambiarlo. In `const [enabled, setEnabled] = useState(false)`, `enabled` è il valore, `setEnabled` è la funzione per cambiarlo e `false` è il valore di partenza.

Per dare un tipo allo stato ci sono due modi.

**Primo modo: lasciar fare a TypeScript.** Guarda il valore di partenza, `false`, e ricava da solo che lo stato è un `boolean` («ricavare il tipo» vuol dire questo). Esempio della pagina:

```ts
// Infer the type as "boolean"
const [enabled, setEnabled] = useState(false);
```

**Secondo modo: scrivere il tipo.** Si scrive tra `<` e `>`, come i generics della lezione 15. Esempio della pagina:

```ts
// Explicitly set the type to "boolean"
const [enabled, setEnabled] = useState<boolean>(false);
```

Per `boolean` non cambia niente. Il secondo modo è utile, dice la pagina, quando lo stato è un tipo unione, come questo `Status` fatto di quattro valori precisi (lezioni 9 e 10):

```ts
type Status = "idle" | "loading" | "success" | "error";

const [status, setStatus] = useState<Status>("idle");
```

Con `useState<Status>` lo stato può valere solo uno di quei quattro valori.

### Dove si vedono gli errori

I piccoli editor online dentro la pagina di React fanno girare il codice ma non controllano i tipi, quindi non mostrano errori di tipo. Serve un posto che controlla i tipi: la pagina cita il TypeScript Playground. Nell'esercizio ho usato `tsc` e VS Code.

### In breve

| | Props | useState |
|---|---|---|
| Cos'è | i valori che si passano al componente | il valore che il componente ricorda e può cambiare |
| Come si dà il tipo | dopo i due punti, nella riga o con un'`interface` | lo ricava TypeScript dal valore di partenza, oppure si scrive tra `<` e `>` |
| Cosa succede se sbaglio | errore sulla prop (passi 3 e 4 dell'esercizio) | errore sulla funzione che cambia lo stato, come `setStatus` (passo 5) |

## Dalla documentazione (parole originali)

Le frasi della pagina [Using TypeScript](https://react.dev/learn/typescript), con la traduzione sotto ognuna.

### Adding TypeScript to an existing React project

- "To install the latest version of React’s type definitions:"

  Traduzione: «Per installare l'ultima versione delle definizioni di tipo di React:»
- "dom must be included in lib (Note: If no lib option is specified, dom is included by default)."

  Traduzione: «dom deve essere incluso in lib (nota: se non è indicata nessuna opzione lib, dom è incluso per impostazione predefinita).»
- "jsx must be set to one of the valid options. preserve should suffice for most applications. If you’re publishing a library, consult the jsx documentation on what value to choose."

  Traduzione: «jsx deve essere impostata a una delle opzioni valide. preserve dovrebbe bastare per la maggior parte delle applicazioni. Se pubblichi una libreria, consulta la documentazione di jsx per scegliere il valore.»

### TypeScript with React Components

- "Every file containing JSX must use the .tsx file extension. This is a TypeScript-specific extension that tells TypeScript that this file contains JSX."

  Traduzione: «Ogni file che contiene JSX deve usare l'estensione .tsx. È un'estensione specifica di TypeScript che dice a TypeScript che quel file contiene JSX.»
- "Writing TypeScript with React is very similar to writing JavaScript with React. The key difference when working with a component is that you can provide types for your component’s props. These types can be used for correctness checking and providing inline documentation in editors."

  Traduzione: «Scrivere TypeScript con React è molto simile a scrivere JavaScript con React. La differenza principale, quando si lavora con un componente, è che si possono dare dei tipi alle props del componente. Questi tipi servono a controllare la correttezza e a fornire documentazione direttamente negli editor.»
- "This inline syntax is the simplest way to provide types for a component, though once you start to have a few fields to describe it can become unwieldy. Instead, you can use an interface or type to describe the component’s props:"

  Traduzione: «Questa sintassi nella riga è il modo più semplice per dare dei tipi a un componente, ma quando i campi da descrivere diventano alcuni può diventare scomoda. In alternativa puoi usare un'interface o un type per descrivere le props del componente:»
- "These sandboxes can handle TypeScript code, but they do not run the type-checker. This means you can amend the TypeScript sandboxes to learn, but you won’t get any type errors or warnings. To get type-checking, you can use the TypeScript Playground or use a more fully-featured online sandbox."

  Traduzione: «Questi sandbox sanno gestire codice TypeScript, ma non eseguono il controllo dei tipi. Quindi puoi modificare i sandbox TypeScript per imparare, ma non avrai errori o avvisi di tipo. Per avere il controllo dei tipi puoi usare il TypeScript Playground o un sandbox online più completo.»

### Example Hooks: useState

- "The useState Hook will re-use the value passed in as the initial state to determine what the type of the value should be."

  Traduzione: «L'Hook useState riusa il valore passato come stato iniziale per stabilire quale deve essere il tipo del valore.»
- "This will assign the type of boolean to enabled, and setEnabled will be a function accepting either a boolean argument, or a function that returns a boolean. If you want to explicitly provide a type for the state, you can do so by providing a type argument to the useState call:"

  Traduzione: «Questo assegna il tipo boolean a enabled, e setEnabled sarà una funzione che accetta un argomento boolean oppure una funzione che restituisce un boolean. Se vuoi indicare esplicitamente un tipo per lo stato, puoi farlo passando un argomento di tipo alla chiamata di useState:»
- "This isn’t very useful in this case, but a common case where you may want to provide a type is when you have a union type. For example, status here can be one of a few different strings:"

  Traduzione: «In questo caso non è molto utile, ma un caso comune in cui si può voler indicare un tipo è quando si ha un tipo unione. Per esempio, qui status può essere una tra poche stringhe diverse:»

### Parti della pagina che non ho provato

Le riporto solo per sapere che esistono.

- useReducer: "The useReducer Hook is a more complex Hook that takes a reducer function and an initial state. The types for the reducer function are inferred from the initial state."

  Traduzione: «L'Hook useReducer è un Hook più complesso, che prende una funzione riduttore e uno stato iniziale. I tipi della funzione riduttore sono ricavati dallo stato iniziale.»
- DOM Events: "When working with DOM events in React, the type of the event can often be inferred from the event handler. However, when you want to extract a function to be passed to an event handler, you will need to explicitly set the type of the event."

  Traduzione: «Quando si lavora con gli eventi del DOM in React, il tipo dell'evento spesso si può ricavare dal gestore dell'evento. Quando però si vuole estrarre una funzione da passare a un gestore, bisogna indicare esplicitamente il tipo dell'evento.»
- Children: "There are two common paths to describing the children of a component. The first is to use the React.ReactNode type, which is a union of all the possible types that can be passed as children in JSX:"

  Traduzione: «Ci sono due strade comuni per descrivere i figli di un componente. La prima è usare il tipo React.ReactNode, che è un'unione di tutti i tipi possibili che si possono passare come figli in JSX:»## Il mio esercizio

Ho fatto l'esercizio in una cartella di prova, `prova-react`, fuori da Orarium e da questo repository, con TypeScript 7.0.2 da riga di comando. I risultati dei comandi sono testo copiato, senza il percorso della cartella. Ho scritto i file con VS Code, che mostra gli errori in rosso con i messaggi in italiano, mentre `tsc` li scrive in inglese.

### Passo 1: la cartella e i pacchetti

Ho inizializzato il progetto con `pnpm init` e ho installato il compilatore e i tipi di React:

```
pnpm add -D typescript @types/react
```

Il comando ha installato:

```
devDependencies:
+ @types/react 19.3.3
+ typescript 7.0.2
```

Non ho installato `react`: nell'esercizio controllo solo i tipi e non eseguo nessun componente.

### Passo 2: le props scritte nella riga

Ho creato il file `IngredientRow.tsx`:

```tsx
function IngredientRow({ name }: { name: string }) {
  return <li>{name}</li>;
}

export default function IngredientList() {
  return (
    <ul>
      <IngredientRow name="farina" />
    </ul>
  );
}
```

Ho controllato i tipi. Il comando non ha stampato niente e il codice d'uscita è 0:

```
pnpm exec tsc --noEmit --jsx react-jsx --pretty false IngredientRow.tsx
$LASTEXITCODE
0
```

La pagina dice che `jsx` deve avere un valore valido e che `preserve` basta per la maggior parte delle applicazioni; io ho scritto `--jsx react-jsx` sulla riga di comando.

### Passo 3: una prop sbagliata e una mancante

Dentro `<ul>`, sotto la riga con `"farina"`, ho aggiunto due righe sbagliate:

```tsx
      <IngredientRow name={5} />
      <IngredientRow />
```

`tsc` ha stampato due errori:

```
IngredientRow.tsx(9,22): error TS2322: Type 'number' is not assignable to type 'string'.
IngredientRow.tsx(10,8): error TS2741: Property 'name' is missing in type '{}' but required in type '{ name: string; }'.
```

In VS Code le due righe sono sottolineate in rosso, con i messaggi «Il tipo 'number' non è assegnabile al tipo 'string'.» e «La proprietà 'name' manca nel tipo '{}', ma è obbligatoria nel tipo '{ name: string; }'.»

![Gli errori delle props in VS Code](immagini/react-errori-vscode.png)

### Passo 4: l'interface e l'unione

Ho sostituito il file con una versione che descrive le props con un'`interface`, con `unit` limitata a cinque valori:

```tsx
interface IngredientRowProps {
  name: string;
  unit: "g" | "kg" | "ml" | "l" | "pc";
}

function IngredientRow({ name, unit }: IngredientRowProps) {
  return <li>{name} ({unit})</li>;
}

export default function IngredientList() {
  return (
    <ul>
      <IngredientRow name="farina" unit="kg" />
      <IngredientRow name="uova" unit="mg" />
    </ul>
  );
}
```

La riga con `unit="mg"` è sbagliata di proposito. `tsc` ha stampato un solo errore, alla riga 14:

```
IngredientRow.tsx(14,34): error TS2322: Type '"mg"' is not assignable to type '"g" | "kg" | "l" | "ml" | "pc"'.
```

Nell'errore di `tsc` i valori sono elencati in un ordine diverso da quello in cui li ho scritti. In VS Code `unit="mg"` è sottolineato e il messaggio dice «Il tipo '"mg"' non è assegnabile al tipo '"g" | "kg" | "ml" | "l" | "pc"'.»

![L'errore sul valore fuori dall'unione](immagini/react-props-interface-errore.png)

### Passo 5: useState

Ho sostituito il file con questo, dove le due chiamate sbagliate stanno dentro una funzione che nessuno richiama:

```tsx
import { useState } from "react";

type Status = "idle" | "loading" | "success" | "error";

export default function Prova() {
  const [enabled, setEnabled] = useState(false);
  const [status, setStatus] = useState<Status>("idle");

  function provaErrori() {
    setEnabled("si");
    setStatus("pippo");
  }

  return <p onClick={provaErrori}>{String(enabled)} {status}</p>;
}
```

`tsc` ha stampato due errori:

```
IngredientRow.tsx(10,16): error TS2345: Argument of type '"si"' is not assignable to parameter of type 'SetStateAction<boolean>'.
IngredientRow.tsx(11,15): error TS2345: Argument of type '"pippo"' is not assignable to parameter of type 'SetStateAction<Status>'.
```

In VS Code le due chiamate sono sottolineate, con i messaggi «L'argomento di tipo '"si"' non è assegnabile al parametro di tipo 'SetStateAction<boolean>'.» e «L'argomento di tipo '"pippo"' non è assegnabile al parametro di tipo 'SetStateAction<Status>'.»

![Gli errori di useState in VS Code](immagini/react-usestate-errori.png)

Passando il mouse su `enabled` nella riga del `return`, VS Code mostra:

```
const enabled: boolean
```

![Il tipo di enabled](immagini/react-usestate-tipo.png)

### Cosa non ho verificato

- Non ho eseguito nessun componente e non ho installato `react` né `@types/react-dom`: ho controllato solo i tipi.
- Non ho provato `--jsx preserve`, che la pagina indica come valore sufficiente per la maggior parte delle applicazioni.
- Non ho provato `useReducer`, `useContext`, `useMemo`, `useCallback`, i tipi degli eventi, i figli di un componente e le props di stile.
- Non ho provato i tipi in Orarium.

## Cosa ho capito

I tipi delle props servono a dire quale valore deve avere ogni prop. Se scrivo `name={5}`, TypeScript dice che è sbagliato, perché `name` deve essere un testo. Se non scrivo `name` per niente, TypeScript dice che manca. Vedo l'errore mentre scrivo, senza far partire l'app.

Per `unit` ho usato l'unione `"g" | "kg" | "ml" | "l" | "pc"`. Se scrivo `unit="mg"`, TypeScript dà errore, perché `"mg"` non è nella lista.

Con `useState<Status>("idle")` il tipo lo scrivo io: la pagina dice che è un caso comune quando lo stato è un tipo unione, come le quattro stringhe di `Status`. Nell'esercizio ho visto che `setStatus("pippo")` dà errore. Non ho provato cosa ricava TypeScript scrivendo `useState("idle")` senza il tipo.

## Fonti

- [Using TypeScript](https://react.dev/learn/typescript), documentazione di React, versione 19.3. Il testo che ho usato non riporta una data di aggiornamento.
