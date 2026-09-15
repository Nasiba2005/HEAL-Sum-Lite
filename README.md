# HEAL-Summ-Lite

A lightweight local pipeline for summarizing health-related texts using Llama 3.2 3B and performing simple automated quality checks.
## Overview

This project was developed as a technical assessment focused on local LLM-based health-text summarization and output quality checking.
The pipeline processes five public health-related articles and generates 120–180 word summaries using Llama 3.2 3B running locally through Ollama.

Each generated summary is evaluated using:
- word-count validation;
- Flesch-Kincaid Grade Level (FKGL);
- a simple numeric risk heuristic;
- a human-review rule.

The complete implementation, generated summaries, results, model-selection process, validation, failure case, and development discussion are available in `Heal-Summ-Lite.ipynb`.


## Project Structure

```text
HEAL-Summ-Lite/
├── README.md
├── Heal-Summ-Lite.ipynb
└── articles/
    ├── article_1.txt
    ├── article_2.txt
    ├── article_3.txt
    ├── article_4.txt
    └── article_5.txt
```

The `articles` folder contains the five cleaned source texts used as input. The Jupyter Notebook contains the complete summarization pipeline, quality checks, generated summaries, and final results.

## Requirements

The project was developed and tested locally using:

- Python
- Jupyter Notebook
- Ollama
- Llama 3.2 3B
- `ollama` Python package
- `textstat`
- `pandas`

## How to Run

1. Install Ollama and download the Llama 3.2 model:

```bash
ollama pull llama3.2
```

2. Install the required Python packages:

```bash
pip install ollama textstat pandas
```

3. Open `HEAL-Summ-Lite.ipynb` in Jupyter Notebook.

4. Make sure the five source `.txt` files are located inside the `articles` folder.

5. Run the notebook cells. The pipeline will generate summaries locally using Llama 3.2 and display the summaries and final quality-check table.

## Quality Checks

The pipeline includes three automatic quality checks:

- **Length check:** verifies that each summary contains 120–180 words.
- **Readability:** calculates the Flesch-Kincaid Grade Level (FKGL) using `textstat`.
- **Numeric risk heuristic:** flags a summary if it contains a numerical value that does not appear in the original article.

A summary is marked for human review if it fails the length requirement or triggers the numeric risk heuristic.

## Results

In the final run, all five generated summaries were within the required 120–180 word range and passed the numeric risk check. The complete summaries, readability scores, and evaluation table are available in `Heal-Summ-Lite.ipynb`.

## AI Tool Usage

ChatGPT was used as a learning and development support tool during this assessment. It assisted with understanding Python and NLP concepts, discussing implementation approaches, troubleshooting errors, and parts of the Python code.

ChatGPT was also used to help organize, structure, and edit the final notebook documentation and Markdown presentation.

I reviewed, ran, and tested the implementation locally. The source articles were collected and cleaned by me, and I independently researched and tested the local LLMs, compared their outputs and performance, selected the final model, and manually validated the generated summaries against the original articles.

All experiments and final results were produced locally on my computer and reviewed by me.


