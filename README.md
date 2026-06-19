# Traffic Flow Forecasting — LSTM and GRU

Traffic flow forecasting using LSTM and GRU models trained on SCATS sensor data to predict 15-minute traffic volumes across intersections in Boroondara, Melbourne.

This project was completed as part of a team. My contributions focused on the model architecture, training pipeline, and evaluation.

## Results

| Model | Dataset | R² | MAE | RMSE |
|--------|---------|------|------|------|
| LSTM | 2006 | 0.971 | 29.46 | 45.81 |
| GRU | 2006 | 0.971 | 29.50 | 45.70 |
| LSTM | 2025 | 0.982 | 32.47 | 51.35 |
| GRU | 2025 | 0.982 | 32.38 | 51.25 |

## Installation

```bash
pip install -r requirements.txt
```

## Training

```bash
python train.py --model lstm --data data1
python train.py --model gru --data data2
```

- `--model`: `lstm` or `gru`
- `--data`: `data1` (2006 dataset) or `data2` (2025 dataset)

## Dataset

The models use SCATS traffic data provided by VicRoads and the Victorian Department of Transport and Planning. Each prediction is based on the previous 12 readings (3 hours of traffic data) to forecast the next 15-minute traffic volume.