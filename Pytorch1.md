#  Create the PyTorch (CPU) environment (CMD):

```python
cd "C:\Users\IAGhe\OneDrive\Documents\Learning\Python"
python -m venv pytorch-cpu
pytorch-cpu\Scripts\activate
python -m pip install --upgrade pip
python -m pip install ipykernel
python -m pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
python -m ipykernel install --user --name pytorch-cpu --display-name "PyTorch (CPU)"
python -m pip install --upgrade notebook
```
## Command: python -m pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
## Explanation:
<img width="1714" height="710" alt="image" src="https://github.com/user-attachments/assets/e7b9d6b9-4ddc-4e6d-b7ba-0fb061464923" />
<img width="1352" height="1004" alt="image" src="https://github.com/user-attachments/assets/b7c93eaa-8966-4fce-9391-18ce02c30d54" />
<img width="1652" height="1122" alt="image" src="https://github.com/user-attachments/assets/34ae6a46-661c-4b34-8c5f-bc46547dd95e" />
<img width="1738" height="682" alt="image" src="https://github.com/user-attachments/assets/cd4ab1bb-719d-4482-8d44-99e0ecabc68f" />
<img width="1678" height="236" alt="image" src="https://github.com/user-attachments/assets/60298e05-35bc-4fc2-bfa3-306464bd148d" />

---

## CMD Command:

```bash
python -m ipykernel install --user --name pytorch-cpu --display-name "PyTorch (CPU)"

```

## Explanation:
<img width="1792" height="1034" alt="image" src="https://github.com/user-attachments/assets/69b9b7c5-1336-465b-9273-6f38e85eb8b4" />
<img width="1642" height="778" alt="image" src="https://github.com/user-attachments/assets/ec4f5b71-a9b6-428b-ba87-cb805bcf5458" />
<img width="1730" height="844" alt="image" src="https://github.com/user-attachments/assets/31b11fdd-95f7-4d54-86de-27a5b0c792b3" />
<img width="1662" height="796" alt="image" src="https://github.com/user-attachments/assets/7365bf5e-182d-4e16-b4b0-44bc94111c95" />


## Launch: 

```python
cd "C:\Users\IAGhe\OneDrive\Documents\Learning\Python"
pytorch-cpu\Scripts\activate
python -m notebook
```
# Syllabus

Module 1 — Tensor & autograd essentials
Goals: Think in tensors; understand gradients.
Topics: Tensor shapes/dtypes, broadcasting, views vs copies, .requires_grad, .backward(), no_grad, gradient accumulation, clipping.
Exercise: Linear & logistic regression from scratch → compare with nn.Linear + CrossEntropyLoss.