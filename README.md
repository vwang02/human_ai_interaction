
# AI Use Across the Day

**COMPSS 211A | University of California, Berkeley**

**Team:** Iris Lang, Yunchuan Wang, Mengyuan Dong, and Ning Ding

**Final Project Website:** [AI Use Across the Day](https://vwang02.github.io/human_ai_interaction/)

## 1. Project Overview

### Research Question

How do the primary purposes of English-language ChatGPT prompts vary by local time among WildChat conversations recorded in California?

### Motivation

People use generative AI for different purposes, including studying, working, and managing everyday life. These activities are often organized around school schedules, working hours, and leisure time.

Our project examines how AI interactions fit into people's daily routines by comparing the frequency and purposes of prompts across four time periods.

### Main Findings

- Among the 1,091 eligible prompts, evening had the largest share (29.5%), closely followed by morning (28.7%).
- Among the 341 Gemini-labeled prompts, Study was the most common assigned purpose (61.3%).
- Study was the most common assigned purpose across all four time periods, reaching its highest share in the afternoon (71.7%).
- Life-related prompts reached their highest share in the evening (31.1%).

These findings describe the retained WildChat records and the first labeled batch rather than all ChatGPT users in California.

## 2. Repository Structure

| File or Directory | Description |
|---|---|
| `README.md` | Project overview, methods, findings, and reproducibility instructions |
| `import.ipynb` | Data loading, filtering, timestamp processing, and exploratory analysis |
| `gemini_labeling.ipynb` | Gemini-based prompt purpose classification |
| `data/` | Data preparation and classification files, subject to access restrictions |
| `notebooks/` | Supporting notebooks and analysis |
| `scripts/` | Directory for supporting Python scripts |
| `docs/index.md` | Final project website content |
| `docs/assets/` | Public-facing figures used on the website |
| `pyproject.toml` | Python environment and dependency requirements |
| `uv.lock` | Pinned dependency versions |
| `.python-version` | Project Python version |
| `.gitignore` | Git exclusion rules |

### Website Figures

The final website uses three figures:

- `docs/assets/time_distribution.png`: Distribution of 1,091 eligible prompts across four time periods.
- `docs/assets/topic_distribution.png`: Distribution of assigned purposes among 341 labeled prompts.
- `docs/assets/topics_by_time.png`: Question type counts across four time periods.

## 3. Environment Setup

### Requirements

- Git
- Python, using the version specified in `.python-version`
- uv
- VS Code with Python and Jupyter extensions, or another compatible notebook environment

### Clone the Repository

```bash
git clone https://github.com/vwang02/human_ai_interaction.git
cd human_ai_interaction
```

### Install Dependencies

From the repository root, run:

```bash
uv sync --frozen
```

The environment is defined by `pyproject.toml` and `uv.lock`, which provide pinned dependency versions for reproducibility.

Open the repository folder in VS Code and select the Python interpreter and notebook kernel from the `.venv` environment.

## 4. Data Source and Access

We use the [WildChat-1M dataset](https://huggingface.co/datasets/allenai/WildChat-1M), a publicly available research dataset of real-world ChatGPT conversations collected through a third-party service.

### Data Characteristics

| Characteristic | Description |
|---|---|
| Dataset | WildChat-1M |
| Initial sample | First 100,000 training records |
| Eligible sample | 1,091 first user prompts |
| Purpose-labeled sample | 341 first user prompts |
| Geographic scope | Recorded in California, United States |
| Language | English |
| Eligible sample coverage | April 8 – May 16, 2023 |
| Labeled sample coverage | April 8 – April 25, 2023 |
| Unit of analysis | One eligible first user prompt per unique conversation |

### Data Preparation

The preparation process includes:

1. Stream the first 100,000 training records from WildChat-1M.
2. Identify the first user message in each conversation.
3. Require both conversation-level and first-user-message location metadata to indicate California, United States.
4. Retain English-language first user messages.
5. Remove empty prompts.
6. Remove duplicate conversation hashes.
7. Use the first assistant response completion timestamp as a proxy for the user request time.
8. Convert timestamps to Pacific Time using `America/Los_Angeles`.
9. Assign each prompt to one of four time periods.

The resulting dataset contains 1,091 eligible first user prompts.

### Time Periods

| Time Period | Pacific Time |
|---|---|
| Night | 00:00–05:59 |
| Morning | 06:00–11:59 |
| Afternoon | 12:00–17:59 |
| Evening | 18:00–23:59 |

## 5. Analysis Methods

### Time-of-Day Analysis

We use descriptive frequency analysis to calculate the number and percentage of eligible prompts across the four time periods.

This part of the analysis uses all 1,091 eligible prompts.

### Purpose Classification

We used `gemini-3.5-flash-lite` to assign one primary purpose to each prompt in the first classification batch.

| Category | Definition |
|---|---|
| Study | Learning, education, or academic work |
| Life | Daily life, personal activities, or leisure |
| Work | Professional or business-related tasks |
| Unclear | Insufficient information or no clear primary purpose |

The categories describe the likely purpose of each request rather than its specific subject matter.

### Classification Sample

The 1,091 eligible prompts were divided into four batches:

| Batch | Input File | Number of Prompts | Used in Purpose Analysis |
|---|---|---:|---|
| 1 | `data/final_data_1of4.csv` | 341 | Yes |
| 2 | `data/final_data_2of4.csv` | 250 | No |
| 3 | `data/final_data_3of4.csv` | 250 | No |
| 4 | `data/final_data_4of4.csv` | 250 | No |

Due to Gemini API runtime and rate limitations, the final purpose analysis uses the first batch of 341 labeled prompts.

The first batch follows the original retained dataset order and was not randomly selected.

### Comparison Strategy

Because the number of labeled prompts differs across time periods, we compare both raw counts and within-period percentages.

Within-period percentage is calculated as:

**Purpose Share = Category Count Within Period / Total Labeled Prompts Within Period × 100**

This allows us to compare purpose distributions across periods with different sample sizes.

## 6. Reproducibility and Run Order

There are two ways to examine the project results:

- Reconstruct the eligible dataset and use the archived classification results, where authorized.
- Verify the published results using the aggregate counts in this README without accessing individual prompt text.

### Step 1: Reconstruct the Eligible Dataset

Open `import.ipynb` from the repository root.

Select the `.venv` notebook kernel and run the data loading and preparation cells in order.

The notebook obtains the original WildChat-1M training records, applies the geographic and language filters, removes duplicate conversations, and processes timestamps.

The expected prepared dataset is:

```text
california_english_prompts_1091.csv
```

The expected number of eligible first user prompts is 1,091.

Authorized readers may alternatively use the archived prepared dataset.

Exact reconstruction depends on access to the same upstream dataset revision and record order.

### Step 2: Prepare Classification Inputs

The prepared dataset was divided into the following four input files:

```text
data/final_data_1of4.csv
data/final_data_2of4.csv
data/final_data_3of4.csv
data/final_data_4of4.csv
```

The files contain 341, 250, 250, and 250 prompts, respectively.

To reconstruct the batches from the prepared dataset, preserve the original row order and split the records using the following row ranges:

| Batch | Python Row Slice |
|---|---|
| 1 | `[0:341]` |
| 2 | `[341:591]` |
| 3 | `[591:841]` |
| 4 | `[841:1091]` |

Compare reconstructed batches against the archived files using conversation hashes before using them for classification.

The four input batches contain 1,091 records in total, with no duplicate conversation hashes according to the project data audit.

### Step 3: Reuse Existing Gemini Classification Results

For reproducing the reported purpose analysis, use the archived first-batch classification file:

```text
data/gemini label/final_data_1of4_labeled.csv
```

Access to this file is subject to applicable data-use and privacy requirements.

The archived file contains 341 labeled prompts and is the basis of the purpose analysis reported on the website.

Two identical copies of the first labeled batch were identified during the data audit. Only one copy should be used in the analysis.

Reusing the archived labels avoids unnecessary API calls and preserves the classification results used in the final project.

A Gemini API key is not required to calculate descriptive statistics from existing classification results.

### Step 4: Optional Gemini Classification

The classification procedure is documented in `gemini_labeling.ipynb`.

If authorized to rerun the classification:

1. Open the notebook using the project Python environment.
2. Ensure that the notebook can access `import.ipynb` and the `data/` directory from the repository root.
3. Set `GEMINI_API_KEY` in the local environment or a private `.env` file.
4. Use the classification instructions and `gemini-3.5-flash-lite` model documented in the notebook.
5. Run the classification cells for the first batch.
6. Save the labeled results in a local, authorized location.

Do not expose API credentials or upload sensitive prompt text to an external service without appropriate permission.

Newly generated labels may differ from the archived results because LLM outputs are not necessarily deterministic.

Reclassification of batches 2–4 is not required to reproduce the reported final results.

### Step 5: Validate the Analysis Data

Check that:

- The eligible dataset contains 1,091 records.
- Conversation hashes are unique.
- The four input batches contain 1,091 records in total.
- The first labeled batch contains 341 records.
- Labeled records match the corresponding source prompts.
- Time-period assignments match the prepared dataset.
- All labels belong to Study, Life, Work, or Unclear.
- Duplicate copies of classification outputs are not counted twice.

### Step 6: Calculate the Final Results

Use the eligible dataset to calculate:

- Prompt counts by time period.
- Each time period's share of all eligible prompts.

Use the first labeled batch to calculate:

- Overall purpose counts and percentages.
- Purpose counts within each time period.
- Purpose percentages within each time period.

The expected aggregate counts are:

| Time Period | Eligible | Study | Life | Work | Unclear | Labeled Total |
|---|---:|---:|---:|---:|---:|---:|
| Night | 175 | 34 | 15 | 9 | 5 | 63 |
| Morning | 313 | 49 | 23 | 3 | 5 | 80 |
| Afternoon | 281 | 66 | 17 | 4 | 5 | 92 |
| Evening | 322 | 60 | 33 | 11 | 2 | 106 |
| **Total** | **1,091** | **209** | **88** | **27** | **17** | **341** |

### Step 7: Verify Published Statistics Without Raw Data

The following Python code reproduces the published summary statistics from aggregate counts only.

It does not require access to individual prompt text or a Gemini API key.

```python
import pandas as pd

summary = pd.DataFrame({
    "Time Period": [
        "Night", "Morning", "Afternoon", "Evening"
    ],
    "Eligible": [175, 313, 281, 322],
    "Study": [34, 49, 66, 60],
    "Life": [15, 23, 17, 33],
    "Work": [9, 3, 4, 11],
    "Unclear": [5, 5, 5, 2]
}).set_index("Time Period")

categories = ["Study", "Life", "Work", "Unclear"]

summary["Labeled"] = summary[categories].sum(axis=1)

assert summary["Eligible"].sum() == 1091
assert summary["Labeled"].sum() == 341

time_share = (
    summary["Eligible"] / summary["Eligible"].sum() * 100
)

purpose_share = (
    summary[categories].sum() / summary["Labeled"].sum() * 100
)

within_period_share = (
    summary[categories]
    .div(summary["Labeled"], axis=0) * 100
)

labeling_coverage = (
    summary["Labeled"] / summary["Eligible"] * 100
)

print("Time-period counts:")
print(summary["Eligible"])

print("\nTime-period percentages:")
print(time_share.round(1))

print("\nOverall purpose percentages:")
print(purpose_share.round(1))

print("\nWithin-period purpose percentages:")
print(within_period_share.round(1))

print("\nLabeling coverage:")
print(labeling_coverage.round(1))
```

The calculated values can be compared with the tables and three figures on the project website. Minor differences in rounding conventions may occur.

This aggregate-based verification does not independently reproduce the original data preparation or Gemini labeling pipeline.

### Step 8: Verify the Website

The final website is maintained in `docs/index.md`.

The three original figures are stored in `docs/assets/`.

Compare the published figures and tables against the aggregate counts above.

The website is published through GitHub Pages using the `main` branch and the `/docs` directory.

[View the final project website](https://vwang02.github.io/human_ai_interaction/).

## 7. Results

### Finding 1: Evening and Morning Have the Largest Shares of Prompts

| Time Period | Count | Share |
|---|---:|---:|
| Night | 175 | 16.0% |
| Morning | 313 | 28.7% |
| Afternoon | 281 | 25.8% |
| Evening | 322 | 29.5% |
| **Total** | **1,091** | **100%** |

Evening had the largest observed count, closely followed by morning. Night had the smallest share of eligible prompts.

### Finding 2: Study Is the Most Common Assigned Purpose

| Purpose | Count | Share |
|---|---:|---:|
| Study | 209 | 61.3% |
| Life | 88 | 25.8% |
| Work | 27 | 7.9% |
| Unclear | 17 | 5.0% |
| **Total** | **341** | **100%** |

Study was the most common assigned purpose in the first labeled batch, followed by Life, Work, and Unclear.

### Finding 3: Purpose Distributions Vary Across Time Periods

| Time Period | Labeled | Study | Life | Work | Unclear |
|---|---:|---:|---:|---:|---:|
| Night | 63 | 54.0% | 23.8% | 14.3% | 7.9% |
| Morning | 80 | 61.3% | 28.8% | 3.8% | 6.3% |
| Afternoon | 92 | 71.7% | 18.5% | 4.3% | 5.4% |
| Evening | 106 | 56.6% | 31.1% | 10.4% | 1.9% |

Study was the most common assigned purpose across all four time periods, with its highest share in the afternoon (71.7%).

Life-related prompts reached their highest share in the evening (31.1%).

Work-related prompts had their highest observed share at night (14.3%), although this percentage represents only nine labeled prompts.

## 8. Validation and Limitations

### Timestamp Validation

All 1,091 eligible first user messages lacked timestamps.

We used the first assistant response completion timestamp as a proxy for the user request time.

The archived sensitivity check in `import.ipynb` shows that using the last-turn timestamp would change the assigned time period for 51 out of 1,091 prompts (4.7%).

This check measures sensitivity to the timestamp proxy rather than establishing the exact user request time.

### Classification Validation

The data audit checked conversation hash uniqueness, source prompt alignment, time-period consistency, and valid category values.

These checks establish data integrity but do not independently establish classification accuracy.

Independent human agreement with the Gemini labels has not been measured for this batch.

### Sample Coverage

| Time Period | Eligible | Labeled | Labeling Coverage |
|---|---:|---:|---:|
| Night | 175 | 63 | 36.0% |
| Morning | 313 | 80 | 25.6% |
| Afternoon | 281 | 92 | 32.7% |
| Evening | 322 | 106 | 32.9% |
| **Total** | **1,091** | **341** | **31.3%** |

The first labeled batch covers an earlier and shorter date range than the full eligible sample.

Because the labeled batch was not randomly selected and coverage differs across time periods, its purpose distribution may not represent the remaining unlabeled records.

### Additional Limitations

- WildChat users are not representative of all ChatGPT users or California residents.
- Recorded location metadata may not reflect actual residence.
- Multiple conversations may come from the same individual.
- Gemini may misclassify ambiguous or multi-purpose prompts.
- The dataset covers April and May 2023 and may not reflect current AI usage patterns.
- The analysis is descriptive and does not establish statistical significance or causal relationships.

## 9. Social Science Interpretation

The relatively high share of Study prompts in the afternoon and Life prompts in the evening suggests that AI interactions may be connected to the organization of everyday activities.

Educational schedules, working hours, and leisure time may help explain these patterns.

However, our dataset does not directly measure users' occupations, student status, personal schedules, or motivations.

The findings provide descriptive evidence for studying human-AI interaction in the context of daily routines.

### Claims Supported by the Evidence

- Evening and morning contain the largest shares of eligible prompts.
- Study is the most common assigned purpose across all four time periods in the labeled batch.
- Study has its highest observed share in the afternoon.
- Life has its highest observed share in the evening.

### Claims Not Supported by the Evidence

- Time of day causes changes in AI usage purposes.
- Individual users change their AI usage purposes throughout the day.
- The observed differences are statistically significant.
- The findings represent all California residents or ChatGPT users.
- The first labeled batch represents the entire eligible sample.
- Gemini labels perfectly reflect users' actual intentions.

## 10. Data Privacy and Responsible Computing

Although WildChat-1M is publicly available for research, individual conversations may contain sensitive or identifying information.

The public project website presents aggregate statistics, tables, and figures rather than individual prompt text.

### Public-Safe Materials

The following materials may be shared subject to applicable data-use requirements:

- Analysis code and classification instructions.
- Sanitized notebooks.
- Aggregate counts and percentages.
- Non-identifying tables and visualizations.
- Research documentation.

### Restricted Materials

The following materials should not be included in public project files:

- API keys, tokens, passwords, and `.env` files.
- Sensitive or personally identifying prompt text.
- Restricted datasets.
- Files that the team does not have permission to distribute.
- Unnecessary large data files.

Prepared and labeled CSVs containing original prompt text should be stored locally unless public distribution is explicitly permitted and reviewed.

Notebook outputs and Git history should also be checked for sensitive information.

Access to public research data does not automatically authorize redistribution or transmission to external AI services.

## 11. Team Contributions

| Team Member | Contributions |
|---|---|
| Iris Lang | Data preparation and cleaning, California and English-language filtering, final presentation preparation, and overall quality assurance. |
| Yunchuan Wang | Timestamp conversion, time-period grouping, exploratory data analysis, and creation of all data visualizations. |
| Mengyuan Dong | Text analysis, Gemini-based prompt classification, topic comparison across time periods, and contributions to the website content in `index.md`. |
| Ning Ding | Website development and deployment, supporting data processing and analysis code, integration of research findings, and final website revisions. |

## 12. AI Use Disclosure

We used Gemini (`gemini-3.5-flash-lite`) to assign primary-purpose labels to the first batch of 341 eligible prompts.

We used ChatGPT to assist with website organization, revision of research explanations, presentation of aggregate findings, and project documentation.

AI-assisted revisions did not generate additional classification results or independently validate the Gemini-assigned labels.

The methodological limitations of AI-assisted classification are documented in the Methods and Limitations sections.

## 13. Final Project Website

The final project website contains the research question, data description, methodology, validation checks, findings, interpretation, limitations, reproducibility information, team contributions, and references.

- [Final Project Website](https://vwang02.github.io/human_ai_interaction/)
- [Website Source](docs/index.md)
- [Project Figures](docs/assets/)

## 14. References

1. [WildChat-1M Dataset and Data Card — Hugging Face](https://huggingface.co/datasets/allenai/WildChat-1M)

2. [WildChat: 1M ChatGPT Interaction Logs in the Wild](https://arxiv.org/abs/2405.01470)

3. [AI Use Across the Day — Project Repository](https://github.com/vwang02/human_ai_interaction)

