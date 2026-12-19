# ADMET-Bench

**Molecular representation benchmarking under chemical distribution shift**  
Independent computational research portfolio | Harjot Kaur

## Research question
How do classical molecular ML models generalize across random, scaffold-group and original challenge partitions? Four experimentally measured ADME endpoints are evaluated; toxicity is not included.

## Key findings
- 7,608 structures, four endpoints and 280 model evaluations. All 28 endpoint/split/seed partitions passed exact-structure separation checks; all 12 scaffold splits had zero scaffold overlap.
- LogD showed the strongest observed challenge performance (combined XGBoost: MAE 0.554, R² 0.503).
- HLM clearance remained difficult (lowest challenge MAE 26.74, R² −0.008), illustrating limitations of retrospective molecular prediction.
- No single representation or algorithm was best across all endpoints. Challenge rankings are descriptive, not independent confirmation of a selected model.

![LogD benchmark](figures/0_benchmark.png)

![LogD parity plot](figures/0_parity.png)

## Repository layout
- `ADMET_Bench.ipynb`: standalone Colab notebook, dataset revision pinned.
- `requirements.txt`: versions recorded in the completed run.
- `results/`: original exported tables, predictions, split assignments and additional split audit.
- `figures/`: original figures from the completed run.

## Reproducibility and interpretation
Upload the notebook to Google Colab, select CPU and run all cells. The original run was executed by the author; the packaged notebook pins the recorded dataset revision and has not been rerun after that change. The notebook exports a fresh results archive. GroupShuffleSplit holds out approximately 20% of scaffold groups, not necessarily 20% of molecules. Units and assay censoring have not been independently verified; metrics are reported on the source numeric scale. The public holdout is retrospective. No prospective validation or statistical significance is claimed.

## Data attribution
OpenADMET–ExpansionRx, DOI [10.57967/hf/9687](https://doi.org/10.57967/hf/9687), CC BY 4.0 as recorded in the original notebook. Exported tables contain source structures and measured values. See the dataset page for terms and attribution. No institutional data or code are used in this notebook. A code license should be selected by the author before public release.

## Reproduce
Open the notebook in Colab, select CPU, Run all. Dataset revision: 6b898ccc43d10d25b230fb09e22a6e30c30022b5. Package versions in provenance.json.

## Dataset
OpenADMET–ExpansionRx, DOI 10.57967/hf/9687, CC BY 4.0. https://huggingface.co/datasets/openadmet/openadmet-expansionrx-challenge-data

## Methods
Fixed median, Ridge, RF and XGB models; 2D descriptors, Morgan and combined features; three random and scaffold-group splits; original challenge holdout. Exact duplicate aggregation and cross-partition overlap removal.

## Observed challenge results (MAE; reported scale)

### Caco-2 Permeability Papp A>B
- XGB / descriptors: MAE 4.99; RMSE 6.428; R² 0.100; n=1616
- XGB / combined: MAE 5.453; RMSE 6.698; R² 0.023; n=1616
- RF / descriptors: MAE 5.48; RMSE 6.787; R² -0.003; n=1616
- RF / combined: MAE 5.664; RMSE 6.907; R² -0.039; n=1616
- Ridge / descriptors: MAE 6.624; RMSE 8.396; R² -0.536; n=1616
- Median / none: MAE 6.904; RMSE 7.817; R² -0.331; n=1616
- RF / morgan: MAE 7.938; RMSE 9.282; R² -0.877; n=1616
- XGB / morgan: MAE 8.178; RMSE 9.664; R² -1.034; n=1616
- Ridge / morgan: MAE 11.23; RMSE 15.04; R² -3.924; n=1616
- Ridge / combined: MAE 14.19; RMSE 21.44; R² -9.017; n=1616
### HLM CLint
- RF / morgan: MAE 26.74; RMSE 43.52; R² -0.008; n=782
- Median / none: MAE 27.76; RMSE 48.48; R² -0.252; n=782
- XGB / morgan: MAE 29.35; RMSE 48.62; R² -0.259; n=782
- RF / combined: MAE 30.59; RMSE 46.6; R² -0.157; n=782
- XGB / combined: MAE 35.21; RMSE 56.82; R² -0.719; n=782
- Ridge / descriptors: MAE 35.61; RMSE 48.04; R² -0.229; n=782
- RF / descriptors: MAE 44.99; RMSE 64.4; R² -1.208; n=782
- XGB / descriptors: MAE 47.2; RMSE 80.53; R² -2.453; n=782
- Ridge / combined: MAE 82.85; RMSE 106.8; R² -5.069; n=782
- Ridge / morgan: MAE 85.54; RMSE 110.5; R² -5.501; n=782
### KSOL
- Ridge / morgan: MAE 88.82; RMSE 108.8; R² 0.100; n=2170
- XGB / morgan: MAE 89.89; RMSE 103.1; R² 0.192; n=2170
- XGB / combined: MAE 91.89; RMSE 107.7; R² 0.118; n=2170
- RF / morgan: MAE 94.19; RMSE 106.2; R² 0.142; n=2170
- RF / combined: MAE 96.51; RMSE 108.5; R² 0.104; n=2170
- Ridge / combined: MAE 96.62; RMSE 119.7; R² -0.089; n=2170
- XGB / descriptors: MAE 98.96; RMSE 112.7; R² 0.034; n=2170
- RF / descriptors: MAE 100.2; RMSE 111.9; R² 0.048; n=2170
- Median / none: MAE 120.9; RMSE 125.4; R² -0.196; n=2170
- Ridge / descriptors: MAE 123.2; RMSE 148.1; R² -0.669; n=2170
### LogD
- XGB / combined: MAE 0.5541; RMSE 0.7322; R² 0.503; n=2270
- RF / combined: MAE 0.585; RMSE 0.7685; R² 0.453; n=2270
- XGB / morgan: MAE 0.6049; RMSE 0.8117; R² 0.389; n=2270
- Ridge / combined: MAE 0.6361; RMSE 0.9124; R² 0.229; n=2270
- RF / descriptors: MAE 0.6566; RMSE 0.8476; R² 0.334; n=2270
- RF / morgan: MAE 0.6582; RMSE 0.8702; R² 0.298; n=2270
- XGB / descriptors: MAE 0.6594; RMSE 0.852; R² 0.327; n=2270
- Ridge / morgan: MAE 0.674; RMSE 0.8954; R² 0.257; n=2270
- Ridge / descriptors: MAE 0.7472; RMSE 0.9536; R² 0.157; n=2270
- Median / none: MAE 0.812; RMSE 1.039; R² -0.000; n=2270

## Limitations
Retrospective public holdout, fixed hyperparameters, no prospective validation, no salt/tautomer normalization, possible assay censoring and missing-not-at-random labels, scaffold split is not a temporal split. Metrics across endpoints have different scales. Repeated split SD is descriptive.

## Outputs
metrics.csv, predictions.csv.gz, splits.csv, summary.csv, paired_split_differences.csv, audit and figures. Review skipped.csv. No claim of superiority without reviewing results.
### Compressed predictions
The full prediction table is stored losslessly as `results/predictions.csv.gz` to accommodate browser upload limits. Read it with `pandas.read_csv("results/predictions.csv.gz")`. The notebook generates the original uncompressed CSV.

## License

The original project code is released under the MIT License. The source dataset remains subject to its original licensing and attribution requirements.
