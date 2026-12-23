# Real-Time Vision-Based Human Fall Detection

This repository contains the implementation and experimental results of my Final Year Project, **Real-Time Vision-Based Human Fall Detection Using Pose Estimation and Deep Temporal Learning**, completed as part of my BSc (Hons) in Computer Science at Sunway University.

## Project Overview

The project investigates a vision-based approach to human fall detection without relying on wearable devices. MediaPipe BlazePose is used to extract 33 skeletal landmarks from video frames. The extracted features are organised into 30-frame temporal windows and classified using deep learning models.

Five architectures were implemented and evaluated: Simple LSTM, Stacked LSTM, Bidirectional LSTM (BiLSTM), GRU and CNN-LSTM. The selected model was subsequently integrated into a webcam-based fall detection prototype.

## Repository Structure

```text
├── notebooks/
│   ├── data_preprocessing.ipynb
│   ├── model_training.ipynb
│   ├── model_evaluation.ipynb
│   └── realtime_demo.ipynb
├── models_urfd_le2i/
├── logs_urfd_le2i/
├── requirements_hpc.txt
├── requirements_local.txt
├── README.md
└── .gitignore
```

| Component                  | Description                                                                               |
| -------------------------- | ----------------------------------------------------------------------------------------- |
| `data_preprocessing.ipynb` | Dataset preparation, pose estimation, feature extraction and temporal window construction |
| `model_training.ipynb`     | Implementation and training of five deep learning models                                  |
| `model_evaluation.ipynb`   | Classification performance, confusion matrices, inference latency and model comparison    |
| `realtime_demo.ipynb`      | Webcam-based prototype and recorded deployment performance                                |
| `models_urfd_le2i/`        | Saved model checkpoints, final trained models and the selected deployment model           |
| `logs_urfd_le2i/`          | Training histories, performance metrics and experimental visualisations                   |

## Datasets

Two publicly available benchmark datasets were used:

- [UR Fall Detection Dataset (URFD)](https://www.fenix.ur.edu.pl/~mkepski/ds/uf.html)
- [Le2i Fall Detection Dataset](https://www.kaggle.com/datasets/tuyenldvn/falldataset-imvia)

The raw datasets and generated feature arrays are not included in this repository due to their size and dataset usage conditions.

## Experimental Results

Simple LSTM achieved the highest F1-score on the combined benchmark test windows.

| Metric                      |   Result |
| --------------------------- | -------: |
| Accuracy                    |   91.59% |
| Precision                   |   74.43% |
| Recall                      |   87.50% |
| F1-score                    |   80.44% |
| HPC model inference latency | 44.29 ms |

The webcam-based prototype achieved an average processing speed of 13.60 FPS and an average model inference latency of 37.41 ms on an Apple M4 MacBook.

The results are subject to the methodological limitations discussed in the final report, including test-based model selection bias, possible training–validation overlap and the absence of systematic live fall detection accuracy evaluation.

## Running the Project

The preprocessing, training and evaluation experiments were conducted using Sunway University's GPU-enabled HPC platform. The real-time prototype was executed locally on a MacBook.

The Python dependencies for both environments are provided in `requirements_hpc.txt` and `requirements_local.txt`.

To run the webcam prototype without retraining:

1. Set up a compatible local Python environment.
2. Open `notebooks/realtime_demo.ipynb`.
3. Update the project directory and camera index to match your device.
4. Run the notebook using the saved `best_model_final.keras` and `best_model_name.txt` files.

## Project Status

The development, benchmark evaluation and webcam prototype have been completed. The system is intended as a research prototype and requires further validation before practical elderly monitoring applications.

## Dataset References

- Kwolek, B., & Kepski, M. (2014). Human fall detection on embedded platform using depth maps and wireless accelerometer. _Computer Methods and Programs in Biomedicine, 117_(3), 489–501. https://doi.org/10.1016/j.cmpb.2014.09.005
- Charfi, I., Miteran, J., Dubois, J., Atri, M., & Tourki, R. (2013). Optimized spatio-temporal descriptors for real-time fall detection: comparison of support vector machine and Adaboost-based classification. _Journal of Electronic Imaging, 22_(4), 041106. https://doi.org/10.1117/1.JEI.22.4.041106
