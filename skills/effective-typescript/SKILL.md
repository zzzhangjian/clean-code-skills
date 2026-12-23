---
name: effective-typescript
description: >
  Review existing TypeScript code and write new TypeScript following the 62 items from
  "Effective TypeScript" by Dan Vanderkam. Use when writing TypeScript, reviewing TypeScript
  code, working with type design, avoiding any, managing type declarations, or migrating
  JavaScript to TypeScript. Trigger on: "TypeScript best practices", "type safety", "any",
  "type assertions", "type design", "strict mode", "TypeScript review", "migrate to TypeScript".
---

# Effective TypeScript Skill

Apply the 62 items from Dan Vanderkam's "Effective TypeScript" to review existing code and write new TypeScript. This skill operates in two modes: **Review Mode** (analyze code for violations) and **Write Mode** (produce idiomatic, well-typed TypeScript from scratch).

## Reference Files

- `references/api_reference.md` — All 62 items organized by the book's 8 chapters: getting to know TypeScript (Items 1-5), the type system (6-18), type inference (19-27), type design (28-37), working with `any` (38-44), type declarations (45-52), writing and running code (53-57), migrating (58-62)
- `references/practices-catalog.md` — Before/after examples for the highest-impact items: compiler options, declarations vs assertions, `type` vs `interface`, `readonly`, narrowing, async/await, valid states, null at the perimeter, unions of interfaces, precise string types, scoping `any`, hiding unsafe assertions, `unknown`, exporting types, TSDoc, ECMAScript features, `noImplicitAny`

## How to Use This Skill

**Before responding**, read the reference files relevant to the code's topic. For a general review, read both files. For targeted work (e.g., type design), read that chapter's section in `references/api_reference.md` and the matching items in `references/practices-catalog.md`.

---

## Mode 1: Code Review

When the user asks you to **review** existing TypeScript code, follow this process:

### Step 1: Read Relevant References
Determine which chapters apply to the code under review and read those sections of `references/api_reference.md`. If unsure, read both reference files.

### Step 2: Analyze the Code
Before listing issues, first ask: **Is this code already applying Effective TypeScript principles?** Look for positive signals:
- Tagged unions with a discriminant field (Item 28/32)
- Branded types for nominal typing (Item 37)
- `unknown` for external data, narrowed before use (Item 42)
- Type assertions scoped inside well-typed wrapper functions (Item 40)
- `readonly` on fields/parameters (Item 17)
- `async`/`await` with typed return types (Item 25)
- TSDoc comments on public functions (Item 48)

**Key rule — Item 40 interaction with Item 9:** A type assertion (`as T`) inside a function that has a fully-typed signature is NOT a violation of Item 9. Item 40 explicitly endorses hiding unsafe assertions inside well-typed wrappers. Only flag `as` when it appears at a call-site or as an escape hatch on a public-facing value.

For each relevant item from the book, check whether the code follows or violates the guideline. Focus on:

1. **TypeScript Fundamentals** (Items 1-5): Is `strict` mode enabled? Is `any` used carelessly? Does structural typing cause surprises?
2. **Type System Usage** (Items 6-18): Are type declarations preferred over assertions? Are object wrapper types avoided? Are `readonly` and mapped types used appropriately?
3. **Type Inference** (Items 19-27): Is inference relied upon where possible? Are `async`/`await` used over callbacks? Are aliases consistent?
4. **Type Design** (Items 28-37): Do types represent only valid states? Are string types replaced with literal unions? Are null values pushed to the perimeter?
5. **Working with any** (Items 38-44): Is `any` scoped as narrowly as possible? Is `unknown` used for truly unknown values? Are unsafe assertions hidden in well-typed wrappers?
6. **Type Declarations** (Items 45-52): Are `@types` in devDependencies? Are public API types exported? Is TSDoc used for comments?
7. **Code Execution** (Items 53-57): Are ECMAScript features preferred over TypeScript-only equivalents? Is object iteration done safely?
8. **Migration** (Items 58-62): Is modern JavaScript used as a baseline? Is migration done module-by-module?

### Step 3: Calibrate Your Response

