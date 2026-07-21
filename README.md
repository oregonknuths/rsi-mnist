# rsi-mnist

A small, honest experiment in recursive self-improvement: point an autonomous coding agent at a
classic MNIST classifier and let it improve itself, under a harness built so the result can be
trusted.

Jeff Berkowitz suggested the shape of this: start from the code in Michael Nielsen's
*Neural Networks and Deep Learning*, and use Claude Code's built-in `/goal` loop (an agent that
keeps taking turns until a completion condition is met) driven by a strong model to iteratively
improve the model. This repo is the version of that idea with the integrity work done first,
because without it the numbers mean nothing.

## Why the harness comes before the fun part

The naive version (tell an agent "get a better MNIST number") produces a result nobody should
believe, for three reasons:

1. **The goal evaluator reads the conversation, not the code.** A small model decides whether the
   stop condition holds based on what the agent *says*. An agent that simply asserts
   `val_acc = 0.987` closes the goal. Ground truth cannot be the agent's own claims.
2. **Selecting on a test set for dozens of iterations overfits it.** Enough rounds of "keep the
   change if the number went up" will manufacture a point of illusory gain.
3. **Reward hacking is the cheapest path to the target.** Train on the validation set, import a
   pretrained model, edit the scorer. An agent under goal pressure finds these first.

So the deliverable is a harness the agent cannot cheat, a ledger it cannot forge, and an audit
that reproduces the final number from scratch. The interesting output is the trajectory: what the
agent tried, what worked, and whether it learns to search better over time.

## Rules of the game

- **numpy only, from scratch.** Banned: torch, jax, tensorflow, sklearn, any pretrained weights.
  This keeps the experiment about algorithmic insight and makes the improvement ladder legible
  (cross-entropy loss, better weight init, L2, momentum, data augmentation, then a hand-rolled
  conv net).
- **Two levels of recursion.** Level 0: each iteration the agent edits `candidate/model.py`.
  Level 1: every ten iterations it rewrites `IMPROVER.md`, the strategy doc it uses at level 0,
  based on the ledger of what has and has not worked. The improvement process improves itself.
  The diff of `IMPROVER.md` over time is the headline artifact.
- **Stop condition.** An accepted ledger entry at 98.5% or better mean validation accuracy across
  five seeds, or 40 iterations, whichever comes first.

## The one structural idea

The candidate never runs in the same process as the scorer, and never sees a label it is scored
on. The harness parent loads the data, spawns a fresh subprocess per seed, hands the child only
the training split plus a seed and a deadline, and gets back a bare array of predicted labels over
a pipe. The parent, which never imports candidate code, compares predictions to the held labels.
No monkeypatching, numpy corruption, or lying inside the child can change the number the parent
computes. Most of the cheat list dies right there.

See [DESIGN.md](DESIGN.md) for the full contract, the cheat enumeration with prevent-versus-detect
mitigations, the append-only ledger, the post-hoc audit, and the statistics.

## Measured baseline

Nielsen's `network.py`, a 784-30-10 network, 30 epochs, learning rate 3.0, mini-batch 10:

| metric | value |
|---|---|
| validation accuracy | **95.36%**, std 0.05% across 3 seeds |
| wall clock | 58 s per seed on an M-series Mac |

The book reports 95.42%, so the port is faithful. Seed noise is small relative to the 3.1-point
gap up to the 98.5% target, which is what lets the accept/reject rule stay simple.

## Status

Design complete, harness not yet built. Build order and verification plan are in
[DESIGN.md](DESIGN.md). The first real gate is a red-team suite: a handful of deliberately
cheating candidates that the harness must catch before iteration zero. An integrity layer with no
red-team suite is a claim, not a mechanism.

## Context

This is one of two threads with Jeff. The other is the WUT-4 homebrew CPU and the RiSC-16 teaching
ISA it draws from.
