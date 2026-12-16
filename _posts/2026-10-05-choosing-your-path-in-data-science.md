---
layout: post
title: Choosing Your Path in Data Science
date: 2026-10-05 15:01:35 +0100
image: '/images/path.jpg'
tags: [Career]
---
I never sat down and chose a path in data science. I took the next step that made sense, three times, and each step showed me what the next one should be.

If you are trying to decide between analytics, engineering and machine learning, here is what I have learned from moving through them, and what I would tell anyone starting out.

## The main paths, in plain terms

Job titles vary, but most data roles sit somewhere on this map:

- **Data analytics:** answering business questions with data. Think SQL, dashboards in tools like Tableau or Power BI, and explaining results to people who do not live in spreadsheets.
- **Data engineering:** building the pipelines and platforms that move data reliably from where it is created to where it is used. Think SQL, cloud platforms and orchestration tools such as Airflow or Prefect.
- **Machine learning and data science:** building models that predict, classify or find patterns. Think Python, statistics, scikit-learn or TensorFlow, and a lot of experimenting.
- **AI engineering:** a path that barely existed by this name a couple of years ago. It sits apart from classic machine learning, less about training models from scratch, more about building products and workflows around models that already exist: integrating LLMs, designing agents, and evaluating output that doesn't come with a neat accuracy score. Think Python, APIs from providers like OpenAI or Anthropic, vector databases, and orchestration frameworks such as LangChain.

They overlap more than the titles suggest. The best analysts understand pipelines, and the best data scientists can explain their results simply. And right now, AI is reshaping all three of the older paths at the same time it's creating this new one: analysts are expected to work alongside AI copilots, engineers are building for LLMs and agentic systems rather than only batch jobs, and "machine learning" itself is splitting into classic model-building on one side and applied AI engineering on the other.

## Step 1: Learning to answer questions

My first step was a Level 4 Data Analyst qualification, which I completed with a Distinction.

This is where I learned the fundamentals that everything else rests on: cleaning messy data, writing queries, and turning a vague request into a question the data can answer. The most important lesson was not technical. A correct analysis that answers the wrong question is still the wrong answer.

## Step 2: Learning to communicate

Next I moved into business intelligence, building Tableau dashboards and reports for stakeholders around the world.

BI taught me that a dashboard is only as good as the decision it supports. It also taught me something I did not expect: one of the most valuable parts of my role is deciding which reports **not** to build. Every request reveals a question, and sometimes the best answer is an existing report, a single number or a short conversation rather than a new dashboard.

<div class="gallery-box">
  <div class="gallery">
    <img src="/images/dataviz-tableau-collage.jpg" loading="lazy" alt="A grid of nine of my personal Tableau Public dashboards">
  </div>
</div>

## Step 3: Learning to predict

The third step was a three-year university degree in Data Science, which I completed while working full time.

This is where I moved from describing what happened to predicting what might happen next: neural networks for employee attrition, NLP on airline reviews and shipment notes, time-series forecasting on a century of temperature data, and an [early warning model for air cargo delays](/project/early-warning-air-cargo-delays/) as my final project. You can see all of them on my [projects page](/projects/).

The biggest surprise was how much my earlier steps mattered. Knowing how the business works told me which features to build. Knowing how to communicate meant the results were actually used.

## What each path looks like day to day

Job titles can be vague, so here is a rough picture of a typical week in each:

- **Analytics:** meeting stakeholders to understand what they need, writing SQL to pull and check the data, building and refining dashboards, and explaining what the numbers mean, including when they *don't* mean what people hoped.
- **Engineering:** building and fixing pipelines that move data between systems, making sure loads run on time, monitoring data quality, and working out why a report broke overnight.
- **Machine learning:** framing a business problem as a prediction task, preparing data, testing several models, checking results on data the model has never seen, and explaining why one model was chosen over another.
- **AI engineering:** wiring up calls to an LLM API, designing and testing prompts, building and evaluating an agent's tool use, and figuring out why a non-deterministic system gave a different answer today than it did yesterday.

---

## Try each path in a weekend

The fastest way to find out what you enjoy is to try a small version of each. Each of these takes a weekend with free tools:

| Path | Weekend project | What you'll learn |
|---|---|---|
| **Analytics** | Download a public dataset, ask three questions about it, and answer them in a single Tableau Public dashboard | Whether you enjoy turning questions into clear visuals |
| **Engineering** | Write a Python script that downloads a public data file each day, cleans it and saves it to a small database | Whether you enjoy making data flow reliably |
| **Machine learning** | Take a classic dataset, such as Titanic survival, and compare a decision tree with a logistic regression on a held-out test set | Whether you enjoy experimenting and measuring |
| **AI engineering** | Build a small command-line assistant using a free LLM API that answers questions about a PDF or a folder of notes | Whether you enjoy working with models you don't train yourself, and evaluating fuzzy, non-numeric output |

Notice which one you lose track of time doing. That is a better guide than any salary table.

---

## What I would tell someone starting out

**Start with the fundamentals.** SQL, data cleaning and clear communication are useful on every path. They are never wasted.

**Try small projects in each area.** The weekend projects above are a good start, and each one also gives you something to show in a portfolio.

**Consider studying while you work.** Learning alongside my job meant every concept had a real problem to attach to, and I could apply new skills at work the following week.

**Don't treat your first choice as final.** People move from analytics to engineering, from engineering to machine learning, and back again. The field rewards curiosity more than a perfect plan.

## Closing thought

Choosing a path in data is less about predicting the future and more about noticing which problems you enjoy solving. Mine went from answering questions, to communicating answers, to predicting what comes next, and each step made me better at the one before.

---

## Key takeaways

- Analytics, engineering and machine learning overlap: the fundamentals transfer between all three.
- AI is reshaping all of those paths at once, and has created a genuinely new one in AI engineering.
- Small projects in each area are the fastest way to find out what you enjoy.
- Your first step does not have to be your final one.
