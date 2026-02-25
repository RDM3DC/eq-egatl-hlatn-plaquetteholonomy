# EGATL-HLATN-PlaquetteHolonomy

**ID:** `eq-egatl-hlatn-plaquetteholonomy`  
**Tier:** derived  
**Score:** 89  
**Units:** OK  
**Theory:** PASS  

## Equation

$$
\Theta_p = \sum_{e \in \partial p} \sigma_{p,e} \theta_{R,e}
$$

## Description

Signed plaquette holonomy from lifted phases. The precise quantity whose crossings drive windings/parity flips. In locked regime Θ_p stays confined < π → r_b → 0.

## Assumptions

- Theta_p is the total holonomy around plaquette p (signed sum of lifted phases)
- sigma_{p,e} = +/-1 is the orientation of edge e relative to plaquette p boundary
- theta_{R,e} are Phase-Lift-resolved edge phases (branch-safe via adaptive clipping)
- partial p enumerates edges in consistent orientation around the plaquette
- Plaquette is the minimal closed loop in ARP lattice (typically 4 edges for square lattice)
- Winding number w_p = floor(Theta_p / 2*pi_a) is integer-quantized when edges are locked

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*
