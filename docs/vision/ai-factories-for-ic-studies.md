# What could an AI software factory contribute to IC design?

In February 2026, StrongDM described a software development practice in which
agents take a specification, build software, exercise it against scenarios,
and revise it in response to the results. One difficulty they encountered
was that an agent could satisfy a narrow test while missing the intended
behavior. They describe keeping some scenarios outside the codebase being
changed. [StrongDM’s account](https://factory.strongdm.ai/)

For Analog Sim Studies, the question is whether a similar loop could help a
designer pursue an investigation they would otherwise set aside. A prepared
deck, a simulator, a measurement, and a report already give us parts that can
be exercised separately. An agent could assemble a study from them. The
designer could inspect or replace any part and rerun the study from Python
or the command line. The following is a proposed experiment.

## Try it on a measurement we understand

Give an agent the public OTA study and ask it to investigate whether a coarse
AC sweep gives a trustworthy estimate of the first downward unity-gain
crossing. Let it propose a denser sweep around the crossing and report where
the estimate changes appreciably. Keep the original deck, both sets of sweep
points, the raw waveforms, and the measurement version with the report. A
designer should be able to trace a disputed number back to the samples.

Before the trial, have an engineer choose a tolerance and reserve an analytic
transfer function with a known crossing, plus one that never crosses unity.
Use those cases to evaluate the proposed measurement independently. The
second case tests whether the study can say that the requested quantity is
undefined. Agreement on these cases supports a claim about the measurement
under those conditions. The OTA fixture uses one set of process models, so a
claim about manufacturing variation would require different evidence.

Compare the agent-assisted investigation with an engineer using the same
tools and simulation budget. Did either uncover an assumption the other
missed? How much engineer time went into preparation and correction? Could a
second person reuse the result after changing the tolerance? Those answers
would help us decide which parts of the work merit further automation and
which decisions still need a conversation with the designer.
