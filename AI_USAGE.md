# AI Usage Documentation

## 1. AI Tools Used
- Google Gemini

## 2. Tasks Delegated to AI
- Structuring the Q1 simulation functions (`simulate_regular`, `simulate_irregular`, `simulate_bursting`) so all three models share a comparable ~20 Hz target firing rate.
- Writing Matplotlib code for the raster plots, ISI histograms, and multi-realization comparison plots.
- Drafting the automated validation checks (temporal ordering, asymptotic Poisson CV check, reproducibility, and edge cases).

## 3. Examples of Important AI-Generated Code / Suggestions
- Parameterizing the bursting neuron as a two-state renewal process (short intra-burst Gaussian ISIs alternating with longer inter-burst quiet intervals) tuned to match the 20 Hz mean firing rate of the regular and irregular models.
- Adding the Fano Factor (200 ms bins) and the fraction of short ISIs (< 15 ms) alongside the Coefficient of Variation (CV) to provide complementary count-based and interval-based diagnostics.

## 4. How Results Were Verified
- Ran the entire `Q1_neural_spikes.ipynb` notebook from top to bottom in a clean environment to confirm there were no errors and that all three figures exported properly to `figures/`.
- Verified that all four automated validation checks passed, including confirming that a 500-second irregular simulation converged to the theoretical Poisson CV of 1.0 and mean ISI of 50 ms.
- Inspected the 20-realization summary table and plots to confirm that the separation between the three firing patterns remained stable across different random seeds.