Here’s the exact CMD commands for your setup:

```bash
REM 1. Navigate to your target directory
cd C:\Users\IAGhe\OneDrive\Documents\Learning\Python

REM 2. Create a virtual environment (call it 'tf_cpu_env')
python -m venv tf_cpu_env

REM 3. Activate the virtual environment
tf_cpu_env\Scripts\activate

REM 4. Upgrade pip to latest
python -m pip install --upgrade pip

REM 5. Install TensorFlow (CPU) and Jupyter Notebook
pip install tensorflow jupyter ipykernel

REM 6. Make this virtual environment available in Jupyter
python -m ipykernel install --user --name=tf_cpu_env --display-name "Python (tf_cpu_env)"

REM 7. (Optional) Install extra common packages for data science
pip install numpy pandas matplotlib seaborn scikit-learn

REM 8. Launch Jupyter Notebook
jupyter notebook

```

# Step 2 — Verify TensorFlow Installation
Inside a notebook:

```python
import tensorflow as tf
print(tf.__version__)
print("Eager execution:", tf.executing_eagerly())
```

# Output:
<img width="420" height="114" alt="image" src="https://github.com/user-attachments/assets/9f5374bf-119b-4e1a-b7f1-50990a9118b1" />

<img width="1232" height="470" alt="image" src="https://github.com/user-attachments/assets/c081fd78-064a-4d83-862e-378c9c7455be" />

```python
t = tf.constant([[1, 2], [3, 4]], dtype=tf.float32)
print(t)
print("Shape:", t.shape)
print("Dtype:", t.dtype)
```
# Output:
<img width="664" height="210" alt="image" src="https://github.com/user-attachments/assets/454c7725-70f9-45d8-a013-b8673533fcea" />

```python
t = tf.constant([[1, 2], [3, 4]], dtype=tf.float32)
print(t)
print("Shape:", t.shape)
print("Dtype:", t.dtype)

```

# Output:
<img width="748" height="276" alt="image" src="https://github.com/user-attachments/assets/ea553e19-d2bd-4f04-83ec-d3b72c9f82ac" />


```python
# Change dtype
t_int = tf.cast(t, dtype=tf.int32)
print(t_int)

```
# Output:
<img width="648" height="132" alt="image" src="https://github.com/user-attachments/assets/baedb6e6-8c1a-4652-b746-44ba2f0fe278" />
