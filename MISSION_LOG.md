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

**Date completed:** December 14, 2026
**Checkpoint passed:** Yes

### Checkpoint Evidence

![Alt text](<Mission 2 Passed.png>)

### Experiment

**What I changed:**

BLOCK_SIZE = 8
![Alt text](<Mission 2 - BLOCK_SIZE 8.png>)

BLOCK_SIZE = 64
![Alt text](<Mission 2 - BLOCK_SIZE 64.png>)

**What I expected:**

I thought that the size of the "window" the model would look at characters with was changing but I wasn't entirely sure what that would look like until I changed the BLOCK_SIZE and decoded the lines.

**What actually happened:**

BLOCK_SIZE = 8

Decoded:
torch.Size([64, 8])
'n doom p'
' doom pe'

BLOCK_SIZE = 64

Decoded:
torch.Size([64, 64])
'resolution, I defy thee;\nNot willing any longer conference,\nSinc'
'esolution, I defy thee;\nNot willing any longer conference,\nSince'

**My interpretation:**

When context length changed, the size of the window of text also changed. With BLOCK_SIZE being a rather small 8, the model could only ever see 8 characters of context and then be expected to predict the next token based on that. With a larger number like 64, this translates to a larger window, as now, 64 characters are used as context to make predictions. Changing this variable does not change the alphabet I set up, that remains the same. Only the length of the context that the model can use changes.

### Comprehension Questions

**1. Why do we use character tokens instead of words or subwords in this project?**

Neural networks cannot understand words the way humans can and do. Instead, they perform calculations on numbers. Thus, text consisting of words must first be converted into token IDs by a tokenizer. Here, we're using characters instead of words or subwords because it keeps the tokenizer small.

**2. What does it mean if encode → decode changes the phrase?**

This would mean that the tokenizer is not preserving the text so information could be getting lost or scrambled at some point in the conversion process.

**3. What does BLOCK_SIZE control, and what does BATCH_SIZE control?**

BLOCK_SIZE is how long the number of tokens in one input sequence is. In other words, it's the amount of text the model sees at one time when predicting the next character.
BATCH_SIZE is the number of examples processed together in one batch.

---

## Mission 03 · Make It Speak Badly

**Date completed:** December 14, 2026
**Checkpoint passed:** Yes

### Checkpoint Evidence

Before training output:

![Alt text](<Mission 3 Before Training.png>)

After training output:

![Alt text](<Mission 3 After Training.png>)

Loss values:

![Alt text](<Mission 3 Loss Values.png>)

### Experiment

**What I changed:**

I performed two separate bigram model trainings and changed only the number of training steps. For each run, I re-created the model with torch.manual_seed(1337) so both started from the same random weights, then trained one for 20 steps (range(20)) and the other for 500 steps (range(500)) using the same optimizer (AdamW, learning rate 1e-2) and the same batch function. After each run, I generated 400 characters from the same prompt ("ROMEO:\n") with torch.manual_seed(42), so the sampling randomness was identical and the only difference was how long each model trained.

**What I expected:**

I expected the 500 step model to perform better than the 20-step model but in different ways. I thought the 20-step model would be flawed and would produce output that was going to be worse than what was actually produced. Conversely, I expected the 500-step model to produce better outputs because it had more training cycles. I did not expect that even though there was noticeable improvement in the model's predictive output, that there would still be much more trianing needed to produce a more realistic response.

**What actually happened:**

20 step model:

![Alt text](<Mission 3 - 20 steps.png>)

500 step model:

![Alt text](<Mission 3 - 500 steps.png>)

**My interpretation:**

