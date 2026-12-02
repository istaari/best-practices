# TypeScript Coding Guidelines

Favor **correctness and clarity** over brevity. Use meaningful names, explicit contracts, and predictable control flow. Preserve existing behavior unless a change is requested.

Use strict TypeScript: type public boundaries explicitly, let inference handle obvious locals. Prefer `unknown` over `any`, narrow before use, and avoid `!` and unsafe casts.

---

## 1. Naming

Use descriptive, domain-specific names. Name intermediate values when they clarify calculations — do not split trivial expressions unnecessarily.

| Case                       | Convention         |
| -------------------------- | ------------------ |
| Functions and variables    | `camelCase`        |
| Types, classes, interfaces | `PascalCase`       |
| Module-level constants     | `UPPER_SNAKE_CASE` |

Do not prefix interface names with `I` — write `User`, not `IUser`. Treat abbreviations as words: `loadHttpUrl` not `loadHTTPURL`; `parseJson` not `parseJSON`.

**Bad**

```typescript
function calc(p: number, d: number): number {
  return p - p * d;
}
```

**Good**

```typescript
function calculateDiscount(price: number, discountRate: number): number {
  const discountAmount = price * discountRate;
  return price - discountAmount;
}
```

---

## 2. Types and contracts

Model valid data and operations with precise types. Prefer `interface` for extensible object contracts and `type` for unions, aliases, and composed types. Use literal unions and discriminated unions for finite states, `readonly` for data that callers should not mutate, and generics when they preserve a real relationship between types. Types do **not** validate runtime values.

| Need                    | TypeScript tool                   |
| ----------------------- | --------------------------------- |
| Object shape            | `interface User { name: string }` |
| Finite set of values    | `type Side = "buy" \| "sell"`     |
| Alternative data shapes | Discriminated union               |
| Optional property       | `name?: string`                   |
| Nullable value          | `string \| null`                  |
| Read-only property      | `readonly id: string`             |
| Read-only collection    | `readonly Trade[]`                |
| Recoverable outcome     | `Result<T, E>` union              |
| Untrusted data          | `unknown` + runtime narrowing     |
| No useful return value  | `void` or `Promise<void>`         |

### Object shapes

**Bad**

```typescript
function greetUser(user: any): string {
  return `Hello, ${user.name}`;
}
```

**Good**

```typescript
interface User {
  readonly name: string;
  readonly active: boolean;
}

function greetUser(user: User): string {
  return `Hello, ${user.name}`;
}
```

### Domain types

**Bad**

```typescript
const trade = ["buy", 25, 3];
const notional = Number(trade[1]) * Number(trade[2]);
```

**Good**

```typescript
type Side = "buy" | "sell";

interface Trade {
  readonly side: Side;
  readonly price: number;
  readonly quantity: number;
}

const trade: Trade = { side: "buy", price: 25, quantity: 3 };
const notional = trade.price * trade.quantity;
```

### Discriminated unions for finite states

**Bad**

```typescript
interface Order {
  status: string;
  filledQuantity?: number;
  rejectionReason?: string;
}
```

**Good**

```typescript
type Order =
  | { readonly status: "pending" }
  | { readonly status: "filled"; readonly filledQuantity: number }
  | { readonly status: "rejected"; readonly reason: string };

function describeOrder(order: Order): string {
  switch (order.status) {
    case "pending":
      return "Awaiting execution";
    case "filled":
      return `Filled ${order.filledQuantity}`;
    case "rejected":
      return order.reason;
    default: {
      const exhaustive: never = order;
      return exhaustive;
    }
  }
}
```

### Result unions for expected failures

Use a `Result` union for expected, recoverable domain outcomes when it makes callers handle failure explicitly. Prefer exceptions for exceptional failures; do not wrap every function in `Result`.

