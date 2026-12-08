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
1. Which layer changed your results the most?

Layer 1 had the biggest impact on the results. Before and after, out of 24 questions, the bare loop got 16 correct / 4 wrong / 4 no answer. Layer 1 got 18/6/0. The number of correct answers increased from 16 to 18, and no answers decreased to 0. However, wrong answers also increased from 4 to 6. It changed what the agent can do. In the bare loop, all four alias questions q21-q24 stopped at the first tool error. With Layer 1, the error was sent back to the model. The model called list_regions and tried again. q23 and q24 became correct, but q21 and q22 became incorrect.

Layer 2 made no difference: it had the same result as Layer 1, 18/6/0. Layer 3 only changed the results from 18/6/0 to 18/4/2. The number of correct answers remained 18, but two wrong answers, q18 and q22, became no answers.

## 2. One failure the full harness did not fix

I chose q21, "What was the unemployment rate in Nur-Sultan in 2022?" Layer 3 gave the answer 3.9%, which was incorrect. In the trace, step 1 was get_series with Nur-Sultan. The tool returned Unknown region. In step 2, the model called list_regions. The mistake happened in step 3. The model used Almaty city instead of Astana and then returned 3.9%.

The harness did not detect this issue. The number 3.9 was actually in the tool output, so the grounding check showed OK. However, a number from a tool is not always the correct number for the question.

I would add another check: the region in the last tool call must match the place mentioned in the question. For example, an additional model call could ask: "Is Almaty city the same place as Nur-Sultan?" The disadvantage is that it would require more model calls and tokens. I did not measure the exact cost. It could also create a new type of failure because the same small model might agree with an incorrect region.

## 3. Workflow or agent for the monthly ranking?

I would choose the fixed workflow. The monthly question always follows the same structure: one indicator, one year, highest and lowest. In Part 1, for the 15 fixed-shape questions, the workflow got 13 correct, 0 wrong and 2 no answers. It required 15 model calls, 3852 tokens and 17 seconds.

The bare agent got 9 correct, 2 wrong and 4 no answers. It required 26 model calls, 19835 tokens and 56 seconds. Therefore, the workflow performed better in every measurement.

The workflow failed only on q21 and q22, which were alias questions. A ranking question does not include a region name, so this issue does not occur. The agent made mistakes on q9 and q11, both lowest questions, while the workflow answered them correctly.

This is only 15 questions, so the evidence is limited. I would choose the agent for a question where the steps are not clear in advance, for example, calculating a percentage change or working with a region that has an unusual name.
 
---

I wrote this file myself, without using any AI tools.