The 20-step model's final loss was about 4.5 and its output looked that way: JFbHnkeafXXea;P'PnZ-gF$'uYGUddXRtRSqTEXSP!:xckJXu!BjZKImJXY-j$S3QKpRpOwisCbcIoITP,Sq-gGRpPsAUttu3WGJcoiy;iqKoTM. The 500-step model's loss fell to about 2.6, and its output show change in specific ways: lines began with capitalized names in showing the speaker followed by a colon and a newline (like ROMEO:), spaces appeared at plausible intervals so the text broke into short word-like chunks, and common letter pairs such as th, ar, and ph showed up. It still produced mostly non-words, because a bigram model sees only one character at a time, but its spelling patterns, spacing, and punctuation were much closer to real words.

### Comprehension Questions

**1. Why build a bigram model first when we know it will be bad?**

Building a bigram model first allows us to test that everything is working properly. With it, we can test the training and generation. It's not necessarily used to create good text in this scenario, but the exercise functions as a baseline, helping us see if it works in the first place.

**2. What are logits?**

Logits are the model's raw scores for each possible next token. A higher score means that the model thinks that character is mnore likely to come next. These are turned into probabilities to pick the nexct character.

**3. What are the five important actions in the training loop?**

The loop has five important actions:

- Predict
- Measure loss
- Clear old gradients
- Backpropagate
- Update the parameters

---

## Mission 04 · Give It a Memory

**Date completed:** December 15, 2026
**Checkpoint passed:** Yes

### Checkpoint Evidence

![Alt text](<Mission 4 Shape Output.png>)

### Experiment

**What I changed:**

I swapped the causal averaging matrix (torch.tril) for an identity matrix (torch.eye). This caused each position to only look at itself instead of earlier characters. I trained both versions for 500 steps with the same seeds, learning rate, and prompt, so the matrix was the only difference.

**What I expected:**

I expected the identity model to have a higher loss than the causal one, probably close to my bigram result from Mission 3, since it only sees the current character. I thought its generated text would look as rough as the bigram output, while the causal model might show slightly better spacing and letter patterns, though still not real sentences.

**What actually happened:**

Causal Matrix Output:

![Alt text](<Mission 4 Causal Averaging.png>)

Identity Output:

![Alt text](<Mission 4 Identity Model.png>)

**My interpretation:**

In my experiments, the identity model did better (about 2.5 vs. about 3.0 for causal), which surprised me because I expected context to help. I think equal-weight averaging blurs the current character together with every earlier one. Having access to context isn't enough on its own, the model will also need to learn which earlier characters matter.

### Comprehension Questions

**1. Why is a token ID not enough—why do we need embeddings?**

A token ID is a reference to value, it does not tell the model anything about its nature. An embedding is needed because it gives each token a list of adjustable numbers that gets tuned during training. In this way, the model can then learn useful information which it can later use in a meaningful way. 

**2. Why is position information necessary? (Think about "dog bites man" vs. "man bites dog")**

Without any positional info, the model just sees the same tokens regardless of order. The breakdown for this mission used the example of "dog bites man" compared to "man bites dog". Although these three-word collections mean very different things, a model with no positional information would be unable to distinguish it. 

**3. What does the lower-triangular matrix enforce?**

The lower-triangular matrix enforces causality since each position can only see itself and earlier positions but never later ones. Future tokens contain the answers the moel is trying to predict so if the model were to see them, it would be cheating. 

---

## Mission 05 · Teach It What Matters

**Date completed:** December 15, 2026
**Checkpoint passed:** Yes

### Checkpoint Evidence

![Alt text](<Mission 5 Lower Triangular.png>)

My attention map is lower triangular. Everything above the diagonal is zero, so each position only attends to itself and earlier positions, never later ones. The brightest cells are in the top-left, since early rows have only a few positions to split their weight across, and the weights get dimmer in later rows as the same total is spread over more positions. Since the head is untrained, the faint streaks don't mean anything yet.

### Experiment

**What I changed:**

I built one attention head and confirmed the shapes: the input was (32, 64, 64) and the head output was (32, 64, 16), so one head outputs head_size and not the full embedding size. The attention map was lower triangular, so each position only used itself and earlier positions. When I removed the causal mask, the upper triangle filled in and positions could attend to future characters. The code still ran with no errors, which shows that code that runs isn't the same as a valid setup, since a model that can see the answers can get a low loss without really learning to predict anything.

