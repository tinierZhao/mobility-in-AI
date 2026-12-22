# Knowledge Distance, Selective Absorption, and Researcher Mobility in AI

## Overview

When researchers change institutions, which parts of their earlier work appear in their new collaborations? A computer vision researcher might bring an unfamiliar method to a familiar task. The same move could also lead to work on a task that neither side has studied before.

We examine **77,044 institutional moves by 76,418 researchers** in artificial intelligence. We trace methods, tasks, and datasets across publications and link subsequent papers to SciSciNet v2.

- **RQ1.** How does pre-move knowledge distance relate to the knowledge that appears in a team's later work?
- **RQ2.** Does this relationship vary with the breadth of the incoming researcher's prior work?
- **RQ3.** How do different forms of knowledge use relate to disruption, novelty, and citation impact?

Three findings stand out.

- The share of team papers combining knowledge from both sides averaged **6.53%** in the closest distance quintile and **0.51%** in the most distant quintile.
- Entities unfamiliar to both sides accounted for **80.20%** of subsequent distinct entities in the closest quintile and **91.03%** in the most distant quintile.
- Combining knowledge from both sides was associated with modestly higher novelty and a greater likelihood of a top-decile paper. A larger share of new-to-both entities was associated with a higher disruption percentile.

[Reproduce all five figures](code/00_reproduce_figures.ipynb) · [Browse the analysis notebooks](code/) · [Inspect the plotted values](figures/source/)

## Research Framework

1. **Identify moves.** We reconstruct annual institutional affiliations from publication bylines. The first observed year at the destination defines the move year, $t$.
2. **Build knowledge profiles.** We extract methods, tasks, and datasets from AI abstracts using HGERE. We normalize entity names and compare the researcher's earlier work with the prior work of collaborators identified at the destination.
3. **Trace subsequent work.** We classify the entities in team publications, then examine the scientific outcomes of papers on which the mover lists the destination affiliation.

## Dataset

**Table 1. Mobility events by first observed year at the destination**

| Period | Moves | Researchers within period |
|:---|---:|---:|
| 1980–1999 | 286 | 286 |
| 2000–2012 | 9,423 | 9,415 |
| 2013–2017 | 11,748 | 11,748 |
| 2018–2023 | 55,587 | 55,587 |
| **All periods** | **77,044** | **76,418** |

The earliest observed move is in 1982. Researchers can move in more than one period. The final row counts each researcher once across the entire sample. The earliest period contains few observations, so its rankings are particularly sensitive to individual moves.

<p align="center">
  <img src="figures/fig1_knowledge_portfolios.png" width="950" alt="Methods, tasks, and datasets in pre-move publications across four periods. Convolutional neural networks, object detection, and ImageNet lead their respective categories in 2018–2023.">
</p>
<p align="center"><strong>Figure 1.</strong> Knowledge in researchers’ pre-move publications. Each entity counts at most once per move. Bars show moves per 1,000 within each period.</p>

### Whose publications enter the analysis?

We identify direct collaborators through papers on which the incoming researcher lists the destination institution. The historical team profile uses earlier destination-affiliated papers by these collaborators, excluding the mover. We use the five years preceding the move, $t-5$ through $t-1$, for both historical profiles.

The intended follow-up runs from $t$ through $t+4$. Two publication sets answer different questions.

| Analysis | Papers included | Unit of observation |
|:---|:---|:---|
| Team knowledge use | Destination-linked team papers, including collaborations with the mover and papers without the mover | One record per move |
| Scientific outcomes | Papers on which the mover lists the destination affiliation | One record per move–paper pair |

A paper linked to two moves contributes two records. The team measures capture both joint production and subsequent work by collaborators. They cannot isolate adoption by established team members working independently.

## Methodology

### Pre-move knowledge distance

We use SPECTER embeddings of entity names. For each entity in the mover's profile, we find the closest match in the team's profile by cosine similarity. We average these matches using square-root frequency weights and repeat the calculation in the opposite direction.

$$
D_e = 1 - \frac{S(M_e,T_e) + S(T_e,M_e)}{2}
$$

Here $M_e$ and $T_e$ denote the mover and team profiles for event $e$. The matching step uses up to 80 mover entities and 120 team entities. Higher values of $D_e$ indicate less similar portfolios.

### Three measures of knowledge use

**Table 2. Definitions of the event-level outcomes**

| Measure | Numerator | Denominator |
|:---|:---|:---|
| New-to-both entity share | Distinct subsequent entities absent from both historical profiles | Distinct entities in subsequent team papers |
| Imported entity share | Distinct subsequent entities previously used by the mover but absent from the team's history | Distinct entities in subsequent team papers |
| Dual-anchor paper share | Subsequent team papers containing both an imported entity and an entity from the team's history | Subsequent team papers |

For example, suppose a mover previously used a method that the team had never used. A later paper applying that method to a task the team already studied counts as a **dual-anchor paper**. The method also counts toward the **imported entity share**. The three percentages therefore do not sum to 100%.

## Results

### 1. Distance and subsequent knowledge use

