# DENSE SENTENCE EMBEDDINGS USING SENTENCE-TRANSFORMERS

The main objective of this experiment is to generate dense semantic vector embeddings for natural language sentences using a pre-trained **Sentence-Transformers** model (`all-MiniLM-L6-v2`).

The notebook installs the required embedding and retrieval libraries, loads `SentenceTransformer("all-MiniLM-L6-v2")` from Hugging Face, encodes a sample collection of 5 sentences into 384-dimensional dense embeddings, and inspects the resulting vector shape and embedding values.

### The experiment includes:

1. **`Sentence_transformers.ipynb`** → Interactive Jupyter/Colab notebook that installs dependencies, loads `all-MiniLM-L6-v2`, encodes sample sentences, and prints their embedding dimensions and values.
2. **`README.md`** → Documentation and execution guidelines for the experiment.

---

### Prerequisites & Installation

Install the packages listed in the first cell of `Sentence_transformers.ipynb`:

```powershell
pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu
```

> **Note for Windows Users:** If running locally instead of Google Colab, you can activate the project's virtual environment (`SKILL\.MyEnv`) before launching Jupyter or VS Code's notebook kernel:
> ```powershell
> ..\SKILL\.MyEnv\Scripts\Activate.ps1
> ```

An internet connection is required on the first run so `sentence-transformers` can download the `all-MiniLM-L6-v2` model weights and tokenizer from Hugging Face.

---

### Running the Notebook

1. Open [Sentence_transformers.ipynb](Sentence_transformers.ipynb) in VS Code, Jupyter Notebook/Lab, or Google Colab.
2. Run **Cell 0** (`pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu`) if the required libraries are not yet installed.
3. Run **Cell 1** to download/load the model, encode the sample sentences, and display the embeddings.

---

### The Program:

1. **Model Loading (`SentenceTransformer`):**
   - Loads the pre-trained `"all-MiniLM-L6-v2"` model using `SentenceTransformer("all-MiniLM-L6-v2")`, which maps text into 384-dimensional dense vectors.

2. **Sample Corpus Definition:**
   - Defines 5 sample sentences:
     - `"Machine learning is a branch of artificial intelligence"`
     - `"Deep learning uses neural networks"`
     - `"Python is a popular programming language"`
     - `"Artificial intelligence makes machines intelligent"`
     - `"Students are learning computer science"`

3. **Embedding Generation & Inspection (`model.encode`):**
   - Calls `model.encode(sentences)` to produce a NumPy embedding matrix of shape `(5, 384)`.
   - Prints the total number of sentences (`5`) and embedding dimensions (`(5, 384)`).
   - Loops through each sentence to display its full 384-dimensional vector (`embeddings[i]`).
   - Prints the first 5 values (`embedding[:5]`) of each sentence's embedding vector for quick inspection.

---

### Expected Output

```text
Number of sentences: 5
Embedding dimensions: (5, 384)

Sentence: Machine learning is a branch of artificial intelligence
Embedding:
[-3.69715272e-03 -7.09490255e-02  2.91141141e-02 ... -8.32787082e-02]
...

First five embedding values:
Sentence 1: [-0.00369715 -0.07094903  0.02911411  0.00175407  0.02938098]
Sentence 2: [-0.10114674 -0.0130303   0.07322454 -0.00393813  0.01818801]
Sentence 3: [-0.02717331 -0.00256361 -0.0116393   0.00637467 -0.02790202]
Sentence 4: [ 0.0250827  -0.00037618  0.08111701  0.01228319  0.02957644]
Sentence 5: [-0.01918985  0.02995386 -0.05835762 -0.01421194 -0.01636885]
```