**What I expected:**

I expected the code to still run without any errors, but I expected the map to change once I removed the mask. I thought the upper part would fill in, meaning positions could look at later characters.

**What actually happened:**

The code ran fine with no errors, and the upper triangle of the map filled in. The weights also spread out more evenly, with a max of about 0.2 instead of the 1.0 I saw in the masked map, since each row's weight was now divided across all 64 positions.

**My interpretation:**

A low loss alone doesn't prove the setup is valid because without the mask, the model can see the answers it's supposed to predict, so it can score well just by copying future characters instead of learning patterns. The code runs and the loss would look great, but the model would be useless for generating text, since at generation time there are no future characters to look at. 

### Comprehension Questions

**1. What are query, key, and value in one sentence each?**

Query is what the current position is looking for. The key is what each positions offers to be matched against so queries compare themselves to keys to get relevance scores. Value is the actual information a position passes forward once it's been given weight. 

**2. Why do we scale the dot products by head_size ** -0.5?**

Scaling keeps the scores in a more manageable range so that the attention weights stay smoother and also easier to train. Otherwise, as dot products get bigger, vectors get longer, and make softmax too sharp, putting almost all the weight on one position.  

**3. Why must the mask be applied before softmax?**

Setting future scores to negative infinity before softmax makes them exactly zero afterward, and the remaining weights still sum to 1. If you masked after softmax, the future positions would already have taken some of the probability, so the rows wouldn't add up to 1 anymore, and the model would have already used future information in computing the weights.

---

## Mission 06 · Assemble the Transformer

**Date completed:** December 15, 2026
**Checkpoint passed:** Yes

### Checkpoint Evidence

torch.Size([32, 64, 65])
4.213250160217285
Parameters: 816,705

### Experiment

**What I changed:**

I built the same Transformer three times with 1, 2, and 4 layers and printed the parameter count for each, without training anything. Everything else stayed the same (n_embd=128, 4 heads, dropout 0.15).

**What I expected:**

I expected the Transformer blocks to be the part that grows with depth, since each layer adds its own attention and feed-forward network. I thought the embeddings and vocabulary head would stay the same size.

**What actually happened:**

1 layer: 223,041 parameters
2 layers: 420,929 parameters
4 layers: 816,705 parameters

**My interpretation:**

Only the blocks grow with depth. Each layer adds about 198,000 parameters, while the embeddings and vocabulary head stay fixed at about 25,000. The 4-layer model will train slowest, since it has about 3.7x the parameters and every batch has to pass through four blocks in a row, which means more computation and memory per step.

### Comprehension Questions

**1. Why does one attention head need multiple heads (multi-head attention)?**

One head can only learn one way of weighting earlier characters, so it isn't a requirement, but it limits the model. With several heads running side by side, each one can learn a different weighting pattern, and their outputs get combined, so the model collects information several different ways at once.

**2. What is the role of the feed-forward layer compared to attention?**

Attention moves information between positions, letting each character gather information from earlier ones. The feed-forward layer then processes the result at each position on its own, so it's like thinking about what was just collected.

**3. What is the purpose of residual connections?**

Residual connections let each layer add a change to what it received instead of replacing it. That keeps the original information flowing through the network, which makes deeper models much easier to train.

---

## Mission 07 · Bring It to Life

**Date completed:** December 15, 2026
**Final checkpoint passed:** Yes

### Final Checkpoint Verification

- [x] Training and validation losses are finite
- [x] Both improve during at least part of training
- [x] The model generates without exceeding the context window
- [x] Low and high temperatures produce visibly different samples
- [x] The checkpoint saves successfully
- [x] I can explain why this is a base model, not a chatbot

### Checkpoint Evidence

**Loss values:**

