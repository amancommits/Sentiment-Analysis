# IMDb Sentiment Analysis: RNN vs LSTM

A binary sentiment-classification project comparing a vanilla Recurrent Neural Network (RNN) with a Long Short-Term Memory (LSTM) network on the IMDb movie-review dataset.

The project covers text preprocessing, vocabulary and sequence preparation, padding, model training, and evaluation using PyTorch.

## Results

The models were evaluated on the test set. The results are:

| Metric | RNN | LSTM |
|---|---:|---:|
| Test accuracy | 77.78% | **89.22%** |
| F1-score | 78.70% | **89.29%** |
| Test loss | 0.4930 | **0.2736** |
| Training time | **188.83 seconds** | 306.14 seconds |

The LSTM achieved higher test accuracy and F1-score, along with a lower test loss, indicating better classification performance in this experiment. This improvement came at the cost of longer training time: the LSTM took 306.14 seconds compared with 188.83 seconds for the RNN.

## Project Workflow

1. Load and inspect the IMDb review dataset.
2. Clean and preprocess review text.
3. Build a vocabulary and convert reviews into token sequences.
4. Pad sequences to prepare batches of consistent length.
5. Train and evaluate a vanilla RNN model.
6. Train and evaluate an LSTM model.
7. Compare the models using test loss, accuracy, precision, recall, F1-score, and training time.

## Dataset

The project uses the IMDb dataset containing 50,000 labeled movie reviews for binary sentiment classification (positive or negative).

If the notebook's dataset download step is unavailable, download the dataset separately and place `IMDB Dataset.csv` in the notebook's expected working directory.

## Setup

Clone the repository:

```bash
git clone https://github.com/<your-username>/imdb-sentiment-analysis.git
cd imdb-sentiment-analysis
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook
```

## Repository Structure

```text
imdb-sentiment-analysis/
├── sentiment-analysis-cleaned.ipynb
├── README.md
└── requirements.txt
```

## Technologies Used

- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Notes

- The notebook contains the implementation and evaluation workflow.
- Training time can vary depending on the hardware and runtime environment.
- The reported metrics are from this experiment and may vary if the models are retrained with different settings or environments.
