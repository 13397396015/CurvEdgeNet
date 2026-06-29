---

## Environment Setup

### Requirements

| Package | Version |
|---|---|
| Python | ≥ 3.8 |
| PyTorch | ≥ 1.12.0 |
| PyTorch Geometric | ≥ 2.1.0 |
| torch-scatter | ≥ 2.1.0 |
| torch-sparse | ≥ 0.6.15 |
| NumPy | ≥ 1.23.0 |
| SciPy | ≥ 1.9.0 |
| scikit-learn | ≥ 1.1.2 |
| pandas | ≥ 1.5.0 |

CUDA 11.3+ is recommended but not required (CPU training is supported).

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/13397396015/CurvEdgeNet.git
cd CurvEdgeNet

# 2. Create and activate a virtual environment (recommended)
python -m venv venv
source venv/bin/activate          # Linux / macOS
# venv\Scripts\activate           # Windows

# 3. Install PyTorch (adjust for your CUDA version)
pip install torch==1.12.1+cu113 \
    torchvision==0.13.1+cu113 \
    --extra-index-url https://download.pytorch.org/whl/cu113

# 4. Install PyTorch Geometric and extensions
pip install torch-scatter torch-sparse -f \
    https://data.pyg.org/whl/torch-1.12.1+cu113.html
pip install torch-geometric==2.1.0

# 5. Install remaining dependencies
pip install -r requirements.txt
```

For **CPU-only** machines:

```bash
pip install torch==1.12.1+cpu --extra-index-url https://download.pytorch.org/whl/cpu
pip install torch-scatter torch-sparse -f \
    https://data.pyg.org/whl/torch-1.12.1+cpu.html
pip install torch-geometric==2.1.0
pip install -r requirements.txt
```

---


---

## Training

### Basic Usage

```bash
python train.py \
    --dataset   CircRNA2Disease_V2 \
    --data_dir  data \
    --result_dir results \
    --epochs    200 \
    --lr        0.001 \
    --dropout   0.3 \
    --gamma     0.3 \
    --bilstm_hidden 64 \
    --hidden_dim    128 \
    --alpha     0.6 \
    --beta      0.6 \
    --seed      42 \
    --device    cuda
```

For large graphs where exact Ollivier–Ricci computation is expensive, use the fast approximate curvature:

```bash
python train.py --dataset CircFunBase --fast_curvature
```

### All Arguments

| Argument | Default | Description |
|---|---|---|
| `--dataset` | `CircRNA2Disease_V2` | Dataset name |
| `--data_dir` | `data` | Root directory for pre-processed .npy files |
| `--result_dir` | `results` | Output directory for checkpoints and metrics |
| `--alpha` | `0.6` | Weight for CF in circRNA similarity fusion (Eq. 13) |
| `--beta` | `0.6` | Weight for DS in disease similarity fusion (Eq. 14) |
| `--hidden_dim` | `128` | GAT hidden dimensionality |
| `--bilstm_hidden` | `64` | BiLSTM hidden units per direction |
| `--gamma` | `0.3` | Curvature influence coefficient γ (Eq. 27) |
| `--dropout` | `0.3` | Dropout rate |
| `--lr` | `0.001` | Learning rate |
| `--epochs` | `200` | Training epochs per fold |
| `--batch_size` | `512` | Pairs per batch |
| `--seed` | `42` | Random seed |
| `--device` | `cuda` | `cuda` or `cpu` |
| `--fast_curvature` | off | Use approximate curvature (faster for large graphs) |

### Outputs

After training, `results/` contains:

```
results/
├── <DATASET>_fold1.pt   … fold5.pt   # PyTorch model checkpoints
├── <DATASET>_fold1_curvature.npy …   # Cached curvature matrices
└── <DATASET>_results.json            # Per-fold and averaged metrics + 95% CI
```

---

## Reproducing Paper Results

Run all three datasets sequentially with the exact hyper-parameters from the paper:

```bash
for DATASET in CircR2Disease_V2 CircRNA2Disease_V2 CircFunBase; do
    python train.py \
        --dataset $DATASET \
        --epochs 200 \
        --lr 0.001 \
        --dropout 0.3 \
        --gamma 0.3 \
        --bilstm_hidden 64 \
        --hidden_dim 128 \
        --seed 42 \
        --device cuda
done
```

Expected results match Table 1 of the paper (see [Performance](#performance-5-fold-cross-validation) above).

---

## Prediction (Novel Associations)

After training, rank all unobserved circRNA–disease pairs using the ensemble of 5 fold models:

```bash
# Top-20 predictions for breast cancer
python predict.py \
    --dataset  CircRNA2Disease_V2 \
    --data_dir data \
    --model_dir results \
    --top_k    20 \
    --disease  "Breast Cancer"
```

Output is saved to `results/predictions_<DATASET>.json`.

---

## Ablation Variants

To reproduce Table 2 (ablation study), disable individual components via code:

| Variant | How to reproduce |
|---|---|
| `w/o CEA` | In `models/curvegdenet.py`, set `gamma=0` in `CurvatureGATLayer` |
| `w/o BiLSTM` | Replace BiLSTM output with zeros: `H_seq = torch.zeros_like(H_GAT)` |
| `w/o MHA` | Replace `self.mha(H_multi)` with `H_multi` directly |
| `w/o ORC` | Replace curvature matrix with all-zeros before `build_graph_data` |

---

## Citation

If you use CurvEdgeNet in your research, please cite:

```bibtex
@article{fan2025curvegdenet,
  title   = {CurvEdgeNet: Edge Feature Integration with Ricci Curvature
             for circRNA-Disease Association Prediction},
  author  = {Fan, Wenjie and Liu, Hao and Lv, Xiaoyi and Chen, Chen
             and Cheng, Chen and Xu, Yandan},
  journal = {--},
  year    = {2025}
}
```

---

## Funding

This research was supported by the Tianshan Talent – Young Science and Technology Talent Project (No. 2022TSYCJC0033 and 2022TSYCCX0060).

---

## License

This project is released for academic research use. See `LICENSE` for details.
