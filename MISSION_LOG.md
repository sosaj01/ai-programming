# Mission Log — LLM Final Project

**Student Name:** Jerrica Sosa
**GitHub Username:** sosaj01
**Repository:** https://github.com/sosaj01/ai-programming
**Semester:** Fall 2026

---

## How to Use This Log

Complete one section per mission **immediately after finishing that mission.** Do not wait until the end to fill everything in.

For each mission, you must provide:

1. **Checkpoint evidence** — screenshot or copied output proving the checkpoint passed
2. **Experiment documentation** — what you changed, what you expected, what actually happened, and your interpretation
3. **Answers to the three comprehension questions** — in your own words

**Reminder:** Commit and push this file to GitHub after every mission. Colab's filesystem is temporary.

---

## Mission 01 · Find the Signal

**Date completed:** December 14, 2026
**Checkpoint passed:** Yes

### Checkpoint Evidence

for fraction in (0.0, 0.5, 0.9):
![Alt text](<Mission 1 - 0.0,0.5,0.9-1.png>)

### Experiment

![Alt text](<Mission 1 Experiments.png>)

**What I changed:**
I changed the fractions in the loop that referred to different positions in the text of strings from the Tiny Shakespeare file. The original example was 0.0, showing the very beginning of the text, 0.5 showing the middle, and 0.9 showing the very end. I played around with those numbers, keeping one of the three positional arguments the same to have a basis for comparison in each experiment.

**What I expected:**
Compared to the control example (0.0, 0.5, 0.9), I made slight variations to the beginning, middle, and end positions to observe small differences. In my first experiment, I kept the first position the same and changed the 2nd and 3rd. In this experiement, I expected the first line to stay the same because the position was unchanged and I expected different lines for the second and third lines because of the changed position. Likewise, for the second experiment, I changed the first and third positions, keeping the second position the same which resulted in the first and last lines with different output, and my second line remained the same as the control example. For the third and final experiment, I changed the first and second positions, keeping the third the same. This also resulted in different lines for positions one and two and the same line for the third position.

**What actually happened:**
Experiment A: (0.0,0.2,0.7)
![Alt text](<Mission 1A - 0.0,0.2,0.7-1.png>)

Experiment B: (0.1,0.5,0.8)
![Alt text](<Mission 1B - 0.1,0.5,0.8.png>)

Experiment C: (0.3,0.6,0.9)
![Alt text](<Mission 1C - 0.3,0.6,0.9.png>)

**My interpretation:**
[What formatting patterns did you notice? Speaker names? Line breaks? Punctuation? Capitalization?]
Formatting was preserved in each of these experiements. Once you got used to seeing the line breaks (\n) which is often invisible to our eye and everything being on the same line, sometimes picking up in the middle of a word, you could see character quotes. It showed a good snapshot of each position of the text with capitalized names, commas, line breaks (\n), exclamation points, and even semicolons. Speaking parts (i.e. BAPTISTA, GREMIO, etc.) look to have been capitalized and proper names like Marcius were capitalized appropriately.

### Comprehension Questions

**1. What is the model's training objective?**
The model's training objective is to predict the next token, or in this case, characters which make up words, given the previous characters.

**2. Which split changes the weights?**
The training splits change the weights since train_text is used to update the model's weights.

**3. Why keep validation separate?**
Validation is best kept separate to test the overall performance of the model on text it has never seen or practiced on.

---

## Mission 02 · Invent an Alphabet

**Date completed:** [Date]
**Checkpoint passed:** [Yes / No]

### Checkpoint Evidence

[Paste the checkpoint output here, or describe your screenshot]

### Experiment

**What I changed:**
[Describe changing BLOCK_SIZE to 8, then 64]

**What I expected:**
[What did you think would change?]

**What actually happened:**
[Paste both decoded rows]

**My interpretation:**
[What changed when context length changed? What stayed the same? Why?]

### Comprehension Questions

**1. Why do we use character tokens instead of words or subwords in this project?**
[Your answer]

**2. What does it mean if encode → decode changes the phrase?**
[Your answer]

**3. What does BLOCK_SIZE control, and what does BATCH_SIZE control?**
[Your answer]

---

## Mission 03 · Make It Speak Badly

**Date completed:** [Date]
**Checkpoint passed:** [Yes / No]

### Checkpoint Evidence

[Paste the before/after generation output and loss values here]

### Experiment

**What I changed:**
[Describe training one model for 20 steps and another for 500]

