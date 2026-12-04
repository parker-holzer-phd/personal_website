---
title: "Do egg prices track grocery inflation?"
description: "Comparing individual grocery prices with food-at-home CPI using BLS data, transparent missing-data preparation, and a historical ranking of inflation tracking error."
tags: ["Statistics", "Time series", "Data exploration"]
draft: false
sample: false
status: "Public repository"
featured: false
order: 0
role: "Project author"
technologies: ["Python", "Jupyter", "BLS API"]
image: "/images/projects/grocery-inflation.webp"
imageWidth: 2000
imageHeight: 1542
imageAlt: "Two stacked line charts comparing annual banana and egg price inflation with food-at-home CPI from 2001 through 2026. Egg price swings are much larger; the panels use separate vertical scales."
imageCaption: "BLS year-over-year inflation for bananas and eggs versus food-at-home CPI. Interior product-price gaps are interpolated; CPI gaps are preserved. Panels use separate vertical scales."
imageSource: "https://github.com/parker-holzer-phd/grocery_inflation_indicator"
links: [{"label": "GitHub repository", "url": "https://github.com/parker-holzer-phd/grocery_inflation_indicator"}]
---
## The question

Do eggs—or another individual grocery product—closely track grocery inflation overall?

## The approach

The project retrieves monthly BLS price and CPI series, excludes products with more than 20% missing observations, and interpolates only interior product-price gaps. CPI gaps stay missing. It compares annual product inflation with food-at-home CPI using mean absolute error over months shared by every retained product.

## What the comparison shows

In the December 4, 2026 analysis, bananas ranked closest to grocery inflation among 27 retained products, with a mean absolute error of 3.462 percentage points. Eggs ranked last at 20.516 percentage points. The supplied figure shows their contrasting price swings; its panels use different vertical scales.

These are retrospective comparisons, not forecasts. Results depend on the selected products, sample, and interpolation choices. Updated BLS releases may change the numbers; held-out evaluation and sensitivity analysis remain future work.
