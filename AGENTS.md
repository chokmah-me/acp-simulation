# AGENTS.md — acp-simulation

Asymmetric Cognitive Projection sim: optimistic ACP vs pessimistic defense against IBLT attackers on enterprise topologies. Default branch is `master`.

## Commands

```powershell
pip install -r requirements.txt
pip install -e .
pytest tests/ -v
```

Conference-scale runs go through `acp_simulation.simulation.enhanced_runner.run_enhanced_experiment` (see README). Do not invent a second CLI.

## Work rules

- Research question is whether optimistic models trained against realistic variance outperform pessimistic models even in worst-case scenarios. Keep that the claim under test.
- Variance-reduction knobs (CRN, warmup, multi-trial) are part of the method. Do not drop them in a “quick” paper number.
- Full guidance beyond this index is in `CLAUDE.md`. Commands stay here.

## Pointers

- `README.md` — topologies and experiment API
- `CLAUDE.md` — architecture
- `tests/` — pytest
- `requirements.txt`
