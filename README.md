# DiCo-NLI_NLP_proj

Team Stack Overscoobers, Introduction to NLP, University of Bonn, WS 2026/27.
Our system for SemEval 2027 Task 2 (DiCo-NLI), Track 1 (English).

## What is where

| Place | Content |
|---|---|
| `official/` | Unchanged copy of the official English data, scorer and starter kit |
| Google Drive `DiCo-NLI_NLP_proj/notebooks` | Colab notebooks (start with `00_start_here.ipynb`) |
| Google Drive `DiCo-NLI_NLP_proj/results` | Scores and predictions |
| Google Drive `DiCo-NLI_NLP_proj/models` | Trained models (too big for Git) |

## The official files

Source: https://github.com/ilopezgazpio/SemEval-2027-Task-2-DiCo-NLI
Commit: `81065cc55104867d18d40e235b7ec05ec8afa816` (31 December 2026)
Licence: GPL-3.0, see `official/LICENSE`

Only Track 1 was copied: train (3,042 instances) and dev (660 instances).
Do not edit anything in `official/`. Put our own code next to it.

- `*_participant_labeled.csv`: use for training and development
- `*_reference.csv`: use only with the official scorer
- `*_submission_template.csv`: the required prediction format

`pair_id` may be used to build folds and to compute the metrics, but never as
input to a system. PhrasIS, the source of this data, must not be used.
