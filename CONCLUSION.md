## 1. Which layer changed your results the most?

Answer: We can notice that after using layer 1, correct answers increased from 16 to 18, and after layer 1, in layers 2 and 3, there was no difference in correct answers. After using layer 1, wrong answers increased from 4 to 6, and no answers decreased from 4 to 0. This allowed the agent to recover from mistakes and make additional attempts.

Output from Colab -> 
bare           correct 16/24  wrong  4  no answer  4  95% [0.47, 0.82]  model calls  51  tokens  39536  seconds   98.3
layer 1        correct 18/24  wrong  6  no answer  0  95% [0.55, 0.88]  model calls  62  tokens  48708  seconds  106.5
layer 2        correct 18/24  wrong  6  no answer  0  95% [0.55, 0.88]  model calls  62  tokens  48708  seconds  102.3
layer 3        correct 18/24  wrong  4  no answer  2  95% [0.55, 0.88]  model calls  74  tokens  60116  seconds  112.5

the first thing that went wrong in each run, counted:
bare           {'no_answer_line': 7, 'bad_args': 4}
layer 1        {'no_answer_line': 7, 'bad_args': 4}
layer 2        {'no_answer_line': 7, 'bad_args': 4}
layer 3        {'no_answer_line': 7, 'ungrounded': 1, 'bad_args': 4}

## 2. One failure the full harness did not fix

Answer: q18. The calculation was incorrect. The model calculated: tool   calculate({"expression": "(16.1 - 10.6)/100"}) -> ok: {"result":0.055}
model: ANSWER: 0.55 percentage points. After that, we can see: harness: Your answer is not supported by the tool results: the number 0.55 is not in any tool output. Use tool results; if the value comes from arithmetic, calculate it with the calculate tool. If the data does 
So I would add a layer that verifies the final answer using the calculator's result.

## 3. Workflow or agent for the monthly ranking?

Answer: I would select the fixed workflow because it is simply better in every aspect: accuracy, token usage, and model calls. However, I would choose the agent for tasks where we need several steps, calculations, or something similar.

Output from Colab->
the 15 fixed-shape questions:
workflow       correct 13/15  wrong  0  no answer  2  95% [0.62, 0.96]  model calls  15  tokens   3852  seconds   17.7
agent (bare)   correct  9/15  wrong  2  no answer  4  95% [0.36, 0.80]  model calls  26  tokens  19835  seconds   53.8
