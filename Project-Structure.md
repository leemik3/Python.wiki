# 파이썬 프로젝트 구조
## 0
```
├── LICENSE
├── Makefile           <- Makefile with commands like `make data` or `make train`
├── README.md          <- The top-level README for developers using this project.
├── data
│   ├── external       <- Data from third party sources.
│   ├── interim        <- Intermediate data that has been transformed.
│   ├── processed      <- The final, canonical data sets for modeling.
│   └── raw            <- The original, immutable data dump.
│
├── docs               <- A default Sphinx project; see sphinx-doc.org for details
│
├── models             <- Trained and serialized models, model predictions, or model summaries
│
├── notebooks          <- Jupyter notebooks. Naming convention is a number (for ordering),
│                         the creator's initials, and a short `-` delimited description, e.g.
│                         `1.0-jqp-initial-data-exploration`.
│
├── references         <- Data dictionaries, manuals, and all other explanatory materials.
│
├── reports            <- Generated analysis as HTML, PDF, LaTeX, etc.
│   └── figures        <- Generated graphics and figures to be used in reporting
│
├── requirements.txt   <- The requirements file for reproducing the analysis environment, e.g.
│                         generated with `pip freeze > requirements.txt`
│
├── setup.py           <- Make this project pip installable with `pip install -e`
├── src                <- Source code for use in this project.
│   ├── __init__.py    <- Makes src a Python module
│   │
│   ├── data           <- Scripts to download or generate data
│   │   └── make_dataset.py
│   │
│   ├── features       <- Scripts to turn raw data into features for modeling
│   │   └── build_features.py
│   │
│   ├── models         <- Scripts to train models and then use trained models to make
│   │   │                 predictions
│   │   ├── predict_model.py
│   │   └── train_model.py
│   │
│   └── visualization  <- Scripts to create exploratory and results oriented visualizations
│       └── visualize.py
│
└── tox.ini            <- tox file with settings for running tox; see tox.readthedocs.io

```
## 1
```
├─ base
│   ├─ base_model.py      # contains abstract class of the model
│   └─ base_train.py      # contains abstract class of the trainer
│
├─ model                  # contain models
│   └─ example_model.py  
│
├─ trainer                # contain trainers
│   └─ example_trainer.py
│
├─ data_loader
│   └─ data_generator.py
│
└─ utils
    ├─ logger.py
    └─ any_other_utils_you_need
```

## 2
```
├─ data
│
├─ docs
│
├─ notebooks
│
├─ checkpoints
│
├─ model                  # contain models
│   └─ example_model.py  
│
├─ trainer                # contain trainers
│   └─ example_trainer.py
│
├─ data_loader
│   └─ data_generator.py
│
└─ utils
    ├─ logger.py
    └─ any_other_utils_you_need
```


### Reference
0. https://neptune.ai/blog/how-to-organize-deep-learning-projects-best-practices
1. https://green-late7.tistory.com/157
2. https://data-newbie.tistory.com/614