# PUSL-3123-Assessment-01
Image classification on the CIFAR-10 dataset using Python and deep learning models.

## Structure

| File / Folder | Purpose |
|---|---|
| `Exercise1_MLP.ipynb` | Multi-Layer Perceptron baseline |
| `Exercise2_CNN.ipynb` | Convolutional Neural Network |
| `Exercise3_Regularisation.ipynb` | Regularisation techniques (dropout, weight decay, augmentation, etc.) |
| `Exercise4_Width_Depth.ipynb` | Effect of network width/depth |
| `data/` | CIFAR-10 downloads (auto-created by the notebooks, not committed) |
| `results/` | Figures/tables saved by the notebooks for the report (not committed) |
| `report/` | `Assessment1_Report.docx` and `AI_Declaration.pdf` |

## Setup

```bash
pip install -r requirements.txt
```

Run each notebook top-to-bottom with Jupyter/VS Code. CIFAR-10 is downloaded automatically via `torchvision.datasets.CIFAR10` into `data/` on first run.
