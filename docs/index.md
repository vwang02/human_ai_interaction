
---
layout: default
title: "AI Use Across the Day"
---

<div class="metrics">
    <div class="metric">
        <span class="metric-value">100,000</span>
        <span class="metric-label">Initial Records</span>
    </div>
    <div class="metric">
        <span class="metric-value">1,091</span>
        <span class="metric-label">Eligible Prompts</span>
    </div>
    <div class="metric">
        <span class="metric-value">4</span>
        <span class="metric-label">Time Periods</span>
    </div>
</div>

## 1. Research Question and Motivation
{: #research}

<div class="callout">
    <strong>Research Question</strong>
    <p>How do English-language ChatGPT prompt topics vary by local time in California?</p>
</div>

People use ChatGPT for many different purposes, including
studying, working, and asking everyday questions.

Our project explores whether the topics people discuss
with AI change depending on the time of day.

Understanding these patterns may help us learn how AI
fits into people's daily routines. For example, people
might use AI for work-related tasks during the day
and personal questions in the evening.

We investigate whether patterns like these appear
in real conversations.

## 2. Data
{: #data}

We use the [WildChat-1M dataset](https://huggingface.co/datasets/allenai/WildChat-1M),
a publicly available dataset of real-world ChatGPT conversations.

| Data Characteristics | Description |
|---|---|
| Dataset | WildChat-1M |
| Initial sample | 100,000 training records |
| Eligible sample | 1,091 first user prompts |
| Geographic scope | California |
| Language | English |
| Date range | April 8 – May 16, 2023 |
| Unit of analysis | One eligible first user prompt per conversation |

### Data Cleaning

We filtered conversations using both conversation-level
and first-user-message location information.

We checked the language of the first user message,
removed empty prompts, and kept one eligible prompt
per conversation hash.

### Data Ethics

Although WildChat-1M is publicly available for research,
some conversations may contain sensitive or identifying information.

We do not publish raw sensitive prompts or personal details.

Location information may also be incomplete or inaccurate,
and the dataset does not represent all California residents.

## 3. Methods
{: #methods}

### Time-of-Day Analysis

We used descriptive frequency analysis to examine
how prompts were distributed across different times of day.

Our workflow included the following steps:

1. Load 100,000 WildChat-1M training records.
2. Identify the first user prompt in each conversation.
3. Filter for English-language prompts recorded in California.
4. Remove empty prompts and duplicate conversation hashes.
5. Use the first assistant response completion time as a timestamp proxy.
6. Convert timestamps to Pacific Time.
7. Assign each prompt to one of four time periods.
8. Calculate prompt counts and percentages.

| Time Period | Local Time |
|---|---|
| Night | 00:00–05:59 |
| Morning | 06:00–11:59 |
| Afternoon | 12:00–17:59 |
| Evening | 18:00–23:59 |

### Timestamp Validation

All 1,091 eligible first user messages had missing timestamps.
Therefore, we used the first assistant response completion
time as a proxy for when each prompt was submitted.

We compared this proxy with the last-turn timestamp
as a sensitivity check.

<div class="callout">
    Using the last-turn timestamp would change the assigned
    time period for 51 out of 1,091 prompts (4.7%).
</div>

### Topic Classification

Our next stage examines how prompt topics vary
across the four time periods.

We will compare topic percentages within each period
rather than relying only on raw counts, because the
number of prompts differs across time periods.

**Status:** Topic classification and evaluation
are currently in progress.

## 4. Findings
{: #findings}

### Finding 1: Evening and Morning Have the Largest Shares of Prompts

Our preliminary analysis identified 1,091 eligible
first user prompts.

<figure>
    <img src="assets/time_distribution.png"
         alt="Bar chart showing prompt counts across four time periods">
    <figcaption>
        Figure 1. Distribution of eligible first user prompts
        by local time in California. Source: WildChat-1M.
        N = 1,091.
    </figcaption>
</figure>

| Time Period | Count | Share |
|---|---:|---:|
| Night | 175 | 16.0% |
| Morning | 313 | 28.7% |
| Afternoon | 281 | 25.8% |
| Evening | 322 | 29.5% |
| **Total** | **1,091** | **100%** |

Evening had the largest share of prompts (29.5%),
closely followed by morning (28.7%).

Afternoon accounted for 25.8%, while night
had the smallest share (16.0%).

<div class="callout">
    <strong>Key Takeaway</strong>
    <p>
        Evening and morning account for the largest shares
        of prompts in our sample. However, the difference
        between these two periods is relatively small.
    </p>
</div>

### Finding 2: Study Is the Most Common Question Type

Our preliminary topic classification analyzed 341
prompts from the first data chunk.

Each prompt was assigned to one of four categories:
Life, Work, Study, or Unclear.

<figure>
    <img src="assets/topic_distribution.png"
         alt="Overall distribution of question types">
    <figcaption>
        Figure 2. Question types in the first classified
        data chunk (N = 341).
    </figcaption>
</figure>

| Question Type | Count | Share |
|---|---:|---:|
| Study | 209 | 61.3% |
| Life | 88 | 25.8% |
| Work | 27 | 7.9% |
| Unclear | 17 | 5.0% |
| **Total** | **341** | **100%** |

Study-related prompts were the most common category,
accounting for 61.3% of the classified sample.

Life-related prompts were the second most common,
followed by work-related and unclear prompts.

### Finding 3: Question Types Vary Across the Day

<figure>
    <img src="assets/topics_by_time.png"
         alt="Question type counts by time of day">
    <figcaption>
        Figure 3. Question type counts across four
        time periods (N = 341).
    </figcaption>
</figure>

Because the number of prompts differs across time
periods, we also compare the proportion of each
question type within each period.

<figure>
    <img src="assets/topic_proportions_by_time.png"
         alt="Question type proportions by time of day">
    <figcaption>
        Figure 4. Percentage distribution of question
        types within each time period (N = 341).
    </figcaption>
</figure>

Study-related prompts were the most common category
across all four time periods:

- Night: 54.0%
- Morning: 61.3%
- Afternoon: 71.7%
- Evening: 56.6%

Study-related prompts accounted for the largest share
in the afternoon, while life-related prompts accounted
for the largest share of their time period in the evening
compared with the other three periods.

<div class="callout">
    <strong>Key Takeaway</strong>
    <p>
        Study-related prompts dominate across all four
        time periods, but their relative frequency
        varies throughout the day.
    </p>
</div>

These findings suggest that the purposes of AI use
may vary across different times of day.

However, these results are based on the first
341 classified prompts rather than the full sample
of 1,091 eligible prompts. Further analysis is
needed before drawing final conclusions.


<!-- Add actual model accuracy and confusion matrix here. -->

<!-- Discuss classification errors and ambiguous prompts. -->

## 5. Interpretation and Limitations
{: #limitations}

### What Can We Conclude?

Our current analysis shows that prompt counts differ
across the four time periods in our sample.

Evening and morning have the largest shares, while
night has the smallest share.

However, the current time distribution alone does not
establish whether prompt topics vary throughout the day.

### Important Limitations

- **Timestamp availability:** First user timestamps
  were missing, so we used assistant response completion
  times as a proxy.

- **Timing errors:** Using a different timestamp would
  change the assigned time period for 4.7% of prompts.

- **Representativeness:** Our sample does not represent
  all ChatGPT users or all California residents.

- **Location accuracy:** Recorded geographic information
  may be incomplete or inaccurate.

- **Repeated users:** Multiple conversations may come
  from the same individual.

- **Classification uncertainty:** Prompt topics may be
  ambiguous or overlap across categories.

### Social Science Implications

Understanding when and why people interact with AI
may help us better understand how AI fits into
everyday activities and routines.

Our preliminary findings provide a starting point
for examining these patterns.

## 6. Conclusion

Our preliminary analysis identified 1,091 eligible
English-language first user prompts recorded in California.

Evening and morning had the largest shares of prompts,
while night had the smallest share.

Further topic analysis is needed to determine whether
the purposes of AI use change throughout the day.

<!-- Update this conclusion with final topic findings. -->

## 7. Reproducibility
{: #reproducibility}

The project code and environment are available in our
[GitHub repository](https://github.com/vwang02/human_ai_interaction).

### Environment Setup

Run the following command from the repository folder:

```bash
uv sync --frozen
```

### Run Order

1. Run `import.ipynb` to load and filter the dataset.
2. Convert timestamps and assign time periods.
3. Calculate prompt counts and percentages.
4. Generate the time distribution visualization.
5. Run additional topic analysis notebooks when available.

The original dataset can be accessed through Hugging Face.

## 8. References

1. [WildChat-1M Dataset — Hugging Face](https://huggingface.co/datasets/allenai/WildChat-1M)

2. [WildChat: 1M ChatGPT Interaction Logs in the Wild](https://arxiv.org/abs/2405.01470)

