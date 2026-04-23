# vue-tsc 3.1.6 template prop assignability regression

## Summary

In `@vue/language-core` 3.1.6, template prop assignability checks regressed
for optional boolean props. Passing a `boolean | undefined` value (declared
as `multiple?: boolean`) to a child component whose `multiple: boolean` prop
is required no longer produces a type error.

Likely cause (per the 3.1.6 changelog):

> `fix(language-core): ensure type consistency for optional boolean props`

## Reproduce

```sh
pnpm install
pnpm check
```

Expected output:

```
src/Parent.vue(11,11): error TS2322: Type 'boolean | undefined' is not
assignable to type 'boolean'.
  Type 'undefined' is not assignable to type 'boolean'.
```

Actual output on `vue-tsc@3.1.6`+: exit 0, no diagnostic emitted.

## Bisection

| vue-tsc | behavior       |
|---------|----------------|
| 3.0.6   | errors (correct) |
| 3.1.5   | errors (correct) |
| 3.1.6   | **regressed — silent** |
| 3.1.8   | silent         |
| 3.2.0   | silent         |
| 3.2.7   | silent (latest) |

To reproduce a specific version locally:

```sh
pnpm add -D vue-tsc@3.1.5   # should report the error
pnpm add -D vue-tsc@3.1.6   # should be silent
```
