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

```python
t = torch.arange(6).reshape(2, 3)
view_t = t.view(3, 2)        # reshapes without copying
copy_t = t.clone().reshape(3, 2)  # makes a copy

```

<img width="1600" height="794" alt="image" src="https://github.com/user-attachments/assets/12eef2f0-f20a-4fbd-90b0-f3028359e313" />
<img width="1226" height="596" alt="image" src="https://github.com/user-attachments/assets/b5279788-2786-4635-818d-ed66260842e7" />
<img width="1662" height="760" alt="image" src="https://github.com/user-attachments/assets/46bc341a-8027-48e1-a980-efa1ee904154" />
<img width="1292" height="930" alt="image" src="https://github.com/user-attachments/assets/3543872e-e18d-49af-9ca6-53425959408e" />
<img width="1514" height="952" alt="image" src="https://github.com/user-attachments/assets/edc068be-90e6-4b58-a6da-14ea978ac00d" />

```python
<img width="874" height="518" alt="image" src="https://github.com/user-attachments/assets/20a2f622-3d16-4712-8cbc-bab0598aefe1" />

```
<img width="530" height="198" alt="image" src="https://github.com/user-attachments/assets/8c603490-559f-4447-99fc-1ab277c42022" />

```python
t = torch.arange(6)
t

```
# Output
<img width="508" height="80" alt="image" src="https://github.com/user-attachments/assets/b516fb7c-3a2a-4ffb-a08e-3cf951b52fee" />


```python
t = torch.arange(6).reshape(2,3)
t
```
# Outut:
<img width="444" height="116" alt="image" src="https://github.com/user-attachments/assets/3e9abe6e-286e-43a0-8059-834540a8732a" />

```python
view_t = t.view(3, 2)  # reshapes without copying
t
```
<img width="396" height="100" alt="image" src="https://github.com/user-attachments/assets/0596eae7-d086-4fb8-8ecd-57550c218b6f" />
<img width="516" height="254" alt="image" src="https://github.com/user-attachments/assets/f845b7b9-261d-4053-9205-165d074e3424" />

```python
view_t[0, 0] = 99
print(t)   # the original tensor `t` will now also have 99 in the same memory spot
```
<img width="1398" height="204" alt="image" src="https://github.com/user-attachments/assets/10f39c3d-b980-4ad7-83b6-09b54230c416" />

```python
copy_t = t.clone().reshape(3, 2)  # makes a copy
copy_t
```
<img width="748" height="248" alt="image" src="https://github.com/user-attachments/assets/c2e70211-1756-48b7-aab9-8a6c0c71f18d" />

```python
copy_t[0, 0] = 77
print(t)   # original stays unchanged
```
<img width="652" height="332" alt="image" src="https://github.com/user-attachments/assets/e22d5df6-4b89-42c7-a707-65058e3d09d7" />

# Part 2 — Autograd Basics
PyTorch tracks operations on tensors with requires_grad=True.

.requires_grad

```python
x = torch.tensor(2.0, requires_grad=True)
y = x**2 + 3*x + 1
y.backward()   # dy/dx computed automatically
print(x.grad)  # derivative at x=2 → 2*x + 3 = 7

```

# Output
<img width="756" height="406" alt="image" src="https://github.com/user-attachments/assets/2152358a-f1ef-4b1b-886b-3c4cff004f8b" />
<img width="1622" height="940" alt="image" src="https://github.com/user-attachments/assets/73b6fe23-c910-4d7e-b0b1-5277c721e810" />
<img width="1682" height="862" alt="image" src="https://github.com/user-attachments/assets/cdf0b3fb-8b7c-4401-b2e6-ce09101e8c45" />
<img width="1526" height="914" alt="image" src="https://github.com/user-attachments/assets/89195821-3b46-446f-b2a8-e48e38e84164" />
<img width="1220" height="844" alt="image" src="https://github.com/user-attachments/assets/312243fe-9f23-41a3-931d-7fd6a331adc9" />
<img width="1610" height="600" alt="image" src="https://github.com/user-attachments/assets/ad01259a-dd0f-4266-9a01-98fe523686fe" />

<img width="1166" height="200" alt="image" src="https://github.com/user-attachments/assets/1a2e5949-ca06-4054-a5a6-80018a6f6353" />

```python
with torch.no_grad():
    y = x**2  # no gradient history is recorded
```
# Output
<img width="274" height="56" alt="image" src="https://github.com/user-attachments/assets/39408ef6-09dc-4807-8f29-508fb8d3f7ca" />


Student: what is gradient accumulation?

Teacher C:
<img width="1666" height="814" alt="image" src="https://github.com/user-attachments/assets/07524e2e-a5c8-488f-9d0c-ae8770123227" />

