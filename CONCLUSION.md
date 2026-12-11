## 
# Lab 05 — Conclusion

<!--
Read this before you write.

This file is graded by your instructor, by hand, and it is worth 6 of the 15 points.

- Type it yourself. Do not use a chatbot, an AI assistant, an AI autocomplete or a "rewrite my
  text" tool for any part of it, not even for grammar. English that is plain and a little
  clumsy but yours is better than polished text that is not.
- Use your own numbers. Every number you quote must be one your own notebook printed. Copy
  the number exactly as it appeared. A number your notebook did not print is marked as wrong.
- Answer in your own words, about 80-200 words per question. A short answer that uses your
  numbers beats a long answer that could have been written by anyone.
- Delete these comment lines if you like. Keep the three headings and the last line.
-->
## 1. Which layer changed your results the most?

Give the numbers before -> after for that layer (correct / wrong / no answer, out of 20) and say
whether it changed what the agent *can do* or only what it *admits*. If no layer changed the
number of correct answers, say so and explain what the layers did change instead.

Layer 1 had the biggest effect on the results. Out of 24 questions, the bare loop gave 16 correct / 4 wrong / 4 no answer, and layer 1 gave 18 / 6 / 0. Correct answers rose from 16 to 18 and "no answer" dropped to 0, but wrong answers also grew from 4 to 6. This layer changed what the agent can do. In the bare loop, all four alias questions (q21-q24) ended at the first tool error. With layer 1, the error is passed back to the model, so the model called list_regions and tried again. As a result q23 and q24 turned correct, while q21 and q22 turned wrong.
Layer 2 had no effect: 18 / 6 / 0, exactly like layer 1. Layer 3 only moved 18 / 6 / 0 to 18 / 4 / 2. The number of correct answers stayed at 18, and two wrong answers, q18 and q22, became "no answer".

## 2. One failure the full harness did not fix

Pick one question that the full harness (layer 3) still gets wrong or refuses. Give its id
(q01 ... q20). Open its trace in the notebook: at which step did it go wrong, and what did
the model do instead? Name one thing you would add to the harness, and what it would cost
(extra model calls, tokens, time, or a new way to fail).

I picked q21, "What was the unemployment rate in Nur-Sultan in 2022?". Layer 3 replied 3.9%, which is incorrect. In the trace, step 1 was get_series with Nur-Sultan, and the tool returned Unknown region. In step 2 the model called list_regions. The mistake happened in step 3: the model picked Almaty city instead of Astana and then answered 3.9%. The harness did not catch it. Because 3.9 really appears in a tool output, the grounding check passed it. But a number that comes from a tool is not always the correct number. I would add one extra check: the region in the final tool call must match the place in the question. For example, one extra model call asking "Is Almaty city the same place as Nur-Sultan?". The price is more model calls and more tokens; I did not measure how many. It also brings a new way to fail, because the checker is the same small model and it may agree with a wrong region.

## 3. Workflow or agent for the monthly ranking?

Dala Insight wants to publish, every month, "which region is highest and which is lowest on one
indicator in one year". Would you ship the fixed workflow or the agent? Use the accuracy, the
number of model calls, the tokens and the time you measured in Part 1. Then say in one sentence
what kind of question would make you choose the other one.

I would ship the fixed workflow. The monthly question always has the same form: one indicator, one year, highest and lowest. In Part 1, on the 15 fixed-shape questions, the workflow got 13 correct, 0 wrong and 2 no answer, using 15 model calls, 3852 tokens and 17 seconds. The bare agent got 9 correct, 2 wrong and 4 no answer, using 26 model calls, 19835 tokens and 56 seconds. So the workflow won on every measure I took. Its only failures were q21 and q22, the alias questions. A ranking question contains no region name, so that problem cannot occur. The agent got q9 and q11 wrong, both "lowest" questions, and the workflow answered them correctly. With only 15 questions the evidence is limited. I would pick the agent for a question whose steps are not known in advance, such as a percent change or a region with an unusual name.



I wrote this file myself and used Claude to rephrase some of my sentences.