step 0: train 4.201, val 4.201
step 250: train 2.445, val 2.448
step 500: train 2.310, val 2.333
step 750: train 2.184, val 2.199
step 1000: train 2.072, val 2.107
step 1250: train 1.981, val 2.031
step 1500: train 1.916, val 1.991

**Sample output - Untrained:**

ROMEO:
vzizlqLlDs
vtX?Wy:-wPnnyzU
wsdnw,pC,jFL,qC?niu.pkHKIkeBxaXMEUwo
lPkstUzcqP.tzjtyk-
H$;o'G;!xERT3AJGk
uwjUPDTiEYu
ne,AiA3!
HNmInj!ConiaB'nyRL flhnztBxMM
bHIHk-jnnqJHTH
IJhwPvnHeXYGykZTEukL!.UDhxVza'noqBsFeERFUdHPRT;tHuEXFEoHN;
NZhCxlmklP,WDH
.U,Vn:PmnT 3fk.tt
';o:wAI
s
-qes!jXDs;xc.'y3ISGTTEYde;zNCUx

**Sample output - Trained:**

LERA:
Mistloulf a diday the my cone not on thne,
Be fe thou fear heed lamston, the crake to ou king,
Hese,
To thou beu
I come the mence:
I and yet fleaction whou harge muser denten if to but
Thy care warnd comentes it thing up of his her;
Wellubp
Theng son and mom and weres
The combster.

COSTERNTENT:
The pet tho we weas'd of I hon be.

PORICLA:
And faintle that bise? Pettere to o-him:
And the dide wich is, this nou we hing
And that night polive wirged her an for thy deing
Munwaght bary sure wee wilf 
ROMEO:
Mistlous shat may the my come not on thnes?

FRICHARD EL:
My go lamsto comrd of be that God, not sear,
For the u
I come the mence:
I and yet fleaction whou harge muser denten if to but
Thy care warnd comentes it thing up of his her;
Wellubp
Theng son and mom and weres
The combster.

COSTERNTENT:
The pet tho we weas'd of I hon be.

PORICLA:
And faintle that bise? Pettere to o-him:
And the dide wich is, this nou we hing
And that night polive wirged her an for thy deing
Munwaght bary sure wee wilf 

**Temperature comparisons:**

TEMPERATURE 0.5

ROMEO:
I sare you her of shall the pace seet cour manne,
And cantter'd of the sto fill he me the so some,
The he should seach we liend me in on this the thou
pearse the caning of the wear and more the he heave the his
Sares on the the him it be song you it
The the and to grevent that me to be for fore his and dean
And my the on he ming withere to morther 

TEMPERATURE 0.9

ROMEO:
In me my day thee's of shall will arth of of and
Murther mesto ress frue that him he rest grew refture!
Hist not be it, that hat heses shat wing carnemmed
Nock.
BUMINCE:
Hen neve it you, I his food a thee.

KING RII:
But thy, sies Hood, the is noursong the ham day
Histiper that e, the sear, in my yourst o's the contall whe his pose.

SADY Compperfi

TEMPERATURE 1.3

ROMEO:
Now you. Whe he ankiour's
And alreath, as our herr ham che utome,
Whim lettemisher, binyr but, man
Of I on d no gow,
My they yis laketistozeng wild it fir autome!
Or mughintlb-cold aner, and pame to dawe bethem!

SAWY:
We thethou crowlys thoursoon:
Whyst ou shy; I heet. hou purrcer: mye seenwd offor
I way' sency.

ADBELY, sin:
And hee.

KING, is my

### Final Experiment

**What I did:**

I used the same prompt (ROMEO:\n) and the same seed to generate 300 characters from three models: the Transformer with random weights, the bigram trained for 500 steps, and the Transformer trained for 1500 steps. Keeping the prompt and seed the same meant the only difference was how much each model had learned.

**The three outputs:**

**1. Random Transformer weights:**

