---
title: Early Warning Model for Air Cargo Delays
date: 2026-09-25 08:01:35 +0100
description: "Flagging air cargo delays early from handling notes with DistilBERT, contradiction features and explainable models."
subtitle: Explainable ML • NLP
image: '/images/daniela-perez-TaUsvIGU6jU-unsplash.jpg'
permalink: /project/early-warning-air-cargo-delays/
---

## At a glance

- **Problem:** Flag air cargo shipments likely to be delayed, using what staff write in handling notes.
- **Data:** 50,000 synthetic shipment records with free-text handling notes and Cargo iQ milestone flags.
- **Approach:** DistilBERT embeddings, rule-based issue flags and note-versus-milestone contradiction features, with three models compared on the same test set and explained with SHAP.
- **Result:** Shipments with a contradiction were late 37.9% of the time against 22.2% without, and the multimodal model's biggest gain was in exactly that group.
- **Tools:** Python, pandas, scikit-learn, PyTorch, Hugging Face Transformers, SHAP, Matplotlib

---

## Why this project matters

Air cargo shipments move through a chain of linked milestones: documentation, acceptance, departure, arrival and final availability. Structured Cargo iQ reporting tracks every step, but it is built to confirm what has already happened, not to flag what is about to go wrong.

Handling notes, the free-text comments staff leave on a shipment, often know earlier. A note like *"customs hold, paperwork incomplete"* can appear while every structured milestone flag still reads on time and correct. I wanted to test a simple idea: can the disagreement between what a note says and what the structured data says become an early-warning signal, helping a team decide which shipments deserve a second look before the delay happens?

This was the final-year project for my Data Science degree. Like several projects on this site, I built it alongside my work in a logistics environment, taking a problem I see every day and testing whether data could solve it. The shipment records are synthetic, so no company or customer information is used.

---

## The questions

I built the analysis around three research questions:

1. Do handling notes contain a measurable signal about delay risk on their own?
2. Do structured shipment attributes, Cargo iQ milestone flags and note-versus-milestone contradiction flags improve on that text-only baseline?
3. Does a more complex neural network outperform a simpler tree-based model when both see the same features?

---

## How I built it

The project runs in five stages, from raw data to explained predictions:

<div class="gallery-box">
  <div class="gallery gallery-columns-1">
    <img src="/images/early-warning-how-it-works.png" loading="lazy" alt="Five-stage project flow: three data sources, data preparation and an 80/20 split, reading the notes with DistilBERT, issue flags and contradiction checks, prediction in two parts, then SHAP explanations and results by shipment group">
  </div>
</div>

