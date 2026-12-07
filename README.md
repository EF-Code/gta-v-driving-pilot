# GTA V Driving Pilot

A vision-based behavior-cloning model for **offline driving in Grand Theft Auto V**. Given one RGB frame from recorded gameplay, a compact convolutional network predicts one of nine keyboard-action classes.

- [Trained checkpoint, inference script, and evaluation metrics on Hugging Face](https://huggingface.co/NewSonnet/gta-v-driving-pilot)
- [Training and evaluation notebook](GTA_V_Driving_Pilot.ipynb)

## Evaluation

The reference run trained for eight epochs on a Colab T4 using 3,300 labeled frames from [Iker/GTAV-Driving-Dataset](https://huggingface.co/datasets/Iker/GTAV-Driving-Dataset). The best checkpoint was selected by macro F1 on 180 separate validation frames. The held-out baseline always predicts the most frequent action in the training sample.

| Condition | Test frames | Model accuracy | Baseline accuracy | Model macro F1 | Baseline macro F1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| City, clear | 180 | 28.9% | 32.2% | 0.083 | 0.054 |
| City, rain | 180 | 28.3% | 19.4% | 0.195 | 0.036 |
| Highway, day | 128 | 59.4% | 67.2% | 0.283 | 0.268 |
| Highway, night | 136 | 69.1% | 73.5% | 0.274 | 0.282 |

The model exceeds the baseline on accuracy in one of four conditions and on macro F1 in three of four. These results measure action prediction on recorded frames, not route completion or autonomous gameplay. Adjacent frames are correlated, and the test samples are small.

## Reproduce the run

1. Open `GTA_V_Driving_Pilot.ipynb` in Colab and select a GPU runtime.
2. Run the setup, data loading, training, and evaluation cells. The notebook streams a bounded sample at a pinned dataset revision.
3. The run produces `model.safetensors`, `metrics.json`, `predict.py`, and a model card. The optional final cell uploads a separate experiment to a private Hugging Face repository.

No gameplay footage or model binaries are stored in this repository. The model is not intended for GTA Online, live mission completion, or real-world vehicle control.
