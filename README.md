# PUSL-3123-Assessment-01
Image classification on the CIFAR-10 dataset with PyTorch: an MLP, a CNN, regularisation, and the effect of CNN width and depth.

## Structure

| File / Folder | Purpose |
|---|---|
| `Exercise1_MLP.ipynb` | Exercise 1: three-layer Multi-Layer Perceptron |
| `Exercise2_CNN.ipynb` | Exercise 2: three-layer CNN, compared with the MLP |
| `Exercise3_Regularisation.ipynb` | Exercise 3: dropout and data augmentation, each against the Exercise 2 baseline |
| `Exercise4_Width_Depth.ipynb` | Exercise 4: three widths and three depths of the CNN |
| `data/` | CIFAR-10 (`data/cifar-10-python/`), downloaded by the notebooks on first run; not committed |
| `results/` | Saved results, model weights and figures; committed, because later notebooks load earlier results |
| `report/` | The report |

## Setup

```bash
pip install -r requirements.txt
```

The notebooks were run with PyTorch 2.14 (CPU for Exercises 1-3, a Colab T4 GPU for Exercise 4).

## Run order

Run each notebook top to bottom (Restart & Run All), in this order:

1. `Exercise1_MLP.ipynb`: saves the MLP results that Exercise 2 reads.
2. `Exercise2_CNN.ipynb`: reads Exercise 1's output and saves the CNN baseline that Exercise 3 loads.
3. `Exercise3_Regularisation.ipynb`: loads the Exercise 2 baseline (`results/ex2_cnn_*`).
4. `Exercise4_Width_Depth.ipynb`: independent of Exercises 1-3.

## Saved runs and retraining flags

Long experiments are saved to `results/` and loaded instead of retrained, so a full run takes minutes rather than hours:

| Notebook | Flag | Default | Effect |
|---|---|---|---|
| Exercise 2 | `RUN_SEEDS` | `False` | Loads the five-seed runs from `ex2_cnn_seeds.json`; `True` trains any that are missing |
| Exercise 3 | `RUN_SEEDS` | `False` | Loads the five-seed runs from `ex3_runs.json`; `True` trains any that are missing |
| Exercise 4 | `RETRAIN_MODELS` | `False` | Loads the seed-42 models; `True` retrains them and overwrites their files |
| Exercise 4 | `RUN_SEEDS` | `True` | Trains the seed 1 and 2 repeats that are not yet in `ex4_seeds.json`, skipping saved ones |

Exercise 1 has no saved-run option and trains everything (about 1 h 20 min on a CPU).
