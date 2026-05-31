# AGENTS.md

## Goal

Complete this neural networks fundamentals lab quickly and correctly.

Required submission file:

- m6-01-neural-networks-fundamentals.ipynb

The notebook must run top-to-bottom without errors.

## Lab requirements

The notebook must include:

1. Task 1 — Single Neuron in NumPy
   - Load Breast Cancer Wisconsin dataset from scikit-learn.
   - Train/test split with test_size=0.2 and random_state=42.
   - Scale features with StandardScaler.
   - Initialize weights w with shape (30,) and bias b.
   - Implement sigmoid and forward(x, w, b).
   - Run on first 5 test rows.
   - Report predicted probabilities.
   - Add markdown interpretation.

2. Task 2 — Two-Layer MLP in NumPy
   - Architecture: 30 -> 8 -> 1.
   - Hidden activation: ReLU.
   - Output activation: Sigmoid.
   - Use He initialization: N(0, sqrt(2 / fan_in)).
   - Biases initialized to zero.
   - Implement vectorized forward pass.
   - Print output shape and first 5 predictions.
   - Add markdown interpretation.

3. Task 3 — Same Network in PyTorch
   - Define TorchMLP(nn.Module).
   - Same architecture: 30 -> 8 -> 1.
   - ReLU then Sigmoid.
   - Manually copy NumPy weights into PyTorch Linear layers.
   - Be careful: nn.Linear stores weights as (out_features, in_features).
   - Compare NumPy and PyTorch outputs.
   - Report maximum absolute difference.
   - Outputs must match to at least 6 decimal places.
   - Add markdown interpretation.

4. Task 4 — Activation Function Experiment
   - Build three PyTorch variants: Sigmoid, Tanh, ReLU.
   - Run forward pass on same scaled test set.
   - Plot histograms of hidden pre-activations in a 1x3 subplot.
   - Plot histograms of hidden post-activation outputs in a separate 1x3 subplot.
   - Calculate saturation fraction for Sigmoid and Tanh.
   - Calculate inactive fraction for ReLU.
   - Add markdown interpretation explaining why ReLU is often a better default.

## Notebook style

- Use clear markdown headings.
- Use code cells that run in order.
- Keep code simple and readable.
- Use fixed random seeds:
  - np.random.seed(42)
  - torch.manual_seed(42)
- Do not use hardcoded local paths.
- Do not overengineer.
- Add a short markdown reflection after each task.
- Final cell should include a checklist confirming completion.

## Explanation style

Notebook markdown should be in English.
Code comments can be in English.
When explaining to the student in chat, use Russian.