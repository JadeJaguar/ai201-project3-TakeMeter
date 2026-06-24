# TakeMeter — Planning Document
## AI201 Project 3

---

## Community

I chose the NovelUpdates review section as my community. NovelUpdates is the largest English-language aggregator for translated web novels, light novels, and manhwa. Readers leave reviews on individual novel pages after completing or reading a significant portion of a novel.

This community is a good fit for a classification task because the discourse varies a lot in quality and purpose. Some reviewers write structured arguments about writing quality and plot. Others just express how a novel made them feel. Others primarily tell new readers whether to pick up or skip a novel. These three types of engagement happen naturally and consistently across thousands of novel pages, making the data varied enough to be interesting and the labels meaningful to people in the community.

---

## Labels

**critique**
A review that makes a structured argument about the novel's writing quality, plot, characters, pacing, or themes, with specific reasons or examples to support the point.

Example 1 (ORV, whisperingkitty): "After a certain arc my enjoyment of the novel decreased. I still think the quality is there but the novel veers towards another direction and there's less focus on MC's interactions with the other characters. The later arcs introduce some meaningful concepts but in my opinion the novel's success stems from its strong foundation."

Example 2 (The Novel's Extra, Cutu): "This novel has too many similarities to HunterXHunter. The Spider Troupe mirrors the Phantom Troupe. The Tower of Wish mirrors Greed Island. The Monster King mirrors the Chimera Ant arc. Putting aside the similarities the author is also too fond of using constant misunderstandings to progress the plot."

---

**reaction**
A review that is primarily an emotional personal response to the novel, with little to no structured argument. The reviewer is expressing how the novel made them feel rather than analyzing it.

Example 1 (ORV, Lotus_booms): "An actual masterpiece I swear. This novel is so gut wrenching but also so painfully heart warming at the same time. I can't even count the amount of times I've cried to this novel I love it so much."

Example 2 (TCF, Reimdesu): "This novel is the STANDARD. Cale Henituse is the ideal MC. Everywhere he went there is chaos destruction war and he ends up being a legend even though he just wants to live a slacker life. READ THIS OR YOU WILL REGRET IT."

---

**endorsement**
A review that primarily tells other readers whether to pick up or skip the novel, with brief reasons but no deep analysis or strong emotional expression.

Example 1 (Solo Leveling, Wundolf): "It is a pretty good solid read. It is not perfect nor one of the best light novels I have read but for its length it is worth your time and is one of the few light novels I have actually completed all the way."

Example 2 (My Disciple Died Yet Again, Mikufanboy): "Read this if you're still new to isekai hero stories and skip it otherwise. It's written well for the most part and the beginning will likely suck you in but the honeymoon ends fast."

---

## Hard Edge Cases

**The main hard case is a review that critiques the novel AND ends with a recommendation.**

Example: "The worldbuilding is seriously good and all the characters MC befriends are so loyal. The only downside is that the author really loves to drag things on. 100% recommended."

This could be critique because it gives specific reasons, or endorsement because it ends with a recommendation.

**Decision rule:** Label based on the dominant content, not the final line. If the body of the review is structured analysis with specific reasons, label it critique even if it ends with "recommended." Only label it endorsement if the primary purpose of the review is to tell others to read or skip, with reasons that are brief rather than analytical.

A second hard case is a short emotional review that also recommends the novel.

Example: "I loved every second of it. I highly recommend giving this novel a shot."

**Decision rule:** If the emotional content is stronger than the recommendation framing, label it reaction. If the recommendation framing is the main point, label it endorsement.

---

## Data Collection Plan

**Source:** NovelUpdates review sections on individual novel pages. All reviews are public.

**novels covered:**
- Omniscient Reader's Viewpoint
- SSS-Class Suicide Hunter
- Trash of the Count's Family
- The Novel's Extra
- Smash All Pots and Pans To Go to School
- Solo Leveling
- What Happens When the Second Male Lead Powers Up
- Crossing to the Future it's Not Easy to Be a Man
- My Death Flags Show No Sign of Ending
- History's Strongest Senior Brother
- The Legendary Moonlight Sculptor
- Rebirth of the Thief Who Roamed The World
- Tensei Shitara Slime Datta Ken
- My Disciple Died Yet Again
- The King's Avatar
- A Slight Smile is Very Charming

**Target per label:** roughly equal split across critique, reaction, and endorsement.

**Actual distribution after collection:**
- critique: approximately 115
- reaction: approximately 65
- endorsement: approximately 35

The endorsement label is underrepresented at roughly 16% of the dataset. This is a known risk. The model may perform worse on endorsement than on the other two labels. This will be analyzed in the evaluation report.

**What I would do if a label was severely underrepresented:** collect more reviews from novels where that type of review is common. Endorsement reviews tend to appear on shorter or more niche novels where readers leave brief verdicts.

---

## Evaluation Metrics

I will use the following metrics:

**Overall accuracy** tells me how often the model gets the label right across all examples. This is a useful starting point but not enough on its own because the dataset is imbalanced toward critique.

**Per-class F1 score** is the most important metric for this task. Because the labels are imbalanced, accuracy alone would reward a model that just predicts critique all the time. F1 balances precision and recall for each label, which tells me whether the model is actually learning all three distinctions or just the majority class.

**Confusion matrix** shows me which labels the model confuses and in which direction. This is important for diagnosing specific failure modes, for example if the model is treating endorsement reviews as critique.

**Per-class precision and recall** alongside F1 to understand whether errors are coming from the model being too aggressive or too conservative with a given label.

---

## Definition of Success

The classifier would be genuinely useful if it meets all of the following:

- Overall accuracy above 70% on the test set for the fine-tuned model
- F1 score above 0.65 for critique and reaction
- F1 score above 0.50 for endorsement, given that it is underrepresented
- The fine-tuned model meaningfully outperforms the zero-shot Groq baseline on overall accuracy

A result where the fine-tuned model matches or beats the baseline on all three labels would be considered a strong result. A result where the model collapses endorsement into critique or reaction would be considered a failure worth analyzing in the evaluation report.

---

## AI Tool Plan

**Label stress-testing:** I used Claude to generate tricky edge case reviews that sat on the boundary between critique and reaction, and between reaction and endorsement. This helped sharpen the decision rules before annotation started. Several of the decision rules in the Hard Edge Cases section above came directly from working through those examples.

**Annotation assistance:** Claude labeled all collected reviews in batches and provided reasoning for each label. I reviewed every label and overrode cases where I disagreed. The final labels in data.csv reflect my decisions, not Claude's raw output.

**Failure analysis:** After training I will paste the wrong predictions into Claude and ask it to identify patterns across the errors. I will then verify those patterns myself by re-reading the examples before writing the evaluation report.

---

## Hard Annotation Decisions

These are three specific reviews that were difficult to label and what I decided:

**1. Godgrid (SSS-Class Suicide Hunter)**
"The way the author expresses scenes and the pain that people go through is exquisite. The comedy is excellent and the sad parts will have you shedding tears. In conclusion I strongly recommend you read this novel because I guarantee you will love it."
Could be reaction (emotional praise) or endorsement (ends with recommendation). Labeled **critique** because the body of the review makes specific observations about writing quality, character development, and the author's craft before landing on the recommendation.

**2. Nocal4951 (ORV)**
"An absolute masterpiece. I read this novel three years ago and it left a mark so deep in my soul. I would definitely recommend giving it a try."
Could be endorsement because it ends with a recommendation. Labeled **reaction** because the dominant content is personal emotional impact rather than a verdict for new readers.

**3. IronHeavy (The Novel's Extra)**
"It starts really well. It got me hooked for two thirds of the story and then there's a sudden drop of quality. This novel is mediocre at best it does not deserve the rating. If not for the ending I would recommend reading."
Could be endorsement because it gives a verdict. Labeled **critique** because it gives a specific structural breakdown of where quality drops and why, which is the dominant content of the review.