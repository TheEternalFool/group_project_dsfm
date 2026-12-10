# What's in a Name?

**Time, Place and Recorded Sex in American First Names**

Data Science Methods for Management · HEC Lausanne · Group AJ

**Group members:** Komivi Assiamua, Selorm Fiadonu, Carles González Saña,
Héctor Honrubia Gonzalez.

We study how American first names vary across time, states and recorded sex.
The research questions concern popularity life cycles, geographical differences
and changes in name–sex associations.

## Report and reference documents

- **Final report:** [HTML](reports/final_AJ/final_AJ.html) · [PDF](reports/final_AJ/final_AJ.pdf) · [Quarto source](reports/final_AJ/final_AJ.qmd)
- **Project update:** [HTML](reports/update_AJ/update_AJ.html) · [PDF](reports/update_AJ/update_AJ.pdf) · [Quarto source](reports/update_AJ/update_AJ.qmd)
- [Data dictionary](reports/project_proposal/data_dictionary.md): fields, preparation rules and limitations.
- [Course requirements](reports/project_proposal/course_requirements.md): deadlines, submission formats and marking rubric.
- [Project proposal](reports/project_proposal/project_proposal.pdf).

## Data and analysis

| Dataset | Period | Files | Records |
|---|---|---:|---:|
| National | 1880–2025 | 146 | 2,181,032 |
| State, including DC | 1910–2025 | 51 | 6,696,687 |

The final report answers all three research questions with exploratory
analysis, k-means clustering of popularity life cycles, ridge regression
on name spelling and hierarchical clustering of state naming profiles.

Raw and processed data are excluded from Git. Download the
[SSA national](https://www.ssa.gov/oact/babynames/names.zip) and
[state](https://www.ssa.gov/oact/babynames/state/namesbystate.zip) archives;
preserve their documentation and place the extracted files here:

```text
data/raw/national/names/yobYYYY.txt
data/raw/state/XX.TXT
```

National files directly under `data/raw/national/` are also supported.
Keep raw files unchanged. Missing published records are not automatically
zero, and national counts must not be added to state counts.

## Run the project

Use Python 3.12 and select the project `.venv` as the notebook kernel.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab
```

On Windows, create the environment with `py -3.12 -m venv .venv` and activate
it with `.venv\Scripts\Activate.ps1`.

Run these notebooks in order, with `notebooks/` as the working directory for
each kernel. The notebook paths are relative to that directory.

1. [00_setup.ipynb](notebooks/00_setup.ipynb): display the environment and paths.
2. [01_state_preparation.ipynb](notebooks/01_state_preparation.ipynb): load, inspect and prepare both datasets.
3. [02_state_eda.ipynb](notebooks/02_state_eda.ipynb): exploratory analysis for the **project update**; generates the update's seven figures and supporting tables.

The **final analysis** (EDA, k-means, ridge regression, hierarchical
clustering and the name–sex tests) is not in a separate notebook: it lives in
[final_AJ.qmd](reports/final_AJ/final_AJ.qmd), next to the text it supports,
so every number in the report is computed by the code beside it.

Prepared CSVs go to `data/processed/`; figures and result tables go to
`reports/update_AJ/`. With [Quarto](https://quarto.org/) installed, render the report
from the repository root:

```bash
quarto render reports/update_AJ/update_AJ.qmd
```

The final report runs its own analysis code (folded in the HTML, hidden in
the PDF). After running `01_state_preparation.ipynb`, activate the `.venv`
and render it; this creates both `final_AJ.html` and `final_AJ.pdf`:

```bash
quarto render reports/final_AJ/final_AJ.qmd
```