```typescript
type Result<T, E> = { readonly ok: true; readonly value: T } | { readonly ok: false; readonly error: E };

type WithdrawalError = "invalid_amount" | "insufficient_funds";

function withdraw(balance: number, amount: number): Result<number, WithdrawalError> {
  if (!Number.isFinite(amount) || amount <= 0) {
    return { ok: false, error: "invalid_amount" };
  }
  if (amount > balance) {
    return { ok: false, error: "insufficient_funds" };
  }
  return { ok: true, value: balance - amount };
}
```

---

## 3. Imports and exports

Keep the module graph explicit and import paths unambiguous.

### import type

**Use `import type` for every import that is only needed for type checking** — it is never needed at runtime. This keeps the compiled output smaller and makes the module graph explicit.

**Bad**

```typescript
import { SyncArgumentError } from "./sync.ts";

function handle(error: SyncArgumentError): void { ... }
```

**Good**

```typescript
import type { SyncArgumentError } from "./sync.ts";

function handle(error: SyncArgumentError): void { ... }
```

If an import is used both as a type and as a value (e.g. `instanceof` check or constructor call), keep it as a plain `import`.

### Prefer named exports

Prefer named exports so readers can search for a consistent name. Use a default export when the framework requires one. Preserve existing public exports unless the change requires a new contract.

### Import across package boundaries

Import internal modules directly within a package. Import from public entry points across package boundaries. A public entry point can re-export the bindings that the package supports. Follow the project's import path and extension conventions.

---

## 4. Language idioms

Prefer these TypeScript features to avoid common pitfalls and keep intent explicit.

### satisfies over unsafe casts

**Bad**

```typescript
const config = { mode: "paper" } as Record<string, string>;
```

**Good**

```typescript
type Mode = "paper" | "live";

const config = { mode: "paper" } satisfies { readonly mode: Mode };
```

### Optional chaining, nullish coalescing, and strict equality

Use `?.` to access properties or call methods on values that can be absent. Use `??` when the default applies only to `null` or `undefined`. Use `===` and `!==` for comparisons.

**Bad**

```typescript
const city = user && user.address && user.address.city;
let timeout = settings.timeout || 30;
const isReady = status == "ready";
```

**Good**

```typescript
const city = user?.address?.city;
const timeout = settings.timeout ?? 30;
const isReady = status === "ready";
```

### String literals over enums

Prefer unions of string literals and `as const` over `enum`. They narrow the same way, add no runtime object, and keep values easy to inspect and serialize.

**Bad**

```typescript
enum Side {
  Buy = "buy",
  Sell = "sell",
}
```

**Good**

```typescript
type Side = "buy" | "sell";

const SIDES = ["buy", "sell"] as const; // readonly ["buy", "sell"]
```

Avoid `const enum` — values are inlined at compile time, which breaks across module boundaries and with most bundlers (including Bun/esbuild). Use a string literal union instead.

### Optional and nullable values

Use `undefined` or omit a property for an absent value when the contract allows it. Preserve `null` when it has a distinct meaning. In this update request, an omitted `displayName` keeps the current name and `null` clears it.

```typescript
interface UpdateUser {
  readonly displayName?: string | null;
}
```

---

## 5. Functions and control flow

### Method calls and data flow

Avoid long chains and nested calls when intermediate results matter. Make execution order, transformations, and debugging points obvious. Prefer array methods for simple, pure transformations; use loops when they make complex logic clearer.

**Bad**

```typescript
const total = trades
  .filter((t) => t.quantity > 0)
  .map((t) => t.price * t.quantity)
  .reduce((a, b) => a + b, 0);
```

**Good**

```typescript
const validTrades = trades.filter((trade) => trade.quantity > 0);
const notionals = validTrades.map((trade) => trade.price * trade.quantity);
const totalNotional = notionals.reduce((total, notional) => total + notional, 0);
```

Do not force intermediate variables for an already-clear short expression.

### Guard clauses

Use guard clauses and shallow nesting. Keep functions focused on one responsibility. Extract helpers only at meaningful boundaries; avoid redundant pass-through wrappers and needless layers.

