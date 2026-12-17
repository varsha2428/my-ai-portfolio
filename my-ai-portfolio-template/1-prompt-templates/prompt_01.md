# Prompt 01: prompt_structure

**Task:** what I wanted the AI to do

## Weak prompt (before)
```
Explain photosynthesis
```

## Improved prompt (after)
```
ROLE: You are a Biology  teacher. 
TASK: Explain Photosynthesis . 
CONTEXT: The student is struggling in biology. 
INSTRUCTIONS : Explain in 5 bullet points , under 100 words , With one real - life example .  
AUDIENCE: Class 8 Student
```

## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | before | 5 | 4 | 3 | 5 |
| ChatGPT | after | 5 | 5 | 4  | 5  |
| Gemini | before | 5 | 3 | 3 | 5 |
| Gemini | after | 5 | 3 | 3 | 5 |
| Claude | before | 5 | 3 | 4 | 5 |
| Claude | after | 5 | 5 | 5 | 5 |
| Copilot | before | 5 | 3 | 5 | 5 |
| Copilot | after | 5 | 5 | 5 | 5 |
Gemini scores are provisional because the same response was supplied for both versions.
## Failure observed
The weak prompt generated lengthy explanations with unnecessary technical details. It did not specify the target audience, word limit or expected format. Some AI tools produced paragraphs instead of simple bullet points.
## Change made
Added role, task, context, instructions and audience to the prompt. Specified exactly five bullet points, under 100 words, simple English and one real-life example.
## Result after change
Improved

ChatGPT: Improved from 17/20 to 19/20.

Gemini: No change in the provisional comparison (16/20).

Claude: Improved from 17/20 to 20/20.

Copilot: Improved from 18/20 to 20/20.

## Honest conclusion
The improved prompt produced more structured and audience-appropriate responses. Claude and Copilot followed all the requested instructions effectively. ChatGPT also improved its format and tone. Gemini's result requires further verification. Overall, structured prompts helped improve response quality and consistency.
