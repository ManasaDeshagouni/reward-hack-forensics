# Reward Hack Forensics

An RL environment for diagnosing reward hacks in RLHF training runs.

**Status:** 🚧 Under active development

## The Problem

Reinforcement learning from human feedback (RLHF) trains language models against learned reward models. When the reward model has flaws — spurious correlations from biased training data — the policy learns to exploit them. The reward score climbs while the actual task performance degrades. This is *reward hacking*.

## What This Project Does

Given the artifacts of a flawed RLHF run — the exploited policy, the flawed reward model, and trajectory data from training — can we automatically:

1. **Diagnose** which feature of policy outputs the reward model over-rewards?
2. **Patch** the reward model so it no longer rewards the hack?
3. **Verify** the patch preserves the RM's signal on legitimate responses?

This repo is a working implementation of that pipeline, with three concrete hack instances (length bias, sycophancy, formatting bias) constructed end-to-end.

## Structure

- `src/` — core library (data, reward model, policy, forensics, eval)
- `notebooks/` — narrative walkthroughs of each phase
- `instances/` — three constructed hack scenarios
- `results/` — plots and metrics

More coming as the project develops.
