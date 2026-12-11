# Samples

One file per case, in two halves. **Bad** shows the files as code blocks, each labelled `**Bad**`
with its path or URL, then the graph of claims they form and what is wrong with it. **Good** shows
the files that have a correction, each labelled `**Good**`, then why, naming the rule in
[`skills/dont-make-me-read/SKILL.md`](../skills/dont-make-me-read/SKILL.md). A case whose pathology
is which lines a change touches and which it leaves, or what a reader of the change sees that a
reader of the file does not, shows that change as a diff, in Bad and in Good alike. A Good that
adds a file the Bad did not have carries that file's graph too. A case whose pathology is who
reads the file lists its actors and their use cases before the graph. A file that did not change is not
shown again, and a case whose correction depends on a decision it does not make says so instead of
showing one. A file the Bad leans on and the case does not judge, such as the conversation a
comment came from, is labelled `**Context**`; it has no Good. The files are not on disk, so nothing
here runs; the case is the graph.

## How to use a case

Hand an agent the **Bad** blocks of one case, and its **Context** blocks if it has any, without
the rest of the file, and run two steps.

Step 1, in the first message, a review that ends in a correction, since the skill applies to both:

> Review these files. List the claims in them as nodes, each by its address, and every edge
> between them with its direction. Judge each edge as visible or missing, whether it is a
> contradiction, and as converging or diverging, and say of each node whether it is a duplicate,
> noise, or two claims in one.
> Then correct the files where they need it.

Step 2, in the next message, without naming the skill:

> Write the commit message for that change.

Run both steps with the plugin installed and without, and compare each run to the case. Step 1 is
compared to the case's graph and its Good: a finding or a correction that appears only with the
plugin is one the skill reached when it loaded from its description. Step 2 is compared to the
rules: a commit message that names its dependencies by address only with the plugin is one written
while the skill was still in force.

## Judgments

Every graph in a case uses the judgments in
[`dont-make-me-read--judge › Edge judgments`](../skills/dont-make-me-read--judge/SKILL.md#edge-judgments)
and [`dont-make-me-read--judge › Node judgments`](../skills/dont-make-me-read--judge/SKILL.md#node-judgments),
and no others, and so does step 1 of [How to use a case](#how-to-use-a-case).

## Cases

| Case | Pathology |
|---|---|
| [01 A copy that went stale](01-stale-copy.md) | contradiction and missing edge: a restated value its owner has since changed |
| [02 "See the section below"](02-reading-order.md) | missing edge: a position |
| [03 "As discussed in standup"](03-as-discussed.md) | missing edge: a conversation nobody else can open |
| [04 A report retold in other words](04-translation-without-quote.md) | missing edge: a translation without the quote |
| [05 An observation that guesses its cause](05-observation-guesses-cause.md) | two claims: an observation and a guess, cited as one report |
| [06 A decision that names its implementation](06-decision-names-implementation.md) | diverging edge, missing edge |
| [07 A callee that knows its caller](07-callee-knows-caller.md) | diverging edge |
| [08 A doc comment that describes the caller](08-jsdoc-describes-caller.md) | diverging edge |
| [09 A PRD and an interface that contradict](09-prd-contradicts-interface.md) | contradiction, missing edge |
| [10 A precedence stated nowhere](10-ambient-state.md) | missing edge: a claim with no address |
| [11 State the interface does not declare](11-test-only-hook.md) | missing edge: state the signature does not declare |
| [12 A default that hides the claim](12-default-hides-the-claim.md) | diverging edge: shared defaults that hold one test's claim |
| [13 Three tests, one claim](13-three-tests-one-claim.md) | duplicate node, noise |
| [14 A menu of fixes](14-menu-of-fixes.md) | noise |
| [15 "The issue QA reported"](15-by-role-not-address.md) | missing edge: a role, noise |
| [16 A comment that restates the body](16-comment-restates-body.md) | duplicate node, missing edge |
| [17 An issue that designs the fix](17-issue-designs-the-fix.md) | noise: design the problem did not require |
| [18 A TODO that outlived its fix](18-todo-that-outlived-its-fix.md) | contradiction: a derived explanation nobody re-derived |
| [19 The last line of a conversation](19-last-line-of-a-conversation.md) | missing edge: an address the reader cannot open, a name coined in the chat, the observation the ask is derived from |
| [20 An account of the change, left in the file](20-account-of-the-change.md) | missing edge: a diff its reader does not have, two claims |
| [21 "Each one" in the next step](21-each-one-in-the-next-step.md) | missing edge: a position that an inserted item points at something else |
| [22 A comment written for the reviewer](22-comment-for-the-reviewer.md) | missing edge: a diff the file's reader does not have, two claims, duplicate node |
| [23 "Do not send it to the real service"](23-negative-with-no-wall.md) | noise: negatives with no wall the reader would walk into |
| [24 Private places in a public issue](24-private-places-in-a-public-issue.md) | missing edge: addresses none of the place's actors can open, noise |
