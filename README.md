# Erdős problem 644: transversals of set families

Take a finite family of k-element sets in which every seven or fewer members can be hit by two points. How many points are needed to hit the whole family? The conjecture is (3/4 + o(1))k. It is **not solved** here.

## Main result

The latest draft claims the partial bound `tau(H) <= ceil(6k/7)` for every integer k >= 2, including a new argument for k = 7. It has had internal AI audits only. It is not externally reviewed, and it is not a certified priority claim. Authorship details and the human verification paragraph are unfinished.

[Manuscript PDF](manuscript/six_sevenths_v3.pdf) · [TeX source](research/claude644_work/fable_publication_revision_20260926/manuscript/six_sevenths_v3.tex) · [Status and limitations](STATUS.md)

## What is here

| Path | Contents |
|---|---|
| [note_644.md](note_644.md) | Working note: structured bounds, failed reductions, constructions, corrections |
| [manuscript/](manuscript) | The current PDF |
| [research/](research), [codex/](codex) | Research sources, reports and experiments |
| [evidence/](evidence) | Certificates, logs and large notes as ZIP archives |
| [verification/](verification) | Output of the checks |
| [PROVENANCE.md](PROVENANCE.md) | Where the files came from, with hashes |

## How to check

Python 3.10 or newer, no other packages:

```sh
python3 -B -S research/claude644_work/fable_publication_revision_20260926/manuscript/check_cases.py --max-rank 120
python3 -B -S research/claude644_work/fable_publication_revision_20260926/k7/verify_k7.py
```

On 7 October 2026 all 2,008,516 branch checks for ranks 7 to 120 and the rank-seven checks passed. These are finite checks, not a formal proof.

To unpack the archived evidence: `python3 tools/unpack_evidence.py`. Older discovery programs may need NumPy, SciPy, SymPy, python-sat or external solvers, and some assume local paths. Some very large proof traces are not uploaded; they are listed in `provenance/local-only-large-traces.json`.

## Credits

AI-assisted research with Claude and Codex. Problem source: [Thomas Bloom's page](https://www.erdosproblems.com/644). Other problems: [index](https://github.com/cubres/erdos-research-index).

## Licence

Our own programs are under the [MIT licence](LICENSE). Manuscripts and third-party material are not covered by it.

Working log: [docs/LOG.md](docs/LOG.md).
