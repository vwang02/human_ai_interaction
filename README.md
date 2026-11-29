# Final project: How ChatGPT Prompt Topics Vary Across Time of Day in California

COMPSS 211A | University of California, Berkeley

## Project overview

- **Research question:** How do the primary purposes of English-language ChatGPT prompts (life, work, study, or unclear) vary across different times of day in California?
- **Team members:** Iris Lang, Yunchuan Wang, Mengyuan Dong, and Ning Ding.
- **Unit of analysis:** One English-language user prompt per retained conversation, identified by a unique conversation_hash.
- **Data source:** https://huggingface.co/datasets/allenai/WildChat-1M
- **Main result:** Preliminary results: the prepared dataset contains 1,091 prompts. Evening has the largest observed count (322), followed by morning (313), afternoon (281), and night (175). Among the first 341 Gemini-labeled prompts, study is the most common purpose (209; 61.3%). The full-sample comparison of prompt purposes is pending.
- **Important limitation:** The recorded timestamp is the first assistant completion time, not the exact time of the user request. The sample is not necessarily representative of California ChatGPT users, and the Gemini labels have not yet been independently validated.

## Start here

One teammate creates the repository from this template with **Use this
template** on
[macss-berkeley/compss-211a-project-template](https://github.com/macss-berkeley/compss-211a-project-template),
then invites the other teammates as collaborators. The team should have only
one shared project repository.

Every teammate then:

1. accepts the GitHub invitation;
2. clones the repository with GitHub Desktop;
3. opens the complete repository folder in VS Code;
4. opens a terminal in that folder and runs:

   ```bash
   uv sync --frozen
   ```

5. selects the `.venv` environment as the Python interpreter and notebook
   kernel in VS Code.

Use `uv sync --frozen --all-groups` only if your project needs the larger NLP
packages used in the optional course materials. Ask the instructional team
before adding a package or changing the environment files.

## What goes where?

```text
.
├── README.md        project question, run order, and main findings
├── docs/            final project website published with GitHub Pages
├── notebooks/       exploration, analysis, figures, and explanations
├── scripts/         repeated tasks that should run the same way each time
├── data/            permitted small data files or data-access instructions
├── pyproject.toml   readable Python and package requirements
└── uv.lock          exact versions used by the team
```

### Start in a notebook

For most of this project, a notebook is the right place to work. Use a
notebook when you are:

- exploring unfamiliar data;
- trying a method for the first time;
- inspecting tables, plots, or individual texts;
- combining code, results, and written interpretation;
- preparing an analysis that a reader should follow step by step.

Give notebooks numbered names so their order is visible, for example:

```text
notebooks/01_explore_data.ipynb
notebooks/02_prepare_text.ipynb
notebooks/03_analyze_text.ipynb
notebooks/04_make_figures.ipynb
```

Not every project needs four notebooks. Use only the files that make your work
easier to understand.

### Move a repeated task into a script

A script is an ordinary Python file ending in `.py`. Create one when a step is
settled and you need to run it the same way more than once. Good candidates
include downloading data, cleaning raw files, or producing final tables and
figures.

For example:

```text
scripts/download_data.py
scripts/prepare_data.py
scripts/make_final_figures.py
```

Run a script from the repository folder:

```bash
uv run python scripts/prepare_data.py
```

Do not turn code into a script merely because it looks more professional. A
short, readable notebook is better than a script nobody on the team
understands. When you do create a script, first make the code work in a
notebook, simplify it, and make sure another teammate can explain what it does.

## Suggested project workflow

A simple notebook-first workflow is:

1. explore the data in `notebooks/01_explore_data.ipynb`;
2. document the data source and sharing limits below;
3. test cleaning and analysis steps in small notebook cells;
4. move only stable, repeated tasks into `scripts/`;
5. restart each important notebook and run it from top to bottom;
6. record the final run order in this README;
7. build the web report in `docs/index.md` from results you have verified.

### Current run order

Replace this example with your actual files:

1. Obtain the WildChat-1M data and run import.ipynb to reconstruct the prepared dataset. This notebook is referenced by the labeling code but has not yet been verified for reproducibility. Alternatively, begin with the existing california_english_prompts_1091.csv if authorized to access it.
2. Use the prepared dataset and the four existing input files, data/final_data_1of4.csv through data/final_data_4of4.csv (341, 250, 250, and 250 rows). These contain Pacific Time timestamps and the four time-period labels. The exact code used to create the chunks still needs to be documented.
3. Run gemini_labeling.ipynb using the course Python environment. The notebook expects import.ipynb and data/ at the project root and reads the four chunk files from data/. Set GEMINI_API_KEY in the local environment or a private .env file at the project root. Run the labeling cells for the four chunks using gemini-3.5-flash-lite. The notebook writes labeled CSVs to data/gemini label/ and resumes from existing results. Chunk 1 is complete in the available files; the outputs for chunks 2–4 remain to be confirmed. Reuse existing labeled files rather than making unnecessary API calls.
4. After all labels are available, combine the labeled chunks, check that each conversation appears once, validate a sample of labels manually, and calculate counts and within-period percentages for life, work, study, and unclear. Save public-safe figures and tables for docs/index.md in docs/assets/. The final analysis notebook or script and its run instructions are still to be completed.

## Working together with GitHub

Do not do substantial project work directly on `main`. For each small task:

1. switch to `main` in GitHub Desktop and **Fetch origin**;
2. pull any new commits;
3. create a short branch named for the task, such as `document-data-source` or
   `add-first-figure`;
4. make one focused change;
5. inspect the changed files in GitHub Desktop;
6. commit with a message that describes the result;
7. publish the branch and open a pull request;
8. ask a teammate to review it;
9. merge only after the reviewer understands and approves the change;
10. switch back to `main` and pull the merged commit.

### Notebook rule

Only one person should edit a particular notebook at a time. Before editing:

- tell the team which notebook you are taking;
- pull the latest `main` and create a branch;
- keep the change focused and merge it promptly;
- restart the notebook and run all cells before requesting review;
- tell the team when the notebook is available again.

Notebook files contain code, prose, outputs, and metadata, so simultaneous
edits can produce conflicts that are hard to resolve safely. If a notebook
conflict occurs, work with the other author and rerun the final notebook. Do
not blindly choose “ours” or “theirs.”

## Team agreements

Complete this section during the repository-setup lab.

- **Who may merge pull requests?** Proposed: any teammate after at least one other teammate has reviewed and approved the changes. Final agreement to be confirmed.
- **Who currently owns each notebook?** Notebook ownership is to be confirmed by the team. Record the assigned owners of import.ipynb, gemini_labeling.ipynb, and the final analysis notebook before editing.
- **Where will the team record tasks?** Proposed: GitHub Issues, with coordination through the team communication channel. Final agreement to be confirmed.
- **How will the team review code it did not write?** Proposed: review pull requests, check the logic and data handling, and rerun relevant notebook cells or verify their outputs before approving changes.
- **What is the next task, and who owns it?** Confirm or complete Gemini labeling for chunks 2–4, validate the labels against human judgments, and compare the purpose distributions across time periods. Task owners are to be confirmed by the team.

## Data and privacy

- **Source and access method:** https://huggingface.co/datasets/allenai/WildChat-1M, The prepared data are stored locally in california_english_prompts_1091.csv and four chunk CSVs. Gemini API is used to assign one primary-purpose label (life, work, study, or unclear) to each prompt using the instructions in gemini_labeling.ipynb.
- **Coverage:** The current prepared sample contains 1,091 English-language prompts associated with California, United States, with recorded Pacific Time timestamps from April 8 to May 16, 2023. Each retained conversation has a unique conversation hash. The four periods are night (00:00–05:59), morning (06:00–11:59), afternoon (12:00–17:59), and evening (18:00–23:59). The original sampling procedure, upstream dataset revision, and additional exclusions need to be confirmed from import.ipynb.
- **What may be committed:** Analysis code, sanitized notebooks, classification instructions, aggregate statistics, and non-identifying derived tables and figures, subject to applicable data-use requirements.
- **What must stay outside GitHub:** API keys, .env files, raw prompt text, potentially identifying or sensitive information, restricted files, and large datasets. The input and labeled CSVs contain original prompt text and should remain local unless public sharing is explicitly permitted and reviewed. Notebook outputs must also be checked for sensitive content. Before further API labeling, confirm that transmitting prompt text to Gemini is permitted.
- **How a new reader can obtain or reconstruct the data:** Access WildChat-1M through Hugging Face and follow the import and preparation steps described in the current run order. Authorized readers can use the prepared CSVs to reproduce the descriptive counts and run gemini_labeling.ipynb with a permitted Gemini API key to generate labels. The original import procedure and dataset revision still need to be documented. Retain the existing labels and prompt_sha256 values to support reproducibility; new API runs may not produce identical labels.

Never commit passwords, API keys, tokens, `.env` files, private data, or files
you do not have permission to share. The template ignores `data/raw/` and
`data/private/`, but a `.gitignore` rule is not a substitute for checking every
commit.

## Results and interpretation

Complete this section as the analysis develops.

- **Main finding:** In the full prepared sample (N = 1,091), evening accounts for 322 prompts (29.5%), morning 313 (28.7%), afternoon 281 (25.8%), and night 175 (16.0%). In the first labeled chunk (n = 341), Gemini assigns 209 prompts to study (61.3%), 88 to life (25.8%), 27 to work (7.9%), and 17 to unclear (5.0%). Study is the most common assigned purpose in every time period in this chunk, with the highest within-period share in the afternoon (66 of 92; 71.7%). These purpose results are preliminary and do not describe the full sample.
- **Evidence:** california_english_prompts_1091.csv supports the full-sample time-period counts. gemini_labeling.ipynb documents the classification method, and data/gemini label/final_data_1of4_labeled.csv supports the first-chunk purpose counts and cross-tabulation. Final tables and figures will be added to the website after the remaining analyses.
- **Validation:** The four input chunks were checked against the prepared dataset and contain exactly 1,091 rows in total, with no duplicate conversation hashes. The first labeled chunk matches its input and contains 341 valid category labels. The two available copies of the first labeled chunk are identical and must not be counted twice. Independent human review of a sample of Gemini labels, including ambiguous cases, is still needed to assess classification quality.
- **Limitations:** The recorded timestamps are proxies based on first assistant completion times. Geographic metadata may not identify a user's residence, and conversation-level records do not necessarily represent distinct users. WildChat-1M and the retained sample may be affected by selection bias. Gemini may misclassify short, ambiguous, or multi-purpose prompts, and only the first 341 labels are currently confirmed. No full-sample statistical comparison or independent assessment of label accuracy has yet been completed.
- **Strongest claim supported:** Within the prepared sample, evening contains the largest observed number of prompts. Within the first labeled chunk, study is the most frequent Gemini-assigned purpose in all four time periods.
- **Claim not supported:** The current evidence does not establish that time of day causes changes in prompt purposes, that all California ChatGPT users are most active in the evening, or that the observed purpose differences apply to the full sample or the wider population.

## Final project website

The website is your final written product and the surface your team will
present from. You do not need to write a separate report or create a separate
slide deck.

Start with `docs/index.md`. The template asks for:

- the research question and why it matters;
- the data source, unit of analysis, coverage, and ethical considerations;
- methods explained in clear language;
- findings supported by readable figures or tables;
- interpretation, limitations, and claims the evidence does not support;
- reproducibility information and a link to the repository;
- references.

This is a web report, not a web-design assignment. Use the provided Markdown
template and simple theme. You are graded on the quality of the research,
evidence, interpretation, reproducibility, and communication—not on custom
HTML, CSS, or JavaScript.

### Publish with GitHub Pages

1. Edit `docs/index.md` and save public-safe figures in `docs/assets/`.
2. Push the finished work to `main` through the normal branch and pull-request
   workflow.
3. On GitHub, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main`, and select the `/docs`
   folder.
5. Open the published URL and check every section, image, and link.

GitHub Pages sites are public. Do not publish restricted data, identifying
information, credentials, or material you do not have permission to share.
If the topic or data cannot be discussed safely on a public page, contact the
instructional team early for a sanitized or offline alternative.

Before presenting, print or export the website to PDF. This is only an
archival copy and offline backup; it is not a separate report.

## Before submitting

- [ ] Every teammate can clone and open the repository.
- [ ] `uv sync --frozen` creates the supported environment.
- [ ] The README gives the actual run order.
- [ ] Important notebooks run from top to bottom in a fresh kernel.
- [ ] Scripts can be run from the repository folder with their documented
      command.
- [ ] The website includes the required research, evidence, interpretation,
      limitation, reproducibility, and reference sections.
- [ ] Figures and reported values match the notebooks and scripts.
- [ ] The GitHub Pages URL works in a signed-out browser.
- [ ] A PDF snapshot of the website is ready as a presentation backup.
- [ ] The data source, exclusions, and sharing limits are documented.
- [ ] No credentials, restricted data, or accidental large files are present.
- [ ] The final contribution of each team member is recorded.
