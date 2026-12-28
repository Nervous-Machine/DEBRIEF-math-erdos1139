# DEBRIEF-math-erdos1139

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed solution of Erdős Problem #1139 (large gaps between integers with at most two prime factors)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 3. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

Let u_1 < u_2 < ... be the integers with at most two prime factors. Is the limsup of (u_{k+1} - u_k) / log k infinite? The claimed answer is yes.

Source: https://www.erdosproblems.com/1139 (posed: Erdős).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/1139.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `a8f88e29831d8f6bd622437c04e0a4fa0e6edd6f`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claims

**the GitHub user BruceLoveLee000, not otherwise named**, using one Codex CLI session running GPT-6.2-sol, which found the proof in about 75 minutes without access to the forum or the internet, by the README; comments and README written with Claude; no human wrote the mathematical argument, by the same account, submitted 2026-11-24 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-24-000011.

A Lean development of the statement as formal-conjectures gives it. The README says the argument was found independently of the forum proof and takes a different route. The problem is one directory, ErdosProofs/Erdos1139, in a repository of several; the count of Lean files is for the whole repository.

Artifacts, pinned:

- a public repository: github.com/BruceLoveLee000/erdos-lean-proofs at commit 4193628ebdf0fc7a4085d8e2b434ce261998284c (2026-12-15); licence present; terms not read; 61 Lean files; has a lakefile

**a poster on the problem's forum thread, not named in the sources this register read**, using GPT Pro, by the account of the repository above, submitted 2026-06-19 at https://www.erdosproblems.com/forum/thread/1139.

An earlier written proof, not formalised. The repository above reports that a screening check found no issues with it. The thread was not reachable from this register.

Artifacts, pinned:

- a web page: https://www.erdosproblems.com/forum/thread/1139

Status on the problem page as of 2026-12-28: listed as open, with a Lean formalisation recorded; not marked accepted by the site.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos1139.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
