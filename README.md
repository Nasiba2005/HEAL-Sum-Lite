# HEAL-Summ-lite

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
HEAL-Summ-lite/
├── README.md
├── HEAL-Summ-lite.ipynb
└── articles/
    ├── article_1.txt
    ├── article_2.txt
    ├── article_3.txt
    ├── article_4.txt
    └── article_5.txt
```

The `articles` folder contains the five cleaned source texts used as input. The Jupyter Notebook contains the complete summarization pipeline, quality checks, generated summaries, and final results.
