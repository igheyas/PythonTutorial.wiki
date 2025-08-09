Part 1 — Thinking in Tensors
Tensors are PyTorch’s core data structure (like NumPy arrays, but with GPU & autograd support).

## Creating tensors

```python
import torch

# Scalars
a = torch.tensor(3.14)    # default dtype: float32
a*a
```
#### Output:
<img width="368" height="90" alt="image" src="https://github.com/user-attachments/assets/801eb668-0416-4ba3-8f3e-edd9e1b3efac" />

```python
import torch

# Scalars
b = torch.tensor(5, dtype=torch.int32)   # integer tensor
b
```
<img width="1212" height="400" alt="image" src="https://github.com/user-attachments/assets/1f8e1f3d-e9aa-479e-9fdc-86e233c70786" />

```python
# 1D vector
v = torch.tensor([1, 2, 3])

```
<img width="516" height="200" alt="image" src="https://github.com/user-attachments/assets/7ec8769e-38a1-4111-8dc9-5b4319905e53" />

```python
# 2D matrix
m = torch.tensor([[1., 2.], [3., 4.]])
```