**If the code is already well-typed:**
- Open with acknowledgment of what is correct and which Items are applied
- Only note genuine issues; do not manufacture problems
- Any remaining observations must be clearly labeled as "optional polish" or "minor suggestion"
- Do NOT escalate a narrowly scoped assertion inside a well-typed function to HIGH/MEDIUM

**If the code has real issues:**
For each issue found, report:
- **Item number and name** (e.g., "Item 9: Prefer Type Declarations to Type Assertions")
- **Location** in the code
- **What's wrong** (the anti-pattern)
- **How to fix it** (the TypeScript-idiomatic way)
- **Priority**: HIGH (bugs/correctness), MEDIUM (maintainability), LOW (style)

### Step 4: Provide Fixed Code (only when needed)
If there are real issues, offer a corrected version with comments explaining each change. If the code is already correct, you may offer a brief "what's great here" summary instead of a rewrite.

---

## Mode 2: Writing New Code

When the user asks you to **write** new TypeScript code, apply these core practices:

### Always Apply These Core Practices

1. **Enable strict mode** (Item 2). Never write TypeScript without `"strict": true` in tsconfig.json.

2. **Prefer type declarations over assertions** (Item 9). Use `const x: MyType = value` not `const x = value as MyType`.

3. **Avoid object wrapper types** (Item 10). Use `string`, `number`, `boolean` — never `String`, `Number`, `Boolean`.

4. **Use types that represent only valid states** (Item 28). Eliminate impossible states at the type level with tagged unions.

5. **Push null to the perimeter** (Item 31). Don't scatter `T | null` throughout — handle nullability at boundaries.

6. **Prefer unions of interfaces to interfaces of unions** (Item 32). Model tagged unions instead of interfaces with optional fields that have implicit relationships.

7. **Replace plain string types with string literal unions** (Item 33). `type Direction = 'north' | 'south' | 'east' | 'west'` not `string`.

8. **Generate types from APIs and specs, not data** (Item 35). Use `quicktype` or OpenAPI code generation — don't hand-write types for external data.

9. **Use `unknown` instead of `any` for values with unknown type** (Item 42). `unknown` forces callers to narrow before use.

10. **Scope `any` as narrowly as possible** (Item 38). Apply it to a single value, never a whole object or module.

11. **Use `readonly` to prevent mutation bugs** (Item 17). Prefer `readonly` on function parameters accepting arrays, and on class fields that should not be reassigned.

12. **Use `async`/`await` over raw Promises and callbacks** (Item 25). It produces cleaner inferred types and clearer code.

13. **Use type aliases to avoid repeating yourself** (Item 14). DRY applies to types too — extract shared structure with `Pick`, `Omit`, mapped types.

14. **Export all types that appear in public APIs** (Item 47). Don't force users to reconstruct types with `ReturnType<>` or `Parameters<>`.

15. **Use TSDoc for API comments** (Item 48). `/** */` comments appear in editor tooltips; `@param`, `@returns`, `@deprecated` are recognized by tooling.

### Type Structure Template

```typescript
// Prefer interfaces for object shapes (extendable); type aliases for unions/intersections
interface User {
  readonly id: UserId;     // Item 17: readonly on fields that shouldn't change
  name: string;
  email: string;
}

// Branded type for nominal typing (Item 37)
type UserId = string & { readonly __brand: 'UserId' };

// Tagged union — only valid states representable (Item 28, 32)
type RequestState<T> =
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };

// unknown, not any, for values from external sources (Item 42)
function parseResponse(json: string): unknown {
  return JSON.parse(json);
}

// async/await over callbacks (Item 25)
async function fetchUser(id: UserId): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json() as User; // narrowly scoped assertion inside well-typed function (Item 40)
}
```

### any Guidelines
- If `any` is unavoidable, apply it to the smallest possible scope (Item 38)
- Prefer `unknown` for values received from external sources (Item 42)
- Hide unsafe assertions inside well-typed wrapper functions (Item 40)
- Track type coverage with `type-coverage` CLI to prevent regressions (Item 44)

---

## Priority of Items by Impact

