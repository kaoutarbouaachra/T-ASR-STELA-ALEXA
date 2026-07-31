# STELA and ALEXA for the T-Adaptive Segment Routing Problem

This repository contains the implementations of **STELA** and **ALEXA** used in the paper:

> **The T-Adaptive Segment Routing Problem**

Authors:
- Amal Benhamiche — Orange Research, Châtillon, France
- Kaoutar Bouaachra — École Polytechnique, Palaiseau, France
- Yannick Carlinet — Orange Research, Châtillon, France
- Morgan Chopin — Orange Research, Châtillon, France
- Eric Gourdin — Orange Research, Châtillon, France
- Nancy Perrot — Orange Research, Châtillon, France

## Repository content

This repository provides the code and data required to reproduce the computational experiments presented in the paper.

It includes:

- the implementation of **ALEXA**, the assignment-based lexicographic optimization approach;
- the implementation of **STELA**, the threshold-exceedance-based lexicographic optimization approach;
- the benchmark instances used in the experiments;
- the scripts required to run the algorithms and reproduce the reported results.

## Requirements

The experiments rely on:
- Python 3.10.11
- Gurobi Optimizer 13.0.2




For detailed installation and execution instructions, see:
 
```bash
codes/Algorithm_codes/alexa/README.md
codes/Algorithm_codes/stela/README.md
```

Most scripts must be launched with `python -m ...` from `codes/Algorithm_codes` so that Python imports resolve correctly.## ECMP backend (nt4python or NetworkX)
 

## ECMP backend (nt4python or NetworkX)
ECMP split coefficients can be computed by two interchangeable backends, chosen at runtime through the `T_ASR_ECMP_BACKEND` environment variable:
 
- `scratch` — NetworkX, cross-platform (works on Windows).
- `nt` — nt4python (Orange NetworkTools), Linux / WSL only.
- unset / `auto` — tries nt4python, falls back to NetworkX if it is unavailable.
```bash
export T_ASR_ECMP_BACKEND=scratch   # recommended on Windows
```
 
All solver code imports from `core.ecmp` only; that module is a selector that loads the right backend.