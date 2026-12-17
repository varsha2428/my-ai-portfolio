# Prompt 05: Role-Based vs Instruction-Based Prompting

## Task
Compare how AI tools respond to an instruction-based prompt and a role-based prompt.

## 1. Instruction-Based Prompt

```text
Explain cloud computing for first-year IT students.

Instructions:
- Explain in exactly 5 bullet points.
- Keep the response under 100 words.
- Include one real-life example.
- Use simple English.
```

## 2. Role-Based Prompt

```text
ROLE: You are an experienced Cloud Computing instructor.

TASK: Explain cloud computing for first-year IT students.

INSTRUCTIONS:
- Explain in exactly 5 bullet points.
- Keep the response under 100 words.
- Include one real-life example.
- Use simple English.
```

## 3. Testing Procedure

Test both prompts using:
- ChatGPT
- Gemini
- Claude
- Copilot

Use the same prompts and requirements in all four tools.

## 4. Scores (1 to 5)

| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | Instruction-based |5 |5 |5 |5 |
| ChatGPT | Role-based | 5|5 |5 |5 |
| Gemini | Instruction-based | 5|5 |5 |5 |
| Gemini | Role-based |5 | 2|5 |5 |
| Claude | Instruction-based |5 |5 |5 |5 |
| Claude | Role-based |5 |5 |5 |5 |
| Copilot | Instruction-based |5 |3 |5 |5 |
| Copilot | Role-based |5 | 5|5 |5 |

## 5. Failure Observed

Some AI tools added extra explanations, repeated bullet points and unnecessary comments instead of providing only the requested five-point answer. Gemini and Copilot showed formatting inconsistencies in some responses. This affected the consistency of the output format.

## 6. Change Made

Added a specific professional role, "Experienced Cloud Computing Instructor", to the original instruction-based prompt while keeping the task, audience, word limit, output format and other instructions the 
same.This helped compare role-based and instruction-based prompting fairly.

## 7. Result After Change
Both role-based and instruction-based prompts generated relevant and understandable explanations of cloud computing. ChatGPT and Claude performed consistently in both approaches. However, some Gemini and Copilot responses included additional content or formatting issues. Adding a role did not consistently improve the output format or overall quality.

## 8. Honest Conclusion

Role-based prompting gives the AI additional context about the role it should adopt, whereas instruction-based prompting directly explains what the AI should do. Both approaches produced useful results in this experiment. The comparison showed that assigning a role does not always guarantee better responses. Clear instructions, output requirements and audience details remain important for achieving consistent results.

