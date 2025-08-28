[Home](https://github.com/igheyas/PythonTutorial/wiki/Pytorch)
<img width="1530" height="882" alt="image" src="https://github.com/user-attachments/assets/749d37c1-5a14-431e-842d-c6e95c46c48e" />

```python

import torch
import torch.nn as nn

class MLP(nn.Module):
    def __init__(self, in_features=28*28, hidden=(256, 128), num_classes=10, p=0.2):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(in_features, hidden[0]),
            nn.ReLU(),
            nn.Dropout(p),
            nn.Linear(hidden[0], hidden[1]),
            nn.ReLU(),
            nn.Dropout(p),
            nn.Linear(hidden[1], num_classes)
        )

        self._init_weights()

    def _init_weights(self):
        # Kaiming init for ReLU layers; biases to 0
        for m in self.modules():
            if isinstance(m, nn.Linear):
                nn.init.kaiming_uniform_(m.weight, nonlinearity="relu")
                nn.init.constant_(m.bias, 0.)

    def forward(self, x):
        # x: (N, 1, 28, 28) → flatten to (N, 784)
        x = x.view(x.size(0), -1)
        return self.net(x)

```

# Parameters and state_dict

```python
model = MLP()
# Inspect parameters
total = sum(p.numel() for p in model.parameters())
trainable = sum(p.numel() for p in model.parameters() if p.requires_grad)
print(f"Parameters: {trainable:,} / {total:,}")

# Save weights (state_dict = Python dict of tensors)
torch.save(model.state_dict(), "mlp_init.pth")

# Load weights later
model.load_state_dict(torch.load("mlp_init.pth", map_location="cpu"))

```
<img width="1132" height="944" alt="image" src="https://github.com/user-attachments/assets/d9077228-b4f7-439e-b355-914f3f586af6" />
<img width="1498" height="484" alt="image" src="https://github.com/user-attachments/assets/b71ede20-2d7d-45b4-ab97-417837b830f0" />

```python
import os, math, time, random
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader, random_split
from torchvision import datasets, transforms

# --- Reproducibility (good interview habit) ---
def seed_all(seed=42):
    random.seed(seed); torch.manual_seed(seed)
    torch.use_deterministic_algorithms(False)  # keep fast paths on CPU
seed_all(42)

# --- Data: Fashion-MNIST (28x28 greyscale, 10 classes) ---
transform = transforms.Compose([
    transforms.ToTensor(),                 # [0,1]
    transforms.Normalize((0.5,), (0.5,))   # zero-mean, unit-ish variance
])

root = "./data"
full_train = datasets.FashionMNIST(root, train=True, download=True, transform=transform)
test_set   = datasets.FashionMNIST(root, train=False, download=True, transform=transform)

# Split train into train/val
val_ratio = 0.1
n_val = int(len(full_train) * val_ratio)
n_train = len(full_train) - n_val
train_set, val_set = random_split(full_train, [n_train, n_val])

# Dataloaders (CPU friendly)
batch_size = 128
train_loader = DataLoader(train_set, batch_size=batch_size, shuffle=True, num_workers=2)
val_loader   = DataLoader(val_set,   batch_size=batch_size, shuffle=False, num_workers=2)
test_loader  = DataLoader(test_set,  batch_size=batch_size, shuffle=False, num_workers=2)

# --- Model, loss, optimiser ---
class MLP(nn.Module):
    def __init__(self, in_features=28*28, hidden=(256, 128), num_classes=10, p=0.2):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(in_features, hidden[0]),
            nn.ReLU(),
            nn.Dropout(p),
            nn.Linear(hidden[0], hidden[1]),
            nn.ReLU(),
            nn.Dropout(p),
            nn.Linear(hidden[1], num_classes)
        )
        self._init_weights()

    def _init_weights(self):
        for m in self.modules():
            if isinstance(m, nn.Linear):
                nn.init.kaiming_uniform_(m.weight, nonlinearity="relu")
                nn.init.constant_(m.bias, 0.)

    def forward(self, x):
        x = x.view(x.size(0), -1)
        return self.net(x)

device = torch.device("cpu")
model = MLP().to(device)
criterion = nn.CrossEntropyLoss()               # expects class indices (0..9)
optimizer = optim.Adam(model.parameters(), lr=1e-3)
# Optional: LR scheduler
scheduler = optim.lr_scheduler.ReduceLROnPlateau(optimizer, mode='min', factor=0.5, patience=2, verbose=False)

# --- Helpers: accuracy, train/eval one epoch ---
def accuracy_from_logits(logits, y_true):
    preds = logits.argmax(dim=1)
    return (preds == y_true).float().mean().item()

def train_one_epoch(model, loader, optimizer, criterion, max_grad_norm=None):
    model.train()
    running_loss, running_acc, n = 0.0, 0.0, 0
    for x, y in loader:
        x, y = x.to(device), y.to(device)

        optimizer.zero_grad()
        logits = model(x)
        loss = criterion(logits, y)
        loss.backward()

        if max_grad_norm is not None:
            nn.utils.clip_grad_norm_(model.parameters(), max_grad_norm)

        optimizer.step()

        bs = x.size(0)
        running_loss += loss.item() * bs
        running_acc  += (logits.argmax(1) == y).float().sum().item()
        n += bs

    return running_loss / n, running_acc / n

@torch.inference_mode()
def evaluate(model, loader, criterion):
    model.eval()
    running_loss, running_acc, n = 0.0, 0.0, 0
    for x, y in loader:
        x, y = x.to(device), y.to(device)
        logits = model(x)
        loss = criterion(logits, y)
        bs = x.size(0)
        running_loss += loss.item() * bs
        running_acc  += (logits.argmax(1) == y).float().sum().item()
        n += bs
    return running_loss / n, running_acc / n

# --- Early stopping ---
best_val_loss = float("inf")
best_path = "mlp_fmnist_best.pth"
patience = 3
min_delta = 1e-4
wait = 0

epochs = 5  # as requested
for epoch in range(1, epochs + 1):
    t0 = time.time()
    train_loss, train_acc = train_one_epoch(model, train_loader, optimizer, criterion, max_grad_norm=1.0)
    val_loss, val_acc = evaluate(model, val_loader, criterion)

    # Scheduler step (ReduceLROnPlateau expects val metric)
    scheduler.step(val_loss)

    improved = (best_val_loss - val_loss) > min_delta
    if improved:
        best_val_loss = val_loss
        torch.save(model.state_dict(), best_path)
        wait = 0
    else:
        wait += 1

    dt = time.time() - t0
    lr_current = optimizer.param_groups[0]["lr"]
    print(f"Epoch {epoch:02d} | {dt:5.1f}s | "
          f"train: loss {train_loss:.4f}, acc {train_acc*100:5.1f}% | "
          f"val: loss {val_loss:.4f}, acc {val_acc*100:5.1f}% | lr {lr_current:.3g}")

    if wait >= patience:
        print("Early stopping triggered.")
        break

# --- Load best and evaluate on test set ---
model.load_state_dict(torch.load(best_path, map_location=device))
test_loss, test_acc = evaluate(model, test_loader, criterion)
print(f"Test: loss {test_loss:.4f}, acc {test_acc*100:5.1f}%")

```

<img width="1462" height="266" alt="image" src="https://github.com/user-attachments/assets/9e90325b-e584-45ab-bfc8-8ebf8c6a1fc9" />

# Explanation

```python
import torch
import torch.nn as nn
```
<img width="1652" height="224" alt="image" src="https://github.com/user-attachments/assets/06c86f38-6a73-4a8b-8bf8-edbe175538ab" />

```python
class MLP(nn.Module):

```
<img width="1320" height="332" alt="image" src="https://github.com/user-attachments/assets/9d2f87f1-7741-4fa2-89be-bcca7ca1e68d" />

# 5: Constructor

```python
def __init__(self, in_features=28*28, hidden=(256, 128), num_classes=10, p=0.2):

```

<img width="1584" height="454" alt="image" src="https://github.com/user-attachments/assets/99895e69-4171-44c2-ae02-480f0096fbe5" />

# 6: Call to superclass constructor

```python
super().__init__()

```
<img width="1548" height="162" alt="image" src="https://github.com/user-attachments/assets/5ab35266-8505-4075-9fa2-fdfb758af149" />

# 7–14: Define the network

```python
self.net = nn.Sequential(
    nn.Linear(in_features, hidden[0]),
    nn.ReLU(),
    nn.Dropout(p),
    nn.Linear(hidden[0], hidden[1]),
    nn.ReLU(),
    nn.Dropout(p),
    nn.Linear(hidden[1], num_classes)
)

```

<img width="1628" height="534" alt="image" src="https://github.com/user-attachments/assets/a13473e0-027a-4faf-8226-fcdc602c5158" />
<img width="1626" height="1104" alt="image" src="https://github.com/user-attachments/assets/9eca981e-7a5e-43df-be59-900a58b4a9f2" />
<img width="1218" height="704" alt="image" src="https://github.com/user-attachments/assets/ac47025f-d465-44aa-9f3d-caa62e50c163" />
<img width="1536" height="752" alt="image" src="https://github.com/user-attachments/assets/8cd91bec-3249-40be-bf80-53a4b5ad05e5" />

---
<img width="1306" height="690" alt="image" src="https://github.com/user-attachments/assets/682e7ef9-9c9e-4188-8c0e-fd28dd370585" />
<img width="1588" height="594" alt="image" src="https://github.com/user-attachments/assets/e0877d11-515f-4113-8b45-ff7b66893c95" />

# Student: what is numel()---is it a built-in function?

<img width="1434" height="564" alt="image" src="https://github.com/user-attachments/assets/b2fc44ec-bd09-4cb0-9574-f7634d652072" />

```python
import torch

a = torch.tensor([1, 2, 3, 4])
print(a.shape)      # torch.Size([4])
print(a.numel())    # 4  (four elements total)

b = torch.ones(2, 3, 5)
print(b.shape)      # torch.Size([2, 3, 5])
print(b.numel())    # 2*3*5 = 30

c = torch.randn(784, 256)
print(c.numel())    # 200,704 (this would be a Linear layer weight matrix)

```
<img width="1804" height="1122" alt="image" src="https://github.com/user-attachments/assets/1888ca85-e137-4468-aebb-a165db66a4ed" />

<img width="1588" height="518" alt="image" src="https://github.com/user-attachments/assets/0af280f7-ddd3-4dd2-9fee-b4682e0b6308" />

<img width="1322" height="756" alt="image" src="https://github.com/user-attachments/assets/39394e8f-0615-4ad4-b886-b40b4a8c7082" />
<img width="1616" height="714" alt="image" src="https://github.com/user-attachments/assets/496826fb-0eba-49c9-bf97-40b6e06d0878" />
<img width="1590" height="648" alt="image" src="https://github.com/user-attachments/assets/7fbecaa5-1575-4a54-a7bc-f03bb2dc2357" />
<img width="1198" height="434" alt="image" src="https://github.com/user-attachments/assets/2a7ed0d3-73ea-4393-a98d-b5f7481eb23b" />

<img width="1510" height="812" alt="image" src="https://github.com/user-attachments/assets/546db102-2315-467f-86ba-7e7f437cb640" />
<img width="1206" height="424" alt="image" src="https://github.com/user-attachments/assets/09f3cde4-bd7b-4bf9-ba77-a3f43d12d30b" />
<img width="1598" height="938" alt="image" src="https://github.com/user-attachments/assets/c762ba26-6362-4b51-a0ce-80ae967bdfc8" />
<img width="1774" height="1088" alt="image" src="https://github.com/user-attachments/assets/f686d1f2-d58f-4c3e-b6c8-838f3ca9e956" />

Student: transforms.Compose()--is transforms a built-in class and Compose is its buil-in method?

TacherC: 
<img width="1812" height="692" alt="image" src="https://github.com/user-attachments/assets/8f9669df-3a0b-4562-89c4-e9ce292d2b52" />
<img width="1400" height="536" alt="image" src="https://github.com/user-attachments/assets/74c4c53c-1d67-49a9-a3d0-6b0b1e1f92df" />
<img width="1554" height="696" alt="image" src="https://github.com/user-attachments/assets/060f88ab-c94e-45c6-8b84-07a40f50e76c" />
<img width="1896" height="1206" alt="image" src="https://github.com/user-attachments/assets/92ecd2bb-edc8-467f-9243-342d55a0b308" />
<img width="1590" height="832" alt="image" src="https://github.com/user-attachments/assets/93527cec-9822-47d5-9bba-dd38d571234f" />
<img width="1676" height="374" alt="image" src="https://github.com/user-attachments/assets/f36e2075-9cae-4773-9119-8824f19059d6" />
<img width="1622" height="798" alt="image" src="https://github.com/user-attachments/assets/993febb8-a5c2-42a9-9e99-bb5df550f527" />
<img width="1188" height="530" alt="image" src="https://github.com/user-attachments/assets/a3c236a0-d8a1-48d9-b1da-96a3e3ecb6c0" />

# Student: transforms.Compose()--is transforms a built-in class and Compose is its buil-in method?

Teacher C:
<img width="1628" height="144" alt="image" src="https://github.com/user-attachments/assets/ecb5674e-d1ed-4a44-a0d0-ad0e341835f9" />

```python
from torchvision import transforms

```
<img width="1598" height="354" alt="image" src="https://github.com/user-attachments/assets/7277fd69-ef1b-47e7-8837-3dc6ba87f747" />
```python
transforms.Compose([...])

```
<img width="1508" height="336" alt="image" src="https://github.com/user-attachments/assets/6a7311a1-c968-4b60-97e2-d2512ce400aa" />

```python
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.5,), (0.5,))
])

```

<img width="1514" height="250" alt="image" src="https://github.com/user-attachments/assets/e3f251ed-73e6-4725-b654-9f133da462fe" />

```python
img, label = full_train[0]   # first sample
print(type(img), img.shape, label)
```
<img width="1426" height="558" alt="image" src="https://github.com/user-attachments/assets/0350b516-bdb3-451b-aa36-25094b9d6d73" />

# Fresh explanation of the code step-by-step
<img width="1752" height="730" alt="image" src="https://github.com/user-attachments/assets/b2c641dd-41ac-4aa3-ad1a-56eb034cd145" />
<img width="1366" height="762" alt="image" src="https://github.com/user-attachments/assets/6491df43-1089-4a71-8531-1277eecc4fe1" />
<img width="1624" height="770" alt="image" src="https://github.com/user-attachments/assets/74811b9c-8f44-499d-b67c-a114b50e0852" />
<img width="1378" height="930" alt="image" src="https://github.com/user-attachments/assets/66db3c5c-c65f-41a3-9064-a617bf400ea2" />
<img width="1616" height="666" alt="image" src="https://github.com/user-attachments/assets/7a9e678f-6518-4123-93dc-4082df5bdaa2" />

<img width="1566" height="712" alt="image" src="https://github.com/user-attachments/assets/2a853b1e-72eb-4b5f-9dc4-c6ead271f42d" />

<img width="1628" height="762" alt="image" src="https://github.com/user-attachments/assets/050c88f0-e97b-4704-87d3-432273808010" />
<img width="1628" height="796" alt="image" src="https://github.com/user-attachments/assets/6dc3b484-f273-4c83-9bc8-45d42afbac32" />
<img width="1046" height="932" alt="image" src="https://github.com/user-attachments/assets/b32bb477-f69a-4ac7-8a99-54e1e8c96453" />
<img width="1272" height="348" alt="image" src="https://github.com/user-attachments/assets/e888f405-8f45-4140-9496-9692c2dc3653" />
<img width="1640" height="928" alt="image" src="https://github.com/user-attachments/assets/3b27654a-56bc-4146-96c5-89ee0df815a9" />
<img width="1820" height="952" alt="image" src="https://github.com/user-attachments/assets/37176518-e086-4baf-ae3d-6d36dbcc59b2" />
<img width="1590" height="588" alt="image" src="https://github.com/user-attachments/assets/ef512652-d5c2-429d-b55a-ef55145e69e8" />
<img width="1436" height="988" alt="image" src="https://github.com/user-attachments/assets/b993e943-92f9-43ca-9049-5d00756ea506" />
<img width="1414" height="108" alt="image" src="https://github.com/user-attachments/assets/1376724b-93d9-409b-8ba5-ee27360f5e44" />

```python
    def _init_weights(self):
        for m in self.modules():
            if isinstance(m, nn.Linear):
                nn.init.kaiming_uniform_(m.weight, nonlinearity="relu")
                nn.init.constant_(m.bias, 0.)

```
self.modules() (PyTorch Module method) – iterates submodules (including self).

isinstance (Python built-in function).

nn.init.kaiming_uniform_ (PyTorch initialiser; in-place) – good for ReLU nets.

nn.init.constant_ (PyTorch initialiser; in-place).

```python
    def forward(self, x):
        x = x.view(x.size(0), -1)
        return self.net(x)

```
<img width="1408" height="348" alt="image" src="https://github.com/user-attachments/assets/602780b5-2878-424a-b8f4-77679c182159" />
<img width="1138" height="296" alt="image" src="https://github.com/user-attachments/assets/1b29454b-e0fd-4472-8d7e-2b4df52cce0c" />

```python
model = MLP().to(device)

```
<img width="1398" height="170" alt="image" src="https://github.com/user-attachments/assets/047ad02b-5227-4ba4-bd3d-a1c3d9dbd394" />

```python
criterion = nn.CrossEntropyLoss()               # expects class indices (0..9)

```
<img width="1718" height="142" alt="image" src="https://github.com/user-attachments/assets/4875aefa-7bb0-4b90-8ae4-bdf759df0f01" />

```python
optimizer = optim.Adam(model.parameters(), lr=1e-3)

```
<img width="1272" height="232" alt="image" src="https://github.com/user-attachments/assets/2f169c83-d514-412f-a343-e5aeddcb09ba" />

```python
scheduler = optim.lr_scheduler.ReduceLROnPlateau(optimizer, mode='min', factor=0.5, patience=2, verbose=False)

```
<img width="1704" height="370" alt="image" src="https://github.com/user-attachments/assets/80d9d098-4548-4dbd-9e08-911e08fa2c14" />

<img width="1222" height="90" alt="image" src="https://github.com/user-attachments/assets/dded23b6-2984-4459-97f9-35e4893b7233" />

```python
def accuracy_from_logits(logits, y_true):
    preds = logits.argmax(dim=1)
    return (preds == y_true).float().mean().item()

```
<img width="1238" height="400" alt="image" src="https://github.com/user-attachments/assets/eb9f7817-39e8-4383-a481-144ad001eb33" />

```python
def train_one_epoch(model, loader, optimizer, criterion, max_grad_norm=None):
    model.train()

```