```python
import torch

x = torch.tensor(2.0, requires_grad=True)

for _ in range(2):
    y = x * 3
    y.backward()
    print("Grad after backward:", x.grad)

```
<img width="1150" height="500" alt="image" src="https://github.com/user-attachments/assets/bb4f963d-5642-4e82-acd6-1f9256b9e989" />

<img width="1630" height="464" alt="image" src="https://github.com/user-attachments/assets/1e7138b4-83d5-418f-8e1d-0a5dd6ad9a11" />

```python
optimizer.zero_grad()  # Preferred when using optimizers
# or
x.grad.zero_()         # For manual param updates

```

<img width="1610" height="506" alt="image" src="https://github.com/user-attachments/assets/dd109cee-c78e-413f-aefc-72e3ed343131" />

```python
accum_steps = 4
optimizer.zero_grad()

for i, (inputs, targets) in enumerate(data_loader):
    outputs = model(inputs)
    loss = criterion(outputs, targets)
    loss.backward()  # accumulate grads

    if (i + 1) % accum_steps == 0:
        optimizer.step()
        optimizer.zero_grad()

```
<img width="1678" height="538" alt="image" src="https://github.com/user-attachments/assets/bd86f86c-d682-4150-b4e6-a64faddf64db" />

Student: just to confirm gradient is percentage change in y for 1% change in X--right?

Teacher C:

<img width="1700" height="1088" alt="image" src="https://github.com/user-attachments/assets/a61e176e-423c-483e-90cb-30c7e41a2a38" />
<img width="1638" height="600" alt="image" src="https://github.com/user-attachments/assets/2acd77a7-d036-4908-8a11-f042b29c2ca1" />
<img width="1616" height="602" alt="image" src="https://github.com/user-attachments/assets/2f085bfc-4a72-4399-b8a5-8bab12cdccf6" />
---
Student: explain gradient clipping ---what is procedure to prevent exploding gradients. Explain torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)--word by word

Teacher C:
<img width="1666" height="762" alt="image" src="https://github.com/user-attachments/assets/cfb578e9-5cc7-40e9-9718-58bb3730efdb" />
<img width="1490" height="718" alt="image" src="https://github.com/user-attachments/assets/833e7aae-b698-4a40-a563-3e51da287b5b" />

```python
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)

```

<img width="1762" height="950" alt="image" src="https://github.com/user-attachments/assets/9019c273-de70-440b-adf7-2bbcb9cff16b" />
<img width="1532" height="1030" alt="image" src="https://github.com/user-attachments/assets/df524464-ab6c-4bed-a144-aa5e1d2a8dd4" />
<img width="1118" height="306" alt="image" src="https://github.com/user-attachments/assets/addb76ff-0d2f-4e86-8a79-dd27f51a5cfa" />

```python
for batch in data_loader:
    optimizer.zero_grad()
    outputs = model(batch_inputs)
    loss = criterion(outputs, batch_labels)
    loss.backward()

    # Clip gradients BEFORE the optimiser step
    torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)

    optimizer.step()

```

<img width="1786" height="554" alt="image" src="https://github.com/user-attachments/assets/24580d7f-9dd1-44ba-86de-57efc06f8a54" />

<img width="976" height="194" alt="image" src="https://github.com/user-attachments/assets/c9df685b-3cd0-49b9-a020-815244a17730" />

```python
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)

```

<img width="1288" height="386" alt="image" src="https://github.com/user-attachments/assets/b3526d5e-b842-491e-a52f-143ae331240a" />

```python
# Data
X = torch.rand(100, 1)
y = 3 * X + 2 + 0.1 * torch.randn(100, 1)  # add small noise

# Params (start random, require grads)
w = torch.randn(1, requires_grad=True)
b = torch.randn(1, requires_grad=True)

lr = 0.1

for epoch in range(100):
    # Forward pass
    y_pred = w * X + b
    loss = torch.mean((y_pred - y)**2)

    # Backward pass
    loss.backward()

    # Update
    with torch.no_grad():
        w -= lr * w.grad
        b -= lr * b.grad

    # Zero grads
    w.grad.zero_()
    b.grad.zero_()

print(f"Learned w: {w.item():.3f}, b: {b.item():.3f}")

```

Student: b = torch.randn(1, requires_grad=True)--explain this word-by-word. b is constant --why is measuring gradient with it

Teacher C:

<img width="384" height="96" alt="image" src="https://github.com/user-attachments/assets/07dbedab-fffc-4425-ae23-b826c9910318" />

