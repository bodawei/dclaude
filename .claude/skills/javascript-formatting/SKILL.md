---
name: javascript-formatting
description: Use when writing or reviewing JavaScript or TypeScript code, including the script blocks of `.vue` and `.svelte` files — placing exports, or deciding where blank lines go around variable declarations, return statements, and control-flow blocks. Covers two conventions: (1) collecting every export in a single `export { ... }` / `export type { ... }` statement at the end of the file instead of inline on each declaration, and (2) blank-line placement around declaration blocks, `return`, and block-bodied statements like `if`, `while`, `do...while`, `for`, `switch`, and `try`.
---

# JavaScript / TypeScript formatting

Two house conventions beyond what `oxfmt` and `oxlint` enforce. Both are about making a file's
shape readable at a glance. Apply them to new code and to code you're already changing; leave
untouched code as it is.

## Exports at the end of the file

Do not put `export` on an individual declaration:

```ts
// Don't
export function foobar() { ... }
export interface Bar { ... }
export const baz = 1;
```

Declare everything without `export`, then list every exported name, sorted alphabetically, in one
statement at the end of the file (or two, if you need both value and type exports):

```ts
// Do
function foobar() { ... }
interface Bar { ... }
const baz = 1;

export type { Bar };
export { baz, foobar };
```

This keeps a module's public interface in one place — readable without scanning the whole file
for scattered `export` keywords.

Notes:

- Keep types and values in separate statements (`verbatimModuleSyntax` requires types to be marked):
  use `export type { ... }` for interfaces/type aliases and `export { ... }` for
  functions/classes/consts, both at the end of the file.
- Export only what another file or a test imports. Add a name when something needs it, not in case
  something might.
- Test files export nothing. Fixtures that several tests share live in a helper file that exports
  them.
- A re-export (`export type { Foo } from "./other.js"`) belongs at the end too, grouped with the
  file's other exports, even though it isn't a local declaration.
- Exempt: the exports a component framework requires or generates (a `.vue` file's `<script setup>`,
  a `.svelte` component's default export and props), and a config file's required `export default`
  (`vite.config.ts` and similar) — those are tool-mandated exports, not a module's public
  interface. Prefer `const config = defineConfig({ ... }); export default config;` if you're
  touching such a file anyway, but it's not required.

## Blank lines around declarations, returns, and blocks

1. **After a block of variable declarations.** One or more consecutive `const`/`let`/`var`
   declarations get a blank line after the last one, before the next statement.

   ```ts
   function total(items: Item[]): number {
     const prices = items.map((item) => item.price);
     const sum = prices.reduce((a, b) => a + b, 0);

     return Math.round(sum);
   }
   ```

2. **Before a `return`.** Unless it's the first statement in its block (nothing precedes it to
   separate from).

   ```ts
   function clamp(x: number): number {
     if (x < 0) {
       return 0;
     }

     return x;
   }
   ```

3. **Before and after a block-bodied statement** — `if`/`else`, `while`, `do...while`, `for`
   (including `for...of`/`for...in`), `switch`, `try`/`catch`/`finally` — **unless** that
   statement is the first or last thing in its enclosing block, in which case skip the blank line
   on that side (it's already adjacent to the enclosing `{`/`}`).

   ```ts
   function process(queue: Queue): void {
     // First in its block: no blank line needed before it.
     if (queue.isEmpty()) {
       return;
     }

     const item = queue.pop();

     while (item.hasNext()) {
       item.advance();
     }
     // Last in its block: no blank line needed after it.
   }
   ```

When two of these rules call for a blank line in the same place (e.g. a block of declarations
immediately followed by a `return`, or a declaration immediately followed by an `if`), insert a
single blank line — never stack two.

```ts
function describe(user: User): string {
  const name = user.displayName;

  if (name.length === 0) {
    return "Anonymous";
  }

  return name;
}
```

Scope: this applies to control-flow statements, not to function, method, or class bodies — a
function declaration right after some `const`s still only needs the one blank line the
declaration-block rule already calls for, not an additional pair around the function itself.

A single-line statement such as `if (!path) return null;` is not block-bodied, so rule 3 does not
apply to it.

In tests, a group of assertions counts as an ordinary statement: put the blank line after the
declarations that set it up.
