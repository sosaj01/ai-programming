# Reflection — LLM Final Project

**Student Name:** Jerrica Sosa

**GitHub Username:** sosaj01

**Repository:** https://github.com/sosaj01/ai-programming

**Semester:** Fall 2026

---

## Instructions

This reflection is the capstone of the entire course. It is worth 15% of your final project grade.

Before you begin writing, re-read the grading criteria:

| Criterion | Weight |
|-----------|--------|
| Addresses all four prompts thoroughly | 40% |
| Shows genuine synthesis (connects concepts, doesn't just restate) | 30% |
| Specific references to your own mission work | 20% |
| Writing quality (clear, organized, proofread) | 10% |

**Length:** 600–1,000 words total (approximately 150–250 words per prompt).

**Format:** Complete prose. No bullet points. No one-sentence answers.

**Honesty requirement:** If your honest answer to any prompt is "I don't think I learned anything here," write that—and then explain why. A thoughtful honest answer earns more credit than a polished non-answer.

---

## Prompt 1: The Black Box, Opened

In Lab 2, you built a Campus Resource Assistant where Gemini decided when to call a tool. At the time, that decision was a black box. Now you've built the internals of a language model yourself.

**Explain, in your own words, what was actually happening inside Gemini when it decided to call `get_campus_resource_info`.**

Which parts of the model you just built correspond to which parts of that decision-making process? Be specific about tokens, embeddings, attention, and next-token prediction.

### My Response

In Mission 2, the tokenizer turned characters into number IDs. Gemini did the same with bigger pieces of text. A student's question, the agent instruction that we wrote, and the tool's docstring all become one long list of token IDs. Each ID is just a list of numbers that captures meaning along with a position embedding for word order. For instance, "Library," "open," and "Saturday" end up close to the docstring's words about campus services.

In Missions 5 and 6, we focused on attention. Each token looked back at earlier tokens and decided which mattered most. When Gemini is about to respond, it might focus on "library" in the question and on the details that outline when to use the tool. Next-token prediction decides the most likely next token. Gemini would predict the start of a function call, then resource_name="library", one token at a time and my small LLM generated Shakespeare the same way. The ADK didn't decide anything. It captured the output, ran the Python function, and fed the result back in as new tokens for the final answer.

---

## Prompt 2: From One Dataset to Another

The lerabyte video trained on Grimm's Fairy Tales. You trained on Tiny Shakespeare. The code transferred; the results differed.

**What does this teach you about the difference between understanding a principle and memorizing a procedure?**

Give one concrete moment from your missions where you had to apply a concept rather than copy a step.

### My Response

The same code produced different results because the data was different. Grimm's tales and Tiny Shakespeare have different words and patterns, so the model learned different things in each case. Memorizing a procedure means I can run the cells in order but understanding a principle means I know why the code works, so I can predict what will change when the data does and then explain it.

One moment where I had to apply a concept came in Mission 5, with the attention map. The notebook showed a lower-triangular pattern, but I had to explain why it looked that way. Each token may only look at earlier tokens, because the model is predicting the next one and can't be allowed to peek at the answer. Copying code wouldn't have taught me that. Once I understood the reason, I could check my own output and know it was correct instead of just assuming it was.

---

## Prompt 3: AI Code, Revisited

In Lab 4, we discussed SlopCodeBench and the idea that AI-generated code erodes and becomes verbose. You've now worked through seven missions of transformer code—some of which you may have written yourself, or prompted an AI to write.

**Reflect on the code quality of what you built.**

Did you notice any "erosion" or verbosity in the code you worked with? Where would a developer's understanding have caught a problem that a test runner might miss? What does this tell you about the relationship between understanding code and trusting it?

### My Response

To be honest, SlopCodeBench was not something I saw as explicitly with the small LLM as I did with our Campus Resource project. In our campus project, I saw the difference between code that AI produced and code that could have been better optimized. Although it still accomplished the task, the code that it produced was  verbose and more longform. Such code can be difficult for others to understand or even for future programmers to update or modify as needs change. 

However, going through the code examples that the lerabyte tutorial shared was helpful as a baseline. In other cases, though, where changes needed to be made for the experiements or to satisfy the checkpoints, I used AI to create some of the code snippets to test and print different outputs, as the missions dictated. The code it produced was sufficient and I was actually impressed in this case with what it returned. 

Although artificial intelligence can be helpful in many ways like saving time, understanding how to write code and how it works is just as important so as to catch errors since it's not infallible. 

---

## Prompt 4: The Honest Limitation

Your trained model is not ChatGPT. It can't follow instructions. It can't hold a conversation. It generates Shakespeare-ish text that drifts into nonsense.

**Why is it still valuable to build something this small and limited?**

What did you learn that you could not have learned from using Gemini's API? Be honest—if the answer is "nothing," explain why.

### My Response

I think that building something small, even if it's not ChatGPT, is incredibly valuable to learn the principles of artificial intelligence, especially as it becomes more prevalent in our lives. Gemini's API was helpful, but it abstracted the process so the building blocks were hidden. The tiny model we built helped me to see every part of the process. Seeing how tokens, embeddings, attention, and  generation all work gave me a new appreciation for AI and how most people take it for granted. Also, because I saw firsthand how my model at first created nonsense, I learned that when it did predict fluent text, it does not necessarily mean understanding. 

I knew that the Campus Resource project data was dependant on the detail and completion of our `campus_resources.json` file that Gemini would access when called. However, our final project really helped me to see how different data like Grimm's fairytales and Shakespeare, can affect the quality and product of even similar LLMs. On a grander scale, it really shows the immense data that it takes to train a GPT or Claude but also the responsibility that's needed to make sure it's factual, diverse, and comprehensive. 

---

## Final Review Checklist

Before submitting, confirm:

- [x] All four prompts addressed
- [x] Total length is 600–1,000 words
- [x] Written in complete prose (no bullet points)
- [x] References specific moments from my missions
- [x] Connects to earlier labs (especially Lab 2 and Lab 4)
- [x] Proofread for clarity and correctness
- [x] This file is committed and pushed to GitHub
- [x] No secrets or tokens appear anywhere in this file

---

## The Question Behind the Reflection

The missions proved you could build a language model. This reflection proves something harder: that you understood what you built and why it matters.

Take the time to do it well.