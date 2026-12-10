# L3 interpreter and Python translator

This started as assignment 2 in Principles of Programming Languages at BGU. It's an interpreter
for L3, a small Scheme-like language from the course, written in TypeScript. I extended it in
three ways:

- **Classes.** You can define a class with fields and methods, create objects, and send them messages.
- **Two evaluators.** The same program can run under an environment model (closures) and under a
  substitution model, so you can compare the two.
- **A Python translator.** Simple L2 expressions are turned into Python source.

The base code (the parser, the shared helpers and the `Result` type) comes from the course and was
written by Michael Elhadad.

## Quick start

You need Node.js and npm. Python 3 is optional; it's only used by a few tests that run the generated code.

```bash
npm install
npm test                    # 34 mocha tests
npm run typecheck
npm run demo:semantics-lab  # runs the examples below and writes reports/semantics-lab.html
```

CI runs the same checks on every push (`.github/workflows/ci.yml`).

## Classes

```scheme
(L3
  (define WorkoutSession
    (class (name sets reps)
      ((getName (lambda () name))
       (total (lambda () (* sets reps)))
       (label (lambda () name)))))
  (define warmup (WorkoutSession "press" 3 12))
  (define coolDown (WorkoutSession "row" 2 8))
  (+ (warmup 'total) (coolDown 'total)))
```

This evaluates to `52`. A class is a constructor. Calling it with field values gives you an object,
and calling the object with a quoted method name runs that method.

There's also a syntactic transformation (`L3/SyntacticTransformation.ts`) that rewrites a class into
plain lambdas, roughly `(lambda (fields...) (lambda (msg) (if (eq? msg 'm1) ... )))`. It only
accepts a strict subset, and rejects the rest with an error instead of guessing:

- at least one field, no duplicate field names
- no duplicate method names
- each method is a lambda with no parameters and a single expression in its body

## Python translation

`l2ToPython` (in `translator.ts`, re-exported from `q3.ts`) takes a parsed L2 expression and returns a
`Result<string>`. Some real outputs:

| L2 | Python |
|---|---|
| `(lambda (x y) (* x y))` | `(lambda x,y : (x * y))` |
| `((lambda (x y) (* x y)) 3 4)` | `(lambda x,y : (x * y))(3,4)` |
| `(if (> x 3) 4 5)` | `(4 if ((x > 3) is not False) else 5)` |
| `(= 1 2)` | `(1 == 2)` |
| `(not #t)` | `(True is False)` |
| `(define pi 3.14)` | `pi = 3.14` |

The `is not False` checks look odd, but they're on purpose. In Scheme only `#f` is false, so `0` and
`""` count as true. A plain Python `if` would treat them as false.

Supported: numbers, booleans, strings, variables, `if`, `lambda`, application, `define`, and the
primitive operators. Anything else comes back as a `Failure`.

## How the code is laid out

```
L3/L3-ast.ts                  AST types, parser, unparser
L3/L3-eval-env.ts             environment-model evaluator (the main one)
L3/L3-eval-sub.ts             substitution-model evaluator, with renaming to avoid capture
L3/SyntacticTransformation.ts class -> lambda desugaring
L3/evalPrimitive.ts           primitives, with arity and type checks
translator.ts, q3.ts          L2 -> Python
semantics-lab.ts              small CLI that runs the examples and writes an HTML/JSON report
shared/                       parser, Result, list and type helpers from the course
test/                         mocha + chai
```

Every step returns a `Result` instead of throwing, so a parse error, a bad class or an unsupported
expression all come back as a readable `Failure`.

## Limits

- It's not a full Scheme. There's no `set!` and no `letrec`.
- The substitution evaluator handles less than the environment one. For example it rejects `let`.
- The Python translator covers L2 only. Classes and `let` aren't translated.
- `not` follows Scheme rules (only `#f` is false). Earlier versions used JavaScript truthiness,
  which gave wrong answers for `(not 0)`.
