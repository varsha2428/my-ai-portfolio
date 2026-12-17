# Prompt 03: Zero shot vs Few Shot 

**Task:** Classification - Query , complaint or feedback
## Zero shot ( before )
```
Classify as complaint , query or a feedback
"My order has not arrived"
```
**output** complaint
## Few shot (after)
```
Classify as complaint , query or feedback.
"Where is my invoice?" -> query
"Great service , thanks !" -> feedback
"Item arrived broken" - > complaint

user-message-to-classify : "My order has not arrived
```
**output** complaint
Copilot Scores (1 to 5)
Version	Relevance	Format	Tone	Accuracy
|Zero-shot|5 |5 |	5|	5|
|---------|------------|
|Few-shot|5 |5 |5 |	5 |
## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | zero | 5 | 5 | 5 | 5 |
| ChatGPT | after | 5 | 5 | 5  |  5 |
| Gemini | zero |  5| 5 |  5| 5  |
| Gemini | Few |  5 | 5 | 5 | 5 |
| Claude | zero | 5 | 5 | 5 | 5 |
| Claude | after | 5 | 5 | 5 | 5 |
| Copilot | zero | 5 | 5 | 5 | 5 |
| Copilot | after | 5 | 5 | 5 | 5 |

## Failure observed
Zero-shot prompting does not provide labelled examples, so the AI must interpret the classification categories independently. This may create inconsistency when customer messages are ambiguous.
## Change made
Introduced few-shot prompting by providing three labelled examples of queries, complaints, and feedback to guide the AI's classification
## Result after change
No change in final classification
All four AI tools produced the correct classification, Complaint, in both zero-shot and few-shot approaches.
## Honest conclusion
Zero-shot prompting successfully classified this straightforward customer message without examples. Few-shot prompting provided additional context through labelled examples but did not change the output. Therefore, this experiment shows that both techniques can perform equally well on simple classification tasks.
