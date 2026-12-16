---
layout: post
title: "From Data to Decisions: My Visualisation Approach"
date: 2026-01-22 15:01:35 +0100
image: '/images/linegraph.jpg'
tags: [Visualisation]
---
When I first started working with data, I thought visualisation was the final step, something you did once the “real” analysis was finished. Clean charts, tidy dashboards, maybe a bit of colour, and you’re done.

Over time, I realised that this way of thinking was backwards.

Now I use visualisation from the start, to understand the data, question it and explain it, often all at the same time.

Much like learning to code, I found that starting simple and building complexity gradually made a huge difference.

---

## Start simple: visualisation as exploration

My first visualisations are rarely pretty. They’re basic charts, quick plots, sometimes even messy. But that’s intentional.

At this stage, I’m not trying to impress anyone. I’m trying to answer simple questions:

* What does the data actually look like?

* Are there obvious trends or gaps?

* Does anything feel wrong or unexpected?

Simple visualisations help surface issues that tables often hide: missing values, outliers, strange distributions. They also help me build intuition before I draw conclusions.

Just like writing a simple script before refactoring, this step is about clarity, not polish.

<div class="gallery-box">
  <div class="gallery">
    <img src="/images/dashboard.jpg" loading="lazy" alt="A hand using a tablet that shows a dashboard">
  </div>

</div>


### Build understanding through iteration

As patterns start to emerge, visualisations evolve.

I might:

* Add time to see how things change

* Compare groups to spot differences

* Layer context to explain anomalies

Each iteration is driven by a question, not by design aesthetics. If a chart doesn’t help answer something meaningful, it usually doesn’t belong.

This step-by-step refinement mirrors how real understanding develops. Jumping straight to a fully formed dashboard often skips the thinking that matters most.

At this point, visualisation shifts from exploration to explanation, helping focus attention on what really matters.

## Define KPIs before designing dashboards

One of the biggest lessons I’ve learned is that dashboards don’t create clarity. KPIs do.

Before deciding what to visualise, I try to be explicit about:

* What problem are we trying to influence?

* What decision needs to be supported?

* What behaviour should change if this number moves?

Good KPIs are focused, actionable, and tied to outcomes. Bad ones are vague, static, or interesting but irrelevant.

Once KPIs are clear, visualisation becomes much easier. A good chart shows what matters and leaves the rest out.

---

## Communicating with stakeholders, not just charts

A technically correct visualisation can still fail if it doesn’t land with the audience.

Different stakeholders care about different things:

* Operational teams want clarity and immediacy

* Managers want trends and risks

* Leadership wants impact and direction

That means the same data often needs to be framed differently. Sometimes the most effective “visualisation” is a single number with a short explanation.

I’ve learned that good communication often involves:

* Reducing complexity, not adding it

* Explaining why something matters, not just what it shows

* Being comfortable leaving details out

A chart should support the message, not compete with it.

---

## Less can be more

It’s tempting to add more charts, more filters, more metrics. But over time, I’ve found that the most useful dashboards often get smaller, not bigger.

Removing noise forces better questions:

* If I had to keep just one chart, which would it be?

* What would I look at if I only had 30 seconds?

* What would actually prompt action?

The best visual is the one that helps someone decide what to do next, however much data sits behind it.

---

## A before-and-after

Here is the difference these principles make. Both charts below show exactly the same numbers: sales for six regions (the data is illustrative).

<div class="gallery-box">
  <div class="gallery gallery-columns-1">
    <img src="/images/dataviz-before-after.png" loading="lazy" alt="Before: a rainbow-coloured bar chart with heavy gridlines, a legend, rotated labels and values to two decimal places. After: a sorted horizontal bar chart in grey with East highlighted in blue, rounded labels and a title that states the insight">
  </div>
</div>

What changed, and why:

- **The title tells you the answer.** "Chart 1" makes the reader work it out. "East sells the most, almost twice Central" says it in one line.
- **One colour carries the message.** Six bright colours suggest six different stories. Grey for context and one highlight colour point straight at what matters.
- **Sorted, not random.** Ordering the bars from largest to smallest makes the ranking obvious without reading a single number.
- **Horizontal bars for names.** Region names are easier to read lying flat than tilted at 45 degrees.
- **Labels on the bars, no gridlines.** If the value is written on the bar, the gridlines and axis add nothing. Rounding to whole numbers removes noise nobody needs.
- **No legend.** The labels already say which bar is which, so the legend just repeats them.

None of these changes needs special software. They are choices, and each one removes a small piece of effort from the reader.

---

## Common mistakes to watch for

- **Starting at zero, or not.** Bar charts should start at zero; cutting the axis makes small differences look huge. Line charts showing change over time don't always need to.
- **Pie charts with many slices.** People are poor at comparing angles. Beyond three or four slices, a sorted bar chart is almost always clearer.
- **Averages without the spread.** An average can hide very different situations. Showing the range, or the individual points, tells a more honest story.

---

## In practice

You can see this approach in my [data visualisation portfolio](/project/data-visualisation). Each dashboard starts from one question and one audience. Global Disaster Hotspots, for example, uses a table of bars rather than a stacked chart, so every disaster type can be compared on the same starting line, and a single "Sort By" control replaces what would otherwise be six separate dashboards.

---

## Closing thought

Data visualisation sits at the intersection of analysis, communication, and decision-making. Done well, it turns complexity into clarity. Done poorly, it becomes decoration.

For me, the most effective approach mirrors how I learned to code:

* start simple

* build understanding

* add structure only when it earns its place

When visualisation is treated as a thinking tool rather than a finishing touch, data stops being something you report on and becomes something you act on.

---

## Key takeaways

- Use quick, simple charts to understand the data before designing anything polished.
- Agree the KPIs and the decision a dashboard supports before choosing charts.
- If you could keep only one chart, which would it be? Start there.
- Make the title state the insight, and use colour only where it carries the message.
