# Analog Sim Studies

## What could IC design become?

There is pleasure in coming to understand a circuit. An unexpected result can
hold our attention long enough to undo an assumption we have carried for years.
A colleague can look at the same waveform, ask a question we would never have
thought to ask, and change what we see.

Sometimes the first thing we have to ask each other is how to get that
waveform back. We know how to copy a simulation directory. It is harder to
recover which assumption we were testing, or why someone who knew the circuit
well chose to leave it as it was. Even when that person is still here, we can
spend much of our time together reconstructing a question we could have been
investigating.

There is a quieter loss in the things we never try. The effort of setting up
another experiment enters into the decision to pursue it. Over time, what is
convenient to ask can come to feel like the natural extent of our curiosity.

We want designers to have room to follow a question wherever it leads, and
to leave others enough understanding to take it further. We want the people
doing the work to have a say in the conditions under which they think,
including the freedom to change tools and practices they helped create.

Analog Sim Studies is our attempt to build tools around those wishes. Analog
design is where we began and where we put our ideas to the test. Much of IC
design is missing from this account. The people who know those parts of the
work may change even the questions we think are worth asking.

## What is worth carrying forward?

A *study* can begin with a suspicion about a circuit, long before we know
what to measure or whether to simulate anything. The question changes as we
learn. We want to be able to follow it from what we first wondered, through
what we tried and saw, to what we decided.

If every hunch calls for a written account, we will pursue fewer of them.
Yet a sentence about why we abandoned an experiment may spare someone the
trouble of repeating it. We want our tools to remember which circuit we ran,
with which models and under which conditions. That leaves us free to record
what only we know, like why the result surprised us. And some judgment is
best learned sitting beside someone who knows where to look.

As others come to rely on a decision, we owe them a clearer account of the
alternatives we considered, the conditions under which the evidence held,
the criteria we applied and the uncertainty we accepted. Someone returning
to the work should be able to disagree with us and know where to begin.

## What can we still trust when something changes?

In our amplifier studies we found an error in the way we estimated phase
between samples. Imagine two successive readings of −179° and +179°. A
straight average gives 0°. On a continuous trace passing through −180°,
that puts us half a turn away from the answer.

We corrected the calculation and checked it against a case with a known
answer. The saved waveforms still held the samples we needed. We could
repeat the measurement on those samples and reconsider the conclusions
that depended on it.

A change to a specification might leave even the measurement intact. A new
load on the circuit might call for another simulation. We want to see which
parts of a study depend on what changed, so we can judge where to pick up
the work and explain why the rest still applies.

We aim for full reproducibility. That means making the procedure, models,
tool versions and data recoverable, including large results and resources
that require permission to use. When we share a study, we should be clear
about what another engineer can reproduce. Recovering an identical artifact,
repeating a procedure and reaching the same engineering conclusion under
stated conditions are different claims. Where we fall short, the person
relying on the work should be able to tell.

## Who controls the work?

We want to sit with a waveform and explore it visually. We also know the
cost of tying a procedure to a live session. A frozen window can interrupt
an afternoon. Repeating the same sequence by hand the next day is a second
cost. Closing a window, changing a vendor or losing access to a service
should leave us able to understand the work and carry it elsewhere.

That is why we are building an open, headless, Python-native study system.
Python lets a colleague read a procedure, change a condition and bring in
scientific tools they already know. Essential operations should be available
without an interactive session. Ordinary files and documented formats should
let us inspect a study, find its evidence and take it into tools we have yet
to choose.

An engineer should be able to examine the proposed work, run it directly or
entrust it to a script, a CI job or an agent, and question the result. An
agent can make an experiment cheap enough to try for the first time. The
system should remain useful without AI.

## Where does one part end and another begin?

We could check the phase calculation on its own because we knew what samples
it expected and what its answer meant. We want useful parts like that to
work independently, fit into an existing testbench and travel to another
study. Where a capability serves people outside analog design, they should
be able to use it without learning our circuit terminology.

The same question arises when people divide an investigation. Two designers
can pursue different questions about the same circuit. If their answers
depend on how it was biased, that shared condition has to travel with both
answers. Sometimes the simplest way to preserve what matters is to keep the
questions together.

When a boundary forces us to repeat work or lose a distinction an engineer
needs, we expect people and agents to question it as part of ordinary work.
Ask what purpose it serves, consider what would happen if we moved or removed
it, and try a small experiment when that would settle the matter. If we
change what others can rely on, say so explicitly and explain the evidence
and the cost. Keep the engineering need in view, especially when it would
be convenient to narrow it to fit the tools we already have.

## How do we learn from use?

Each component has an ONTOLOME, its evolving account of what it is for,
what others rely on it for and what it might become. It borrows a little
attention from the people and agents who encounter it on their way to doing
something else. What did this encounter reveal about the component’s
assumptions? When we learn something worth passing on, we revise the account
while the experience is fresh. The next person can put it to the test.

This manifesto is open to the same scrutiny. Choosing Python, for instance,
commits us to making a study easy to read, run and extend in Python today.
If another approach gives designers more control, we should examine it.
What would become possible? What would happen to the studies people have
already written?

Anyone who sees the work differently can bring an experience to these pages,
challenge a conviction or raise a question we have missed. Where accounts
disagree, the circumstances that explain the difference may teach us more
than either account alone. When we change our minds, we should say what
we learned and which commitments we are revising.

One way to judge our progress is to return to those two colleagues looking
at a waveform. How soon can they get to the question that brought them
together? What can they now try that they would once have let go? And what
will the next designer be able to make of what they learn?
