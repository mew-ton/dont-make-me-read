# Prose

How to write prose, as `dont-make-me-read--glossary` › *Reading it* says what prose is, under the
rules in `SKILL.md`.

## Saying which you are

A paragraph that explains something names it and says so: "This describes what `foo` does today."
A paragraph that something reproduces is the source, and it does not list what reproduces it: the
implementation cites the decision, the decision does not name its implementations. One clause
settles it. A reader of the decision who wants the code searches for the decision's words, which
the code carries.

## Citing

Name the owner by address, quote the words the reader needs in order to act, and only then
translate into the reader's vocabulary if it differs. Keep the quote: a translation on its own
cannot be searched for and cannot be checked against the owner.

One instance. A task tracked in another tool, written up as an issue for an agent:

> **Not this.** The whole task restated in the engineer's words, a guessed cause added, and from
> then on edited here while the tracker is not.
>
> **This.** "Task: `<tracker link>`. Reported as 'the screen freezes after saving' (QA report,
> `<report link>`). Reproduce by … Done when …". The parts the agent needs, in the reporters'
> words, each with its owner, so an edit to the substance goes to the owner.

## Saying what to do

State what the reader does. "Send it to the local server" leaves nothing else to do, where "do not
send it to the real service" leaves every other destination open.

Add a negative only for a wall the reader would otherwise walk into, as *Noise* in
`dont-make-me-read--judge` says which that is, and put it next to the statement of what the
reader does.

## Dividing by use case

The document its readers open first says what the thing is, holds what every use case needs, such
as the first set-up, and names each use case by the address where it starts.

What one use case needs and the others do not is in a section or a file of its own, at the
address where that use case starts, so that its actor reads from there to the end of that place.

## Placement

- A decision reproduced by one declaration, and read only by readers of that declaration, is that
  declaration's doc comment.
- A decision that readers reach from elsewhere too, an issue, another module, a product document,
  is in the narrowest document all of them reach, and each declaration's doc comment cites it.
- An account of a change, what it removed, moved or replaced and why, is in its commit message or
  its pull request description, which are read with the diff. A file read for what it says now
  says only that: its reader has the file, not the diff, as rule 3 in `SKILL.md` asks of every
  dependency.
- Which tool holds which kind of claim, an observation, a task, a decision, is set by the project's
  own instructions. Where they set nothing for this kind, rule 7 in `SKILL.md` applies.
