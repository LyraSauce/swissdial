# Project 2: Audio-to-Phoneme Recognition for Swiss German Dialects

## Installation

Install the required dependencies before running the project:

```bash
pip install -r requirements.txt

## Overview

This project explores automatic phoneme recognition in Swiss German dialects using wav2vec-based models. Using the SwissDial dataset, we compare a pre-trained baseline, a fine-tuned baseline, and an adapted general speech model.

Models are evaluated using Phone Error Rate (PER), both overall and across individual dialects. We also analyse dialect-specific spelling and pronunciation patterns and inconsistencies in the phonetic annotations.

## Models

| Model | Starting point | Output layer |
|---|---|---|
| Pre-trained baseline | `facebook/wav2vec2-xlsr-53-espeak-cv-ft` | original, no training |
| Fine-tuned baseline | same model | one row per symbol, known symbols copied |
| Adapted general model | `facebook/wav2vec2-large-xlsr-53` | one row per symbol, random start |

## Data

- **SwissDial**: the same sentences in 8 dialects (`ag`, `be`, `bs`, `gr`, `lu`, `sg`, `vs`, `zh`), 20,231 utterances with audio, 16 kHz mono.
- **Labels**: machine-generated phonetic transcriptions. Vocabulary: 39 symbols plus the CTC blank.
- **Fixed test set**: 230 sentences x 8 dialects = 1,840 utterances. Validation is 5% of the training sentences. The test set is never used for training or tuning.
- **One speaker per dialect**, so dialect and speaker effects cannot be separated.

## Metric

PER = (substitutions + deletions + insertions) / number of reference symbols, summed over all utterances. One Unicode character is one symbol, whitespace is removed, no other normalisation.


## Notebooks

- `baseline.ipynb`: zero-shot evaluation and error analysis
- `hp_search_baseline.ipynb`: hyperparameter search
- `fine_tune_baseline.ipynb`: fine-tuning of the baseline
- `fine_tune_xlsr.ipynb`: fine-tuning of the general model

`data/` and `outputs_private/` are not in git. Clear notebook outputs before committing.
