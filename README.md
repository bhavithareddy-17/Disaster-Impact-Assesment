# AI-Based Post-Disaster Infrastructure Damage Assessment

> Status: Phase 1 (project setup) complete. Not yet trained. This section will
> be replaced by full documentation in Phase 15.

Automatically localizes buildings and classifies damage severity (no-damage /
minor / major / destroyed) from paired pre-disaster and post-disaster
satellite imagery, using the [xBD / xView2](https://xview2.org/dataset)
dataset (CC BY-NC-SA 4.0).

This is a decision-support tool for prioritizing manual inspection after a
disaster — **not** a replacement for professional structural assessment.

## Setup (Phase 1)

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # fill in ANTHROPIC_API_KEY later, for Phase 9
```

## Project structure

```
disaster-damage-assessment/
├── app.py                  # Streamlit entry point (Phase 8)
├── config.yaml              # single source of truth for paths/hyperparameters
├── requirements.txt
├── .env.example
├── data/
│   ├── raw/                # untouched xBD download (git-ignored)
│   ├── processed/          # tiled images + masks (git-ignored)
│   └── sample/             # small demo set (committed)
├── models/                 # trained checkpoints (git-ignored)
├── notebooks/               # exploration notebooks
├── src/
│   ├── data/                # dataset loading
│   ├── preprocessing/       # tiling, normalization, splitting
│   ├── training/             # training loop
│   ├── inference/            # run trained model on new image pairs
│   ├── evaluation/           # metrics (IoU, Dice, F1, confusion matrix)
│   ├── visualization/        # overlays, heatmaps
│   └── report_generation/    # structured stats -> LLM -> text report
└── tests/
```

More sections (methodology, results, screenshots, deployment) get added as
each phase actually produces something real to document.
"# Disaster-Impact-Assesment" 
