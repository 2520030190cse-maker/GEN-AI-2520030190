# BERT VS GPT-2 VS FLAN-T5: TRANSFORMER ARCHITECTURE COMPARISON

The main objective of this experiment is to compare the three primary Transformer architecture families—**Encoder-only (`bert-base-uncased`)**, **Decoder-only (`gpt2`)**, and **Encoder-Decoder (`google/flan-t5-small`)**—across masked word prediction, open-ended sentence continuation, and text summarization tasks.

The notebook loads BERT via a `fill-mask` pipeline, GPT-2 via a `text-generation` pipeline, and FLAN-T5 via `AutoTokenizer` and `AutoModelForSeq2SeqLM`, then runs all three models on Tasks A, B, and C to highlight how each architecture's design affects its strengths and limitations.

### The experiment includes:

1. **`Week-10.ipynb`** → Interactive Jupyter/Colab notebook that installs dependencies, loads `bert-base-uncased`, `gpt2`, and `google/flan-t5-small`, and evaluates all three models across three NLP tasks.
2. **`README.md`** → Documentation and execution guidelines for the experiment.

---

### Prerequisites & Installation

Install the required packages (included in the first cell of `Week-10.ipynb`):

```powershell
pip install torch transformers matplotlib seaborn
```

> **Note for Windows Users:** If running locally instead of Google Colab, you can activate the project's virtual environment (`.MyEnv`) before launching Jupyter or VS Code's notebook kernel:
> ```powershell
> ..\.MyEnv\Scripts\Activate.ps1
> ```

An internet connection is required on the first run so Hugging Face `transformers` can download `bert-base-uncased`, `gpt2`, and `google/flan-t5-small`.

---

### Running the Notebook

1. Open [Week-10.ipynb](Week-10.ipynb) in VS Code, Jupyter Notebook/Lab, or Google Colab.
2. Run **Cell 0** (`!pip install torch transformers matplotlib seaborn`) if the required libraries are not yet installed.
3. Run **Cell 1** to load all three models and run the comparison tasks.

---

### The Program:

1. **Model Loading:**
   - **BERT (`bert-base-uncased`):** Loaded with `pipeline("fill-mask", model="bert-base-uncased")` (Encoder-only).
   - **GPT-2 (`gpt2`):** Loaded with `pipeline("text-generation", model="gpt2")` (Decoder-only).
   - **FLAN-T5 (`google/flan-t5-small`):** Loaded with `AutoTokenizer` and `AutoModelForSeq2SeqLM`, paired with a `flan_generate(prompt, max_new_tokens=40)` helper function (Encoder-Decoder).

2. **Task A — Fill in the Missing Word:**
   - **BERT:** Predicts the top 5 candidates (`top_k=5`) for `"The student studied hard for the [MASK]."` along with confidence scores.
   - **GPT-2:** Generates a greedy continuation (`do_sample=False`, `max_new_tokens=10`) from `"The student studied hard for the"`.
   - **FLAN-T5:** Answers the prompt `"Fill in the blank: The student studied hard for the ____."` (`max_new_tokens=20`).

3. **Task B — Continue the Sentence:**
   - Uses the seed prompt `"Artificial Intelligence is transforming education because"`.
   - **BERT:** Prints a note explaining that BERT is designed for contextual representations rather than open-ended text generation.
   - **GPT-2:** Generates a continuation using nucleus sampling (`do_sample=True`, `temperature=0.8`, `top_p=0.9`, `max_new_tokens=35`).
   - **FLAN-T5:** Runs `"Continue this sentence: " + sentence` (`max_new_tokens=40`).

4. **Task C — Summarization:**
   - Summarizes a short paragraph about Artificial Intelligence in education.
   - **BERT:** Prints a note explaining that standard BERT is not a text summarization generator.
   - **GPT-2:** Generates from `"Summarize this paragraph: ... \nSummary:"` with `do_sample=False` and `max_new_tokens=45`.
   - **FLAN-T5:** Generates a summary for `"Summarize this paragraph: " + paragraph` (`max_new_tokens=45`).

---

### Expected Output

```text
===========================================================================
       BERT vs GPT-2 vs FLAN-T5: TRANSFORMER COMPARISON
===========================================================================

Loading models... Please wait.

All three models loaded successfully!


TASK A: FILL IN THE MISSING WORD

BERT:
exam : 0.1257
job : 0.0739
exams : 0.051
day : 0.0324
test : 0.0231

GPT-2:
The student studied hard for the first time in his life, and he was able

FLAN-T5:
student


TASK B: CONTINUE THE SENTENCE

BERT:
BERT is not designed for open-ended text generation.
It produces contextual representations.

GPT-2:
Artificial Intelligence is transforming education because ... (sampled continuation varies per run)

FLAN-T5:
education is a globalized society.


TASK C: SUMMARIZATION

BERT:
Standard BERT is not a text summarization generator.

GPT-2:
Summarize this paragraph: Artificial Intelligence helps teachers prepare learning materials, assess student performance, provide personalized feedback, and support students with different learning needs.
Summary: Artificial Intelligence is a new field of research that has been gaining momentum in recent years. It is a new field of research that has been gaining momentum in recent years. It is a new field of research that has been gaining momentum

FLAN-T5:
Learn how to use artificial intelligence.


EXPERIMENT COMPLETED!
```
