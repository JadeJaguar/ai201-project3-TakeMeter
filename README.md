# TakeMeter — Novel Review Classifier
## AI201 Project 3

A fine-tuned text classifier that evaluates discourse quality in the NovelUpdates web novel review community. The model classifies reviews into three categories: critique, reaction, and endorsement.

---

## What I Built

TakeMeter is a DistilBERT-based classifier trained on 222 labeled reviews collected from NovelUpdates. The goal was to distinguish between three types of reviewer engagement: structured analytical critique, emotional personal reaction, and brief read-or-skip endorsements.

---

## Community

**NovelUpdates** is the largest English-language aggregator for translated web novels and light novels. Readers leave reviews on individual novel pages. The discourse varies a lot in quality and purpose, making it a good fit for a classification task.

Reviews were collected from 16 novels across different genres including Korean webnovels, Chinese cultivation novels, Japanese isekai, and romance novels.

---

## Labels

| Label | Definition |
|---|---|
| critique | A review that makes a structured argument about writing quality, plot, characters, pacing, or themes with specific reasons or examples |
| reaction | A review that is primarily an emotional personal response with little to no structured argument |
| endorsement | A review that primarily tells other readers whether to pick up or skip the novel with brief reasons but no deep analysis |

**Label distribution in dataset:**
- critique: 106 (47%)
- reaction: 67 (30%)
- endorsement: 49 (22%)

---

## Data Collection

Reviews were collected manually from NovelUpdates review sections. All reviews are public. Only reviews from readers who had completed or read a significant portion of the novel were collected, since completed readers tend to have more stable and labelable opinions compared to mid-read reviewers.

**Novels included:** Omniscient Reader's Viewpoint, SSS-Class Suicide Hunter, Trash of the Count's Family, The Novel's Extra, Smash All Pots and Pans To Go to School, Solo Leveling, What Happens When the Second Male Lead Powers Up, Crossing to the Future it's Not Easy to Be a Man, My Death Flags Show No Sign of Ending, History's Strongest Senior Brother, The Legendary Moonlight Sculptor, Rebirth of the Thief Who Roamed The World, Tensei Shitara Slime Datta Ken, My Disciple Died Yet Again, The King's Avatar, A Slight Smile is Very Charming.

**Labeling process:** Claude pre-labeled all reviews in batches with reasoning for each decision. Every label was reviewed and corrected where needed. Final labels reflect my own decisions.

**Difficult annotation cases:**

1. Godgrid (SSS-Class Suicide Hunter) wrote specific observations about writing quality and character development but ended with "I strongly recommend you read this novel." Could be critique or endorsement. Labeled critique because the body is structured analysis, not a verdict for new readers.

2. Nocal4951 (ORV) wrote about personal emotional impact but ended with "I would definitely recommend giving it a try." Could be endorsement. Labeled reaction because the dominant content is personal feeling rather than a read-or-skip verdict.

