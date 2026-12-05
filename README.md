# Neural Ordinary Differential Equations

An individual research presentation for COMP3202 at Memorial University,
Winter 2026.

[View the presentation (PDF)](neural_ode_presentation.pdf)

## Topics covered

- **Continuous depth:** How Neural ODEs extend residual networks by modeling hidden states as evolving continuously.
- **Hyperparameters:** How solver choice, error tolerance, integration interval, and network architecture affect the model.
- **Assumptions and inductive bias:** Why the formulation favours smooth, deterministic evolution, and how abrupt changes can make modeling harder.
- **Limitations:** How stiffness affects numerical stability and runtime, illustrated by comparing explicit and implicit Euler methods.
- **Training and applications:** How the adjoint method reduces memory use when computing gradients, and why continuous-time models are useful for irregularly sampled data.
