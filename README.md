# PUSL-3123-Assessment-01
Image classification on the CIFAR-10 dataset with PyTorch: an MLP, a CNN, regularisation, and the effect of CNN width and depth.

## Structure

| File / Folder | Purpose |
|---|---|
| Foundation_Shared.ipynb | Shared code used by all four exercises |
| Exercise1_MLP.ipynb | Exercise 1: three-layer MLP |
| Exercise2_CNN.ipynb | Exercise 2: three-layer CNN, compared with the MLP |
| Exercise3_Regularisation.ipynb | Exercise 3: dropout and data augmentation, compared with the Exercise 2 CNN |
| Exercise4_Width_Depth.ipynb | Exercise 4: three widths and three depths of the CNN |
| data/ | CIFAR-10, downloaded by the notebooks on first run; not committed |
| results latest/ | Final results, model weights and figures for all four exercises |
| results/ | Older results from earlier runs |
| report/ | The report |

## Setup

```bash
pip install -r requirements.txt
```

The notebooks were run with PyTorch 2.14: Exercises 1-3 on a CPU, Exercise 4 on GPUs (Colab T4 and an RTX 2050 laptop).

## Run order

Run each notebook top to bottom (Restart and Run All), in this order:

1. Exercise1_MLP.ipynb: saves the MLP results that Exercise 2 reads.
2. Exercise2_CNN.ipynb: saves the CNN baseline that Exercise 3 loads.
3. Exercise3_Regularisation.ipynb: loads the Exercise 2 baseline from results latest/.
4. Exercise4_Width_Depth.ipynb: does not depend on Exercises 1-3.

Exercises 1-3 save to results latest/. Exercise 4 saves to results/, and its final files were copied to results latest/.

## Saved runs and retraining flags

Long runs are saved and loaded again instead of being retrained.

| Notebook | Flag | Current value | Effect |
|---|---|---|---|
| Exercise 2 | RUN_SEEDS | True | Loads the saved seed runs and trains any that are missing. False only loads them. |
| Exercise 3 | RUN_SEEDS | True | Loads the saved seed runs from ex3_runs.json and trains any that are missing. False only loads them. |
| Exercise 4 | RETRAIN_MODELS | False | Loads the saved seed 42 models. True retrains them and overwrites their files. |
| Exercise 4 | RUN_SEEDS | True | Trains the seed 1 and 2 runs that are not yet in ex4_seeds.json. False only loads them. |

Exercise 1 has no saved-run option and trains everything (about 1 h 20 min on a CPU).

## Group contributions

| Member | Implementation and experiments | Analysis and report writing |
|---|---|---|
| 10965315 - Sanuthi Weerasinghe | Built the shared foundation used by all four notebooks (seeded split, normalisation, data loaders, training, evaluation and plotting functions) as part of Exercise 1, and implemented Exercise 1 (MLP classifier) with its learning-rate search and five-seed check. Analysed overfitting and per-class errors to set the baseline for the CNN. | Wrote the Exercise 1 section (MLP results and analysis) and the shared experimental setup section (data partitions, preprocessing and learning-rate selection). |
| 10965284 - Yatagama Nethkini | Designed, implemented and ran Exercise 2 (CNN classifier): the learning-rate search, a five-seed repeatability check, and the MLP vs CNN comparison, including a same learning-rate check, filter and feature map visualisations and a per-class confusion analysis. Extended Exercise 4 with a three-seed check (training seeds 1 and 2), selected the model by highest mean validation accuracy, and reran the final test evaluation and figures. | Designed the report structure and wrote the Exercise 2 section, Introduction, Conclusion and References. Coordinated, edited and formatted the final report, and verified all results against the saved outputs. |
| 10965236 - Modara Induwara | Implemented Exercise 3 (regularisation and generalisation), using the Exercise 2 CNN as the baseline to test dropout and data augmentation separately and in a combined model. Compared dropout and augmentation with the baseline over five seeds, analysed the train-test gap and variation between seeds, and compared per-class test recall. Set up the GitHub repository, wrote the initial README and reviewed and merged pull requests. | Wrote the Exercise 3 section, analysing how dropout and data augmentation affected generalisation, the train-test gap and per-class accuracy. |
| 10965297 - Rathnayaka Rathnayaka | Implemented Exercise 4 (effect of network width and depth), building and training CNNs with three widths (small, medium and large) and three depths (shallow, medium and deep), where the medium-width model also serves as the shallow-depth model. Compared validation accuracy against parameter count to analyse the trade-off between accuracy and model complexity, and examined overfitting in the training and validation curves. | Wrote the Exercise 4 section, comparing how width and depth affected accuracy, parameter count and overfitting, discussing the accuracy-complexity trade-off and recommending the best-balanced model. |
