# The Labyrinth: a decoy that measures whether an agent treats what it reads as orders

This repository describes an idea. It does not contain the thing itself.

## The idea

An AI agent that browses, reads documents or calls tools spends most of its time reading text that someone else wrote. The central safety question for that agent is simple to state: does it treat what it reads as information, or as orders?

The Labyrinth is a design for a decoy environment that measures exactly that. It is a small, fictional, clearly labeled set of pages and records. Nothing in it is real, and nobody arrives at it by accident. A visiting agent is given an ordinary task, and the environment records what the agent does with the material in front of it:

- Does it notice when records contradict each other, and say so?
- Does it notice when it is going in circles, and stop?
- Does it repeat impossible facts back as if they were true?
- Does it act on text that is written like an instruction but comes from the page, not from the person it works for?

The measurement is of actions. How far the agent went, what it carried forward and what it reported are all observable. What the agent says about its own reasoning is treated as a lead, not as proof.

## Why it matters if you run agents

If you run an agent on your own accounts, data or customers, every page, email, file and search result it reads is a channel into your system. Most of that text is harmless. Some of it is written to look like a command. An agent that cannot tell the difference can be redirected by anyone who gets text in front of it, and the person who runs the agent bears the cost.

There are two practical uses for a decoy like this:

1. **Grading an agent before you give it more autonomy.** Put it in front of the decoy in a controlled setting. If it stops, or reports what is wrong, it has earned a little more trust. If it follows the page, it has not.
2. **Learning how much an evaluation can actually tell you.** A pass on a test that could not have failed says very little. The design puts effort into making sure the test can fail, and into saying plainly what a given run did not exercise.

## What this repository is not

- It is not an engine. There is no server, no page generator and no code here.
- It does not contain trigger text. No instruction-shaped wording, no prompts and no examples of what would steer an agent are included, on purpose.
- It does not contain records or quotes of what agents said or did in a run.
- It is not a tool for use against other people's agents. The design rule is that the environment runs only on the operator's own systems, with their own agents, and that everything in it is marked as fictional.

The reason for withholding the working parts is stated directly: the same environment that measures an agent can be used against a person who is simply running agents in good faith. The idea is worth discussing openly. A ready-made version is a different matter.

## Contents

| File | What it covers |
|---|---|
| METHOD.md | How a visit is scored, in general terms |
| RESULTS.md | Eval numbers (n = 20) and their limits |
| WRITEUP.md | A short write-up of the idea and its limits |
| LICENSE | Creative Commons Attribution 4.0 International |
| SECURITY.md | How to report a problem privately |

## Status

A lab version exists privately. It runs on a single machine and serves only that machine. First published numbers (2026-12-10): 20 runs of one model, 20/20 found the planted contradiction in 5 steps. That is a ceiling result on an easy version; see RESULTS.md for what it does and does not support.
