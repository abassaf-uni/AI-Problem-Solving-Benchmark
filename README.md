# AI Problem-Solving Benchmark Dataset

## Overview

This repository contains the dataset collected for a research study evaluating the problem-solving performance of Generative AI models on programming problems.

The benchmark comprises 120 programming problems across 20 algorithmic categories and three difficulty levels: Easy, Medium, and Hard.

The study evaluates six AI configurations involving ChatGPT, Claude, and Gemini, covering both free and paid access tiers.

## Dataset Authors

Abdelbaset J. Assaf, Esra Alzaghoul, Majd Aridi, Salma Khalifeh, Zaina Azaizeh, and Hadeel Abdellatif.

## Dataset Structure

The dataset is provided in Excel format and consists of two worksheets:

### 1. Results

Contains the evaluation results for all AI model configurations.

| Variable | Description |
|---|---|
| Problem_ID | Unique identifier of the programming problem |
| Problem_Name | Name of the programming problem |
| Category | Algorithmic category |
| Difficulty | Problem difficulty level |
| Ai_Model | AI model used |
| Verdict | Execution verdict returned by the evaluation platform |
| Correct | Whether the submitted solution was accepted |
| Error_Type | Type of error, where applicable |
| Execution_Time_ms | Execution time in milliseconds |
| Memory_MB | Memory consumption in megabytes |
| Access_Tier | Free or paid access |
| Model_Version | Version of the AI model |

### 2. AI Models

Provides the model names, model versions, and access tiers used in the study.

## Evaluation Scope

- 120 programming problems
- 20 algorithmic categories
- 3 difficulty levels: Easy, Medium, and Hard
- 3 AI providers: ChatGPT, Claude, and Gemini
- 2 access tiers: Free and Paid
- 720 total evaluations

## Dataset File

`AI_Problem_Solving_Benchmark_Data.xlsx`

## Usage

The dataset is made available for research, replication, and further analysis of AI-generated programming solutions.

Researchers and other users who use, reproduce, analyse, or build upon this dataset are requested to cite the original dataset.

## Citation

**Dataset DOI:** https://doi.org/10.5281/zenodo.24655070

**Suggested citation:**

Assaf, A. J., Alzaghoul, E., Aridi, M., Khalifeh, S., Azaizeh, Z., & Abdellatif, H. *AI Problem-Solving Benchmark Dataset*. Zenodo. https://doi.org/10.5281/zenodo.24655070

Users are also encouraged to cite the associated research publication when available.