**Bad**

```typescript
function shippingFee(isMember: boolean, subtotal: number): number {
  if (isMember) {
    if (subtotal >= 50) {
      return 0;
    }
  }
  return 5;
}
```

**Good**

```typescript
function shippingFee(isMember: boolean, subtotal: number): number {
  if (!isMember) {
    return 5;
  }
  if (subtotal >= 50) {
    return 0;
  }
  return 5;
}
```

### Name complex conditions

Name a condition when the name explains its purpose. Preserve the order of evaluation. Use a guard clause before a later check that depends on it or does more work.

**Bad**

```typescript
if (
  bucket.length !== expectedMinutes ||
  new Set(bucket.map((c) => c.openTimeMs)).size !== expectedMinutes ||
  openTimeMs + durationMs > completedBeforeMs
) {
  continue;
}
```

**Good**

```typescript
if (bucket.length !== expectedMinutes) {
  continue;
}

const timestamps = new Set(bucket.map((candle) => candle.openTimeMs));
const hasDuplicateTimestamps = timestamps.size !== expectedMinutes;
if (hasDuplicateTimestamps || openTimeMs + durationMs > completedBeforeMs) {
  continue;
}
```

### Separate logical phases with blank lines

Parsing, validation, transformation, and output are different concerns. A blank line between phases is a cheap visual boundary that makes a function's structure readable without extracting unnecessary helpers.

**Bad**

```typescript
function process(input: unknown): Result {
  const data = schema.parse(input);
  data.items.sort((a, b) => a.ts - b.ts);
  const totals = data.items.map((item) => item.value * item.qty);
  const sum = totals.reduce((acc, v) => acc + v, 0);
  return { sum, count: data.items.length };
}
```

**Good**

```typescript
function process(input: unknown): Result {
  const data = schema.parse(input);

  data.items.sort((a, b) => a.ts - b.ts);

  const totals = data.items.map((item) => item.value * item.qty);
  const sum = totals.reduce((acc, v) => acc + v, 0);

  return { sum, count: data.items.length };
}
```

---

## 6. Design and architecture

Separate a calculation from I/O when it needs independent tests or reuse. Let the caller coordinate the calculation and persistence.

```typescript
function calculateTotal(trades: readonly Trade[]): number {
  return trades.reduce((sum, trade) => sum + trade.price * trade.quantity, 0);
}

interface TotalRepository {
  save(total: number): Promise<void>;
}

async function recordTotal(trades: readonly Trade[], repository: TotalRepository): Promise<number> {
  const total = calculateTotal(trades);
  await repository.save(total);
  return total;
}
```

---

## 7. State and mutation

Pass dependencies and configuration explicitly. Avoid hidden singletons, unexpected global state, mutation of caller-owned objects, and side effects in functions presented as pure. Prefer `readonly` contracts and immutable updates when practical. Remember that TypeScript `readonly` is a compile-time restriction, **not** runtime or deep immutability.

### Inject what varies

**Bad**

```typescript
const FEE_RATE = 0.001;

function calculateFee(notional: number): number {
  return notional * FEE_RATE;
}
```

**Good**

```typescript
function calculateFee(notional: number, feeRate: number): number {
  return notional * feeRate;
}
```

Module constants are fine for genuine invariants; inject values that vary by environment, strategy, or test.

### Avoid mutating caller-owned data

**Bad**

```typescript
function addTag(tags: string[], tag: string): string[] {
  tags.push(tag);
  return tags;
}
```

**Good**

```typescript
function addTag(tags: readonly string[], tag: string): string[] {
  return [...tags, tag];
}
```

---

## 8. Validation and error handling

Validate external inputs and domain invariants at boundaries: JSON, HTTP, databases, environment variables, command-line arguments, and third-party SDKs. Type assertions (`as T`) do **not** perform validation. Catch errors only where you can recover, translate them meaningfully, or add context. Never silently swallow failures or return success-shaped defaults for errors.