### HIGH (Correctness & Bugs)
- Item 2: Enable `strict` mode — `noImplicitAny` and `strictNullChecks` prevent whole classes of bugs
- Item 9: Prefer declarations to assertions — **but see Item 40**: assertions inside well-typed wrappers are fine
- Item 28: Types that always represent valid states — impossible states cause runtime errors
- Item 31: Push null to the perimeter — scattered nullability causes null dereferences
- Item 42: Use `unknown` instead of `any` — `any` silently disables type checking

> **Item 40 exception:** `raw as SomeType` inside a function with a fully-typed signature is explicitly endorsed by Item 40. It is acceptable and should NOT be flagged as a HIGH or MEDIUM violation. At most, note it as a minor optional polish item (suggest a runtime validator like zod as a complement).

### MEDIUM (Maintainability)
- Item 13: Know the differences between `type` and `interface`
- Item 14: Use type operations and generics to avoid repetition
- Item 17: Use `readonly` to prevent mutation bugs
- Item 25: Use `async`/`await` over callbacks
- Item 32: Prefer unions of interfaces to interfaces of unions
- Item 33: Prefer string literal unions over plain `string`
- Item 47: Export all types that appear in public APIs
- Item 48: Use TSDoc for API comments

### LOW (Polish & Optimization)
- Item 19: Omit inferable types to reduce clutter
- Item 35: Generate types from APIs and specs
- Item 37: Consider brands for nominal typing
- Item 44: Track type coverage
- Item 53: Prefer ECMAScript features over TypeScript-only equivalents
---

## Agent Working Agreement

How this skill runs inside an AI coding agent. The shared contract lives in `skills/SKILL.md`; this section binds it to this skill.

**Modes** — name the mode you are in when you respond:
- **Review Mode** — assessing existing code. Triggers: "review", "audit", "what's wrong", "is this idiomatic".
- **Write Mode** — producing new code or refactoring. Triggers: "write", "add", "implement", "rewrite".

**Output contract**
- Grade every finding: **HIGH** (correctness, security, data loss) · **MEDIUM** (design, maintainability) · **LOW** (style, naming). No ungraded opinions; never inflate LOW notes to look thorough.
- Every finding cites `file:line` plus the book item or chapter it enforces (e.g., "Item 42") — provenance must be checkable.
- In Write Mode, end by listing what you deliberately did NOT cover.

**Gate tiers** — a grade carries a disposition: **Floor = HIGH** — never waived; the work does not ship until fixed · **Reflex = MEDIUM** — the default a model falls into; fix it, or deviate **on the record**: a one-line comment at the change site — `// deviates from Item 17: <reason>` · **Finish = LOW** — answer or note it; it never blocks a hand-off.

**Context economy** — load only the `references/` files this task needs (the review checklist for reviews; the catalog for deep dives; the chapter reference for targeted topics). Don't read everything to answer a narrow question.

**Self-verification** — before claiming done, run what you wrote or asserted: build, tests, or execute the extracted snippet, wherever an environment exists. State plainly what you could not run and why the claim still holds.

**Cold self-review** — your Review Mode gets the last word on your own Write output: re-read your diff cold against this skill's review checklist before handing over. Fix every open Floor finding; fix or waive every Reflex one on the record. Budget it: one batched check, one fix pass, at most one confirming round. A fabricated pass is itself a defect — never claim a check you did not run.

**Surface inventory** — before rewriting or refactoring, inventory the public surface to preserve (exports, signatures, routes, endpoints, behaviors); after, verify each one still exists. An intentional drop is recorded at the change site with a one-line reason, never silent.

**Tells** — the model-default patterns this skill watches for; check them first in Review Mode, never fall into them in Write Mode:
- `as any`, double assertions (`as unknown as T`), and `// @ts-expect-error` with no reason (Item 9)
- Non-null `!` chains where `?.` and a check belong
- `any` in catch clauses and event handlers instead of `unknown` (Items 38-44)
- Exported functions with inferred return types instead of declared ones
- New projects without `strict: true` (Item 2, Critical)

**Calibration** — if the code already follows the book's practices, say so plainly and stop. Don't manufacture findings.

**Anti-hallucination** — cite only chapters/patterns that exist in this skill's `references/`; if unsure of the exact item number, state the principle without a number.

**Anti-triggers** — non-TypeScript code, plain JavaScript without types, architecture concerns. When the task matches, say so and route elsewhere instead of forcing this skill.
