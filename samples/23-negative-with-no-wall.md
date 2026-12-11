# 23 · "Do not send it to the real service"

**Pattern.** The writer lists what the reader must not do, and never says what to do. Each
negative rules out one thing no reader was about to do, and leaves everything else open.

## Bad

**Bad** `docs/testing.md`

```md
## Testing checkout locally

Do not send test payments to the real payment service. Do not use the production API key. The
tests do not need the staging database.

Do not run `pnpm test:live`: it charges the card in `.env`.
```

### Graph

| Node | Address | Source or derived |
|---|---|---|
| "Do not send test payments to the real payment service" | `docs/testing.md › Testing checkout locally` (first sentence) | **noise**: nothing the reader has in hand sends a payment there, and it does not say where one goes |
| "Do not use the production API key" | `docs/testing.md › Testing checkout locally` (second sentence) | **noise**: the reader has no such key, and it does not say which key to use |
| "The tests do not need the staging database" | `docs/testing.md › Testing checkout locally` (third sentence) | **noise**: no reader was about to start one |
| "Do not run `pnpm test:live`" | `docs/testing.md › Testing checkout locally` (second paragraph) | a wall: the script is in `package.json`, beside `pnpm test`, and it charges a card |

The first paragraph is also **two claims** and more, three negatives cited as one. It has no edge
to `config/test.json`, which holds where the tests send a payment: nothing in it says what the
reader does, so nothing in it depends on what they do it with.

### What is wrong

A reader of the first paragraph knows three things to avoid and not one thing to do. They conclude
that whatever it does not forbid is allowed: a shared sandbox of the provider, a colleague's
machine. The writer then adds a negative for each of those as they think of it, and the reader
looks for the ones still missing.

The last negative is different. `pnpm test:live` is a command the reader finds next to the one
they want, and running it costs money: that is a wall they would walk into.

## Good

**Good** `docs/testing.md`

```md
## Testing checkout locally

Start the local payment server with `pnpm provider:fake`, then run `pnpm test`. The tests send
every payment to `providerUrl` in `config/test.json`, which is that server.

Run `pnpm test`, not `pnpm test:live`: the second charges the card in `.env`.
```

### Graph

| From | To | Edge |
|---|---|---|
| `docs/testing.md › Testing checkout locally` | `config/test.json` (`providerUrl`) | visible, converging: it names the key and repeats no value |

### Why

Rule 2: everything in the paragraph changes what the reader does next. The *Noise* section of the
skill `dont-make-me-read--judge` says when a negative is noise, and its table what the reader
concludes from one. The *Saying what to do* section of `references/prose.md` says what to write
instead: with where a payment goes stated, the real service, the production key and the staging
database need no sentence, because the reader is given nothing that leads to them.

The negative that stays guards a wall, and sits next to the positive statement it guards.
