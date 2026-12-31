# Two Ways to Get a Zero

**Household Finance Lab · Project 1 · 2024 NFCS Investor Survey**

First released August 2026. Text revised December 2026.

Wrong answer: zero. Don't know: zero. Same score — but are they telling us the same thing?

Among investors who answered the same number of knowledge questions correctly, each additional "don't know" in place of a wrong answer was associated with about a **4.7 percentage-point lower probability** of accepting an investment promising a guaranteed, risk-free 25% annual return (95% CI: 3.4 to 5.9; 2,796 respondents). Estimated directly as a one-answer swap among respondents with at least one wrong answer, the figure is the same: 4.7 points (95% CI: 3.4 to 6.0).

**How far it holds:** the estimate stayed between 4.0 and 4.7 points across the primary and auxiliary-measure sensitivity specifications. A separate Yes-versus-No analysis, which excludes respondents who answered "don't know" to the offer, gave a smaller 2.9 points (95% CI: 1.3 to 4.6; 1,828 respondents).

**Where the difference goes:** in the primary model, most of the lower probability of "yes" appears as a higher probability of answering "don't know" to the offer (3.8 points; 95% CI: 2.7 to 4.8). The increase in "no" was 0.9 points, and its interval included zero (95% CI: −0.3 to 2.1).

**What it does not show:** why respondents select "don't know," that "don't know" is inherently beneficial, or that changing how people answer would improve their judgment. Nobody was assigned to say "I don't know." The outcome (G43) is a stated intention in response to a hypothetical proposition; it is not a measure of actual fraud victimization or real-world investment behavior.

