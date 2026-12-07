# GTA V Driving Pilot

A small vision policy that learns driving controls from recorded Grand Theft Auto V gameplay. The first milestone is to measure whether the model predicts held-out human inputs better than always choosing the most common training action.

## Run in Colab

1. Open `GTA_V_Driving_Pilot.ipynb` in Google Colab and select a GPU runtime.
2. Run the setup, data, training, and evaluation cells. The notebook reads a bounded sample of a pinned [GTA V driving dataset](https://huggingface.co/datasets/Iker/GTAV-Driving-Dataset) rather than downloading the whole dataset.
3. Read the per-condition results in `metrics.json`. The validation set selects the best checkpoint; independent test shards are used only for evaluation.
4. To upload your own weights, set the account guard to your Hugging Face username (or leave it as-is for this project's account), add an `HF_TOKEN` secret with write access, and run the optional upload cell. It refuses to upload to a public repo.

The notebook exports Safetensors weights, an inference script, metrics, and a model card. No footage, credentials, or large model binaries belong in this repository.

## Scope

This is a single-frame behavior-cloning baseline for offline driving. It does not play missions, control GTA Online, or establish that the policy can complete a live route. The initial evaluation measures action predictions, not gameplay success.

Inspired by [Ali Shobeiri’s Inkling Football project](https://github.com/alishobeiri/inkling-football), which used Google Research Football, not EA FIFA.
