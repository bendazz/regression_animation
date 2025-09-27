# Gradient Descent Practice — Simple Regression (Front-end only)

A tiny, framework-free web app for students to build intuition about gradient descent using 1-parameter regression models:

- y = a·x (through the origin)
- y = b (constant model)

On load/reset, the app:
- Generates 20 noisy points from one of the models (50/50).
- Plots the dataset (scatter) and the mean squared error vs the parameter (a or b), which forms a quadratic.

This is intentionally simple with a light theme and minimal UI. Chart.js is used via CDN.

## Quick start

You can open `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit:

```
http://127.0.0.1:8000/
```

Use the Reset button to generate a new dataset. The status bar shows the true (hidden) parameter and the best-fit closed-form solution.

## Next steps (optional)

If you'd like, we can extend this with interactive gradient descent controls:
- Pick a learning rate and step the parameter along the negative gradient.
- Animate the descent and display the path on the MSE curve.
- Show residuals or the current prediction line on the scatter plot.

No build tools required; everything runs in the browser.