# Lezione 18: il tipo unknown

**Data:** 12/12/2026
**Fonte:** [More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions), TypeScript Handbook, sezione «Other Types to Know About», sottosezione «unknown».

## Teoria

### L'idea in due righe

`unknown` è un tipo che rappresenta qualsiasi valore, come `any`, ma è più sicuro: con un valore di tipo `unknown` non è permesso fare niente.

### `any` e `unknown` a confronto

L'esempio della pagina mette a confronto le due funzioni:

```ts
function f1(a: any) {
  a.b(); // OK
}
function f2(a: unknown) {
  a.b();
'a' is of type 'unknown'.
}
```

Con `any`, la riga `a.b()` viene accettata. Con `unknown`, TypeScript segnala che `a` è di tipo `unknown`.

### Una funzione che restituisce `unknown`

La pagina mostra anche una funzione che restituisce un valore di tipo `unknown`:

```ts
function safeParse(s: string): unknown {
  return JSON.parse(s);
}

// Need to be careful with 'obj'!
const obj = safeParse(someRandomString);
```

La funzione restituisce il risultato di `JSON.parse` dichiarando che il suo tipo è `unknown`. Il commento nel codice della pagina avverte di fare attenzione a `obj`.

### Quando è utile

La pagina dice che `unknown` è utile per descrivere le funzioni, perché permette di scrivere funzioni che accettano qualsiasi valore senza poter usare quel valore nel corpo della funzione.

### In breve

| | Cosa dice la pagina |
|---|---|
| Che cos'è | un tipo che rappresenta qualsiasi valore |
| Differenza da `any` | è più sicuro: con un valore `unknown` non è permesso fare niente |
| Errore che compare | `'a' is of type 'unknown'.` |
| Dove è utile | funzioni che accettano qualsiasi valore, funzioni che restituiscono un valore di tipo `unknown` |

## Dalla documentazione (parole originali)

Le frasi della pagina [More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions), con la traduzione sotto ognuna.

### unknown

- "The unknown type represents any value. This is similar to the any type, but is safer because it's not legal to do anything with an unknown value:"

  Traduzione: «Il tipo `unknown` rappresenta qualsiasi valore. È simile al tipo `any`, ma è più sicuro, perché non è legale fare niente con un valore `unknown`:»

- "This is useful when describing function types because you can describe functions that accept any value without having any values in your function body."

  Traduzione: «Questo è utile quando si descrivono i tipi delle funzioni, perché si possono descrivere funzioni che accettano qualsiasi valore senza avere nessun valore nel corpo della funzione.»

- "Conversely, you can describe a function that returns a value of unknown type:"

  Traduzione: «All'inverso, si può descrivere una funzione che restituisce un valore di tipo `unknown`:»

Nell'esercizio ho scritto `leggiRisposta` al posto di `safeParse`, con lo stesso corpo.

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), che ha `strict` acceso.

### `any` contro `unknown`

Ho scritto le due funzioni della pagina:

```ts
function f1(a: any) {
  a.b();
}
function f2(a: unknown) {
  a.b();
}
```

La sottolineatura è solo nella funzione con `unknown`, sotto `a` nella riga 5. Il messaggio è:

```
'a' is of type 'unknown'.
```

Nella funzione con `any` non c'è nessun errore.

![Errore solo nella funzione con unknown: 'a' is of type 'unknown'](immagini/unknown-errore-su-unknown.png)

### Una risposta di tipo `unknown`

Ho cancellato tutto e ho scritto una funzione come `safeParse` della pagina, con un testo come quello di una risposta:

```ts
function leggiRisposta(testo: string): unknown {
  return JSON.parse(testo);
}
const risposta = leggiRisposta('{"nome":"Farina","prezzo":2.5}');
```

Passando il mouse su `risposta`, il Playground mostra `const risposta: unknown`.

![Il tipo di risposta è unknown](immagini/unknown-tipo-risposta.png)

Poi ho aggiunto una riga che legge un campo:

```ts
risposta.nome;
```

La sottolineatura è sotto `risposta`. Il messaggio è:

```
'risposta' is of type 'unknown'.
```

![Errore: risposta è di tipo unknown](immagini/unknown-errore-risposta.png)

### Assegnare un valore unknown a una variabile con un tipo

Ho tolto la riga `risposta.nome;` e ho aggiunto un tipo con una variabile che lo usa:

```ts
type Ingrediente = { nome: string; prezzo: number };
const ingrediente: Ingrediente = risposta;
```

L'errore è sulla riga dell'assegnazione. Il messaggio è:

```
Type 'unknown' is not assignable to type 'Ingrediente'.
```

![Errore: unknown non è assegnabile a Ingrediente](immagini/unknown-non-assegnabile.png)

## Cosa ho capito

- Ho capito che `unknown` è come `any` nel senso che accetta qualsiasi valore, ma è più severo: con `any` la riga `a.b()` era accettata, con `unknown` no. Con `unknown` danno errore anche `risposta.nome` e l'assegnazione a `Ingrediente`.
- Non mi è chiaro: come si fa a usare il contenuto di un valore `unknown`. La pagina dice che con `unknown` non si può fare niente, e io ho visto solo gli errori.

## Fonti

- [More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions), TypeScript Handbook (ultimo aggiornamento indicato: 9 dicembre 2026).
