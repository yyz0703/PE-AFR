# Per-Image Evaluation Logs

This directory contains the per-image evaluation results for Tables 2, 5, and 6 of the PE-AFR manuscript.

- **t2_per_image_log.csv**: Independently retrained network structure ablations on four benchmark datasets.
- **t5_per_image_log.csv**: Inference-time guidance interventions using the same trained checkpoint without retraining.
- **t6_per_image_log.csv**: Direct regression and ODE inference comparisons with different integration steps and solvers.

All configurations in Tables 2 and 5 use 20-step Euler integration. The solver, integration steps, and NFE are recorded for each configuration in Table 6.

The Full configuration shares the same Lytro results across Tables 2, 5, and 6. The Baseline in Table 2 corresponds to the 20-step Flow Baseline in Table 6.

Image indices follow the original evaluation order. Per-image metric values are retained at their original precision for traceability.
