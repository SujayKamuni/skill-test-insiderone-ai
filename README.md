# AI and ML: how often are these skill tags right?

Work sample: checking how accurate a model's skill tags are on 50 made-up job descriptions.

## Contents
- `Skill assessment.docx` / `Skill assessment.pdf`: one-page write-up (the check, the numbers, three failure patterns, one fix)
- `labels.csv`: per job description, the tags judged right, wrong and missing (required and preferred)
- `job-descriptions-tagged.csv`: the 50 job descriptions with the model's tags (provided dataset)
- `skill-list.csv`: the approved skill list (provided)

## Headline numbers
- 170 of 200 model tags right (85.0%); 30 wrong
- 57 of 227 skills the ads asked for were missed (25.1%): 27 of 177 required (15.3%), 30 of 50 nice-to-have (60.0%)
