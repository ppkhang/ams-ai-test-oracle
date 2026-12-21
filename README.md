# AI-Assisted Test Oracle Generation: AMS Pilot Study

Pilot study on whether an LLM can draft expected results (test oracles) from requirements for the Emerald Skyline Apartment Management System (AMS), and whether it reports ambiguous or conflicting requirements instead of guessing.

Authors: Ha Nguyen Viet Anh, Pham Phu Khang, Pham Thai Vinh, Nguyen Dang Minh Quan, Truc Nguyen (corresponding author). Software Verification and Validation course, University of Information Technology (UIT), VNU-HCM. Group 7.

## Related project

The system under study is the group's Apartment Management System (Emerald Skyline). Its source code is at https://github.com/wangming1389/emerald-skyline. This repository holds only the oracle study (paper, prompt, dataset, results and workbook), not the system itself.

## Contents

| Folder | What it holds |
|---|---|
| `paper/` | Paper draft: compiled PDF (`AMS_AI_Test_Oracle_Paper.pdf`) and LaTeX source (`main.tex`, IEEEtran class; compile with pdflatex, e.g. on Overleaf) |
| `prompt/` | Prompt P-01, used for the single batch run |
| `data/` | The 20 samples with their reference (gold) oracles: 12 clear, 6 ambiguous, 2 conflict |
| `results/` | AI output and the proposed rubric scores per sample |
| `workbook/` | Full research workbook (brief, literature matrix, dataset, rubric, logs, dependencies) |

## Method

Dataset (from the team SRS) -> reference oracle -> AI generation with fixed prompt P-01 -> rubric scoring (5 criteria, 0 to 2) -> analysis.

## Preliminary results (descriptive, not validated)

- Requirement alignment = 2 on 19 of 20 samples.
- Ambiguity flagged in 7 of 8 ambiguous or conflicting samples.
- 5 of 12 clear samples were flagged as ambiguous (over-flagging).
- AI-12 and AI-20 flagged the conflict but still chose one interpretation.

## Limitations

- One batch run, 20 samples, one system. Repeated-run stability was not measured.
- The reference oracles were drafted with Claude and reviewed by a team member; they are not two independent human oracles.
- The model under test (Claude Sonnet 5.5) is the same model that drafted the gold oracles.
- The scores in `results/` were proposed by Claude and have not been independently replicated. The overall rubric labels were not formally agreed by the group.
- Generation time and review time were not measured.
- `results/raw_run1.json` is the raw model output of the run, as recovered from the original chat. It matches the per-sample output recorded in the workbook for all 20 sample IDs and all 12 ambiguity flags. Interface, temperature and generation time were not recorded.

## Status

Draft. Independent blind scoring of four samples (AI-12, AI-13, AI-14, AI-20) is pending.