### Throw only `Error` instances

Always throw `Error` objects or subclasses. Throwing strings or plain objects loses the stack trace and breaks `instanceof` checks in catch blocks.

**Bad**

```typescript
throw "Order not found";
throw { code: 404, message: "not found" };
```

**Good**

```typescript
throw new Error("Order not found");
throw new RangeError("Amount must be positive");
```

### Reject malformed input

**Bad**

```typescript
function parsePrice(input: any): number {
  return Number(input.price) || 0;
}
```

**Good**

```typescript
function parsePrice(input: unknown): number {
  if (typeof input !== "object" || input === null || !("price" in input)) {
    throw new TypeError("Expected an object containing price");
  }

  const price = input.price;
  if (typeof price !== "number" || !Number.isFinite(price) || price <= 0) {
    throw new RangeError("Price must be a positive finite number");
  }

  return price;
}
```

For substantial external schemas, use the runtime validator already established in the project instead of maintaining a parallel manual schema.

### Enforce business invariants

**Bad**

```typescript
function remainingBalance(balance: number, amount: number): number {
  return balance - amount;
}
```

**Good**

```typescript
function remainingBalance(balance: number, amount: number): number {
  if (!Number.isFinite(balance) || balance < 0) {
    throw new RangeError("Balance must be non-negative and finite");
  }
  if (!Number.isFinite(amount) || amount <= 0) {
    throw new RangeError("Amount must be positive and finite");
  }
  if (amount > balance) {
    throw new RangeError("Insufficient balance");
  }
  return balance - amount;
}
```

For financial amounts requiring exact decimal arithmetic, use integer minor units or the project's approved decimal representation; do not assume binary floating-point is exact for currency.

### Preserve failure context

**Bad**

```typescript
async function saveReport(path: string, report: string): Promise<void> {
  try {
    await writeFile(path, report, "utf8");
  } catch {
    // Ignore the error.
  }
}
```

**Good**

```typescript
async function saveReport(path: string, report: string): Promise<void> {
  try {
    await writeFile(path, report, "utf8");
  } catch (error: unknown) {
    throw new Error(`Could not save report to ${path}`, { cause: error });
  }
}
```

Handle only failures that can be meaningfully handled; otherwise let errors propagate. Do not leak credentials, secrets, or sensitive records in error messages.

---

## 9. Async work

Always `await`, return, or deliberately handle promises; avoid floating promises and unhandled rejections. Use `Promise.all` only when operations are independent and concurrent execution is intended. Use `try/finally` for cleanup and honor cancellation/timeout mechanisms already used in the project. Keep I/O failure paths visible.

### Handle each promise

**Bad**

```typescript
async function publishOrder(broker: Broker, order: OrderRequest): Promise<void> {
  broker.submit(order);
}
```

**Good**

```typescript
async function publishOrder(broker: Broker, order: OrderRequest): Promise<void> {
  await broker.submit(order);
}
```

### Preserve the async contract

Use a synchronous function when callers expect a direct result. When callers expect a promise, preserve the return type and rejection behavior. An `async` function can serve this contract even without `await`. If `parseConfig` throws here, `loadConfig` returns a rejected promise.

```typescript
async function loadConfig(text: string): Promise<Config> {
  return parseConfig(text);
}
```

### Handle promises from array callbacks

`forEach` discards the promises that its callbacks return. `filter` treats a promise as truthy, so resolve async predicates before filtering. `map` collects the promises in an array. Use `for...of` for sequential work or `Promise.all` with `map` for independent work.

**Bad**

```typescript
items.forEach(async (item) => {
  await save(item);
});
```

For sequential work, await each operation.

```typescript
for (const item of items) {
  await save(item);
}
```

For independent work, await the group of operations.

```typescript
await Promise.all(items.map((item) => save(item)));
```

---

