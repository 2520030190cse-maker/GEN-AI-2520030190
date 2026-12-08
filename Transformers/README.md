# DOCUMENT SEARCH AND RANKING USING TF-IDF AND COSINE SIMILARITY

The main objective of this experiment (contained in `transform.ipynb` under the `Transformers` folder) is to perform keyword-based semantic retrieval over a small document collection by transforming text into **TF-IDF (`TfidfVectorizer`)** vectors and ranking documents against a user search query using **Cosine Similarity (`cosine_similarity`)** in `scikit-learn`.

The notebook sets up retrieval dependencies, defines a 5-document corpus, accepts an interactive search query, maps both the corpus and query into a shared TF-IDF vector space, computes pairwise cosine similarity scores, and identifies the most relevant document.

### The experiment includes:

1. **`transform.ipynb`** → Interactive Jupyter/Colab notebook that installs retrieval packages and implements interactive TF-IDF query search and cosine similarity ranking.
2. **`README.md`** → Documentation and execution guidelines for the experiment.

---

### Prerequisites & Installation

Install the packages listed in the first cell of `transform.ipynb`:

```powershell
pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu
```

> **Note for Windows Users:** If running locally instead of Google Colab, you can activate the project's virtual environment (`SKILL\.MyEnv`) before launching Jupyter or VS Code's notebook kernel:
> ```powershell
> ..\SKILL\.MyEnv\Scripts\Activate.ps1
> ```

---

### Running the Notebook

1. Open [transform.ipynb](transform.ipynb) in VS Code, Jupyter Notebook/Lab, or Google Colab.
2. Run **Cell 0** (`pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu`) if the required libraries are not yet installed.
3. Run **Cell 1**.
4. When prompted (`Enter your search query: `), enter a search query and press **Enter** to view similarity scores and the top matching document.

---

### The Program:

1. **Sample Corpus Definition:**
   - Defines 5 sample documents:
     - `"Python is used for machine learning"`
     - `"Java is used for application development"`
     - `"Deep learning uses neural networks"`
     - `"Python supports artificial intelligence"`
     - `"Machine learning algorithms learn from data"`

2. **Query Input & Vector Transformation (`TfidfVectorizer`):**
   - Prompts the user for a search query via `input("Enter your search query: ")`.
   - Fits `TfidfVectorizer()` on the 5 documents (`fit_transform(documents)`) to create `doc_vectors`.
   - Projects the query into the same vocabulary and IDF weighting via `vectorizer.transform([query])` to produce `query_vector`.

3. **Cosine Similarity Ranking (`cosine_similarity`):**
   - Computes `similarity_scores = cosine_similarity(query_vector, doc_vectors)`.
   - Prints the similarity score (formatted to 4 decimal places) alongside each document.
   - Selects the index with the highest score (`similarity_scores.argmax()`) and prints the most relevant document.

---

### Expected Output

For example, with the query `what is the best match`:

```text
Enter your search query: what is the best match

Document Similarity Scores:
Document 1: 0.4193
Python is used for machine learning
Document 2: 0.3625
Java is used for application development
Document 3: 0.0000
Deep learning uses neural networks
Document 4: 0.0000
Python supports artificial intelligence
Document 5: 0.0000
Machine learning algorithms learn from data

Most Relevant Document:
Python is used for machine learning
```