Across the five distance quintiles, the share of entities new to both sides rises steadily. Imported entities and dual-anchor papers become less common. The latter pattern is especially pronounced between the two closest quintiles.

<p align="center">
  <img src="figures/fig2_knowledge_distance.png" width="950" alt="Across increasing distance quintiles, the new-to-both share rises and both the imported and dual-anchor shares decline.">
</p>
<p align="center"><strong>Figure 2.</strong> Mean event-level shares by pre-move knowledge distance, from the closest quintile (Q1) to the most distant (Q5).</p>

**Table 3. Mean shares by distance quintile**

| Measure | Q1 | Q2 | Q3 | Q4 | Q5 | Q5 − Q1 |
|:---|---:|---:|---:|---:|---:|---:|
| New to both | 80.20% | 84.25% | 86.71% | 88.75% | 91.03% | +10.82 pp |
| Imported | 3.66% | 3.26% | 2.95% | 2.74% | 2.41% | −1.25 pp |
| Dual anchor | 6.53% | 3.52% | 2.07% | 1.08% | 0.51% | −6.03 pp |
| Moves | 15,409 | 15,409 | 15,408 | 15,409 | 15,409 | |

*Note.* Differences are calculated from unrounded [quintile means](figures/source/quintiles.csv) and reported in percentage points.

### 2. Regression estimates

We estimate a separate ordinary least squares model for each event-level share. The year-adjusted specification is

$$
Y_e = \alpha + \beta D_e + \mathbf{X}_e^{\prime}\gamma + \lambda_{t(e)} + \varepsilon_e
$$

The event controls account for cross-country mobility and the scale of the publication and knowledge portfolios. The coefficients retain their signs across all six specifications, including the restriction to events with at least two subsequent papers.

<p align="center">
  <img src="figures/fig3_robustness.png" width="950" alt="Distance has a positive coefficient for new-to-both entities and negative coefficients for imported entities and dual-anchor papers in all six models.">
</p>
<p align="center"><strong>Figure 3.</strong> Distance coefficients and 95% confidence intervals across six specifications. Each panel has its own horizontal scale.</p>

<details>
<summary><strong>Table 4. Distance coefficients by model specification</strong></summary>

| Specification | New to both | Imported | Dual anchor | Moves |
|:---|---:|---:|---:|---:|
| 1. Unadjusted | 0.9083 (0.0129) | −0.1094 (0.0078) | −0.4844 (0.0089) | 77,044 |
| 2. Event controls | 0.3924 (0.0159) | −0.0940 (0.0097) | −0.3132 (0.0111) | 77,044 |
| 3. Year fixed effects | 0.4013 (0.0159) | −0.0922 (0.0097) | −0.3137 (0.0111) | 77,044 |
| 4. Destination-country fixed effects | 0.3597 (0.0160) | −0.0683 (0.0099) | −0.2951 (0.0111) | 77,044 |
| 5. Destination-clustered errors | 0.4013 (0.0175) | −0.0922 (0.0102) | −0.3137 (0.0120) | 77,044 |
| 6. At least two subsequent papers | 0.3269 (0.0130) | −0.0683 (0.0069) | −0.2810 (0.0091) | 71,243 |

*Note.* Shares are on a 0–1 scale. Parentheses contain standard errors. Model 5 clusters by destination institution. [Full estimates](figures/source/robustness.csv).

</details>

### 3. Breadth of prior knowledge

We split movers at the sample median of five distinct pre-move entities. In the closest quintile, the mean dual-anchor share was **7.85%** for movers with at least five entities and **2.19%** for those with fewer. In the most distant quintile, the corresponding shares were **0.74%** and **0.42%**.

<p align="center">
  <img src="figures/fig4_knowledge_breadth.png" width="950" alt="The gap in dual-anchor paper shares between higher- and lower-breadth movers narrows as distance increases.">
</p>
<p align="center"><strong>Figure 4.</strong> Unadjusted means by pre-move distance and breadth of the mover's knowledge portfolio.</p>

### 4. Scientific outcomes of subsequent papers

We link papers to SciSciNet v2. We rank disruption scores across unique matched papers before linking the percentiles back to events. We measure novelty as the negative of the tenth-percentile atypicality z-score. A paper qualifies as a top-decile hit if it meets the citation threshold in any assigned level-1 field for its publication year.

Each model includes one knowledge measure at a time. We adjust for event and paper characteristics, publication year, and primary field. The second specification adds pre-move distance. Standard errors are clustered by mobility event.

<p align="center">
  <img src="figures/fig5_paper_outcomes.png" width="950" alt="After adjusting for distance, new-to-both and imported shares have opposite associations with disruption. The dual-anchor share has small positive associations with novelty and top-decile citation status.">
</p>
<p align="center"><strong>Figure 5.</strong> Standardized coefficients and 95% confidence intervals. Blue diamonds include pre-move distance. One, two, and three stars indicate p &lt; 0.10, 0.05, and 0.01, respectively.</p>

<details>
<summary><strong>Table 5. Standardized associations after adjusting for pre-move distance</strong></summary>