## 10. Anti-patterns

Avoid `any`, blanket type assertions, non-null assertions (`!`), double assertions (`as unknown as T`), and side-effect-only array methods. Do not suppress compiler or linter errors without a specific, documented reason.

### Prefer `@ts-expect-error` over `@ts-ignore`

`// @ts-ignore` silently suppresses a TypeScript error and stays in place even after the underlying issue is fixed. Use `// @ts-expect-error` with a required explanation instead — it fails to compile when the suppressed error no longer exists.

**Bad**

```typescript
// @ts-ignore
const value = thirdParty.undocumentedMethod();
```

**Good**

```typescript
// @ts-expect-error: third-party type is missing `undocumentedMethod` — upstream issue #456
const value = thirdParty.undocumentedMethod();
```

Never use `// @ts-ignore`.

### Do not use `map` for side effects

**Bad**

```typescript
incoming.map((item) => processed.push(item));
```

**Good**

```typescript
processed.push(...incoming);
```

Use a `for...of` loop when each item needs meaningful processing or error handling.

### Guard index access

**Bad**

```typescript
function firstSymbol(symbols: readonly string[]): string {
  return symbols[0]!;
}
```

**Good**

```typescript
function firstSymbol(symbols: readonly string[]): string | undefined {
  return symbols[0];
}
```

### Prefer built-in operations

**Bad**

```typescript
function containsSymbol(symbols: readonly string[], target: string): boolean {
  return symbols.filter((symbol) => symbol === target).length > 0;
}
```

**Good**

```typescript
function containsSymbol(symbols: readonly string[], target: string): boolean {
  return symbols.includes(target);
}
```

---

## 11. Testing

Test changed behavior, invalid inputs, boundary cases, failure paths, and numerical results. Preserve public APIs, rounding, units, ordering, and business rules. For floating-point results, compare with an appropriate tolerance; use exact comparisons for integers and exact-value types. Optimize measured bottlenecks only; do not sacrifice clarity for speculative performance.

**Bad**

```typescript
expect(calculateFee(100, 0.01)).toBeTruthy();
```

**Good**

```typescript
expect(calculateFee(100, 0.01)).toBeCloseTo(1, 10);
```

Use the project's existing test runner and assertion style.

---

## 12. Toolchain

Follow the project's compiler settings, lockfile, scripts, supported runtime, and import conventions. Use the project's formatter and linter for mechanical style. Adopt stricter checks when the task calls for a change to the project's rules.

### Curly braces — always

Always use `{` `}` for `if`, `else`, `for`, `while`, and `do` bodies, including single-line bodies. ESLint can enforce this with `curly: ["error", "all"]`.

**Bad**

```typescript
if (condition) doSomething();
for (const item of items) process(item);
```

**Good**

```typescript
if (condition) {
  doSomething();
}
for (const item of items) {
  process(item);
}
```

### Blank lines around function declarations

Separate function declarations from adjacent statements with blank lines. A linter can enforce this with a statement padding rule.

**Bad**

```typescript
function a(): void { ... }
function b(): void { ... }
```

**Good**

```typescript
function a(): void { ... }

function b(): void { ... }
```

### Document public and non-obvious APIs

Explain behavior, units, invariants, side effects, and errors — not merely the name.

**Bad**

```typescript
function loadItems(path) {
  // read stuff
  return readFile(path);
}
```

**Good**

```typescript
/** Read a UTF-8 file without changing its line endings. */
async function loadItems(path: string): Promise<string> {
  return readFile(path, "utf8");
}
```

### Project toolchain

Use the project's existing check script. Run the documented commands when the project provides separate checks.

| Check | Example tools or commands |
| --- | --- |
| Formatting | Prettier or Biome |
| Linting | ESLint with typescript-eslint |
| Type checking | `tsc --noEmit` |
| Tests | The project's test runner |

`strict` enables a group of compiler checks. `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` are separate opt-in checks.
