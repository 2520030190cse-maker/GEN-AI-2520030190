# BERT VS GPT-2: REAL ATTENTION VISUALIZATION

The main objective of this experiment is to inspect and compare how **bidirectional encoder attention** (`bert-base-uncased`) and **causal autoregressive decoder attention** (`gpt2`) operate on the same input sentence by extracting and visualizing their real post-softmax attention weights.

The notebook loads both pre-trained Transformer models from Hugging Face using eager attention (`attn_implementation="eager"`), tokenizes a user-supplied sentence, runs forward inference with `output_attentions=True`, and renders annotated attention heatmaps for a selected layer and attention head using Matplotlib and Seaborn.

### The experiment includes:

1. **`Week9.ipynb`** → Interactive Jupyter/Colab notebook that installs dependencies, loads `bert-base-uncased` and `gpt2`, extracts layer-wise attention tensors, and plots attention heatmaps side by side.
2. **`README.md`** → Documentation and execution guidelines for the experiment.

---

### Prerequisites & Installation

Install the required packages (already included in the first cell of `Week9.ipynb`):

```powershell
pip install torch transformers matplotlib seaborn
```

> **Note for Windows Users:** If running locally instead of Google Colab, you can activate the project's virtual environment (`.MyEnv`) before launching Jupyter or VS Code's notebook kernel:
> ```powershell
> ..\.MyEnv\Scripts\Activate.ps1
> ```

An internet connection is required on the first run so Hugging Face `transformers` can download the `bert-base-uncased` and `gpt2` tokenizers and model weights.

---

### Running the Notebook

1. Open [Week9.ipynb](Week9.ipynb) in VS Code, Jupyter Notebook/Lab, or Google Colab.
2. Run **Cell 0** (`!pip install torch transformers matplotlib seaborn`) if the required libraries are not yet installed.
3. Run **Cell 1** to execute the program.
4. When prompted (`Enter a sentence (press Enter for the default):`), type a sentence and press **Enter** (note: enter a non-empty sentence, as `DEFAULT_SENTENCE` is not defined in the notebook cell).

---

### The Program:

1. **Configuration:**
   - Compares `BERT_NAME = "bert-base-uncased"` and `GPT2_NAME = "gpt2"`.
   - Inspects the final transformer layer (`LAYER_INDEX = -1`) and first attention head (`HEAD_INDEX = 0`) by default.

2. **Model Loading (`load_model`):**
   - Loads `AutoTokenizer` and `AutoModel` with `attn_implementation="eager"` so full attention weight matrices are returned during inference.
   - Switches each model to evaluation mode (`model.eval()`).

3. **Attention Extraction (`get_attention`):**
   - Tokenizes the input sentence into PyTorch tensors (`return_tensors="pt"`).
   - Executes a forward pass under `torch.no_grad()` with `output_attentions=True`.
   - Converts token IDs back to readable token strings and extracts the attention tensor for `LAYER_INDEX` with shape `(num_heads, seq_len, seq_len)`.

4. **Heatmap Visualization (`plot_attention`):**
   - Plots the selected head's post-softmax attention matrix via `seaborn.heatmap` (`cmap="YlGnBu"`, `annot=True`, `fmt=".2f"`, range `[0, 1]`).
   - Displays **Query tokens** (tokens doing the attending) on the y-axis and **Key tokens** (tokens being attended to) on the x-axis.

5. **Key Observations:**
   - **BERT (`bert-base-uncased`)** uses WordPiece tokenization (including `[CLS]` and `[SEP]`) and can attend to tokens on **both sides** (bidirectional context).
   - **GPT-2 (`gpt2`)** uses byte-level BPE tokenization (with `Ġ` denoting leading spaces) and can attend **only to previous tokens and itself** (causal masking, resulting in zeros in the upper triangle).
   - Every row of post-softmax attention weights sums to `1`.
   - Different attention heads learn different attention patterns across tokens.

---

### Expected Output

For example, with the input sentence `a cat likes to have `:

```text
=================================================================
       BERT vs GPT-2: REAL ATTENTION VISUALIZATION
=================================================================

Enter a sentence (press Enter for the default):
> a cat likes to have 

Loading bert-base-uncased ...
Loading gpt2 ...

BERT tokens:
['[CLS]', 'a', 'cat', 'likes', 'to', 'have', '[SEP]']

GPT-2 tokens:
['a', 'Ġcat', 'Ġlikes', 'Ġto', 'Ġhave']

Attention tensor shapes:
BERT: (12, 7, 7)
GPT-2: (12, 5, 5)

Displaying BERT attention heatmap...
<Figure size 1000x800 with 2 Axes>

Displaying GPT-2 attention heatmap...
<Figure size 1000x800 with 2 Axes>

Classroom observations:
1. BERT can attend to tokens on both sides.
2. GPT-2 can attend only to previous tokens and itself.
3. Each row contains attention weights that sum to 1.
4. Different attention heads can learn different patterns.
```
