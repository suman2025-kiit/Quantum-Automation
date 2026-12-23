# Distributed Quantum-Automation

# Distributed Quantum Automata for Regular Languages

This repository accompanies *Distributed Quantum Automata for Regular Languages using Modular Recognition with Terminal One-Bit Aggregation*. Two independent measure-once sites process counts of `a` modulo 3 and `b` modulo 4; each sends one terminal bit to an AND coordinator. The paper validates this example with a classical NumPy state-vector simulation and seeded synthetic outcomes, not quantum hardware.

## Files

- `regenerate_validation.py` — reproduces the paper's 12 residue-pair checks and Table II.
- `data/residue_pairs_state_vector.csv` — analytical and simulated probabilities for all 12 residue pairs.
- `data/table_ii_synthetic_counts.csv` — aggregate counts for seven words, with 8192 synthetic shots per word.
- `requirements.txt` — pinned Python dependency.

## Reproduce

Use Python 3.12 and run:

```bash
python -m pip install -r requirements.txt
python regenerate_validation.py
```

The script uses NumPy PCG64 seed `2027` and checks the reported counts `(8192, 8192, 495, 905, 56, 51, 52)`. The CSV records aggregate binomial draws, not individual shot outcomes or measured hardware data.
