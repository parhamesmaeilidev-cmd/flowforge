# FlowForge | Interactive workflow demo

[**Run the live demo**](https://parhamesmaeilidev-cmd.github.io/flowforge/#demo) · [Python planner and tests](https://github.com/parhamesmaeilidev-cmd/flowforge-python) · [Portfolio](https://parhamesmaeilidev-cmd.github.io/)

A sales team reviews orders worth **$150 or more**. Should a $150 order still qualify after a discount? Change the rule and trace the decision from the original order to its final destination.

## Try it in a minute

1. Open **Order totals**, select **Reset**, then **Run flow**. Two docks at $75 each put order `0005` in Priority.
2. Select **Priority rule**, change **At least (≥)** to **More than (>)** and apply. The dock order moves to Standard. Priority drops from $597 to $447.
3. Select **Reset**, then **Trade discount**. A 10% discount brings the dock order to $135. Open **Execution log** to see when the discount is applied.
4. Select **Priority** above the results table and download **CSV** or **JSON**. Only the visible rows are exported.

## Reference results

Six fictional orders, default connections and an inclusive $150 threshold:

| Template | Adjustment per order | All orders | Priority | Standard |
| --- | --- | ---: | ---: | ---: |
| Order totals | None | $783.50 | $597.00 | $186.50 |
| Trade discount | 10% off | $705.15 | $402.30 | $302.85 |
| Shipping fee | Add $15 | $873.50 | $642.00 | $231.50 |

## Editor controls

- **Edit data** changes quantities and unit prices in memory. Reloading restores the sample.
- **Add node** inserts one optional discount or shipping step before the rule. Select that node to edit or remove it.
- **Connections** swaps the two output destinations. Dragging a node only changes its position.
- **Fit** restores the layout without resetting the rule or data.

## Run locally

Download and extract this repository, then open [index.html](index.html) in a modern browser. No package installation, API key or backend is required.

[Sample records](data.js) · [Workflow logic and export](demo.js) · [Styles](style.css)

JavaScript calculates totals in integer cents and rounds discounts per order. The [Python example](https://github.com/parhamesmaeilidev-cmd/flowforge-python) illustrates graph validation and execution for the base order workflow. The browser does not call Python.

## Desktop workspace

![Desktop preview showing the template library and activity panel](workspace.png)

The screenshot shows the desktop workspace, not the browser editor. This repository contains the three browser templates, not the full desktop application, scheduler or installer.

**Font licenses:** [Instrument Sans](InstrumentSans-OFL.txt) · [IBM Plex Mono](IBMPlexMono-OFL.txt) · [Outfit](Outfit-OFL.txt)

Personal project by [Parham Esmaeili](https://github.com/parhamesmaeilidev-cmd), developed with AI assistance.
