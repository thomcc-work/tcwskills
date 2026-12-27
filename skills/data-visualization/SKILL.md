---
name: data-visualization
description: >-
  Design or review charts, plots, and other quantitative visuals. Use to choose what to plot,
  turn exploratory results into a figure, clarify a chart, or check whether a figure supports a claim.
---

# Data visualization

## Start with the reader's comparison

An exploratory figure helps someone ask several questions of the same data.
An explanatory figure gives someone a way to check a particular finding.
Find out which job the figure has at its destination.
A plot in a blog post and a plot in the linked analysis can legitimately look different.
Process internal data only in approved environments.
Check what the audience can see in exports, including labels, tooltips, embedded rows, and linked datasets.

Name the comparison the reader needs to make.
Find the values that answer it and look for a case that could limit the finding, such as another
period, subgroup, threshold, or reasonable measurement choice.
A statement about "every year" requires checking every year in scope.
If the proposed takeaway is stronger than the data support, narrow it or show the counterexample.
Keep the context that makes the original statement false.

When reviewing a chart without its source data, assess the design and what the visible evidence supports.
Say which values or conclusions you cannot verify.

## Choose what readers compare directly

- To show change over calendar time, fix the measurement period and plot the measure against calendar time.
  To show how records change as they age, plot elapsed time since each record began.
  Keep both dimensions visible when their interaction is the finding.
- To compare two groups at the same time and age, try plotting their difference.
  Label which group you subtracted and mark zero.
  Keep absolute levels available if the size of the underlying rates matters.
  To compare many groups, use a shared scale and emphasize the intended comparison.
- To show regions or threshold crossings in a heatmap, try distinct color bands.
  If a small difference within a band matters, give exact values or choose a display that resolves it.
  Use the same color mapping in panels meant to be compared.
  Make missing or uncertain values visibly different from low values.

## Check what a mark actually means

When source data is available, trace a representative point, bar, or cell back to its source rows.
Identify the population and denominator, what starts and ends the measurement, and how the chart
handles incomplete observations.
For a rolling window, specify which date the column marks, how wide the window is, and how far it advances.
Adjacent columns for a trailing year advanced one month at a time share 11 months of data.
A run of darker columns can reflect the same events appearing repeatedly.

Suppose you're measuring how many proposals still await a decision a year after filing.
A pending proposal filed six months ago could still go either way.
If 30 of 100 proposals were still waiting at one year and 10 more are pending at six months,
the one-year figure lies between 30% and 40%, assuming the other 60 closed within a year.
Show those bounds.
Avoid plotting an unknown as zero or joining a lower bound into an apparently exact trend.

## Choose a figure for the question

Eight panels, one per filing year, can show how the fraction of proposals still waiting falls with age.
They let a reader find a crossover where one project has a higher percentage still waiting at one
year but a lower percentage at three years.

If the post asks whether one-year waits grew, keep the age fixed at one year and plot the percentage
still waiting by filing year.
Emphasize the featured project, keep relevant peer lines in view, and show incomplete years as ranges.
Keep the panels available for readers who want to examine the crossover.
The simpler plot answers a narrower question. Neither figure shows who could have moved a proposal forward.

## Verify what the reader receives

Give an explanatory figure a title whose takeaway survives reading the chart.
Give an exploratory figure a title that identifies the question it helps answer.
Name the metric in words the reader can parse at a glance.
Put qualifications beside the affected marks when they change the reading.
Leave detailed inclusion rules for a caption or linked methods.
Use [holistic-writing](../holistic-writing/SKILL.md) when developing the surrounding explanation.

When making a figure, open the export at its intended display size.
For a review, use the rendered artifact available to you.
Try the comparison from the title.
Can you find the series, read the quantity, and tell where the evidence is incomplete?
Check representative plotted values against the data when available, including an incomplete case.
Verify that the caption, accessible description, and any linked data agree with the plot.
A request for a critique or prototype leaves the live chart unchanged.
For browser layout or interactive charts,
[check the rendered interface](../ui-design/references/rendered-verification.md).
Check that interactions save changes only to disposable data and keep private records out of screenshots.
