# 24 · Private places in a public issue

**Pattern.** The writer found a bug in a public library while working in a private repository,
and wrote the issue for the readers of that work. Nobody asked who opens an issue in a public
repository, or what they come to it to do. Every address in it is exact, and none of its actors
can open one of them.

## Bad

**Bad** `https://github.com/example/orderly/issues/262` (`example/orderly` is public)

```md
# withRetry drops an attempt

Found during acme/storefront#412, the checkout rework for the November sale. With the settings
in `apps/checkout/config/pay.json` we see two provider calls where there should be three:
`logs/2026-11-02-pay.log`.

Repro: `apps/checkout/test/pay.retry.test.ts`. The storefront migration is blocked on this
until sprint 14.
```

### Actors and use cases

| Actor | Use case | What they can open |
|---|---|---|
| a maintainer of `example/orderly` | reproduce the bug and fix it | `example/orderly`, and nothing of `acme` |
| a user of `example/orderly` who sees the same thing | tell whether this is their bug | `example/orderly`, and nothing of `acme` |
| an engineer on `acme/storefront` | follow the fix | both |

The writer wrote for the third row. The place the issue sits in is open to everyone, so the first
two rows are its readers too, and they are the ones who act on it.

### Graph

| Node | Address | Source or derived |
|---|---|---|
| the report | `https://github.com/example/orderly/issues/262` | derived from an observation in `acme/storefront` |
| "blocked … until sprint 14", "the checkout rework for the November sale" | `https://github.com/example/orderly/issues/262` | **noise**: a maintainer of `example/orderly` does nothing differently for it |

| From | To | Edge |
|---|---|---|
| the report | `acme/storefront#412` | **missing**: the number is exact, and the repository is private |
| the report | `apps/checkout/config/pay.json` | **missing**: the settings that produce the bug are in a file its actors cannot open |
| the report | `logs/2026-11-02-pay.log` | **missing**: the observation is in a file on the writer's side |
| the report | `apps/checkout/test/pay.retry.test.ts` | **missing**: the reproduction is in a file its actors cannot open |

### What is wrong

The maintainer cannot start: the settings, the observation and the reproduction are each one click
away for the writer and unreachable for them. All they can do is ask, and wait. The user with the
same symptom cannot tell whether it is the same bug, because the issue never says which settings
drop the attempt.

The same four addresses are visible for an engineer on `acme/storefront`. Nothing in the text is
wrong for that actor; it was sent to a place whose actors are others.

What those actors can read, they were not meant to: that `acme` has a private `storefront`, what
it is reworking, and by when. Deleting the issue later does not take that back from whoever read
it.

## Good

**Good** `https://github.com/example/orderly/issues/262`

````md
# withRetry calls the provider one time fewer than `maxAttempts`

With `maxAttempts` set to `3`, `withRetry` (`src/retry.ts`) calls a provider that always fails
twice, then throws. Seen on v2.4.1.

Reproduce:

```ts
let calls = 0;
await withRetry(() => { calls += 1; throw new Error("down"); }, { maxAttempts: 3 }).catch(() => {});
console.log(calls); // 2
```

Done when: with `maxAttempts` set to n, `withRetry` calls the provider n times before it throws.
````

### Graph

| From | To | Edge |
|---|---|---|
| the report | `withRetry` (`src/retry.ts`) | visible: a name and a path in the repository the issue sits in |
| the report | the reproduction | visible: it is in the issue |

### Why

Step 0 of *Steps* in `skills/dont-make-me-read/SKILL.md` sets the readers and their use cases
before a paragraph is written, and the *Reader* section of the skill `dont-make-me-read--glossary`
says who they are: "the people and agents who can open the place it sits in". For an issue in a
public repository that is everyone, and step 0 has each use case listed with its actor, as the
*Use case* section of the skill `dont-make-me-read--glossary` defines one.

Rule 3: a dependency is named by address, and the *Address* section of the skill
`dont-make-me-read--glossary` says "A URL holds only for the readers who can open it". So what the
maintainer needs is said in the issue, in terms of `example/orderly` alone: the settings as a
value, the observation as a count, the reproduction as code that runs against the library.

Rule 2: what `acme` is reworking, and when, changes nothing the maintainer or the user does, so it goes. The
engineer on `acme/storefront` follows the fix from their own side: `acme/storefront#412` waits
on this issue, so it is the one that names the other, as rule 6 has the derived name its source.
Case 19 is the neighbour: there
one reader cannot open a chat; here no actor of the place can open the writer's repository.
