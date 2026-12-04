# Core concepts

[README](../README.md) · [Getting started](getting-started.md) · [API reference](api-reference.md)

A flow describes how to produce a Result. Its type records the success value,
typed failures, and context required at execution.

## Type parameters

`ResultFlow<Success, Failure, Context = Record<never, never>>` uses neverthrow's
success-first ordering. Context is optional when the flow has no context keys.
A failure type of `never` means no typed Err, not that execution cannot throw.

## Lazy and immutable

Factories passed to `from`, and callbacks passed to `of` and `gen`, are deferred.
Each time execution reaches a factory or builder, it is invoked again; ResultFlow
does not memoize its result. Retries re-execute the portion of the workflow they
wrap. Preconditions or short-circuiting can prevent execution from reaching an operation.
An already-created Result is reused. An already-created Promise or ResultAsync
may already be doing work; wrapping it does not defer or restart that work.

This complete example distinguishes invocation from reuse:

```ts
import { ResultFlow } from '@youldali/result-flow';
import { okAsync } from 'neverthrow';

let calls = 0;
const operation = () => okAsync(++calls);
const eagerFlow = ResultFlow.from(operation()); // Calls operation now.
const lazyFlow = ResultFlow.from(() => operation());
await eagerFlow.run(); // Ok(1)
await eagerFlow.run(); // Ok(1)
await lazyFlow.run();  // Ok(2)
await lazyFlow.run();  // Ok(3)
```

Flow combinators return new flows; the original flow remains usable:

```ts
import { ResultFlow } from '@youldali/result-flow';
import { ok } from 'neverthrow';

const baseFlow = ResultFlow.from(ok(10));
const doubledFlow = baseFlow.map(value => value * 2);
await baseFlow.run();    // Ok(10)
await doubledFlow.run(); // Ok(20)
```

Immutability applies to the flow composition, not to captured variables, context
objects or success values. Those can still contain mutable state.

`run()` returns `Promise<Result<A, E>>`. `runAndMatch()` handles the returned `Ok`
or `Err` and returns a promise of the selected handler's value. `runPeriodically()`
starts interval execution and returns `void`.
See [execution](execution.md) for periodic execution and operator scope.

## Short-circuiting

Inside `ResultFlow.of`, use `await tryTo(step())` when the next line needs the
step's success value. If the step produces `Ok(value)`, the expression evaluates
to `value` and the callback continues. If it produces `Err(error)`, execution
leaves the callback at the `await`. Without a recovery handler, `run()` resolves
to that `Err(error)`.

```ts
import { ResultFlow } from '@youldali/result-flow';
import { err, ok } from 'neverthrow';

function orderTotal(quantity: number) {
  return ResultFlow.of<number, 'invalid-quantity'>(async ({ tryTo }) => {
    const units = await tryTo(quantity > 0 ? ok(quantity) : err('invalid-quantity' as const));
    return units * 10; // Reached only when the quantity is positive.
  });
}

await orderTotal(3).run(); // Ok(30)
await orderTotal(0).run(); // Err('invalid-quantity')
```

Always await `tryTo` or return its promise directly when it is the callback's
final step. In `ResultFlow.gen`, `yield* step()` follows the same rule for a
yieldable step. An `Ok` supplies the value and resumes the generator. An `Err`
ends the step there and passes the failure to the enclosing flow.

While the flow carries an `Err`, it skips the callbacks passed to `map`, `chain`,
`ensure`, `tap`, and `ifSuccess`. A later `recover` can supply a success value
so subsequent success steps run again. Unexpected throws and rejected promises
reject `run()` by default.
See [failure handling](failure-handling.md) for recovery and cleanup boundaries.

## Context

Declare context when constructing a flow. Supplying it later to `run` does not
retroactively type earlier callbacks. The run parameter is required when `keyof C`
is nonempty, even if the properties of that type are optional. With no context
keys, `run()` is valid and callbacks receive an empty context by default.

```ts
import { ResultFlow } from '@youldali/result-flow';

type Context = { requestId: string };
const flow = ResultFlow.of<number, never, Context>(async (_helpers, { context }) => {
  return context.requestId.length;
}).map((length, { context }) => `${context.requestId}:${length}`);

await flow.run({ context: { requestId: 'req-123' } }); // Ok('req-123:7')
```

Nested flows executed by `tryTo`, `chain`, fallback handlers, generator helpers,
and coordinators receive the current context and abort signal. Callbacks that
accept extras receive context as `extras.context` and the optional signal as
`extras.abortSignal`. `from` factories take no arguments; use `of` to access extras
inside an operation.

Not every callback receives extras. `retryPolicy.condition` receives only the
error; `beforeRetry` receives error, retry number, and extras. `of` inline recovery
callbacks and `tryTo` error mappers receive only the error, while generator
recovery helpers also receive extras. See the [canonical signatures](api-reference.md).

## Composition and types

- `map` changes success; `mapError` changes the typed error; `mapBoth` changes
  both with separate handlers, invoking only the matching one.
- `chain` replaces success, unions old and new errors, and intersects context
  requirements (`C & C2`). `orElse` keeps the success type, replaces the error type,
  and combines contexts. `recover` unions success types and removes typed errors.
- `catch` unions the success and error types of the handler with the original
  types. An Err-only handler preserves success; a rethrow-only handler preserves
  both. Its returned flow uses the same context type.
- `ensure`, `precondition`, `timeout`, and `repeatUntil` can add typed errors.
- Coordination combines context requirements across all inputs. `all` preserves
  tuple success positions; `allSettled` preserves tuple Result positions.
  `firstOk` and `race` union input success types. See [coordination](execution.md#coordinate-flows).

```ts
import { ResultFlow } from '@youldali/result-flow';
import { ok } from 'neverthrow';

type Context = { requestId: string };
const combinedFlow = ResultFlow.all([
  ResultFlow.of<number, 'missing', Context>(async (_helpers, { context }) =>
    context.requestId.length),
  ResultFlow.from<boolean, 'invalid'>(ok(true)),
] as const);
// Success: readonly [number, boolean]; error: 'missing' | 'invalid'.
await combinedFlow.run({ context: { requestId: 'req-123' } });
```
