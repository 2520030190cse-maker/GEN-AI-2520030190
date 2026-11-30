# IMPLEMENT SCALED DOT-PRODUCT ATTENTION AND MULTI-HEAD ATTENTION FROM SCRATCH USING PYTORCH

The main objective of this experiment is to understand and implement the foundational building blocks of Transformer architectures: **Scaled Dot-Product Attention** and **Multi-Head Attention (MHA)** from scratch using PyTorch.

The program constructs the mathematical operations behind the attention mechanism: calculating raw dot-product scores between Query and Key representations, scaling by the square root of the head dimension ($\sqrt{d_k}$), optionally applying a causal mask to enforce autoregressive constraints, converting scores into attention weights via softmax, and computing the weighted sum over Value representations. It then extends this mechanism into a full Multi-Head Attention module using `torch.nn.Module` with linear projections for Query, Key, Value, and Output.

### The experiment includes:

1. **`main.py`** → Implements Scaled Dot-Product Attention and the `MultiHeadAttention` module, followed by verification on sample input tensors.
2. **`requirements.txt`** → Lists the required dependencies (`torch`).
3. **`README_Week-8.md`** → Documentation and execution guidelines for the experiment.

---

### Prerequisites & Installation

Before running the code, activate the virtual environment and install the required dependencies:

```powershell
python -m pip install -r requirements.txt
```

> **Note for Windows Users:** Activate the project's virtual environment (`.MyEnv`) to ensure PyTorch and its C++ runtime DLLs load without Application Control restrictions:
> ```powershell
> ..\.MyEnv\Scripts\Activate.ps1
> ```

---

### Running the Program

Run the Python script using:

```powershell
python main.py
```

Or run directly with the virtual environment's Python executable:

```powershell
..\.MyEnv\Scripts\python.exe main.py
```

---

### The Program:

1. **Scaled Dot-Product Attention:**
   - Computes raw attention scores: $\text{scores} = \frac{Q K^T}{\sqrt{d_k}}$.
   - Supports an optional causal upper-triangular mask (`causal=True`) filled with $-\infty$ so tokens cannot attend to future positions.
   - Computes attention weights by taking the softmax across the last dimension.
   - Produces the attended output tensor: $\text{output} = \text{weights} \times V$.

2. **Multi-Head Attention (`MultiHeadAttention` class):**
   - Implements linear projection layers $W_Q, W_K, W_V$ to map input embeddings into Query, Key, and Value spaces.
   - Reshapes and splits the projections across multiple heads (`num_heads = 2`, `head_dim = 4`).
   - Applies Scaled Dot-Product Attention across all attention heads in parallel.
   - Concatenates the head outputs and passes them through a final linear projection $W_O$.

3. **Verification & Testing:**
   - Evaluates single-head scaled dot-product attention with $Q, K, V$ tensors of shape `[1, 3, 4]`.
   - Tests the `MultiHeadAttention` module on an input tensor of shape `[1, 3, 8]`.
   - Outputs Query, Key, Value shapes, attention weights, multi-head attention weights shape `[1, 2, 3, 3]`, and final output shape `[1, 3, 8]`.

---

### Expected Output

```text
Scaled Dot-Product Attention
--------------------------------
Query Shape: torch.Size([1, 3, 4])
Key Shape: torch.Size([1, 3, 4])
Value Shape: torch.Size([1, 3, 4])

Attention Weights:
tensor([[[...]]])

Attention Output:
tensor([[[...]]])

Output Shape: torch.Size([1, 3, 4])


Multi-Head Attention
--------------------------------
Input Shape: torch.Size([1, 3, 8])
Number of Heads: 2
Attention Weights Shape: torch.Size([1, 2, 3, 3])

Multi-Head Attention Output:
tensor([[[...]]], grad_fn=<UnsafeViewBackward0>)

Output Shape: torch.Size([1, 3, 8])
```