```python
b = torch.randn(1, requires_grad=True)

```
<img width="1232" height="652" alt="image" src="https://github.com/user-attachments/assets/6ec34bff-4f84-4ca3-a2e2-29664e530cfa" />
<img width="1734" height="966" alt="image" src="https://github.com/user-attachments/assets/94b9ba2f-28c0-4dd6-ab54-7c958e59a277" />
<img width="1910" height="932" alt="image" src="https://github.com/user-attachments/assets/17f1e33c-35b2-431b-8f90-679af813f2b4" />
<img width="1910" height="838" alt="image" src="https://github.com/user-attachments/assets/407f6c66-bd1b-4f29-b49f-b240dbc03664" />
<img width="1240" height="362" alt="image" src="https://github.com/user-attachments/assets/b10ec9e6-297b-4d57-ad20-feb12f122ef0" />

Student: can you explain  # Zero grads
    w.grad.zero_()
    b.grad.zero_()---what these two lines doing

<img width="1664" height="506" alt="image" src="https://github.com/user-attachments/assets/2aac981c-d652-45a5-9abc-77fa897c089a" />

```python
loss.backward()

```
<img width="1634" height="510" alt="image" src="https://github.com/user-attachments/assets/cf2e6e10-d22d-4bc0-950d-7144d443f666" />

```python
# Zero grads
w.grad.zero_()
b.grad.zero_()

```
<img width="1362" height="738" alt="image" src="https://github.com/user-attachments/assets/5416a7cf-6923-4d86-bec3-f409302e13f6" />

```python
w.grad.zero_()

```
<img width="1326" height="566" alt="image" src="https://github.com/user-attachments/assets/152ca472-d234-40da-85f7-fe563eaf5a15" />

```text
# Suppose gradient from batch 1 is 0.3
# Gradient from batch 2 is 0.2

First backward: w.grad = 0.3
Second backward: w.grad = 0.5  # 0.3 + 0.2 (accumulated!)

```
<img width="1252" height="354" alt="image" src="https://github.com/user-attachments/assets/ec4548c5-380b-4223-937a-2a69baf9c5ce" />

```python
optimizer = torch.optim.SGD([w, b], lr=0.1)

```
<img width="1656" height="748" alt="image" src="https://github.com/user-attachments/assets/d9ec41a9-97b7-4c9a-81bf-5d1f356cc0da" />

# Logistic Regression (LR)
<img width="1236" height="382" alt="image" src="https://github.com/user-attachments/assets/106c130c-ce20-49f9-a743-e25acdddaf21" />

```python
# Dummy binary data
X = torch.randn(100, 2)
y = (X[:, 0] + X[:, 1] > 0).float().view(-1, 1)  # label=1 if sum>0

w = torch.randn(2, 1, requires_grad=True)
b = torch.randn(1, requires_grad=True)
lr = 0.1

def sigmoid(z):
    return 1 / (1 + torch.exp(-z))

for epoch in range(200):
    # Forward
    z = X @ w + b
    y_pred = sigmoid(z)
    loss = -torch.mean(y * torch.log(y_pred + 1e-8) + (1-y) * torch.log(1-y_pred + 1e-8))

    # Backward
    loss.backward()

    # Update
    with torch.no_grad():
        w -= lr * w.grad
        b -= lr * b.grad

    w.grad.zero_()
    b.grad.zero_()

print("Final loss:", loss.item())

```

## Explain

```python
y = (X[:, 0] + X[:, 1] > 0).float().view(-1, 1)  # label=1 if sum>0

```

<img width="1658" height="598" alt="image" src="https://github.com/user-attachments/assets/0a90c414-aa74-4a00-bfc7-226f5fdbd60c" />
<img width="1426" height="932" alt="image" src="https://github.com/user-attachments/assets/fe9fcc70-ebd1-4fea-af9b-7738de3d694f" />
<img width="1420" height="624" alt="image" src="https://github.com/user-attachments/assets/2d5b3572-01b1-4c58-aadd-3ad7e11c1813" />
<img width="1976" height="1106" alt="image" src="https://github.com/user-attachments/assets/a04dbbfc-9be2-4442-bba0-453b701a75ee" />
<img width="1082" height="492" alt="image" src="https://github.com/user-attachments/assets/461a4c39-57aa-48c4-b187-75977f383cbd" />
<img width="1358" height="718" alt="image" src="https://github.com/user-attachments/assets/979146b6-8e59-4fd3-ad67-336ada9ef04f" />
<img width="1670" height="796" alt="image" src="https://github.com/user-attachments/assets/f2c31c59-9554-4c24-8590-70a44607a049" />
<img width="1624" height="972" alt="image" src="https://github.com/user-attachments/assets/989cb1a3-b17a-49a3-9b14-db6da7be1d13" />
<img width="1614" height="396" alt="image" src="https://github.com/user-attachments/assets/13d236eb-a401-4bc1-a29b-90403fc920b3" />
<img width="658" height="118" alt="image" src="https://github.com/user-attachments/assets/5735adb8-b291-4325-80fd-be936ff7db16" />

