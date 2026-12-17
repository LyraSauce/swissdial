# Machine Learning Course - Fall 2026
## Project 2: Audio-to-Phoneme Recognition for Swiss German Dialects

> **_NOTE:_** You are engaging in an audio-to-phoneme task. Your models learn to map the audio to the phonetic labels (the IPA transcriptions). The written dialect text (the orthographic transcript) is therefore not used in model training, and you do not need to apply any preprocessing or normalization steps to it. However, you should use the written text to understand the data and to answer the questions under 'Data Analysis and Reporting'. The phonetic labels, on the other hand, are your training targets, so make sure you look at them carefully before training.

> **_NOTE:_** Keep in mind that the phonetic annotation is machine generated. It is a silver standard and contains errors and inconsistencies. You do not have to search for all errors in the annotation. However, the quality of the labels affects how we can interpret your results and your learning curves: a model is measured against labels that are themselves imperfect. Take this into account when you discuss your results in the report.

## Data
- **Audio:** SwissDial, https://mtc.ethz.ch/publications/open-source/swiss-dial.html
- **Phonetic labels and test split:** SWITCHdrive: https://drive.switch.ch/index.php/s/NiG5sm549nCjMra

## Rules
- **Collaboration between groups:** you may discuss problems and ideas, but do not share code, results or text.
- **Handling the data:** the phonetic labels and the SwissDial audio must not be committed to your repository, in any form, and must not be shared with anyone outside your group. If you use platforms such as Kaggle or Google Drive, keep the data private there. Please delete the phonetic labels once your project has been graded.
- **Other rules:** all other rules and requirements are specified in your project PDF.

## Your Task

### Data Analysis
- Familiarize yourself with the data by reading and listening to some samples. Make sure you listen to the same sample in different dialects, and compare what you hear with the written text and the phonetic annotation.
- Report at least one 'spelling rule' you discover in the data: `Example: Dialects x, y, z write <letter1>, while dialects u, v, w write <letter2>`
- Report at least one 'pronunciation rule'. Study the phonetic annotation to discover them; the kick-off slides give you a hint. `Example: Sound <IPA> only occurs in dialect x`
- Reflect on your pronunciation rule: does it describe how the dialect is pronounced, or rather how it is spelled? How could you tell the difference?
- Find and report at least one error in the phonetic annotation: a sound that is transcribed with an IPA symbol that does not match what you hear in the audio. Listening to the same sentence in different dialects helps: the same symbol may stand for sounds that clearly differ between dialects. Report the dialect, the word, the transcribed symbol and what you actually hear, and check whether the error occurs only once or systematically.

### Model Training
1. **Baseline:** Evaluate the provided baseline model on the test set without any training: `facebook/wav2vec2-xlsr-53-espeak-cv-ft` (Hugging Face).
2. **Fine-tuning:** Fine-tune the baseline model on the SwissDial data. The exact fine-tuning setup is up to you.
3. **Adapting a general speech model:** Choose a wav2vec-based model from Hugging Face that has *not* already been trained for phoneme recognition, adapt it to the task as needed and fine-tune it on the SwissDial data.

Make sure to include your reasoning and intuition for your model choices and training setups in your report.

### Evaluation
- The test set is fixed and provided as a txt-file listing the sentence IDs. Each test sentence is held out in all 8 dialects. Have a look at which sentences are in the test set and which are not, and elaborate on your findings in the report.
- **Main metric: Phone Error Rate (PER):** the total edit distance (substitutions + deletions + insertions) over all test utterances, divided by the total number of reference symbols.
    - Every Unicode character of the reference transcription counts as one symbol. For example, `iː` counts as two symbols (`i` and the length mark `ː`).
    - Whitespaces (word boundaries) are ignored: remove them from both the reference and the prediction before computing the PER.
    - The IPA symbols are special symbols that may look like normal ASCII characters. Make sure you handle them correctly. For example, the length symbol `ː` is not identical to the colon `:`, and the IPA `ɡ` is not identical to the ASCII `g`.
- Report the overall PER and the PER per dialect.
- Compare the results of 1.–3. from above. For a fair comparison, give the models in 2. and 3. a similar amount of training (e.g. number of epochs or GPU hours).

### Training Time
- Plan your runs early: training with audio takes a while.
- If you need free compute options:
    - Kaggle Notebooks
    - Google Colab

## Contact
- Melvin Steiger: stgv@zhaw.ch; git: PaprikaSteiger