## The Pareto Principle (80/20 Rule) – Interactive Visualizer

A single‑page, dependency‑free web app that demonstrates the Pareto Principle. It includes a visual overview, a concrete business revenue example, and an interactive slider that lets you explore how concentrating on the “vital few” inputs drives a disproportionate share of outputs.

### What this app does
- **Explains the 80/20 rule**: Shows that roughly 80% of outcomes often stem from 20% of inputs.
- **Visual representation**: A CSS‑only pie chart highlights the classic 80/20 split.
- **Business revenue example**: A simple bar chart illustrates how the top 20% of customers can drive the majority of revenue (e.g., $90k out of $140k total).
- **Interactive simulator**: A slider lets you vary the “vital few” share (10–40%) and see output bars update in real time.
- **Real‑world applications**: Quick examples across business, wealth, software, time management, healthcare, and learning.
- **Key insights**: Actionable takeaways to focus effort where it matters most.

### Why this is important
- **Focus on the vital few**: Identify the small set of inputs (customers, features, tasks) that produce most results.
- **Better allocation**: Prioritize time and resources toward high‑leverage areas.
- **Lean execution**: Reduce effort spent on low‑value activities.
- **Data‑informed thinking**: Use 80/20 analysis to guide strategy without needing perfect precision.

### How it works
This project is pure HTML, CSS, and vanilla JavaScript contained in `index.html`—no build, no frameworks.

- **Pie chart**: Uses a CSS `conic-gradient` to render the 80/20 slice, with a center label.
- **Bar charts**: Flexbox columns with gradient fills. On load, bars animate in (`scaleY`) and brighten on hover.
- **Interactive slider**: The slider (`#paretoSlider`) ranges from 10 to 40. On `input`, the script recalculates:
  - **vital** = slider value (e.g., 20)
  - **trivial** = `100 - vital`
  - **output** = `100 - vital + 60` (a simple illustrative mapping), then clamped between 5% and 95%
  - Labels and bar heights update to reflect the new distribution

Note: The formula is illustrative to show disproportionate impact; it is not a statistical model.

### Usage
- **Open locally**: Double‑click `index.html` or open it in any modern browser.
- **Serve locally (optional)**:
  - Python: `python3 -m http.server 8000`
  - Then visit `http://localhost:8000`

### Customize
- **Change colors**: Tweak gradients in `.bar`, `.bar.vital`, `.bar.trivial`, and the pie in `.pie-chart`.
- **Adjust slider range**: Edit the `min`, `max`, and `value` attributes of `#paretoSlider`.
- **Use a different mapping**: Modify the formula near the slider handler (look for `output = 100 - vital + 60`) to reflect your scenario.
- **Revise examples**: Update labels/values in the revenue chart or the list of real‑world applications.

### Project structure
- `index.html`: All markup, styles, and JavaScript.
- `README.md`: This document.
- `LICENSE`: MIT License.

### License
Licensed under the **MIT License**. See `LICENSE` for details.
