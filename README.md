# Seq2Seq LLM Implementation and Experiments

This repository contains implementations of various Sequence-to-Sequence (Seq2Seq) tasks using Large Language Models (LLMs). The experiments focus on text summarization and automated code generation using the Hugging Face Transformers library.

## Project Structure

The primary code is contained within the notebook `Seq2Seq_LLM.ipynb`. It covers the following experiments:

### Experiment 1: Language Translation

This experiment implements neural machine translation using the Helsinki-NLP Opus-MT models.

* **Model**: Helsinki-NLP/opus-mt-en-es (English to Spanish)
* **Methodology**: The system uses a pre-trained Transformer-based encoder-decoder architecture to translate English text into Hindi. It features an interactive loop for real-time translation testing.

### Experiment 2: Text Summarization

This experiment implements abstractive summarization using the BART model.

* **Model**: facebook/bart-large-cnn
* **Dataset**: CNN/DailyMail
* **Methodology**: The model is fine-tuned on news articles to generate concise highlights. It includes logic for text truncation and length constraints (30 to 130 tokens) to ensure summary quality.

### Experiment 9: Natural Language to Code Generation

This experiment demonstrates the generation of Python source code from natural language descriptions.

* **Model**: Salesforce/codegen-350M-mono
* **Methodology**: The system uses a decoder-only architecture to predict code sequences based on a provided function name and docstring description.

## Requirements

The following dependencies are required to run the experiments:

* transformers
* datasets
* torch
* accelerate

Installation command:

```bash
pip install transformers datasets torch accelerate

```

## Usage Instructions

### Running the Translator

1. Initialize the translation pipeline with the English-to-Hindi model.
2. Input the English text when prompted.
3. The model will output the corresponding Hindi translation.

### Running the Summarizer

1. Initialize the summarization pipeline.
2. Input the target text when prompted.
3. The model will output an abstractive summary.

### Running the Code Generator

1. Initialize the text-generation pipeline with the CodeGen model.
2. Provide a description of the desired function (e.g., "Prime number generator").
3. The model will generate the corresponding Python function definition and logic.

## Technical Notes

* **Inference**: The notebook includes an interactive loop for real-time testing of all implemented models.
* **Fine-tuning**: For demonstration purposes, training is performed on a subset of the CNN/DailyMail dataset to fit within standard hardware constraints.
* **Memory Management**: The models utilize the accelerate library to optimize memory usage during large-scale model loading.
