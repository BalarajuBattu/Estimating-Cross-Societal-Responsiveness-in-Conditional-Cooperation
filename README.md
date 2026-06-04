# Estimating Cross-Societal Responsiveness in Conditional Cooperation

This repository contains the code, supplementary materials, and replication files accompanying the manuscript:

**Balaraju Battu, *Estimating Cross-Societal Responsiveness in Conditional Cooperation*.**

## Project Summary

Conditional cooperation is one of the most robust findings in the study of collective action. While previous research has focused on cooperation levels, punishment, and social norms, this project examines a different behavioral quantity: **responsiveness to observed cooperation**.

Using voluntary-cooperation trajectories from the cross-societal public-goods experiments of Herrmann, Thöni, and Gächter (2008), the study estimates a society-specific responsiveness parameter governing how strongly individuals adjust their behavior when observed cooperation deviates from their expectations.

The results suggest that societies differ not only in how much they cooperate, but also in how strongly individuals respond to observed cooperation.

## Repository Contents

* **Manuscript** – Main paper.
* **Supplementary Material** – Model description, estimation procedure, supplementary figures, and robustness analyses.
* **Replication Package and User Guide** – Instructions for reproducing all results.
* **MATLAB Code** – Estimation and figure-generation scripts.

## Reproducing the Results

1. Run the estimation script:

```matlab
results = calculate_cultural_betas_all();
```

2. Generate figures and analyses:

```matlab
make_beta_paper_figures
```

## Data Source

The empirical trajectories are reconstructed from:

Herrmann, B., Thöni, C., & Gächter, S. (2008). *Antisocial punishment across societies*. Science, 319(5868), 1362–1367.

## Contact

Balaraju Battu
New York University Abu Dhabi
[bb3404@nyu.edu](mailto:bb3404@nyu.edu)