**What I expected:**
[What did you think would differ between the two?]

**What actually happened:**
[Paste both generated outputs]

**My interpretation:**
[Be specific about spelling, spacing, punctuation, and letter combinations. "It got better" is not enough.]

### Comprehension Questions

**1. Why build a bigram model first when we know it will be bad?**
[Your answer]

**2. What are logits?**
[Your answer]

**3. What are the five important actions in the training loop?**
[Your answer]

---

## Mission 04 · Give It a Memory

**Date completed:** [Date]
**Checkpoint passed:** [Yes / No]

### Checkpoint Evidence

[Paste the shape output here]

### Experiment

**What I changed:**
[Describe replacing the causal matrix with an identity matrix]

**What I expected:**
[What did you think would happen to loss and generation?]

**What actually happened:**
[Paste both results—identity vs. causal]

**My interpretation:**
[Why did the results differ, or not differ? What does this tell you about context?]

### Comprehension Questions

**1. Why is a token ID not enough—why do we need embeddings?**
[Your answer]

**2. Why is position information necessary? (Think about "dog bites man" vs. "man bites dog")**
[Your answer]

**3. What does the lower-triangular matrix enforce?**
[Your answer]

---

## Mission 05 · Teach It What Matters

**Date completed:** [Date]
**Checkpoint passed:** [Yes / No]

### Checkpoint Evidence

[Describe your attention map—is it lower triangular? Include screenshot if possible]

### Experiment

**What I changed:**
[Describe removing the causal mask]

**What I expected:**
[What did you think would happen?]

**What actually happened:**
[Describe what the code did and what the map showed]

**My interpretation:**
[Why does a low loss alone not prove that a language-model setup is valid?]

### Comprehension Questions

**1. What are query, key, and value in one sentence each?**
[Your answer]

**2. Why do we scale the dot products by head_size ** -0.5?\*\*
[Your answer]

**3. Why must the mask be applied before softmax?**
[Your answer]

---

## Mission 06 · Assemble the Transformer

**Date completed:** [Date]
**Checkpoint passed:** [Yes / No]

### Checkpoint Evidence

[Paste the logits shape, loss value, and parameter count here]

### Experiment

**What I changed:**
[Describe printing parameter counts for one, two, and four layers]

**What I expected:**
[Which parts did you think would grow with depth?]

**What actually happened:**
[Paste the parameter counts for each layer count]

**My interpretation:**
[Which parts grow with depth? Which model will train more slowly and why?]

### Comprehension Questions

**1. Why does one attention head need multiple heads (multi-head attention)?**
[Your answer]

**2. What is the role of the feed-forward layer compared to attention?**
[Your answer]

**3. What is the purpose of residual connections?**
[Your answer]

---

## Mission 07 · Bring It to Life

**Date completed:** [Date]
**Final checkpoint passed:** [Yes / No]

### Final Checkpoint Verification

- [ ] Training and validation losses are finite
- [ ] Both improve during at least part of training
- [ ] The model generates without exceeding the context window
- [ ] Low and high temperatures produce visibly different samples
- [ ] The checkpoint saves successfully
- [ ] I can explain why this is a base model, not a chatbot

### Checkpoint Evidence

[Paste loss values, sample outputs, and temperature comparisons here]

### Final Experiment

**What I did:**
[Describe generating from random weights, trained bigram, and trained Transformer using the same prompt]

**The three outputs:**

**1. Random Transformer weights:**
[Paste output]

**2. Trained bigram model:**
[Paste output]

**3. Trained Transformer:**
[Paste output]

**My comparison:**
[Compare spelling, punctuation, structure, consistency, and repetition across the three stages. What does this three-stage comparison tell the story of?]

### Comprehension Questions

**1. What three questions must training answer? (What proves training worked?)**
[Your answer]

**2. What does temperature change, and what does it not change?**
[Your answer]

**3. Why is this a base model, not a chatbot?**
[Your answer]

---

## Submission Checklist

Before submitting, confirm:

- [ ] All seven mission sections complete
- [ ] Every mission has checkpoint evidence
- [ ] Every mission has a documented experiment with interpretation
- [ ] Every mission has all three questions answered in my own words
- [ ] This file is committed and pushed to GitHub
- [ ] No secrets or tokens appear anywhere in this file

---

## Final Note

> "If you can only run the final cell, you ran a notebook. If you can explain those eight ideas, you built a language model."
>
> — lerabyte, llm-from-scratch
