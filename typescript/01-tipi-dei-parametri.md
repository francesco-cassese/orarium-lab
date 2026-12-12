# Lezione 1: i tipi dei parametri

**Data:** 29/11/2026
**Fonte:** [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook, sezioni «any» (sottosezione «noImplicitAny») e «Functions» (sottosezione «Parameter Type Annotations»).

## Teoria

### L'idea in due righe

Un'annotazione di tipo dice a TypeScript che tipo di valore ci si aspetta. Su un parametro di funzione si scrive dopo il nome, e TypeScript controlla gli argomenti a ogni chiamata.

### Il tipo su un parametro

Quando si dichiara una funzione si possono aggiungere le annotazioni di tipo dopo ciascun parametro, per dichiarare quali tipi di valori la funzione accetta. L'annotazione va subito dopo il nome del parametro (per esempio `name: string`). Con l'annotazione, TypeScript controlla gli argomenti passati alla funzione ogni volta che viene chiamata.

L'esempio della pagina:

```ts
// Parameter type annotation
function greet(name: string) {
  console.log("Hello, " + name.toUpperCase() + "!!");
}
```

Qui `name: string` dice che `name` deve essere un testo (`string`).

### Un argomento del tipo sbagliato

Se a un parametro con annotazione si passa un argomento di tipo non compatibile, TypeScript segnala un errore. Nell'esempio della pagina si passa un numero a una funzione che vuole una stringa, e l'errore è `Argument of type 'number' is not assignable to parameter of type 'string'.` Il commento nel codice della pagina dice che quella chiamata sarebbe un errore a runtime se fosse eseguita.

```ts
// Would be a runtime error if executed!
greet(42);
```

Nel Playground l'errore compare subito, prima di eseguire il codice.

### Quando manca il tipo: noImplicitAny

Quando non si specifica un tipo e TypeScript non riesce a dedurlo dal contesto, il compilatore di solito usa `any`. Il tipo `any` non viene controllato, quindi la fonte consiglia di evitare questa situazione. Il flag `noImplicitAny` segnala come errore ogni `any` implicito.

`any` vuol dire «qualsiasi tipo»: TypeScript non controlla più il valore. Per questo la pagina consiglia di evitare gli `any` impliciti.

### In breve

| | Cosa dice la pagina |
|---|---|
| Dove si scrive il tipo di un parametro | dopo il nome del parametro |
| Argomento del tipo sbagliato | TypeScript segnala un errore |
| Tipo non scritto e non ricavabile | di solito `any`, che non viene controllato |
| Come segnalare gli `any` impliciti | con il flag `noImplicitAny` |

## Dalla documentazione (parole originali)

Le frasi della pagina [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), con la traduzione sotto ognuna.

### Functions: Parameter Type Annotations

- "When you declare a function, you can add type annotations after each parameter to declare what types of parameters the function accepts. Parameter type annotations go after the parameter name:"

  Traduzione: «Quando dichiari una funzione, puoi aggiungere annotazioni di tipo dopo ciascun parametro per dichiarare quali tipi di parametri la funzione accetta. Le annotazioni di tipo dei parametri vanno dopo il nome del parametro:»

- "When a parameter has a type annotation, arguments to that function will be checked:"

  Traduzione: «Quando un parametro ha un'annotazione di tipo, gli argomenti di quella funzione verranno controllati:»

### any: noImplicitAny

- "When you don't specify a type, and TypeScript can't infer it from context, the compiler will typically default to any."

  Traduzione: «Quando non specifichi un tipo e TypeScript non può dedurlo dal contesto, il compilatore di solito utilizzerà come valore predefinito any.»

- "Use the compiler flag noImplicitAny to flag any implicit any as an error."

  Traduzione: «Usa il flag del compilatore noImplicitAny per segnalare qualsiasi any implicito come errore.»

## Il mio esercizio

Ho lavorato nel TypeScript Playground (versione v6.0.3), che ha `strict` acceso.

Codice di partenza, con i parametri senza tipo:

```ts
const somma = (a, b) => {
  return a + b;
};

console.log(somma(2, 4));
```

Il Playground ha segnalato due errori, uno su `a` e uno su `b`: `Parameter 'a' implicitly has an 'any' type.` (codice 7006) e lo stesso per `b`.

![Errore 7006 sui parametri senza tipo](immagini/errore-7006-parametri-senza-tipo.png)

Codice dopo la correzione, con un tipo su ogni parametro. Le sottolineature sono sparite e il pannello degli errori era vuoto:

```ts
const somma = (a: number, b: number) => {
  return a + b;
};

console.log(somma(2, 4));
```

![Parametri con tipo, nessun errore](immagini/parametri-con-tipo-nessun-errore.png)

Poi ho cambiato la chiamata passando un testo al posto del primo numero:

```ts
console.log(somma("due", 4));
```

L'errore è comparso sulla riga della chiamata: `Argument of type 'string' is not assignable to parameter of type 'number'.` Con i tipi sui parametri l'errore non è più sulla riga della funzione ma sulla chiamata sbagliata. Poi ho rimesso `2`.

![Errore con l'argomento di tipo stringa](immagini/errore-argomento-stringa.png)

## Cosa ho capito

- Il messaggio diceva che i parametri `a` e `b` avevano "implicitamente" tipo `any`
  (errore 7006): non avevo scritto nessun tipo e TypeScript non poteva dedurlo.
- Ho scritto `a: number` e `b: number` dopo il nome dei parametri e le sottolineature
  sono sparite. Poi ho cambiato la chiamata in `somma("due", 4)` e l'errore è comparso
  su quella riga: `Argument of type 'string' is not assignable to parameter of type 'number'.`
  Con i tipi sui parametri, l'errore non è più sulla riga della funzione ma sulla
  chiamata sbagliata.
- Non mi è chiaro: quando TypeScript riesce a dedurre il tipo da solo e non serve
  scriverlo.

## Fonti

- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types), TypeScript Handbook (ultimo aggiornamento indicato: 25 novembre 2026).
