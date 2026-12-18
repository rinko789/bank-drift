# Does a bank marketing model survive the financial crisis?

Semester project, Advanced Data Analytics, HEC Lausanne, autumn 2026.
Author: Omar Jebril Oueslati.

## Research question

Does a model trained on the 2008 telemarketing calls of a Portuguese bank still predict
term-deposit subscriptions on the 2009–2010 calls, after the Euribor rate collapsed?
And does a flexible model (random forest) lose more performance than a simple one
(logistic regression)?

**Design.** The calls are cut into four time blocks (2008, Mar–May 2009, Jun–Dec 2009, Mar–Nov 2010).
Models are trained at three dates (end of 2008, end of May 2009, end of 2009), each time on every call
known at that date, and tested on every later block. This shows how long a model trained before the
crisis stays useful, and how much updating it helps.

## Data

`data/raw/bank-additional-full.csv`: Bank Marketing data set (41,188 calls, May 2008 to
November 2010), UCI Machine Learning Repository, https://doi.org/10.24432/C5K306.
Licence: Creative Commons Attribution 4.0 (CC BY 4.0).

Moro, S., Cortez, P. and Rita, P. (2014). A Data-Driven Approach to Predict the Success of
Bank Telemarketing. *Decision Support Systems*, 62, 22–31.

## Repository layout

```
data/raw/          original file, unchanged
data/processed/    data with reconstructed dates and periods (notebook 01), model predictions (notebook 03)
notebooks/         one notebook per stage, run in numeric order
src/data_utils.py  shared code: loading, date reconstruction, period boundaries
src/modelling.py   shared code: time blocks, training windows, features, model definitions
figures/           figures used in the paper (made by the notebooks)
results/           tables used in the paper (made by the notebooks)
paper/main.tex     LaTeX source of the paper (SIAM article class)
paper.pdf          the research paper
```

## The paper

`paper.pdf` is the research paper. Its source is `paper/main.tex`. To rebuild it, open the course SIAM
template on Overleaf, upload `main.tex` and the three PDF files of `figures/` into a folder named
`figures`, and compile. Every figure and table in the paper is produced by the notebooks.

## How to run

From the root of the repository (the `bank-drift` folder):

```
pip install -r requirements.txt
```

This also installs the shared code in `src/` as a small package (see `pyproject.toml`), so the notebooks
can import it whatever folder Jupyter is started from.

Then run the notebooks in order, each from top to bottom in a fresh kernel:

| Notebook | Stage | Produces |
|---|---|---|
| `01_prepare_data.ipynb` | load, check, rebuild dates, assign periods, drop `duration` | `data/processed/bank_with_dates.csv` |
| `02_explore_time.ipynb` | exploration of the change over time | Figure 1, Tables 1–2 |
| `03_models.ipynb` | fit and tune logistic regression and random forest at three dates | Table 3, `data/processed/predictions.csv` |
| `04_evaluate.ipynb` | evaluate every model on the later blocks (ROC-AUC with bootstrap intervals, PR-AUC, predicted vs real rate) | Tables 4–6, Figures 2–3 |

Running time on the course Nuvolos workspace (1 CU), measured on 16 December 2026: about five minutes in
total. Notebooks 01 and 02 take a few seconds each, notebook 03 about 4 min 40 s, notebook 04 about 20 s. No other resource is needed.

## Declaration of tools

This section is also reproduced in the appendix of the paper (Requirements 4.5(9), 5.2 and 6.6).

**Claude (Anthropic)** — generative AI assistant, used through claude.ai and Claude Code.

1. **Initial version of the repository.** Claude generated the first version of all six project files at the
   student's request: `README.md`, `requirements.txt`, `.gitignore`, `src/data_utils.py`,
   `notebooks/01_prepare_data.ipynb` and `notebooks/02_explore_time.ipynb`. Claude later added `pyproject.toml`
   and `src/__init__.py`, so that the notebooks also run on Nuvolos, where Jupyter starts in another folder. This includes the data loading,
   the reconstruction of the year of each call, the definition of the four time periods, the removal of
   `duration`, Figure 1 and Tables 1–2.
2. **Review and corrections (commits authored by "Claude" in the history).** Claude re-ran both notebooks from
   a fresh clone, corrected inaccurate statements in their text (months with no calls, the description of
   the validation period, the date the Euribor fell below 1%), changed Figure 1 so that its lines break at
   months with no calls, added a check for duplicate rows and a table of the macro-economic variables in
   the training period, and saved the notebooks with their outputs.
3. **Modelling (notebook 03 and `src/modelling.py`).** After the first version of notebook 03 showed that
   a model trained on 2008 performs at chance level even before the crisis, Claude proposed the
   expanding-window design (training at three dates), which the student chose. Claude wrote
   `src/modelling.py` and `notebooks/03_models.ipynb`; the choice of columns (leaving out the earlier-campaign
   columns at first, then `pdays` and `month`; keeping the economic columns with a version without them)
   was discussed with and decided by the student. Claude also wrote `notebooks/04_evaluate.ipynb`
   (scores, bootstrap intervals, Tables 4–6 and Figures 2–3).
4. **Interpretation text.** Claude drafted the interpretation of the client-mix table (last cell of
   `notebooks/02_explore_time.ipynb`) and the commentary on Figure 1.
5. **Commentary on the results (notebooks 03 and 04).** At the student's request, Claude wrote these
   text cells of `notebooks/04_evaluate.ipynb`: the paragraph "Reading of Table 4", the paragraph
   "Comparison of Tables 4 and 5", the paragraph "Reading of Figure 3" (end of section 5), and the whole of
   section 6, "Summary for the paper". The paragraph "Reading of Table 3" in `notebooks/03_models.ipynb`
   was written by the student from a draft by Claude, then corrected by Claude for language and figures.
6. **The paper (`paper.pdf`, `paper/main.tex`).** At the student's request, Claude wrote the text of the
   paper, including the literature review and the LaTeX tables, from the results of the notebooks, and
   compiled it with the SIAM article class of the course template. For this, Claude also added to
   `notebooks/04_evaluate.ipynb` a cell that computes how far the later Euribor values lie from the 2008
   values, which the paper cites. The research question and the data were chosen by the student in the
   approved proposal.

The data set is not AI-generated: it is the original UCI file cited above. No code was taken from other
repositories, forums or students. The student remains responsible for all submitted work (Requirement 5.4).
