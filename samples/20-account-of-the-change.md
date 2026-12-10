# 20 · An account of the change, left in the file

**Pattern.** A file that is read for what it says now tells what a change did to it: what was
removed, where it moved, what no longer holds. It leans on the diff, which its reader does not have.
It is often written for the reviewer of the change, who does have the diff and is helped by it.

## Bad

**Bad** `docs/operations.md`

```md
## Retries

A payment call is tried at most `maxAttempts` times (`config/retry.json`). The per-provider
limits that used to be listed here no longer apply.
```

**Bad** `src/cache.test.ts`

```ts
import * as cache from "./cache";

it("no longer exports resetCache", () => {
  expect("resetCache" in cache).toBe(false);
});
```

**Bad** the change to `Dockerfile` in `https://github.com/example/orderly/pull/270`

```diff
-FROM node:24-slim
+FROM node:26-slim

-RUN corepack enable && corepack prepare pnpm@12 --activate
+# corepack was removed in Node 25, so pnpm is copied from its official image.
+COPY --from=ghcr.io/pnpm/pnpm:12 /opt/pnpm /opt/pnpm
+RUN for bin in pnpm pn pnpx pnx; do ln -s "/opt/pnpm/$bin" "/usr/local/bin/$bin"; done
```

### Graph

| Node | Address | Source or derived |
|---|---|---|
| the retry limit | `docs/operations.md › Retries` | derived from `config/retry.json` |
| the account of the change | the same address | derived from the diff that replaced the per-provider limits |
| the test | `src/cache.test.ts › no longer exports resetCache` | derived from the diff that removed `resetCache` |
| the install | `Dockerfile › COPY --from=ghcr.io/pnpm/pnpm:12` and the `RUN` after it | source |
| the comment's account of the change | the comment above it | derived from the diff of #270, which replaced `corepack` |
| the comment's "pnpm is copied from its official image" | the same address | **duplicate**: a second telling of the install |

| From | To | Edge |
|---|---|---|
| the retry limit | `config/retry.json` | visible |
| the account of the change | the diff that replaced the per-provider limits | **missing**: "used to be" and "no longer" name a diff by nothing its reader can open |
| the test | the diff that removed `resetCache` | **missing**: the reason it went was given in that change, and nothing names it |
| the comment's account of the change | the diff of #270 | **missing**: "was removed" explains a choice against `corepack`, which only the diff shows |

`docs/operations.md › Retries` holds both the retry limit and the account of the change: **two
claims** in one paragraph. The comment in `Dockerfile` holds two too: the account of the change,
and a restatement of the install it sits above.

### What is wrong

A reader opens `docs/operations.md` to find how retries behave now. "No longer apply" names
per-provider limits they can find in neither the file nor `config/retry.json`, and "used to be
listed here" points at a version of the file they do not have. Both say what the diff did, and only
the diff gives them a subject.

A reader of `src/cache.test.ts` finds a test whose subject exists nowhere in the tree. Why
`resetCache` went was said in the change that removed it, which the test does not name, so the
reader can neither keep the test for a reason nor drop it for one.

The comment in `Dockerfile` answers the reviewer of #270, who sees the `corepack` lines go and asks
why. After the merge, a reader opens `Dockerfile` to change the image. It has no `corepack` in it,
so the comment answers a question the file no longer raises, and its other half says what the lines
beneath it already say. The reader it helped had the diff in front of them; the file does not.

## Good

The retry section says what holds now.

**Good** `docs/operations.md`

```md
## Retries

A payment call is tried at most `maxAttempts` times (`config/retry.json`).
```

The test goes: a call to an export that does not exist already fails the type check.

The comment goes.

**Good** the change to `Dockerfile` in `https://github.com/example/orderly/pull/270`

```diff
-FROM node:24-slim
+FROM node:26-slim

-RUN corepack enable && corepack prepare pnpm@12 --activate
+COPY --from=ghcr.io/pnpm/pnpm:12 /opt/pnpm /opt/pnpm
+RUN for bin in pnpm pn pnpx pnx; do ln -s "/opt/pnpm/$bin" "/usr/local/bin/$bin"; done
```

The account of each change is in its own commit message or pull request description, as the
*Placement* section of `references/prose.md` says: "An account of a change, what it removed, moved
or replaced and why, is in its commit message or its pull request description, which are read with
the diff."

**Good** the commit that replaced the per-provider limits

```text
Replace the per-provider retry limits with one limit

As #312 asks: one maxAttempts in config/retry.json, and the
per-provider table in docs/operations.md goes.
```

**Good** the commit that removed `resetCache`

```text
Remove resetCache

It had no callers left after #298.
```

**Good** `https://github.com/example/orderly/pull/270` (its description)

```md
Move the image from Node 24 to Node 26.

Node 25 and later do not ship corepack, so `Dockerfile` copies pnpm from
ghcr.io/pnpm/pnpm:12, as https://pnpm.io/docker#adding-pnpm-to-your-own-image
gives it for a Debian-based image.
```

### Graph of the added files

| Node | Address | Source or derived |
|---|---|---|
| the first commit message | its commit | derived from its diff |
| the second commit message | its commit | derived from its diff |
| the pull request description | `https://github.com/example/orderly/pull/270` | derived from its diff |

| From | To | Edge |
|---|---|---|
| each commit message | its own diff | visible: the message is attached to the diff it describes |
| the first commit message | #312 | visible, by number |
| the second commit message | #298 | visible, by number |
| the pull request description | its own diff | visible: the description is read with the diff it describes |
| the pull request description | `https://pnpm.io/docker#adding-pnpm-to-your-own-image` | visible, by URL |

### Why

Rule 3: a dependency is named by address. A reader of a file as it stands has the file, not the
change that made it, so an account of the change names the diff by nothing that reader can open.
The instances of *Dependency* in `dont-make-me-read--glossary` list this way of naming: "the diff
that produced the text, which a reader of the text as it stands does not have".

The instances of *Dependency* in `dont-make-me-read--glossary` list the test too: "a test that
asserts a removed declaration, flag or file is gone, which only the change that removed it gives a
reason for".

The comment in `Dockerfile` was right for its reader and in the wrong place for them: its reader
reads the diff, and the pull request description is read with the diff. With it there, the reviewer
of #270 has the reason beside the `corepack` lines going, and a reader of `Dockerfile` has only the
install.

Rule 1: with the account gone, the paragraph under `docs/operations.md › Retries` holds one claim.
Rule 4: with the comment gone, the install is said once, by the lines that do it.