| Measure | Disruption percentile | Novelty | Top-decile citation status |
|:---|---:|---:|---:|
| New to both | 0.0471 (0.0030) | 0.0048 (0.0032) | 0.0000 (0.0026) |
| Imported | −0.0278 (0.0029) | −0.0009 (0.0030) | −0.0001 (0.0025) |
| Dual anchor | −0.0042 (0.0029) | 0.0107 (0.0027) | 0.0101 (0.0025) |
| Move–paper records | 264,090 | 189,050 | 264,090 |
| Unique papers | 220,541 | 156,142 | 220,541 |
| Moves | 69,898 | 58,625 | 69,898 |

*Note.* Each cell gives a coefficient from a separate model with its event-clustered standard error in parentheses. Both the focal measure and outcome are standardized within the outcome-specific sample. Coefficients for top-decile status are in standard deviation units. [Both specifications and confidence intervals](figures/source/paper_outcomes.csv).

</details>

## Interpretation and limitations

These estimates describe associations. Subsequent coauthorship determines which collaborators enter the team profile, and the researcher's observed affiliation change may differ from the date of an employment change.

- **Affiliation coverage.** In 31,192 moves, at least one historical team paper listed the destination through an author other than the relevant collaborator. A paper-level affiliation cannot establish that every collaborator was already based there.
- **Follow-up.** The publication data extend through 2024. For 37,942 moves, the intended five-year window extends beyond that endpoint. Shorter follow-up leaves less time to observe knowledge use.
- **Knowledge coverage.** An entity classified as new to both sides is absent from the two observed histories. It may already be familiar elsewhere in the field.

## Code and Reproducibility

### Redraw the figures

Use Python 3.10 in a clean environment. From the repository root, run

```bash
python -m pip install -r requirements.txt
python -m jupyter lab code/00_reproduce_figures.ipynb
```

Run the notebook from top to bottom. It reads six small [aggregate tables](figures/source/) and writes five PNG files to `reproduced/`. The supplied [figures](figures/) remain unchanged. Font availability and export resolution can affect the rendering.

### Analysis notebooks

The following notebooks document the research workflow. They retain the original mix of Chinese and English comments. The figure notebook above runs independently of these steps.

| Stage | Notebook | Purpose |
|:---|:---|:---|
| 1 | [Entity normalization](code/entity_normalization_hgnn.ipynb) | Normalize HGERE predictions and cluster name variants |
| 2 | [Paper linkage](code/paper_entity_merge_analysis.ipynb) | Join entity sets to bibliographic records |
| 3 | [Mobility histories](code/researcher_mobility_trends.ipynb) | Identify moves and construct publication windows |
| 4 | [Similarity benchmarks](code/mobility_entity_similarity_placebo.ipynb) | Explore post-move similarity against random teams and cache entity vectors |
| 5 | [Pre-move distance](code/mobility_pre_distance_similarity.ipynb) | Compare historical profiles using matching and embedding measures |
| 6 | [Knowledge portfolios](code/mobility_carried_knowledge_atlas.ipynb) | Rank pre-move entities within each period |
| 7 | [Distance and knowledge use](code/mobility_knowledge_distance_story_full.ipynb) | Analyze quintiles, model specifications, and knowledge breadth |
| 8 | [SciSciNet paper outcomes](code/mobility_entity_transfer_sciscinet_impact_Dpercentile_top10.ipynb) | Link papers to impact metrics and estimate pathway-specific regressions |

<details>
<summary><strong>Inputs for the full analyses</strong></summary>

The figure package contains aggregate results. Rebuilding individual records and refitting the models requires additional data and preprocessing outside this repository.

- The normalization notebook expects HGERE prediction shards in `saves/HGERE_windows/` and dictionary files in `Dataset/normalization/`.
- The linkage and mobility notebooks expect a project-specific OpenAlex extract at `data/ai_papers.pkl`. Only load pickle files from a trusted source.
- The distance analysis uses `data/entity_normalization_full/`, event windows, the SPECTER cache, and precomputed event measures under `data/mobility_analysis/`. The exploratory similarity notebook defaults to 5,000 events. The reported results use the full event sample.
- The paper analysis uses a SciSciNet paper extract or `sciscinet_papers.parquet` under `data/SciSciNet_v2/`. Set the `SCISCINET_DIR` environment variable to use another location. The analysis also requires matched field and top-decile files under `data/mobility_analysis/sciscinet_impact_link/`.
- The analysis notebooks use additional packages including SciPy, statsmodels, tqdm, PyArrow, seaborn, openpyxl, PyTorch, and Transformers. The included requirements file covers figure reproduction.

</details>

## Resources

- [OpenAlex](https://openalex.org/) — publication metadata and institutional affiliations
- [HGERE](https://arxiv.org/abs/2310.17238) — entity and relation extraction
- [SPECTER](https://huggingface.co/allenai/specter) — semantic representations used for entity matching
- [SciSciNet v2](https://huggingface.co/datasets/Northwestern-CSSI/sciscinet-v2) — publication-level scientific outcomes

## Citation

If you use the notebooks or aggregate results, please cite *Knowledge Distance, Selective Absorption, and Researcher Mobility in AI* and include the repository URL and commit identifier for the version you used.
