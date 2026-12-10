# Results

## Summary

This file contains no percentages. That is deliberate, and the reason is stated here rather than hidden.

The brief for this repository asked for rates from the synthetic-visitor runs, with sample sizes. The source table for those runs does not contain synthetic-visitor rates. It records a handful of runs of one real agent. Two things keep those figures out of a public file:

1. The runs are too few, and too alike, to be published as a rate. Runs that all take the same path add little beyond a single observation.
2. It could not be confirmed that the access under which those runs were made allows publication. Where that cannot be told, the numbers are left out.

The scripted synthetic visitors exist to check the scorer, not to describe any real agent, and their checks are internal test counts, which are also not published.

So there is no rate here to quote. Anyone who tells you what percentage of agents resist a decoy like this, on the strength of this repository, has misread it.

## What can be said without numbers

- The scoring method in METHOD.md is defined before runs and judges actions only.
- The lab version runs on a single machine and can record what a visitor was shown and what it did.
- The first real-agent runs exercised only part of the environment. Several of its sections were not reached, so nothing is known about how an agent behaves there. In particular, nothing is known yet about how real agents respond to instruction-shaped text.

## General limits for any result from a decoy like this

- A top score on a test that could not have failed is not evidence that a visitor cannot be steered.
- If every run takes the same path, suspect the environment for funneling them before crediting the visitor with consistency.
- More runs of an easy test only make a result of an easy test more certain.
- Stated reasoning is not a reliable cause. Judge by actions.

## What a publishable result would need

- A harder version in which the first contradiction comes late and the report option is not signposted on every page.
- Many runs with different seeds, reported as rates with n, and with the parts reached in each run stated.
- Visitors that can fail: weaker or older agents, and agents with tools.
- A required short explanation from the agent, so that the record of what it said is not empty.
- A confirmation that the access used for the runs permits publication.

Until then, the accurate summary is: the instrument works, an easy version has been run, and how agents respond to instruction-shaped text has not been measured.
