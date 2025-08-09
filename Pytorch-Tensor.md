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

<img width="728" height="238" alt="image" src="https://github.com/user-attachments/assets/2d8cc5cb-78b3-42b7-8bcf-731489dad598" />
<img width="1614" height="574" alt="image" src="https://github.com/user-attachments/assets/eb62aa31-d921-41a8-91ba-5ca041c3fc2d" />

```python
torch.tensor([[1, 2], [3, 4]])     # dtype: torch.int64
torch.tensor([[1., 2.], [3., 4.]]) # dtype: torch.float32

```

<img width="1566" height="564" alt="image" src="https://github.com/user-attachments/assets/cf9e3c6f-8499-4983-aef2-117320997eb2" />

```python
m = torch.tensor([[1., 2.], [3., 4.]])

```

<img width="806" height="64" alt="image" src="https://github.com/user-attachments/assets/d134a45f-6e93-4fab-a345-ab32c7a91d43" />

```python
m = torch.tensor([[1, 2], [3, 4]], dtype=torch.float32)

```

```python
# Random tensors
r = torch.rand(2, 3)                     # uniform [0,1)
n = torch.randn(2, 3)                    # normal dist.

# Shape & dtype
print(r.shape, r.dtype)
```

<img width="966" height="652" alt="image" src="https://github.com/user-attachments/assets/13828c14-08f8-469d-8491-d852369de577" />

# Broadcasting
<img width="1480" height="182" alt="image" src="https://github.com/user-attachments/assets/4c61aff3-08bd-4c01-ae38-5a3b3fdb503d" />

```python
x = torch.ones(3, 1)    # shape (3,1)
y = torch.ones(1, 4)    # shape (1,4)
z = x + y               # shape (3,4) after broadcasting
print(z)

```

<img width="590" height="138" alt="image" src="https://github.com/user-attachments/assets/f695d8a3-774b-4287-8dd1-91df47f136ce" />

<img width="1590" height="452" alt="image" src="https://github.com/user-attachments/assets/9a229f84-04ea-49af-8854-87a1853218d2" />
