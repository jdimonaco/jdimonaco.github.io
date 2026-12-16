---
title: Strategic Flight Delay Prediction
date: 2025-05-05 09:01:35 +0100
description: "Predicting cargo flight delays before departure with Decision Tree, Random Forest and XGBoost, and why the most explainable model won."
subtitle: Machine Learning • Model Selection
image: '/images/airbnw.jpg'
---

## At a glance

- **Problem:** Predict which cargo flights will be delayed, using only information known before departure.
- **Data:** 4,000 synthetic cargo flights with 19 fields, from route and cargo load to departure weather.
- **Approach:** Decision Tree, Random Forest and XGBoost, tuned with grid search and cross-validation, after finding and fixing data leakage.
- **Result:** 74–76% accuracy on unseen flights. Random Forest was chosen because 94% of the flights it flags are genuinely delayed.
- **Tools:** Python, pandas, scikit-learn, XGBoost, Matplotlib, Seaborn

---

## Why this project matters

My first model scored over 99% accuracy. That was the problem: no model predicts flight delays that well, and finding out why became the most valuable part of this project.

Flight delays create cascading disruption across airline operations, cargo logistics, staffing and customer commitments. The challenge is not simply predicting delays, but predicting them early enough, and explaining them clearly enough, for people to act on them: rebooking cargo, briefing ground handling, or warning customers before the problem reaches them.

This project explores how machine learning can support better operational judgement, not just better predictions. The emphasis is on choosing a model that fits real decision-making needs: clarity, reliability and the trust of the people who will use it.

---

## The data

The dataset covers **4,000 cargo flights** (synthetic data, with airline and airport identities anonymised) and 19 fields: route, aircraft type, distance, cargo weight and load factor, container count, cargo type, special handling and dangerous goods flags, peak season, and departure weather. The target is simple: was the flight delayed?

To reflect how operations actually work, I engineered additional features: planned flight duration, cargo density (weight per container), and departure hour, day and time-of-day bands taken from the planned schedule. Every feature had to be something known **before** the flight leaves, because that is when a prediction is useful.

---

## What the data pushed back on

The obvious hypothesis going in was that weather drives delays. The data told a more specific story. Poor weather roughly doubles the chance of a delay: 34% of flights in clear weather were delayed, compared with 67% in snow. But the number of **severe** delays (over an hour) barely moved, sitting between 188 and 207 flights whatever the conditions.

In other words, weather changes whether a flight is delayed at all, but it isn't what turns a delay into a severe one. Weather-based rules alone would be a poor predictor, which pointed the modelling towards features that capture operational load as well as conditions.

A correlation check reinforced the point. None of the numerical variables (flight duration, distance, cargo weight, container count, load factor) correlated strongly with delay on its own; every coefficient sat between -0.16 and -0.03 (on a scale where 0 means no relationship and 1 or -1 a perfect one). Delay comes from combinations of conditions, which is exactly what tree-based models are designed to learn.

<div class="gallery-box">
  <div class="gallery gallery-columns-2">
    <img src="/images/flight-weather-vs-severity.png" loading="lazy" alt="Delay severity counts by departure weather: no-delay flights fall sharply in poor weather while severe delays stay level">
    <img src="/images/flight-correlation-heatmap.png" loading="lazy" alt="Correlation matrix of numerical features, with weak correlations between total delay and every other variable">
  </div>
</div>

---

## How I built it

The project follows four steps: prepare the flight data fairly, build up three models from simple to complex, tune and check each one, and finally choose the model the business can actually use.

Before any modelling, I prepared the data so the comparison would be fair. I turned categories such as aircraft type and weather into numbers (one yes/no column per option), removed every column that is only known after the flight lands, and split the data into 70% for training and 30% for testing. I then scaled the numerical features so that large values, like distance in kilometres, would not drown out small ones, like the number of containers.

### A progressive modelling approach

Rather than treating model selection as a one-step decision, I built up in stages, with each model answering a specific question.

**Stage 1: Decision Tree, for understanding.** A decision tree asks a series of yes/no questions, like a flowchart, so it is easy to see how it decides. Which combinations of features separate delayed flights from on-time ones, and do they match operational intuition? The baseline tree reached 69% accuracy, rising to 74% once its depth was limited, confirming that pre-departure information carries a genuine signal.

**Stage 2: Random Forest, for reliability.** A random forest builds hundreds of slightly different trees and lets them vote. Does combining many trees make predictions more stable? Averaging many trees lifted cross-validation accuracy above the single tree's (0.71 against 0.68 before tuning), and the tuned forest became the most precise model of the three.

**Stage 3: XGBoost, for the performance ceiling.** XGBoost also uses many trees, but builds them one after another, each correcting the mistakes of the last. How much more can be gained, and at what cost? Tuned with shallow trees and a slow learning rate, it achieved the highest accuracy and ROC-AUC.

I tuned all three with grid search and five-fold cross-validation, then tested them on the same 1,200 held-out flights. **Grid search** tries many combinations of settings and keeps the best; **cross-validation** checks each combination on five different slices of the training data, so the choice does not depend on one lucky split. I also plotted a **learning curve** for each model, which shows whether it is still learning from more data or has started memorising the training set instead.

