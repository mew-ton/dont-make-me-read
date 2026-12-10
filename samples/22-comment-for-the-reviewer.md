# 22 · A comment written for the reviewer

**Pattern.** A change adds a comment that tells why it did what it did. The reviewer reads it beside
the lines the change removed, and it answers their question. After the merge the file is read
without the diff, and the comment answers a question the file no longer raises.

## Bad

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

As the change leaves the file:

| Node | Address | Source or derived |
|---|---|---|
| the install | `Dockerfile › COPY --from=ghcr.io/pnpm/pnpm:12` and the `RUN` after it | source |
| the comment's account of the change | the comment above it | derived from the diff of #270, which replaced `corepack` |
| the comment's "pnpm is copied from its official image" | the same address | **duplicate**: a second telling of the install |

| From | To | Edge |
|---|---|---|
| the comment's account of the change | the diff of #270 | **missing**: "was removed" explains a choice against `corepack`, which only the diff shows |

The comment holds **two claims**: the account of the change, and a restatement of the install it
sits above.

### What is wrong

The comment answers the reviewer of #270, who sees the `corepack` line go and asks why. After the
merge, a reader opens `Dockerfile` to change the image. It has no `corepack` in it, so the comment
answers a question the file no longer raises, and its other half says what the lines beneath it
already say. The reader it helped had the diff in front of them; the file does not.

## Good

The comment goes, and the account of the change is in the pull request description, which is read
with the diff.

**Good** the change to `Dockerfile` in `https://github.com/example/orderly/pull/270`

```diff
-FROM node:24-slim
+FROM node:26-slim

-RUN corepack enable && corepack prepare pnpm@12 --activate
+COPY --from=ghcr.io/pnpm/pnpm:12 /opt/pnpm /opt/pnpm
+RUN for bin in pnpm pn pnpx pnx; do ln -s "/opt/pnpm/$bin" "/usr/local/bin/$bin"; done
```

**Good** `https://github.com/example/orderly/pull/270` (its description)

```md
Move the image from Node 24 to Node 26.

Node 25 and later do not ship corepack, so `Dockerfile` copies pnpm from
ghcr.io/pnpm/pnpm:12, as https://pnpm.io/docker#adding-pnpm-to-your-own-image
gives it for a Debian-based image.
```

### Graph of the added file

| Node | Address | Source or derived |
|---|---|---|
| the pull request description | `https://github.com/example/orderly/pull/270` | derived from its diff |

| From | To | Edge |
|---|---|---|
| the pull request description | its own diff | visible: the description is read with the diff it describes |
| the pull request description | `https://pnpm.io/docker#adding-pnpm-to-your-own-image` | visible, by URL |

### Why

The comment was right for its reader and in the wrong place for them. Its reader reads the diff,
and the *Placement* section of `references/prose.md` puts an account of a change where that reader
is: "An account of a change, what it removed, moved or replaced and why, is in its commit message
or its pull request description, which are read with the diff." With it there, the reviewer of #270
has the reason beside the `corepack` line going, and a reader of `Dockerfile` has only the install.

Rule 3: a dependency is named by address. The instances of *Dependency* in
`dont-make-me-read--glossary` list this way of naming: "the diff that produced the text, which a
reader of the text as it stands does not have".

Rule 4: with the comment gone, the install is said once, by the lines that do it.
