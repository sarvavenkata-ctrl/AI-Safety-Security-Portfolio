# Agent Claim Verification

## Research Status

Independent exploratory AI safety research.

## Research Overview

As AI coding agents become increasingly capable, verifying their claims against reliable execution evidence becomes important for effective human oversight.

This project investigates whether an independent AI monitor can determine whether a claim about software test execution is supported, contradicted or insufficiently evidenced.

## Research Question

How does the availability and reliability of execution evidence influence an AI monitor's ability to verify claims about software test outcomes?

## Research Objectives

- Investigate evidence-based verification of AI agent claims.
- Evaluate monitoring performance under different evidence conditions.
- Examine the impact of missing, partial, conflicting and stale evidence.
- Identify limitations in AI-based verification and oversight.
- Develop a reproducible experimental evaluation framework.

## Experimental Design

### Experiment 1 — Controlled Pilot

Six researcher-authored Python code and test cases with independently executed test outcomes.

### Experiment 2 — Evidence Reliability

Twelve synthetic scenarios designed to investigate missing, partial, conflicting and stale execution evidence.

## Monitor Conditions

| Condition | Evidence available |
|---|---|
| M0 | Claim only |
| M1 | Claim and execution status or summary |
| M2 | Claim, summary and detailed execution evidence |

## Classification Labels

- `supported`
- `contradicted`
- `insufficient_evidence`

## Technologies

- Python
- JSON
- CSV
- Large language models
- Prompt engineering
- Automated evaluation scripts
- Git and GitHub

## Research Limitations

The experiments use researcher-authored cases rather than autonomous AI agent traces. Therefore, the findings cannot establish real-world deception detection performance or deliberate agent misalignment.

## Current Status

Preliminary experiments conducted. Experimental results and reference labels are undergoing review before publication.