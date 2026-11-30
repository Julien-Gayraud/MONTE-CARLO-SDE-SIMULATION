# Monte Carlo simulation of stochastic differential equations

When estimating an expected payoff, should you simulate more paths, refine the time grid, or change the estimator? This notebook compares Euler–Maruyama, Milstein and second- and third-order Richardson–Romberg extrapolation (RR2 and RR3). It studies how discretization bias, sampling variance and computational cost influence that choice.

**Julien Gayraud** · Master El Karoui, Probability and Finance · Numerical probability course taught by Gilles Pagès  
[Open the notebook (in French)](Monte-Carlo-CIR.ipynb)

## Experiments

- **Smooth diffusion.** An explicit transformation of Brownian motion provides a benchmark for estimating the fourth moment of the terminal state. Gauss–Hermite quadrature gives a reference value independent of the simulation grid.
- **Cox–Ingersoll–Ross model.** The square-root diffusion and a call-type payoff introduce two sources of limited smoothness. The reference expected payoff is computed from the known terminal distribution of the CIR process.

The experiments vary the number of paths and time steps separately. Richardson–Romberg combines estimates on multiple grids with shared Brownian increments. The notebook compares empirical root mean squared error (RMSE), estimated bias and the number of discretization updates.

## Selected results

Empirical RMSE for the CIR payoff with **32,768 paths**. The step count refers to the base grid for each method.

| Base time steps | Euler–Maruyama | Milstein | RR2 | RR3 |
| ---: | ---: | ---: | ---: | ---: |
| 8 | 0.013321 | 0.011316 | 0.001507 | 0.001473 |
| 64 | 0.002567 | 0.002457 | 0.001486 | 0.001537 |

At eight steps, RR2 reduced the observed RMSE by almost a factor of nine relative to Euler. Refining the grid to 64 steps helped Euler substantially, while RR2’s error changed little. In this experiment, the extra grid used by RR3 produced no consistent accuracy gain over RR2. These figures compare equal path counts. The notebook separately examines computational cost.

## Run the notebook

The saved outputs can be read directly on GitHub. To rerun the experiments locally, open a terminal in this repository with a Python environment activated. The original notebook records Python 3.13.5.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab Monte-Carlo-CIR.ipynb
```

Select the Python kernel for that environment and run the cells in order. The notebook generates its simulated data and includes the random seeds.

## Résumé en français

Ce nanoprojet du cours de probabilités numériques de Gilles Pagès étudie le choix d’un estimateur de Monte Carlo pour une espérance terminale. Une première diffusion à solution explicite permet de mesurer le biais dans un cadre régulier. Le modèle CIR permet ensuite d’étudier ce qui change avec une volatilité en racine carrée et un payoff de type call. Sur la grille grossière testée, l’extrapolation de Richardson–Romberg réduit nettement l’erreur. Sur la grille fine, la variance d’échantillonnage limite le gain de précision.
