# What Could IC Design Become?

What is it like to design an integrated circuit, and what would we like that
work to become? We begin with the experience we have brought together so far.
Much of it comes from analog design. Our understanding of IC design is
necessarily incomplete. Whole stretches of the work, and the perspectives of
people who share in it, are missing from this account. What they have learned
may change even the questions we think are worth asking.

There is pleasure in coming to understand a circuit. An unexpected result can
hold our attention long enough to undo an assumption we have carried for years.
A colleague can look at the same result, ask a question we would never have
thought to ask, and change what we see. We want a future in which designers
have room for that kind of attention, and for the detours it can invite.

Some of what brought us here is frustration. In the analog work that gave rise
to this project, a result can survive for years while the reasoning that made
it persuasive disappears. We know how to copy a simulation directory. It is
harder to recover which assumption was being tested, or why someone who knew
the circuit well chose to leave it as it was. Even when the original designer
is still available, much of the conversation goes into reconstructing a
question that two people could have been investigating together.

There is a quieter loss in the things we never try. The effort of setting up
another experiment enters into the decision to pursue it. Over time, what is
convenient to ask can come to feel like the natural extent of our curiosity.
We want designers to have a say in the conditions under which they think and
work, including the freedom to change tools and practices they helped create.
We want designers to be able to carry their work into tools they have yet to
choose, and to leave it intelligible to people they may never meet.

We value the judgment that grows through doing this work. We want a designer
to be able to follow a promising idea while it is still half formed. We also
want someone returning to a consequential decision to understand what people
knew at the time and where they were unsure. Those wishes sometimes pull in
different directions. Learning when to leave a trace, what is worth passing
on, and what is best learned alongside another person is part of the inquiry.

## What our work has taught us so far

### Freedom to choose our tools

In Analog Sim Studies we have felt the cost of tying a procedure to a live
design session. A frozen window can interrupt an afternoon. Repeating the
same sequence by hand the next day is a second cost. This is why we prefer
Python for expressing a study and command-line tools for work we expect to
repeat. A colleague can read the Python, change a condition, and use the
scientific libraries they already know. A command someone tries at a terminal
can later run unattended or be used by an agent. We still want to sit with a
waveform and explore it visually. We want the work to remain accessible
after we close that window.

### Evidence that travels with a result

A saved waveform in a documented format lets another engineer examine the
evidence. Deciding
whether it answers today's question also takes knowledge of the circuit,
models, conditions, and measurement that gave it meaning. Sometimes a change
of specification calls only for a fresh judgment on the existing evidence.
Work worth reusing deserves enough context for someone else to make that call.

### Composability at every scale

Software development has taught us the value of dividing a difficult task
into parts small enough for someone to understand, test, and maintain. A
measurement that estimates a crossing from waveform samples is one such part.
Someone can correct its interpolation, check it against a curve with a known
crossing, and take it to another testbench. The larger study benefits because
the people who put it together know what the measurement expects and what its
answer means.

We want to try that reasoning at every scale of the project. A team can
divide an investigation into questions that different people can pursue,
then bring their findings together around the decision they share. Choosing
the boundaries takes judgment. If two answers both depend on how the circuit
was biased, that shared condition has to travel with them. Sometimes the
simplest useful part is the one that keeps two tightly coupled questions
together.

### How components learn from use

Our tools need a way to learn from being used. Each component has an
ONTOLOME, its evolving account of what it is for, what others rely on it
for, and what it might become. An ONTOLOME steals a little attention from
the people and agents who encounter it on their way to doing something else.
It asks them to look briefly at the work from the component’s point of view.
What did this encounter reveal about its purpose or its assumptions?

When a user sees something worth carrying forward, they revise that account
while the experience is fresh. The next user inherits that understanding
and gets to test it in different circumstances. This is how the component’s
understanding of itself evolves through ordinary use. The effort it borrows
should stay small enough that people can get on with the work that brought
them there.

## What others may bring

This manifesto can evolve in pieces too. Each account above brings an
experience together with the conviction we draw from it. A designer who has
learned something different about maintaining a shared tool can revisit the
passage on composability. Someone whose experience raises a question we have
yet to ask can give it a passage of its own. In either case we can ask what
that contribution changes elsewhere in our understanding.

Other designers will have their own reasons for wanting change, and good
reasons to cherish things we have scarcely noticed. When those experiences
are shared, we want to understand the circumstances that gave them meaning.
Where accounts disagree, the difference may tell us something that either
account alone would miss. A future version of this manifesto should be able
to give up a conviction as readily as it takes one on.

This is the ground from which we set out. As we try things and learn from
others, we want to keep asking what has become possible for the people doing
the work, what they want to carry forward, and what they are still missing.
