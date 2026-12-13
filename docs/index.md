---
layout: default
title: "AI Use Across the Day"
---

# AI Use Across the Day

**Team:** Iris Lang, Yunchuan Wang, Mengyuan Dong, and Ning Ding

Among the first 341 Gemini-labeled prompts, Study was the most common purpose across all four time periods. Its share was highest in the afternoon, while Life-related prompts reached their highest share in the evening. A separate analysis of all 1,091 eligible prompts shows that evening and morning contained the largest numbers of requests.

## 1. Research Question and Motivation

**Research Question**

How do the primary purposes of English-language ChatGPT prompts vary by local time among WildChat conversations recorded in California?

People use ChatGPT for many different purposes, including studying, working, and asking everyday questions.

Our project explores whether the purposes of AI interactions change depending on the time of day.

From a social-science perspective, people's daily activities are often organized around school schedules, working hours, and leisure time. Understanding these patterns may help us learn how AI fits into existing social structures and daily routines.

For example, people might use AI for educational activities during the day and personal questions in the evening. We investigate whether these patterns appear in real conversation records.

## 2. Data

### Data Source and Provenance

We use the [WildChat-1M dataset](https://huggingface.co/datasets/allenai/WildChat-1M), a publicly available research dataset of real-world ChatGPT conversations collected through a third-party service providing access to conversational AI.

The data collection process is described in the original [WildChat research paper](https://arxiv.org/abs/2405.01470).

Because users voluntarily interacted with this service, the dataset is not a random sample of all ChatGPT users.

| Data Characteristics | Description |
|---|---|
| Dataset | WildChat-1M |
| Initial sample | First 100,000 training records |
| Eligible sample | 1,091 first user prompts |
| Purpose-labeled sample | 341 first user prompts |
| Geographic scope | Recorded in California, United States |
| Language | English |
| Eligible sample date range | April 8 – May 16, 2023 |
| Labeled sample date range | April 8 – April 25, 2023 |
| Unit of analysis | One eligible first user prompt per unique conversation |

The two samples serve different purposes. We use all 1,091 eligible prompts to examine the distribution of requests across time periods and the first 341 labeled prompts to examine differences in their purposes.

### Data Cleaning

We streamed the first 100,000 training records from WildChat-1M.

We required both conversation-level and first-user-message location information to indicate California, United States.

We checked the language of the first user message, removed empty prompts, and kept one eligible prompt per unique conversation hash.

After preprocessing, 1,091 eligible first user prompts remained.

### Data Ethics

Although WildChat-1M is publicly available for research, some conversations may contain sensitive or identifying information.

Our website presents aggregate counts, percentages, and visualizations rather than publishing individual prompt text or personal details.

Location information may be incomplete or inaccurate. A recorded location in California does not necessarily mean that the user resides in California.

Multiple conversations may also come from the same individual. Therefore, our unit of analysis is the first user prompt rather than the individual user.

Access to underlying prompt-level records should follow applicable data-use and privacy requirements. Sensitive information and API credentials should not be included in public project files.

## 3. Methods

### Time-of-Day Analysis

We used descriptive frequency analysis to examine how prompts were distributed across different times of day.

Our workflow included the following steps:

1. Stream the first 100,000 WildChat-1M training records.
2. Identify the first user prompt in each conversation.
3. Filter for English-language prompts recorded in California.
4. Remove empty prompts and duplicate conversation hashes.
5. Use the first assistant response completion time as a timestamp proxy.
6. Convert timestamps to Pacific Time using `America/Los_Angeles`.
7. Assign each prompt to one of four time periods.
8. Calculate prompt counts and percentages.

| Time Period | Local Time |
|---|---|
| Night | 00:00–05:59 |
| Morning | 06:00–11:59 |
| Afternoon | 12:00–17:59 |
| Evening | 18:00–23:59 |

### Timestamp Validation

All 1,091 eligible first user messages had missing timestamps. Therefore, we used the first assistant response completion time as a proxy for when each prompt was submitted.

We compared this proxy with the last-turn timestamp as a sensitivity check.

**Using the last-turn timestamp would change the assigned time period for 51 out of 1,091 prompts (4.7%).**

This suggests that most time-period assignments remain unchanged when using the alternative timestamp. However, this check measures sensitivity to the choice of timestamp proxy rather than establishing the exact time when each prompt was submitted.

### Topic Classification

We used `gemini-3.5-flash-lite` to assign one primary purpose to each prompt.

Each prompt was classified into one of four categories:

| Category | Definition |
|---|---|
| Study | Learning, education, or academic work |
| Life | Daily life, personal activities, or leisure |
| Work | Professional or business-related tasks |
| Unclear | Insufficient information or no clear primary purpose |

These categories describe the likely purpose of a request rather than its specific subject matter.

For example, a programming question could belong to either Study or Work depending on the context provided in the prompt.

The Unclear category allows the classifier to avoid assigning a specific purpose when there is insufficient context.

### Classification Sample

We divided the 1,091 eligible prompts into four batches containing 341, 250, 250, and 250 prompts.

Due to API runtime and rate limitations, we completed the classification of the first batch of 341 prompts.

This batch followed the original retained dataset order and was not randomly selected.

Therefore, the purpose analysis is based on a subset of the eligible sample rather than all 1,091 prompts.

### Comparison Strategy

Because the number of prompts differs across time periods, we compare both raw counts and within-period percentages.

We calculate the percentage of each purpose within a time period by dividing the number of prompts assigned to that purpose by the total number of labeled prompts in that time period and multiplying by 100.

This allows us to compare the relative frequency of different purposes without allowing differences in sample size to dominate the comparison.

### Classification Validation

The data audit checked:

- Whether conversation hashes were unique.
- Whether labeled records matched the corresponding source prompt text.
- Whether labeled records matched their original time-period assignments.
- Whether all assigned labels belonged to the four permitted categories.

These checks help confirm that classification outputs correspond to the intended records.

However, data integrity checks do not establish classification accuracy. Independent human agreement with the Gemini labels has not been measured for this batch.

Therefore, we interpret the results as model-assigned purposes rather than independently verified user intentions.

## 4. Findings

### Finding 1: Evening and Morning Have the Largest Shares of Prompts

Our analysis identified 1,091 eligible first user prompts.

![Bar chart showing prompt counts across four time periods](assets/time_distribution.png)

*Figure 1. Distribution of eligible first user prompts by local time in California. Source: WildChat-1M. N = 1,091.*

| Time Period | Count | Share |
|---|---:|---:|
| Night | 175 | 16.0% |
| Morning | 313 | 28.7% |
| Afternoon | 281 | 25.8% |
| Evening | 322 | 29.5% |
| **Total** | **1,091** | **100%** |

Evening had the largest share of prompts (29.5%), closely followed by morning (28.7%).

Afternoon accounted for 25.8%, while night had the smallest share (16.0%).

The difference between evening and morning was only nine prompts, suggesting that their request frequencies were relatively similar in our sample.

**Key Takeaway**

Evening and morning account for the largest shares of eligible prompts. However, these counts describe retained first requests rather than the total number of ChatGPT users or all AI interactions in California.

### Finding 2: Study Is the Most Common Question Type

Our topic classification analyzed 341 prompts from the first data batch.

Each prompt was assigned to one of four categories: Life, Work, Study, or Unclear.

![Overall distribution of question types](assets/topic_distribution.png)

*Figure 2. Question types in the first Gemini-labeled data batch (N = 341).*

| Question Type | Count | Share |
|---|---:|---:|
| Study | 209 | 61.3% |
| Life | 88 | 25.8% |
| Work | 27 | 7.9% |
| Unclear | 17 | 5.0% |
| **Total** | **341** | **100%** |

Study-related prompts were the most common category, accounting for 61.3% of the classified sample.

Life-related prompts were the second most common, followed by Work and Unclear.

This suggests that educational activities were especially common in the first labeled batch.

However, this finding does not establish that Study is the dominant purpose of ChatGPT use among all California residents.

### Finding 3: Question Types Vary Across the Day

![Question type counts by time of day](assets/topics_by_time.png)

*Figure 3. Question type counts across four time periods (N = 341).*

Because the number of prompts differs across time periods, we also compare the proportion of each question type within each period.

| Time Period | Eligible | Labeled | Study | Life | Work | Unclear |
|---|---:|---:|---:|---:|---:|---:|
| Night | 175 | 63 | 54.0% | 23.8% | 14.3% | 7.9% |
| Morning | 313 | 80 | 61.3% | 28.8% | 3.8% | 6.3% |
| Afternoon | 281 | 92 | 71.7% | 18.5% | 4.3% | 5.4% |
| Evening | 322 | 106 | 56.6% | 31.1% | 10.4% | 1.9% |

*Percentages are calculated within each time period and rounded independently.*

Study-related prompts were the most common category across all four time periods:

- Night: 54.0%
- Morning: 61.3%
- Afternoon: 71.7%
- Evening: 56.6%

Study-related prompts accounted for their largest share in the afternoon, representing 66 of 92 labeled prompts.

Life-related prompts reached their highest share in the evening (31.1%), compared with 18.5% in the afternoon.

Work-related prompts had their highest observed share at night (14.3%). However, this percentage represents only nine labeled prompts and should be interpreted cautiously.

**Key Takeaway**

Study-related prompts were the most common category across all four time periods, but the relative frequency of different purposes varied throughout the day.

These findings are descriptive and are based on the first 341 classified prompts rather than the full sample of 1,091 eligible prompts.

## 5. Interpretation and Limitations

### Social Science Implications

Our findings suggest that AI use may be connected to the organization of everyday activities.

The relatively high proportion of Study prompts in the afternoon is consistent with the possibility that educational activities are more prominent during structured daytime hours.

Similarly, the relatively high proportion of Life-related prompts in the evening may reflect a shift toward personal activities and leisure.

From a human-AI interaction perspective, these patterns suggest that AI may serve multiple roles in people's daily lives rather than functioning as a tool for one specific purpose.

These findings also raise broader questions about how educational schedules, working hours, and leisure time may shape interactions with AI.

However, our dataset does not directly measure users' occupations, student status, personal schedules, or motivations. These interpretations are possible social explanations rather than conclusions directly established by our analysis.

### Sample Coverage and Selection Bias

Only 341 of the 1,091 eligible prompts were labeled, representing 31.3% of the eligible sample.

The classification coverage also differs across time periods.

| Time Period | Eligible | Labeled | Labeling Coverage |
|---|---:|---:|---:|
| Night | 175 | 63 | 36.0% |
| Morning | 313 | 80 | 25.6% |
| Afternoon | 281 | 92 | 32.7% |
| Evening | 322 | 106 | 32.9% |
| **Total** | **1,091** | **341** | **31.3%** |

The labeled batch also covers an earlier and shorter date range than the full eligible sample.

| Sample | Date Range |
|---|---|
| Full eligible sample | April 8 – May 16, 2023 |
| First labeled batch | April 8 – April 25, 2023 |

Because the first batch was not randomly selected, prompts in the remaining unlabeled batches could have different purposes.

The uneven labeling coverage and differences in date ranges introduce potential selection bias.

Therefore, we cannot assume that the first 341 labeled prompts represent all 1,091 eligible prompts.

### Important Limitations

- **Timestamp availability:** First user timestamps were missing, so we used assistant response completion times as a proxy.

- **Timestamp uncertainty:** Using a different timestamp would change the assigned time period for 4.7% of eligible prompts.

- **Representativeness:** Our sample does not represent all ChatGPT users or all California residents. Users of a third-party AI service may differ from users of the official ChatGPT platform.

- **Location accuracy:** Recorded geographic information may be incomplete or inaccurate and may not reflect a user's actual residence.

- **Repeated users:** Multiple conversations may come from the same individual.

- **Classification uncertainty:** Prompt purposes may be ambiguous or overlap across categories. Gemini may confuse Study and Work when a prompt provides limited context. Independent human agreement with the labels has not been measured.

- **Historical coverage:** The data was collected in April and May 2023. The results may not reflect current AI usage patterns.

### What the Evidence Supports

Our evidence supports the following descriptive conclusions:

- Evening and morning contained the largest shares of eligible prompts.
- Study was the most common assigned purpose across all four time periods in the labeled batch.
- Study reached its highest share in the afternoon.
- Life reached its highest share in the evening.

### What the Evidence Does Not Support

Our analysis does not establish that:

- Time of day causes changes in AI usage purposes.
- Individual users switch from studying to personal activities throughout the day.
- The observed differences are statistically significant.
- All ChatGPT users in California follow the same usage patterns.
- The first labeled batch represents the full eligible sample.
- Gemini labels perfectly reflect users' actual intentions.

Our analysis is descriptive rather than causal or predictive.

## 6. Conclusion

Our analysis identified 1,091 eligible English-language first user prompts recorded in California.

Evening and morning had the largest shares of eligible prompts, while night had the smallest share.

Among the first 341 Gemini-labeled prompts, Study was the most common purpose across all four time periods, accounting for its largest share in the afternoon (71.7%).

Life-related prompts reached their highest share in the evening (31.1%).

These findings suggest that the purposes of AI interactions may be connected to the organization of people's daily activities.

However, the nonrandom selection of the labeled sample, timestamp uncertainty, and potential classification errors limit the conclusions we can draw.

Future research could classify prompts across the full date range and independently evaluate Gemini labels through human annotation.

This would help determine whether the observed patterns remain consistent across different samples and classification methods.

## 7. Reproducibility

The project code, notebooks, and environment files are available in our [GitHub repository](https://github.com/vwang02/human_ai_interaction).

The original dataset can be accessed through [Hugging Face](https://huggingface.co/datasets/allenai/WildChat-1M).

### Environment Setup

Run the following command from the repository folder:

```bash
uv sync --frozen
```

### Analysis Workflow

1. Run `import.ipynb` to load and filter the dataset.
2. Convert timestamp proxies to Pacific Time and assign time periods.
3. Calculate prompt counts and percentages for the 1,091 eligible prompts.
4. Prepare the four batches for Gemini classification.
5. Use the archived first-batch classification results, where authorized.
6. Audit conversation hashes, source text, time periods, and category values.
7. Calculate aggregate counts and within-period percentages.
8. Generate and verify the figures presented on the website.

The archived output in `import.ipynb` documents the timestamp sensitivity check involving 51 of 1,091 eligible prompts.

### Aggregate Data

The following aggregate counts support the purpose analysis and allow readers to verify the reported percentages without accessing individual prompt text.

| Time Period | Eligible | Study | Life | Work | Unclear | Labeled Total |
|---|---:|---:|---:|---:|---:|---:|
| Night | 175 | 34 | 15 | 9 | 5 | 63 |
| Morning | 313 | 49 | 23 | 3 | 5 | 80 |
| Afternoon | 281 | 66 | 17 | 4 | 5 | 92 |
| Evening | 322 | 60 | 33 | 11 | 2 | 106 |
| **Total** | **1,091** | **209** | **88** | **27** | **17** | **341** |

These aggregate values allow readers to independently calculate the counts and percentages reported on the website.

For detailed notebook descriptions, data-access requirements, and execution instructions, refer to the repository README.

Re-running the original Gemini classification may require authorized data access and API credentials. Newly generated model outputs may also differ from the archived labels.

## 8. Team Contributions and AI Use

### Team Contributions

| Team Member | Contributions |
|---|---|
| Iris Lang | Data preparation and cleaning, California and English-language filtering, final presentation preparation, and overall quality assurance. |
| Yunchuan Wang | Timestamp conversion, time-period grouping, exploratory data analysis, and creation of all data visualizations. |
| Mengyuan Dong | Text analysis, Gemini-based prompt classification, topic comparison across time periods, and contributions to the website content in `index.md`. |
| Ning Ding | Website development and deployment, supporting data processing and analysis code, integration of research findings, and final website revisions. |

All team members contributed to the research design, interpretation of findings, and collaborative discussions throughout the project.

### AI Use Disclosure

We used Gemini (`gemini-3.5-flash-lite`) to assign primary-purpose labels to the first batch of 341 eligible prompts.

We also used ChatGPT to assist with website organization, revision of research explanations, and presentation of aggregate findings.

AI-assisted website revisions did not generate additional classification results or independently validate the Gemini-assigned labels.

The limitations of AI-assisted classification are discussed in the Methods and Limitations sections.

## 9. References

1. [WildChat-1M Dataset and Data Card — Hugging Face](https://huggingface.co/datasets/allenai/WildChat-1M)

2. [WildChat: 1M ChatGPT Interaction Logs in the Wild](https://arxiv.org/abs/2405.01470)

3. [AI Use Across the Day — GitHub Repository](https://github.com/vwang02/human_ai_interaction)
