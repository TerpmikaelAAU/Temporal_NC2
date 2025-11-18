## qPCR and Nanodrop Statistics (Neurospora and 3 Fungi × 3 Media)

Reproducible notebooks for RNA quality/quantity (Nanodrop) and RT-qPCR analyses. The workflows load raw Excel data, run appropriate non-parametric tests, compute post-hoc comparisons, and export results and figures.

### Repository structure
- `qPCR_Neurospora/`
  - `Data.xlsx`: Raw qPCR data (Ct values with factors: Substrate, Time, BioRep, TechRep, Gene).
  - `Results/`
    - `Data_analysis/RT_qPCR.xlsx`: ΔCt/ΔΔCt and fold change calculations.
    - `Data_analysis/RT_qPCR_adjusted_by_IPA_d6.xlsx`: Alternative scaling (IPA D6 reference).
    - `Figures/Foldchange_combined.png`: Final figure produced by the notebook.
  - `Statistics.ipynb`: Complete analysis and figure generation.
- `Nanodrop_Neurospora/`
  - `Nanodrop_data.xlsx`: Raw Nanodrop data (Concentration, 260/280, 260/230).
  - `Results/Nanodrop_results.xlsx`: Summary statistics.
  - `Statistics.ipynb`: Neurospora-specific Nanodrop analysis.
- `Nanodrop_3Fungi_3Media/`
  - `Nanodrop_data.xlsx`: Raw Nanodrop data across 3 fungi and 3 media.
  - `Results/Nanodrop_results_groupings.xlsx`: Summary statistics.
  - `Statistics.ipynb`: Cross-species/media Nanodrop analysis.
- `LICENSE`: Project license.

### What the notebooks do
- Normality checks (Shapiro–Wilk).
- Group comparisons with Kruskal–Wallis.
- Post-hoc Dunn tests with Bonferroni adjustment (via `scikit-posthocs`).
- qPCR:
  - Computes ΔCt (NC2 − BT), baseline ΔCt at D3, 2^-ΔΔCt fold change, and scaled fold change.
  - Alternative scaling using IPA as a stable reference at D6.
  - Saves processed matrices and generates a publication-ready combined figure with statistical annotations (Mann–Whitney + Bonferroni; `statannotations`).
- Nanodrop:
  - Summary stats by grouping factors (Time, Substrate; and 3 Fungi × 3 Media).
  - Optional bootstrap 95% CI for medians (configurable).

### Environment
Tested with Python 3.12.6. Core packages (as used in notebooks):
- pandas
- numpy
- matplotlib
- seaborn
- scipy
- scikit-posthocs
- statannotations
- openpyxl (Excel I/O)

Install (example):
```bash
python -m venv .venv
.venv\Scripts\activate  # Windows
pip install pandas==2.2.2 numpy==2.1.1 matplotlib==3.9.2 seaborn==0.13.2 scipy==1.14.1 scikit-posthocs==0.9.0 statannotations==0.7.2 openpyxl
```
Install (example_2 HPC):
```bash
mamba create -n qPCR_env python=3.12.6
conda activate qPCR_env
pip install -r Requirements.txt
```
### Reproducibility
1. Open each `Statistics.ipynb` in Jupyter/VS code or equivalent.
2. Ensure the current working directory is the project root so relative paths resolve (as in the notebooks).
3. Run all cells. Outputs will be written to the corresponding `Results/` folders.

Key outputs:
- qPCR processed tables:
  - `qPCR_Neurospora/Results/Data_analysis/RT_qPCR.xlsx`
  - `qPCR_Neurospora/Results/Data_analysis/RT_qPCR_adjusted_by_IPA_d6.xlsx`
  - `qPCR_Neurospora/Results/Data_analysis/Supplementary_2.xlsx` 
- qPCR figure:
  - `qPCR_Neurospora/Results/Figures/Foldchange_combined.png`
- Nanodrop summaries:
  - `Nanodrop_Neurospora/Results/Nanodrop_results.xlsx`
  - `Nanodrop_3Fungi_3Media/Results/Nanodrop_results__groupings.xlsx`

### Notes and assumptions
- Non-normal distributions → non-parametric tests are used throughout.
- Dunn post-hoc p-values are Bonferroni-adjusted.
- The combined qPCR figure relabels substrates to: BSG-A (`I`), BSG-B (`P`), BSG-C (`S`), BSG-D (`SB`). I=Indian plae ale, P=Pilsner, S=Stout, SB=microbrewery BSG.
- If Excel files are moved/renamed, update the paths in the notebooks accordingly.

### Citation
If you use or adapt these analyses, please cite this our article 'INSERT DOI' and the specific packages listed above.

### License
See `LICENSE` for details.
