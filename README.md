<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="Shopping-CS50AI icon"></p>

<div align="center">

# Shopping

**An AI that predicts whether online shopping customers will complete a purchase.**

</div>

Coursework: the *Shopping* project of Harvard's [CS50 AI](https://cs50.harvard.edu/ai/).

## How it works

It trains a 1-nearest-neighbor classifier (scikit-learn) on 60% of the sessions, tests on the rest and prints correct and incorrect counts, true positive rate and true negative rate.

The visitor type column is not included in the features.

## How to run

```sh
pip install scikit-learn
python shopping.py shopping.csv
```

## Credits

- Course starter code: the program skeleton, `main` and `shopping.csv`.
- Mine: `load_data`, `train_model` and `evaluate`.
