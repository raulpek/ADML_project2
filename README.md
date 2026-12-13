# Classifying Movie Reviews and Banking Queries Using Various ML Models
This is a course project for the course Advanced Data Analysis and Machine Learning at LUT University. Different machine learning models for text classification are studied and implemented using the IMDb and Banking77 datasets. This repository serves as the submission space for our code and reports.

# How to import the data
```
import pandas as pd

splits = {'train': 'plain_text/train-00000-of-00001.parquet', 'test': 'plain_text/test-00000-of-00001.parquet', 'unsupervised': 'plain_text/unsupervised-00000-of-00001.parquet'}
df = pd.read_parquet("hf://datasets/stanfordnlp/imdb/" + splits["train"])
```
