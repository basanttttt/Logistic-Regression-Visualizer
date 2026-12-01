# Logistic Regression Visualizer

**Live Demo:** https://basanttttt.github.io/logistic-regression-visualizer/

An interactive, single-page visualization built to explain **Logistic Regression** step by step — starting from an unbounded linear equation and transitioning to a bounded Sigmoid probability curve with manual parameter tuning and automated training.

## Features

- **Linear to Sigmoid Transition**: Start with a straight line ($z = w \cdot x + b$) on binary class data, then click **Apply Sigmoid Function** to smoothly morph outputs into probabilities between `0` and `1` ($\hat{y} = \sigma(w \cdot x + b)$).
- **Manual Parameter Tuning**: Adjust **Weight (`w`)** and **Bias (`b`)** sliders in real time to see how slope, steepness, horizontal shift, decision boundary ($p = 0.5$), Log Loss (BCE), and Accuracy respond.
- **Automated Training (`Start Training`)**: Runs gradient-based optimization (Adam on regularized Binary Cross-Entropy) step by step until convergence, stopping automatically at the optimal Weight and Bias.
- **Two Educational Datasets**:
  - `All Positive (x > 0)`: Class 0 and Class 1 both have positive $x$ values, demonstrating why Bias shifting ($b < 0$) is essential.
  - `Class 1 Neg / Class 0 Pos`: Class 1 has negative $x$ values and Class 0 has positive $x$ values, demonstrating how a negative Weight ($w < 0$) flips the Sigmoid curve.
- **Light & Dark Mode**: Defaults to Light Mode with a one-click toggle to Dark Mode.

## Usage

Open `index.html` in any modern browser, or visit the **Live Demo** link above via GitHub Pages.