```python
import torch

X = torch.tensor([
    [ 2.0,  1.0],   # sum =  3.0 (>0) → 1.0
    [-1.0,  0.5],   # sum = -0.5 (<=0) → 0.0
    [-2.0, -3.0],   # sum = -5.0 (<=0) → 0.0
    [ 0.5,  0.5]    # sum =  1.0 (>0) → 1.0
])

y = (X[:, 0] + X[:, 1] > 0).float().view(-1, 1)
print(y)

```
<img width="672" height="422" alt="image" src="https://github.com/user-attachments/assets/ef5f9fb2-5609-41cf-b6fc-a0c8c7d9c65e" />

<img width="1568" height="800" alt="image" src="https://github.com/user-attachments/assets/c189dcbe-9996-489f-a3a3-bae2d3b1f67e" />

```python
y = torch.where(X[:, 0] + X[:, 1] > 0, 1.0, -1.0).view(-1, 1)

```

Student: view(-1, 1) → reshapes from shape (N,) to (N, 1) but does not turn zeros into -1. is this shape (N,)--a vector and (N, 1) is this a matrix--what is the difference

Teacher C:
<img width="1600" height="740" alt="image" src="https://github.com/user-attachments/assets/0c5de4ef-a7d9-4267-8c8b-54906e36fe65" />

```python
v = torch.tensor([1., 2., 3.])
print(v.shape)  # torch.Size([3])

```
<img width="1198" height="510" alt="image" src="https://github.com/user-attachments/assets/d1e0a762-8088-45ad-8dd3-776354c2706a" />

```python
m = torch.tensor([[1.], [2.], [3.]])
print(m.shape)  # torch.Size([3, 1])

```

<img width="1638" height="1038" alt="image" src="https://github.com/user-attachments/assets/519c05b0-7eee-4054-bd1c-18f64b417693" />
<img width="1500" height="622" alt="image" src="https://github.com/user-attachments/assets/0306ad7e-3130-4971-968f-993a0baf3c60" />
<img width="1146" height="726" alt="image" src="https://github.com/user-attachments/assets/679f45c3-9aec-44ed-ab1a-b89c94f73d75" />

Student: z = X @ w + b---what is @ here

Teacher C:

<img width="1800" height="832" alt="image" src="https://github.com/user-attachments/assets/eeb62e56-0a83-4e9d-b25f-ac54934d1b63" />


```python
z = X @ w + b

```

<img width="1544" height="778" alt="image" src="https://github.com/user-attachments/assets/6c1b092b-3918-4ef0-abd7-0a9e5b42b3e1" />

```python
import torch

X = torch.tensor([[1., 2.],
                  [3., 4.],
                  [5., 6.]])   # shape (3, 2)
w = torch.tensor([[0.5],
                  [1.0]])      # shape (2, 1)
b = torch.tensor([0.1])        # shape (1,)

z = X @ w + b
print(z)

```
<img width="1242" height="756" alt="image" src="https://github.com/user-attachments/assets/a60ce689-d3fd-4566-bc41-0fa126682bdd" />


Student: loss = -torch.mean(y * torch.log(y_pred + 1e-8) + (1-y) * torch.log(1-y_pred + 1e-8))--what is 1e-8 here

Teacher C:

<img width="426" height="102" alt="image" src="https://github.com/user-attachments/assets/f6e8e34b-2a5b-4bfe-a47e-3e0925baf907" />

```python
loss = -torch.mean(y * torch.log(y_pred + 1e-8) + (1-y) * torch.log(1-y_pred + 1e-8))

```
<img width="1300" height="772" alt="image" src="https://github.com/user-attachments/assets/e6799be0-2043-4137-9c22-4d2a25e6fc2c" />
<img width="1592" height="1054" alt="image" src="https://github.com/user-attachments/assets/1d6170f8-de86-4f61-a648-58c0ff91b8c7" />
<img width="936" height="100" alt="image" src="https://github.com/user-attachments/assets/bd15d00f-46b1-4572-b6cd-641f96db9ed7" />

```python
torch.nn.BCELoss()
# or
torch.nn.BCEWithLogitsLoss()

```
<img width="1614" height="308" alt="image" src="https://github.com/user-attachments/assets/5dd8fa8b-2ddf-4553-8a55-7e2b517a0742" />



[Home](https://github.com/igheyas/PythonTutorial/wiki/Pytorch1)