📖 [**Read the story**](docs/empirically-yours-01-two-ways-to-get-a-zero.md) (Empirically Yours №1) · 🔁 [**Reproduce it**](#reproduce-it) · 📎 [**Cite it**](CITATION.cff)

> **Research status:** exploratory analysis of observational data. **Not peer reviewed.** The expectation was formalized after a related result was already known, and this is documented rather than obscured. See [`ANALYTICAL-DECISIONS.md`](ANALYTICAL-DECISIONS.md).

---

## Methodological lesson

**Check what a score throws away.** A knowledge score counts correct answers, so a wrong answer and a "don't know" both count as zero. Here they were not interchangeable: they were associated with different judgments, and out of sample the wrong-answer count alone captured most (about 90%) of what the full correct/don't-know composition added to prediction. Before collapsing response categories into one score, check whether the categories carry different information.

## What this study supports

Among Investor Survey respondents with the same number of correct quiz answers, replacing an incorrect response with a "don't know" is associated with a lower probability of accepting the implausible proposition. The association remained across the inferential specifications examined, though it was smaller in the Yes-versus-No analysis, and across every defensible construction of the auxiliary non-quiz DK control.

The predictive analysis adds a different result. Out of sample, the number of wrong answers alone captured most (about 90%) of the improvement in discrimination that the full correct/DK response composition added over demographics, though overall discrimination remained modest. For this judgment, a correct-answer total alone discards useful information about whether the remaining responses were wrong or "don't know." That does not mean "don't know" should receive credit as demonstrated knowledge.

## What changed along the way

Three interpretations were revised during this project, and all three are documented rather than quietly dropped:

- a nested-model result that turned out to depend on the order variables were entered;
- a coefficient read as though it were a marginal effect;
- an auxiliary index whose item list was anchored on an earlier version rather than derived from a stated rule.

The third prompted a full measurement audit. The central result survived it.

## What's here

| File | What it is |
|---|---|
| [`docs/empirically-yours-01-two-ways-to-get-a-zero.md`](docs/empirically-yours-01-two-ways-to-get-a-zero.md) | The readable write-up: what we asked, what we found, and where we were wrong |
| [`CODEBOOK.md`](CODEBOOK.md) | Every variable used, answer keys, derived measures, and how to rebuild them in R, SPSS, or Python |
| [`ANALYTICAL-DECISIONS.md`](ANALYTICAL-DECISIONS.md) | Every consequential choice, its alternative, and whether the number changed — including three interpretations we discarded |
| [`docs/workflow.md`](docs/workflow.md) | One-page map from the two source datasets through Stata inference, Python prediction, measurement sensitivity, and the next experiment — including a [diagram of the pipeline as files](docs/etl-pipeline.svg) |
| [`LITERATURE.md`](LITERATURE.md) | Who established what before us, on what data, and what remains open. A living map: entries carry verification markers |
| [`data/README.md`](data/README.md) | Where to get the source data, what the build expects, how to verify your build |
| [`docs/nonquiz-dk-sensitivity-interpretation.md`](docs/nonquiz-dk-sensitivity-interpretation.md) | Measurement audit of the auxiliary DK control, undertaken after we found the original was under-specified |
| [`docs/REPRODUCTION-STATUS.md`](docs/REPRODUCTION-STATUS.md) | The end-to-end verification run: what reproduced, to what tolerance, and the one table it corrected |

## Repository layout

```
code/      Build, analysis, prediction, and sensitivity scripts, in run order
data/      Where you place the FINRA source files. Nothing is redistributed here
docs/      Write-up, workflow map, measurement audit, item audit table
output/    Aggregate result tables. Built datasets land here and stay gitignored
logs/      Stata run logs from the build and analysis, committed as receipts
```

All scripts resolve their paths relative to the repository root. Run them from
the root and nothing needs editing.

## Study workflow

```mermaid
flowchart TD
    A["<b>2024 NFCS Investor Survey</b><br/>N = 2,861"]
    B["<b>2024 NFCS State-by-State Survey</b><br/>N = 25,539"]
    C["<b>01_build.do</b><br/>Merge 1:1 on NFCSID<br/>Validation gate vs FINRA published figures<br/>Construct quiz tallies and outcome"]

    A --> C
    B --> C

    C --> D["Full built data<br/>N = 2,861"]
    C --> E["Strict analytic data<br/>N = 2,797<br/><i>quiz refusals dropped</i>"]

    D -.->|loose-sample robustness| F
    E --> F["<b>02_analyze.do</b><br/>Survey-weighted multinomial logit<br/>Average marginal effects<br/>Item audit, robustness, heterogeneity"]
    E --> G["Python common sample<br/>N = 2,783"]
    E --> H["<b>05_nonquiz_dk_sensitivity.py</b><br/>Measurement sensitivity of the<br/>auxiliary non-quiz DK control"]

    G --> I["<b>03_nested_prediction.py</b><br/>Repeated stratified 5-fold CV x 10"]
    G --> J["<b>04_symmetric_comparison.py</b><br/>Equal-sized model comparison"]

    F --> K["<b>Inferential result</b><br/>At a fixed number correct,<br/>substituting DK for a wrong answer is<br/><i>associated with</i> a lower probability<br/>of accepting G43"]
    I --> L["Out-of-sample evidence"]
    J --> L
    L --> M["<b>Predictive result</b><br/>The wrong-answer count alone captures<br/>most of the discrimination added by<br/>the full correct/DK composition"]
    H --> N["<b>Sensitivity result</b><br/>The P(Yes) association is stable across<br/>every non-quiz DK construction<br/>(30-item, 69-item, battery-balanced)"]

    K --> O["Joint interpretation"]
    M --> O
    N --> O

    O --> P["<b>Wrong and DK both score zero,<br/>but they do not carry the same information<br/>for judgment</b>"]

    P --> Q["<i>Empirically Yours</i><br/>Two Ways to Get a Zero"]
    P --> R["Next study<br/>Preregistered experiment"]

    classDef source fill:#e8eef5,stroke:#1f3a5f,stroke-width:1px,color:#12263a
    classDef code fill:#eaf0e6,stroke:#4a6b3a,stroke-width:1px,color:#22331a
    classDef data fill:#ffffff,stroke:#8a94a0,stroke-width:1px,color:#12263a
    classDef result fill:#f7f0e0,stroke:#8a6d1f,stroke-width:1px,color:#3d2f08
    classDef headline fill:#1f3a5f,stroke:#1f3a5f,stroke-width:1px,color:#ffffff
    classDef output fill:#ffffff,stroke:#1f3a5f,stroke-width:2px,color:#12263a

    class A,B source
    class C,F,H,I,J code
    class D,E,G data
    class K,L,M,N,O result
    class P headline
    class Q,R output
```

**How to read it.** The three branches answer different questions. Stata estimates the survey-weighted association; Python asks what predicts responses out of sample; the measurement-sensitivity branch asks whether the auxiliary non-quiz DK construction changes the inferential result. They complement one another, but none converts this observational study into a causal design.

The sample moves from 2,861 Investor Survey respondents to 2,797 after the strict quiz-refusal rule, 2,796 where valid G43 is required, and 2,783 for the common predictive comparison.

See [`docs/workflow.md`](docs/workflow.md) for the full workflow notes.

## Reproduce it

**Software.** Stata 19.0 or later (`01_build.do` and `02_analyze.do` declare `version 19.0`). Python 3.10+: `pip install -r code/requirements.txt`.

**Data.** Not included in this repository. Download the 2024 NFCS Investor Survey and State-by-State Survey from the [FINRA Investor Education Foundation](https://www.finrafoundation.org/nfcs-data-and-downloads), free and without registration, and place the `.dta` files in `data/`. Full instructions in [`data/README.md`](data/README.md).

**Run order,** from the repository folder:

```
do code/01_build.do                          # merge, construct, validate, freeze
do code/02_analyze.do                        # descriptives, item audit, models, robustness
python code/03_nested_prediction.py          # nested out-of-sample comparison
python code/04_symmetric_comparison.py       # symmetric response-composition diagnostic
python code/05_nonquiz_dk_sensitivity.py     # measurement sensitivity of the auxiliary control
python code/06_discrete_substitution.py      # literal one-answer swap vs. the average derivative
```

**Runtime.** The Stata scripts run in under two minutes. The Python scripts take roughly five, most of it in repeated cross-validation.

**How you know it worked.** `01_build.do` asserts its expected values in code and halts if the reconstruction drifts. A successful build reports a weighted mean correct of 5.33 against FINRA's published 5.3, male and female incorrect counts of 3.31 and 3.33 (both rounding to the published 3.3), 64 respondents with quiz refusals, and an analytic sample of 2,797. If the gate prints `VALIDATION GATE PASSED`, your build matches ours. The full verification run is recorded in [`docs/REPRODUCTION-STATUS.md`](docs/REPRODUCTION-STATUS.md).

## Authors

- **Lena Gan, PhD, CFP®, CIMA®**
- **Sara Kay** ([sarakay.me](https://sarakay.me))

AI tools assisted with the analysis. The research questions, design, interpretation and decisions are the authors' own. The authors ran all code and verified all results.

## Tell us we're wrong

Open an Issue on this repository, or email householdfinancelab@gmail.com. Corrections, failed reproductions, and "you've mischaracterized my paper" messages are all welcome — that's a large part of why the work is here.

## Using this work

Code: MIT. Written research and documentation: CC BY 4.0. See [`LICENSE`](LICENSE). No survey data are redistributed here; the NFCS belongs to the FINRA Investor Education Foundation.

Citation information is in [`CITATION.cff`](CITATION.cff), which GitHub renders as a "Cite this repository" button.
