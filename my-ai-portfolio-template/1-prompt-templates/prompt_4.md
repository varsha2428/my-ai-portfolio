# Prompt 04: Output Format in Prompt Engineering

## Task

Understand how specifying an output format improves the structure and organization of AI-generated responses.

## 1. Weak Prompt (Before)

```text
Explain the advantages of Artificial Intelligence.
```

## 2. Improved Prompt (After)

```text
Explain the advantages of Artificial Intelligence.

INSTRUCTIONS:
- Provide exactly 5 bullet points.
- Keep the response under 100 words.
- Use simple English.
- Make each point clear and informative.
```

## 3. Testing Procedure

Test both prompts using ChatGPT, Gemini, Claude and Copilot. Use the same prompts in all four tools and compare their responses.

## 4. Scores (1 to 5)

| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | Before | 5 | 3 | 4 | 5 |
| ChatGPT | After | 5 | 5 | 5 | 5 |
| Gemini | Before | 5 | 4 | 5 | 5 |
| Gemini | After | 5 | 5 | 5 | 5 |
| Claude | Before | 5 | 4 | 5 | 5 |
| Claude | After | 5 | 4 | 5 | 5 |
| Copilot | Before | 5 | 3 | 5 | 5 |
| Copilot | After | 5 | 4 | 5 | 5 |

## 5. Failure Observed

The weak prompt did not specify the expected output structure, word limit or number of points. Different AI tools generated paragraphs, lengthy explanations and different numbers of points. Some responses included unnecessary details and additional explanations.

## 6. Change Made

Added specific output format instructions, including exactly five bullet points, a word limit of under 100 words and simple English. These instructions helped define the expected response structure clearly.

## 7. Result After Change

The improved prompt generated more organized and concise responses. ChatGPT and Gemini followed the five-bullet format effectively. Claude and Copilot provided five relevant points, but their pasted responses did not visibly use bullet markers. Overall, the average score improved from 4.56 to 4.88.

## 8. Honest Conclusion

The experiment demonstrated that specifying an output format improves the structure and consistency of AI-generated responses. Clear formatting instructions help reduce unnecessary explanations and make the information easier to understand. ChatGPT and Gemini achieved the highest scores in this experiment.