3. IronHeavy (The Novel's Extra) gave a clear verdict but also broke down exactly where quality drops and why. Could be endorsement. Labeled critique because the structural breakdown is the dominant content.

---

## Model

**Base model:** distilbert-base-uncased

**Training approach:** Fine-tuned with a classification head on 155 training examples. The dataset was split 70% train / 15% validation / 15% test with stratified sampling to preserve label distribution.

**Hyperparameter decisions:**
- `num_train_epochs`: increased from 3 to 5 because the model was not learning with 3 epochs, validation accuracy stayed flat at 0.48 through epoch 2 before jumping to 0.79 at epoch 3
- `per_device_train_batch_size`: reduced from 16 to 8 to give the model more gradient update steps per epoch on the small dataset
- `learning_rate`: increased from 2e-5 to 3e-5 to help the model break out of the flat learning region in early epochs
- `warmup_steps`: reduced from 50 to 30 to match the smaller effective batch count

---

## Evaluation Results

### Overall Accuracy

| Model | Accuracy |
|---|---|
| Zero-shot baseline (Groq llama-3.3-70b-versatile) | 0.735 |
| Fine-tuned DistilBERT | 0.676 |
| Difference | -0.059 |

The fine-tuned model performed worse than the zero-shot baseline overall. This is discussed in the reflection below.

### Per-Class Metrics — Fine-Tuned Model

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| critique | 0.70 | 1.00 | 0.82 | 16 |
| reaction | 0.60 | 0.60 | 0.60 | 10 |
| endorsement | 1.00 | 0.12 | 0.22 | 8 |

### Per-Class Metrics — Baseline Model

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| critique | 0.67 | 1.00 | 0.80 | 16 |
| reaction | 1.00 | 0.30 | 0.46 | 10 |
| endorsement | 0.86 | 0.75 | 0.80 | 8 |

### Confusion Matrix — Fine-Tuned Model

| | Predicted: critique | Predicted: reaction | Predicted: endorsement |
|---|---|---|---|
| True: critique | 16 | 0 | 0 |
| True: reaction | 4 | 6 | 0 |
| True: endorsement | 3 | 4 | 1 |

---

## Error Analysis

**Wrong predictions: 11 out of 34**

The model made three types of errors. All of them involve endorsement or reaction being confused with critique.

**Error 1 — Endorsement predicted as reaction (4 cases)**

Example: "TKA is a realistic novel and that's the unique trait of this novel and the reason I love it. If you're looking for an overpowered MC with luck beyond heaven TKA is not for you. But if you're looking for something refreshing and out-of-the-box then yes you hit the jackpot."
True: endorsement. Predicted: reaction. Confidence: 0.35.

Why it failed: This review uses enthusiastic language that looks like emotional expression. The model picked up on "I love it" and "you hit the jackpot" as reaction signals. The actual purpose of the review is to tell specific types of readers whether to pick it up, which is endorsement. The model has not learned to distinguish enthusiasm from endorsement framing.

**Error 2 — Endorsement predicted as critique (3 cases)**

Example: "I can definitely recommend this novel. It comes with everything you would expect from a tower climbing novel. If I had to complain about anything it would be that the romance was very rushed and that there were very long intervals without any action."
True: endorsement. Predicted: critique. Confidence: 0.57.

Why it failed: This review mentions specific flaws like rushed romance and long intervals without action. The model treated those specific observations as critique signals. But the dominant purpose of the review is a brief verdict with minor supporting reasons, which is endorsement. The model has not learned that specificity alone does not make something a critique.

**Error 3 — Reaction predicted as critique (4 cases)**

Example: "This novel is rushed and very bad. The MC is a hypocrite. The death mage who doesn't want a fourth time is much better overall."
True: reaction. Predicted: critique. Confidence: 0.72.

Why it failed: This review uses strong evaluative language like "rushed and very bad" and "hypocrite" which the model reads as analytical. But the review has no structured argument and is really just an emotional negative response. Short negative reviews are especially hard because strong opinions look like analysis even when they are not.

---

## Sample Classifications

| Text (truncated) | True Label | Predicted | Confidence |
|---|---|---|---|
| "ORV is extremely well written. There isn't excessive fluff or filler..." | critique | critique | high |
| "An actual masterpiece I swear. This novel is so gut wrenching but also so painfully heart warming..." | reaction | reaction | high |
| "It is a pretty good solid read. It is not perfect nor one of the best light novels I have read but for its length it is worth your time..." | endorsement | endorsement | moderate |

The critique prediction is reasonable because the review makes specific observations about pacing and writing quality. The reaction prediction is reasonable because the review is dominated by emotional language with no structured argument. The endorsement prediction is the only correct endorsement prediction in the test set, and it worked because the review is short, balanced, and clearly framed as a verdict for new readers.

---

## Reflection — What the Model Learned vs What I Intended

I intended the model to learn that endorsement is defined by purpose: telling others whether to read or skip. What the model actually learned is that endorsement looks like a short review with mild language. When an endorsement review used enthusiastic or specific language it got misclassified.

The model learned critique very well because critique reviews consistently use analytical vocabulary and specific examples. The signal is strong and consistent across 106 training examples.

The model partially learned reaction but confused it with critique when reaction reviews used evaluative language like "bad" or "hypocrite" without emotional markers.

The model essentially failed to learn endorsement as a category. It only got 1 out of 8 correct. The most likely reasons are: the endorsement label had only 49 training examples which was not enough, and the endorsement boundary is defined by purpose rather than surface features, which is much harder for a model to learn from text alone.

The gap between intended and learned behavior is clearest with endorsement. The label distinction I cared about was communicative intent. The model learned surface features instead.

---

## Why Fine-Tuning Did Not Beat the Baseline

The zero-shot baseline outperformed the fine-tuned model overall. This is a valid and informative finding. The baseline is a large language model with billions of parameters that has seen enormous amounts of text about reading and reviewing. It understood endorsement well because it could reason about communicative intent from its pre-training. The fine-tuned DistilBERT model has 66 million parameters and only 155 training examples to learn from. On a task where one label is defined by purpose rather than surface features, the larger model has a structural advantage that fine-tuning on a small dataset cannot overcome.

The fine-tuned model did learn critique better than the baseline in terms of recall, getting 16 out of 16 correct compared to the baseline which also got 16 out of 16. But the fine-tuned model performed significantly worse on endorsement, which brought its overall accuracy below the baseline.

---

## Spec Reflection

The spec helped most during the label design phase. The guidance to define labels by decision boundaries rather than vague quality terms pushed me to write specific rules like "label based on dominant content not the final line." This made annotation faster and more consistent.

My implementation diverged from the spec in one way: I collected reviews from people who had not necessarily completed the novel, even though I intended to collect only from completed readers. NovelUpdates does not always make this clear from the review page alone. Some reviews in the dataset are from mid-read reviewers which may have added noise to the endorsement label in particular since mid-read reviewers are more likely to give tentative verdicts.

---

## AI Usage

**Instance 1: Label stress-testing and annotation**
I gave Claude my label definitions and asked it to label all collected reviews in batches with reasoning. Claude produced labels and explanations for all 222 reviews. I reviewed every label and overrode decisions where I disagreed, particularly in edge cases where a review mixed critique and endorsement framing. The final labels in data.csv reflect my decisions.

**Instance 2: Failure analysis**
After training I gave Claude the list of 11 wrong predictions and asked it to identify patterns. Claude identified three patterns: endorsement reviews with enthusiastic language being predicted as reaction, endorsement reviews with specific observations being predicted as critique, and short negative reaction reviews being predicted as critique. I verified all three patterns by re-reading the examples myself and confirmed they were accurate. These patterns are reported in the Error Analysis section above.

---

## How to Run

**Requirements:** Python 3.9+, Google Colab (T4 GPU recommended), Groq API key

1. Open the starter Colab notebook
2. Set runtime to T4 GPU
3. Add your Groq API key to Colab Secrets as `GROQ_API_KEY`
4. Upload `data.csv` when prompted in Section 1
5. Run sections in order: 1, 2, 5 (baseline), 3 (fine-tuning), 4 (evaluation), 6 (comparison)

**Files in this repo:**
- `data.csv` — labeled dataset (222 examples)
- `planning.md` — design decisions and annotation notes
- `evaluation_results.json` — model comparison metrics
- `confusion_matrix.png` — confusion matrix for fine-tuned model