*Want the full technical architecture? See the detailed diagram on [GitHub](https://github.com/jdimonaco/Early-Warning-Model-for-Air-Cargo-Delays).*

### 1. Three data sources, one shipment reference

The data comes in three files, just as it would in a real operation: shipment details (route, carrier, commodity and the handling notes), the Cargo iQ milestone flags (was each step completed on time and correctly?) and the delivery times. I joined them on the master air waybill, the unique reference every air shipment carries, and checked for duplicates and mismatched keys before going any further.

The dataset holds 50,000 shipment records. A shipment counts as late when the customer is notified more than 30 minutes after the planned time, which applies to 23.6% of shipments.

### 2. Preparing the data without leaking the answer

The delivery times were used for one thing only: creating the late or on-time label. I then removed them, and anything else recorded after the event, from the inputs, so the models cannot simply read the answer. This mistake, called **data leakage**, is one of the most common ways a model looks brilliant in testing and fails in real life.

I also split the data into 80% for training and 20% for testing **before** any cleaning, encoding or text processing. That way, nothing learned from the test shipments could quietly influence the training.

### 3. Reading the notes

Models cannot work with raw text, so the notes had to become numbers. I kept two versions of each note: a cleaned version for the language model, and a version with operational abbreviations expanded (such as "fwb", short for freight waybill) for the rules.

- **DistilBERT embeddings.** DistilBERT is a language model that has learned from huge amounts of text. It turns each note into a list of 768 numbers that captures its meaning, so notes that say the same thing in different words end up close together, including phrasing no rule anticipated.
- **Issue flags.** Simple yes/no flags for 13 issue types, such as documentation, customs, temperature and damage. They are less clever, but anyone can understand them.

Next, I sorted every issue into two kinds. Some problems, such as security screening, physical damage, temperature excursions and dangerous goods, have no matching Cargo iQ milestone. Others map directly to a milestone, which I linked using my knowledge of how shipments move:

- **Documents** → FWB, when the electronic air waybill is received
- **Acceptance** (the shipper or supplier running late) → LAT, the latest time the cargo can be handed over
- **Haulier and warehouse** (road transport, build-up) → RCS, when the cargo is received and accepted for the flight
- **Flight** and **export customs** → DEP, when the flight departs
- **Transhipment** and **customer** (consignee) issues → ARR, when the flight arrives
- **Import customs** and **RCF not updated** → RCF, when the cargo is received from the arriving flight

That mapping made the key feature possible: the **contradiction flag**. It is raised when a note describes a problem linked to a milestone while that milestone's flags still look clean. In other words, the note has spotted a risk the structured data has not caught up with yet. I built nine of these flags, one for each milestone-linked issue type.

The signal was visible before any modelling. In total, 4,487 shipments, about 9% of the dataset, had at least one contradiction, and 37.9% of them were late, against 22.2% of shipments without one.

### 4. Choosing the models

I designed the modelling in two parts, so each research question had a fair answer:

- **Part 1: a text-only Logistic Regression**, using the 781 note features alone (768 DistilBERT numbers plus 13 issue flags). Logistic Regression is simple and fast, which makes it a good baseline: it shows how much the notes know before anything else is added.
- **Part 2: two multimodal models on the full 821 features**, adding 14 shipment attributes, 12 Cargo iQ milestone flags, a milestone-failure count, 4 note metadata features (such as note length and issue count) and the 9 contradiction flags. *Multimodal* simply means it combines different types of data: text and structured fields.
  - A **Random Forest** of 300 decision trees. It handles a mix of numbers and yes/no flags well, copes with the imbalance between late and on-time shipments through class weighting, and its decisions can be explained.
  - A **neural network** (an MLP with layers of 256, 128 and 64 units, with regularisation to stop it memorising the training data). It was there to test whether deep learning finds patterns the Random Forest misses.

Both Part 2 models saw exactly the same features, and all three models were tested on the same 10,000 held-out shipments. Because every prediction is linked back to its shipment reference, I could compare the models shipment by shipment, and later group by group.

---

## Results: three models, one test set

| Model | ROC-AUC | F1 | Precision | Recall | Accuracy |
|---|---|---|---|---|---|
| Logistic Regression, text only | 0.616 | 0.396 | 0.729 | 0.272 | 0.804 |
| Random Forest, multimodal | **0.628** | **0.398** | 0.685 | **0.281** | 0.799 |
| MLP, multimodal | 0.625 | 0.394 | 0.728 | 0.270 | 0.804 |

**How to read this table:**

- **Precision:** when the model flags a shipment as late, how often it is right.
- **Recall:** of all the shipments that really were late, how many the model caught.
- **F1:** a single score that balances precision and recall.
- **ROC-AUC:** how well the model ranks late shipments above on-time ones, from 0.5 (a coin toss) to 1.0 (perfect).
- **Accuracy** looks high, but is misleading here: because only about a quarter of shipments are late, a model that always says "on time" would already be about 76% accurate.

Adding structured and contradiction data lifted ROC-AUC from 0.616 to 0.628, a real but modest gain. The Random Forest edged out the MLP, so the extra neural-network complexity added nothing on this feature set.

Recall is the most important number here, and the least flattering. Of the 2,364 late shipments in the test set, the models catch between 639 and 663. When they do raise a flag, they are right roughly 7 times out of 10. So I would use it to decide which shipments a person checks first, and leave the decision with that person.

<div class="gallery-box">
  <div class="gallery gallery-columns-1">
    <img src="/images/early-warning-confusion-matrices.png" loading="lazy" alt="Confusion matrices for the text-only Logistic Regression, Random Forest and MLP on 10,000 test shipments, each catching around 640 to 660 of 2,364 late shipments">
  </div>
</div>

*A confusion matrix shows the four possible outcomes: late shipments caught, late shipments missed, false alarms, and on-time shipments correctly left alone.*

---

## The finding that justified the project: contradictions

The most useful result sits in a specific slice of the data. When I broke performance down by shipment group, it became clear where the extra features help:

| Shipment group | Test shipments | Text only | Random Forest | MLP |
|---|---|---|---|---|
| Contradiction | 934 | 0.655 | **0.681** | 0.675 |
| Note and milestone agree on an issue | 1,383 | 0.803 | 0.808 | **0.810** |
| Issue not linked to a milestone | 559 | 0.524 | 0.511 | **0.544** |
| Neutral or no note | 7,124 | 0.495 | **0.513** | 0.509 |

*ROC-AUC by group; 0.5 is no better than chance.*

The contradiction group shows the largest gain over the text-only baseline. Where notes describe a recorded milestone issue, all models do well. Where a note is neutral or missing, which covers most shipments, every model is close to chance, and this is where most of the missed delays sit.

To check *why* the models behaved this way, I used **SHAP**, a method that shows how much each feature pushed a prediction up or down. For contradiction shipments, the Random Forest's top drivers include `Haulier_Contradiction` and `Import_Customs_Contradiction`, the exact flags built to catch a note disagreeing with a clean milestone. For neutral shipments, no contradiction flags appear; the model relies on note length, milestone flags such as `FWB_Correct` and arrival timeliness, and route attributes.

<div class="gallery-box">
  <div class="gallery gallery-columns-1">
    <img src="/images/early-warning-contradiction-vs-neutral-shap.png" loading="lazy" alt="Random Forest SHAP feature importance for the contradiction group, where two contradiction flags appear in the top features, against the neutral or no note group, where none do">
  </div>
</div>

---

## What the model actually relies on

Across all shipments, SHAP shows that the meaning of the note carries most of the signal. DistilBERT embeddings account for 81.5% of the Random Forest's SHAP importance and 89.0% of the MLP's. Contradiction flags account for 0.7% and 1.4% respectively.

<div class="gallery-box">
  <div class="gallery gallery-columns-1">
    <img src="/images/early-warning-shap-group-importance.png" loading="lazy" alt="SHAP importance by feature group: BERT embeddings 81.5% for the Random Forest and 89.0% for the MLP, with structured attributes, note metadata, Cargo iQ flags and contradiction flags making up the rest">
  </div>
</div>

These two findings fit together. Contradiction flags only exist for 9% of shipments, so they cannot carry much weight overall, but where they apply, they are among the strongest interpretable drivers. Among the non-text features, the ones that matter most have a clear operational reading: longer notes usually mean more went wrong, and documentation correctness and arrival timeliness are the milestones an operations team would expect to see.

---

## Limitations

This is a proof of concept, not a production system:

- **Synthetic data.** The relationships and text patterns are simulated. The workflow is real, but real-world performance is not proven.
- **Low recall.** At around 27–28%, most delayed shipments go undetected at the default threshold. The model supports review rather than replacing it.
- **No proven lead time.** Without reliable note timestamps, the analysis cannot prove that each contradiction note was written before the milestone slipped, only that the two disagree.
- **Single train/test split.** Results come from one stratified split (one that keeps the same share of late shipments in training and test data) rather than repeated cross-validation or a test on later time periods.

The next steps are note timestamps to measure genuine warning lead time, a test on later time periods, and a decision threshold set by the real cost of a missed delay against an unnecessary review.

---

## What I learned

- **Domain knowledge creates the best features.** The contradiction flag came from understanding how shipments go wrong in practice, not from the algorithm. No model would have invented it on its own.
- **Simpler often holds its own.** The neural network did not beat the Random Forest, and the Random Forest was far easier to explain. It reinforced how I choose models: start simple and make complexity earn its place.
- **Honest results build trust.** An 80% accuracy sounds impressive, but it hides how many delays are missed. Reporting the low recall plainly, and positioning the model as a way to prioritise reviews, is what makes the work credible.
- **What I'd do differently:** I would plan for timestamps on the notes from the very start. Without them, I can show that notes and milestones disagree, but not that the notes came first, and that is the heart of an *early* warning.

---

## View the code

The full notebook, data and analysis are on GitHub:

**[View the project on GitHub](https://github.com/jdimonaco/Early-Warning-Model-for-Air-Cargo-Delays)**