=== 1. RANDOM TRANSFORMER ===
ROMEO:
vzizlqLlDs
vtX?Wy:-wPnnyzU
wsdnw,pC,jFL,qC?niu.pkHKIkeBxaXMEUwo
lPkstUzcqP.tzjtyk-
H$;o'G;!xERT3AJGk
uwjUPDTiEYu
ne,AiA3!
HNmInj!ConiaB'nyRL flhnztBxMM
bHIHk-jnnqJHTH
IJhwPvnHeXYGykZTEukL!.UDhxVza'noqBsFeERFUdHPRT;tHuEXFEoHN;
NZhCxlmklP,WDH
.U,Vn:PmnT 3fk.tt
';o:wAI
s
-qes!jXDs;xc.'y3ISGTTEYde;zNCUx

**2. Trained bigram model:**

=== 2. TRAINED BIGRAM ===
ROMEO:

K:
YOLIf avefowind f my chardal, onoutnqurnd fe t o e tar ENTo lamatoX!qurd ctake thall k!
gnl he?

T:
TEDou in
Lereie t

NUSIOM:
IAn's, bLUzlercthin ?
NI hareng n d p,S:PUn if lfe, thothunir his, bd sWen coditRTh huruFONINomy he lloll ut 
TEren: mnd bes th ang wends
ThesitobQqucmay IS: whedeals bJ

**3. Trained Transformer:**

=== 3. TRAINED TRANSFORMER ===
ROMEO:
Mistlous shat may: whonk cone no, on annour mane thou feartheed
And to cqurtoon be to ou kungnly soid, that it'u
I come the mence:
I and yet flence, a whought for neer devern,
They buth thunge his, but mentes it you ham word;
Thang mold und
They homny bef thou grown
seequer't wouch, by that that whi

**My comparison:**

The random Transformer produced a jumble of capitals, symbols, and digits (vzizlqLlDs, H$;o'G;!xERT3AJGk) with almost no real spacing or structure. The bigram (final loss 2.51) learned spaces, line breaks, and speaker-style labels in caps with colons (NUSIOM:, TEDou), plus a few small real words like "my", "if", and "his", but its words fall apart and it puts capitals in the middle of words (bLUzlercthin, coditRTh). The trained Transformer was the most consistent: it used mostly lowercase words with capitals at the starts of lines, short verse-like lines, commas and semicolons in believable places, and Shakespeare-style words like "thou", "yet", and "come", though many words are still invented (feartheed, thunge) and it isn't coherent, with a little repetition ("that that"). Overall, the three stages show the project's story: random weights, then a simple memoryless baseline that learned letter patterns, then a model that uses context to produce more consistent structure.

### Comprehension Questions

**1. What three questions must training answer? (What proves training worked?)**

Is training loss falling? Is validation loss also falling? Does the sampled text become more structured? No single answer proves training worked on its own, since a falling training loss could just be overfitting and nice-looking text could be luck.

**2. What does temperature change, and what does it not change?**

Temperature changes how the model picks the next character: low values make it pick safer, more likely characters, and high values flatten the probabilities so less likely choices appear more often. It doesn't change the learned weights, so the model itself is the same at every temperature.

**3. Why is this a base model, not a chatbot?**

A base model only continues text. It predicts the next character from whatever it's given, so it needs a starting piece like ROMEO:\n instead of a question. It was never trained to follow instructions or answer questions, which would take extra steps like instruction tuning.

---

## Submission Checklist

Before submitting, confirm:

- [x] All seven mission sections complete
- [x] Every mission has checkpoint evidence
- [x] Every mission has a documented experiment with interpretation
- [x] Every mission has all three questions answered in my own words
- [x] This file is committed and pushed to GitHub
- [x] No secrets or tokens appear anywhere in this file

---

## Final Note

> "If you can only run the final cell, you ran a notebook. If you can explain those eight ideas, you built a language model."
>
> — lerabyte, llm-from-scratch
