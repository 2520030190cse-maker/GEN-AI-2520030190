# TF-IDF TEXT VECTORIZATION USING SCIKIT-LEARN

The main objective of this experiment is to convert a collection of raw text documents into numerical feature vectors using **Term Frequency–Inverse Document Frequency (`TfidfVectorizer`)** in `scikit-learn`.

The notebook installs information-retrieval and vector-search libraries, builds a small corpus of 5 AI/Python-related sentences, fits a `TfidfVectorizer`, extracts the learned vocabulary, and prints both the full TF-IDF matrix and each document's individual vector representation.

### The experiment includes:

1. **`WEEK_11.ipynb`** → Interactive Jupyter/Colab notebook that installs retrieval dependencies and demonstrates TF-IDF text vectorization on a sample 5-document corpus.
2. **`README.md`** → Documentation and execution guidelines for the experiment.

---

### Prerequisites & Installation

Install the packages listed in the first cell of `WEEK_11.ipynb`:

```powershell
pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu
```

> **Note for Windows Users:** If running locally instead of Google Colab, you can activate the project's virtual environment (`.MyEnv`) before launching Jupyter or VS Code's notebook kernel:
> ```powershell
> ..\.MyEnv\Scripts\Activate.ps1
> ```

---

### Running the Notebook

1. Open [WEEK_11.ipynb](WEEK_11.ipynb) in VS Code, Jupyter Notebook/Lab, or Google Colab.
2. Run **Cell 0** (`pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu`) if the required libraries are not yet installed.
3. Run **Cell 1** to vectorize the sample documents and inspect the vocabulary and TF-IDF vectors.

---

### The Program:

1. **Sample Corpus Creation:**
   - Defines 5 sample sentences covering machine learning, artificial intelligence, deep learning, neural networks, and Python:
     - `"Machine learning is a branch of artificial intelligence"`
     - `"Deep learning uses neural networks"`
     - `"Artificial intelligence includes machine learning"`
     - `"Python is used for machine learning"`
     - `"Neural networks are useful in deep learning"`

2. **TF-IDF Vectorization (`TfidfVectorizer`):**
   - Instantiates `TfidfVectorizer()` and runs `fit_transform(documents)` to build the sparse TF-IDF document-term matrix (shape `5 × 18`, where single-character tokens like `"a"` are excluded by scikit-learn's default tokenizer).

3. **Vocabulary & Matrix Inspection:**
   - Prints the 18-term sorted vocabulary via `vectorizer.get_feature_names_out()`.
   - Converts and prints the full TF-IDF matrix (`tfidf_matrix.toarray()`).
   - Iterates through each document and displays its text alongside its corresponding 18-dimensional TF-IDF vector (`tfidf_matrix[i].toarray()`).

---

### Expected Output

```text
Vocabulary:
['are' 'artificial' 'branch' 'deep' 'for' 'in' 'includes' 'intelligence'
 'is' 'learning' 'machine' 'networks' 'neural' 'of' 'python' 'used'
 'useful' 'uses']

TF-IDF Matrix:
[[0.         0.3750169  0.46482379 ... 0.        ]
 [0.         0.         0.         ... 0.5607893 ]
 [0.         0.46756681 0.         ... 0.        ]
 [0.         0.         0.         ... 0.        ]
 [0.43938302 0.         0.         ... 0.        ]]

Document: Machine learning is a branch of artificial intelligence
Vector: [[0.         0.3750169  0.46482379 0.         0.         0.
  0.         0.3750169  0.3750169  0.22149102 0.31129791 0.
  0.         0.46482379 0.         0.         0.         0.        ]]
...
```
