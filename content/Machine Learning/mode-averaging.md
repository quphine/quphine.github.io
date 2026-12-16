---
title: Mode Averaging
date: 2026-12-01
tags:
  - probabilistic-DL
  - mode-averaging
---
Consider a scenario where we are tasked to solve an ill-posed problem, meaning a given input can have multiple plausible solutions or the question answer pair is a multivalued one-to-many mapping.

For simplicity, let $x_{i}$ be a low-resolution signal (say a blurry image or telephonic audio) and let us assume we only have four correct high-resolution signals $\{y_{i1}, y_{i2}, y_{i3}, y_{i4}\}$ and we are tasked with predicting any of the $y_{ik}$ given $x_{i}$. Let us assume the following in the forthcoming discussion to model practicality. 
- Our dataset $D$ is huge and has variable pairing (say) and as a consequence, we are not restricted to a single type of solution, i.e. $x_{1}$ may be paired with $y_{11}$ (the first type) but $x_{2}$ may be paired with $y_{23}$ (the third type).
- No $x_{i}$ in the dataset is isolated. For any $x_{i}\in D$  there may exist neighbors that are arbitrarily close
- The function that we train to predict the solution is continuous with differentiable parameters. This directly enforces the fact that there cannot be abrupt jumps in its contour (when plotted between the outputs/inputs)

If we choose a deterministic machine with some architecture and a simple loss function like the RMSE, the following sequence of failures can be observed.
- The model sees the first training example, ($x_{1}$, $y_{11}$) and tunes itself to predict the first type of solution
- The next training example may be ($x_{2}$, $y_{23}$) and without tuning itself, it predicts a solution that is very deviant from ground truth (the third type). It now tries to tune itself to predict the solution of the third type.
- Because the machine (function) is continuous and no sample is completely isolated, it cannot assign a separate prediction mechanism for $x_{1}$ and another for an arbitrary $x_{i}$ depending on the training pair, nor does it have the capacity to do so (unless it overfits where no two $x_{i}$ are identical). 
- Therefore to minimize the loss in all steps simultaneously over a batch/$D$, the model predicts a blurry average. Despite succeeding to minimize the overall batch loss, it is an incorrect solution and is a wrongly interpreted optimal minimum. (In fact the chosen loss function is incapable of correctly guiding the machine towards convergence to a single sharp solution)

This is called mode averaging (regression to mean). Our machine ultimately failed to recognize the existence of four different solutions and cheats by predicting the average. 