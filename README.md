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

`data/` files are not in git. Clear notebook outputs before committing.

## Kaggle Setup

All experiments requiring SwissDial data or GPU acceleration must be run on Kaggle.

- Keep all datasets and notebooks **Private**.
- Never upload SwissDial audio or phonetic labels to GitHub.
- Add the private data and code datasets as notebook inputs.
- Enable Internet access and select a GPU when required.
- Configure dataset paths before execution.
- Run the provided tests before starting full experiments.
- Download important outputs, as Kaggle sessions do not preserve files after ending.
- Use committed notebook execution for longer experiments.

See the accompanying Kaggle guide for detailed setup instructions and troubleshooting.

## Part 0: Kaggle Account (one-time setup)

1. Create an account at [kaggle.com](https://www.kaggle.com/).
2. Go to **Profile picture → Settings → Phone Verification**. Verification is required for GPU and Internet access in notebooks.
3. Check your available GPU quota in Settings (approximately 30 hours per week).
4. Obtain SwissDial **version 1.0** from ETH using the request form on the SwissDial website. This version matches the provided labels.
5. Download the labels and test split files from the SWITCHdrive link provided in the project brief (password shared during kick-off):
   - `filtered_ch_de_transcribed_phonetic_v1.json`
   - `test_ids_fixed.txt`
   - `test_split_meta_fixed.json`
6. Create a private Kaggle dataset:
   - Go to **Datasets → + New Dataset**.
   - Upload the `data` folder (containing `ag/`, `be/`, etc.) and the three files above.
   - Set the title to `swissdial-private`.
   - Set visibility to **Private** and click **Create**.

## Part 2: Code on Kaggle (whenever code changes)

1. On GitHub, select **Code → Download ZIP** to download the repository.
2. In Kaggle, go to **Datasets → + New Dataset**.
3. Upload the repository ZIP and set visibility to **Private**.
4. For subsequent code updates, open the dataset page, select **+ New Version**, remove the previous files, and upload the updated ZIP.
