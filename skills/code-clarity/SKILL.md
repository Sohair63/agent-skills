---
name: code-clarity
description: Naming, consistency and shape rules Sohair expects in review: names that say what they do at the call site, sibling APIs that behave alike, i18n keys shaped like their neighbours, no narrating comments, no speculative structure. Use when writing or reviewing code, and before pushing a branch.
---

# Code clarity

Sohair reviews names first. If a reader has to open a method to learn what it does, the name is the bug.

## Names say what happens at the call site

Read the call site out loud. If you cannot say what happens next without opening the method, rename it: `prefetch(products)`, not `warm(products)`.

- Use the product's own terms, ones a reader can grep for in the models or the glossary. Adjectives that only made sense while writing (`fresh`, `held`, `real`, `proper`) are not names.
- A predicate and a filter over the same idea get different names: `priced?(product)` beside `priceable(products)`, never the same word for both.
- A constant or reason symbol is named for the fact it records, and symbols that form a set read as a set (`:no_contract_price`, `:no_list_price`).
- A memo variable matches its method.

## Sibling methods handle the same cases the same way

Two methods that sit side by side and do the same kind of job treat edge cases alike. If one raises on an unsupported input, the other does too; one silently returning `nil` while its sibling raises is what a reader trips on. Keep "not configured" (a legitimate `nil`) apart from "configured but unsupported" (raise).

## i18n keys take the shape of their neighbours

A new key follows the keys around it. Do not nest a child under a parent just to name it:

```yaml
# ❌
checkout:
  price_missing:
    tooltip: "List price shown…"

# ✅
checkout:
  price_missing: "List price shown…"
```

## Comments

Only for a constraint the code cannot show. If a line needs narrating, its names are wrong. Reasoning goes in the commit message.

## Split for clarity, not for architecture

Break a method up when a piece of it has a name worth reading. Do not add a class, module or service because a change might need it later. Propose the lightest thing that works; Sohair will ask for more if he wants it.

## Destructive defaults

A maintenance task's no-argument path is never the destructive one. Require the arguments, and put the blunt version behind an explicit flag such as `ALL=1`.