---

## Results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Decision Tree | 0.741 | 0.772 | 0.717 | 0.744 | 0.786 |
| **Random Forest** | 0.738 | **0.936** | 0.537 | 0.683 | 0.843 |
| XGBoost | **0.758** | 0.847 | 0.658 | 0.741 | **0.860** |

**How to read this table:** *precision* is how often a flagged flight really is delayed; *recall* is how many of the delayed flights the model catches; *F1* balances the two; and *ROC-AUC* measures how well the model ranks delayed flights above on-time ones, from 0.5 (a coin toss) to 1.0 (perfect).

The three models land within about two percentage points of each other on accuracy. The real differences are in **how** they make mistakes. The confusion matrices show it clearly: the Decision Tree catches the most delays (451 of 629) but raises the most false alarms (133), while the Random Forest raises only 23 false alarms but misses 291 delays. XGBoost sits in between.

<div class="gallery-box">
  <div class="gallery gallery-columns-2">
    <img src="/images/flight-cv-accuracy.png" loading="lazy" alt="Five-fold cross-validation accuracy for the three models before tuning">
    <img src="/images/flight-roc-curves.png" loading="lazy" alt="ROC curves: XGBoost AUC 0.860, Random Forest 0.843, Decision Tree 0.786">
  </div>
</div>

<div class="gallery-box">
  <div class="gallery gallery-columns-1">
    <img src="/images/flight-nb-confusion-matrices.png" loading="lazy" alt="Confusion matrices for the tuned Decision Tree, Random Forest and XGBoost on 1,200 test flights">
  </div>
</div>

---

## Why I chose Random Forest

XGBoost scored highest, but **I chose Random Forest** as the final model. The decision reflects what the prediction is for, not just which number is biggest.

- **Explainability for stakeholders.** Random Forest's feature importance gives a clear, intuitive picture of what drives delays, which builds trust with operational teams and supports conversations about prevention and contingency planning.
- **Proportionate to the problem.** With 4,000 flights, the extra tuning effort and complexity of gradient boosting is hard to justify. Random Forest performed well with modest tuning and is simple to retrain and maintain.
- **Alerts people can act on.** 94% of the flights it flags are genuinely delayed. When it raises an alert, it is almost always right.
- **A small trade-off.** It gives up about 2 points of accuracy and 0.02 of ROC-AUC compared with XGBoost.

The drivers it found are ones an operations team would recognise: planned flight duration matters most, followed by distance, cargo weight, container count and load factor, with snow the strongest weather signal.

<div class="gallery-box">
  <div class="gallery gallery-columns-1">
    <img src="/images/flight-nb-rf-feature-importance.png" loading="lazy" alt="Top 10 Random Forest features: planned flight duration, distance, cargo weight, number of containers, freight load factor, snow, cargo density, aircraft type and cargo type">
  </div>
</div>

The honest trade-off is recall: at the default threshold, the model catches around half of delayed flights. Because its ROC-AUC is strong, the threshold can be lowered to catch more delays at the cost of more alerts. That decision belongs to the people who carry the cost of each type of error, and the model makes it easy to have that conversation.

---

## What evaluation caught

My first version of this project reported accuracy above 99% for every model. Three different models all scoring above 99% is a warning sign, not a win. The cause was **data leakage**: some inputs contained information that is only known after a delay has happened.

- `Total Delay (mins)` (actual arrival minus planned arrival) was being used as a model input. It only exists once the flight has landed, so the models were reading the answer rather than predicting it. It is now used for exploratory analysis only.
- Departure hour, day of week and time of day were taken from the actual departure time, which already reflects any delay. They now come from the planned schedule.

With both removed and every model re-run, accuracy settled at a realistic 74% to 76%. The results above are the corrected ones, and the modelling approach and the reasoning behind the final choice stayed the same.

---

## Limitations

- **Synthetic, coursework-scale data.** The dataset is realistic in structure but small, so the results are a proof of method, not a production benchmark.
- **Single train/test split.** Results come from one 70/30 split plus cross-validation, not an out-of-time test on later flights.
- **Missing real-time signals.** En-route weather, airport congestion and handling milestones would likely improve recall.

---

## What I learned

- **Be suspicious of a great score.** My first results were above 99% for every model. Finding out why (data leakage) taught me more than any model did.
- **Every input must exist at prediction time.** A feature is only useful if it is known before the flight leaves, so departure times now come from the schedule, not from what actually happened.
- **Model choice is a business decision.** The highest score is not automatically the best model. I chose the one people can understand, trust and act on.
- **What I'd do differently:** I would test on later flights, not just a random split, and agree the cost of a missed delay against a false alarm with stakeholders before setting the alert threshold.

---

## View the code

The full notebook, including the corrected results and a note on the leakage fix, is on GitHub:

**[View the project on GitHub](https://github.com/jdimonaco/flight-delay-prediction)**
