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

```python
# Reshape
t_reshaped = tf.reshape(t, (4, 1))
print(t_reshaped)
```
## Output:
<img width="642" height="194" alt="image" src="https://github.com/user-attachments/assets/d4fd0435-7cd7-460c-950f-7dd0ec38fdd2" />

<img width="1302" height="342" alt="image" src="https://github.com/user-attachments/assets/84ef0898-5ddb-41a6-a2b6-2c3dc0c2a80e" />

```python
a = tf.constant([1, 2, 3], dtype=tf.float32)
b = tf.constant([[1], [2], [3]], dtype=tf.float32)
print(a + b)  # Broadcasting

```
## Output:
<img width="804" height="168" alt="image" src="https://github.com/user-attachments/assets/bf609fb4-1b6c-4373-9599-5e318d123960" />

# tf.math Operations in TensorFlow

```python
import tensorflow as tf

# Example tensors
x = tf.constant([1.0, 2.0, 3.0], dtype=tf.float32)
y = tf.constant([4.0, 5.0, 6.0], dtype=tf.float32)

print("x:", x.numpy())
print("y:", y.numpy())
```
## Output:
<img width="304" height="88" alt="image" src="https://github.com/user-attachments/assets/1ba46bd9-ddc7-4c32-aeaf-af832eb3642e" />

```python
# --- Basic arithmetic ---
print("\nAddition:", tf.add(x, y).numpy())       # x + y
print("Subtraction:", tf.subtract(x, y).numpy()) # x - y
print("Multiplication:", tf.multiply(x, y).numpy()) # x * y
print("Division:", tf.divide(x, y).numpy())      # x / y

```

## Output:
<img width="608" height="204" alt="image" src="https://github.com/user-attachments/assets/c4f9bc33-faa8-4bf7-97fe-970c3e995979" />

```python
# --- Reductions ---
print("\nSum of x:", tf.reduce_sum(x).numpy())     # 1.0 + 2.0 + 3.0
print("Mean of y:", tf.reduce_mean(y).numpy())     # average of y
```
## Output:
<img width="450" height="122" alt="image" src="https://github.com/user-attachments/assets/4a1756a9-c506-49d2-8551-d54e8ad38a9c" />

```python
# --- Mathematical functions ---
print("\nExponent (e^x):", tf.math.exp(x).numpy())
print("Natural log:", tf.math.log(y).numpy())
print("Square root:", tf.math.sqrt(y).numpy())

```
## Output:
<img width="854" height="172" alt="image" src="https://github.com/user-attachments/assets/30b0b6c5-9530-4207-b22a-147d57730403" />

```python
# --- Combining operations ---
z = tf.multiply(x, y)  # elementwise product
result = tf.reduce_mean(tf.math.sqrt(z))
print("\nMean of sqrt(x * y):", result.numpy())
```

## Output:
<img width="760" height="270" alt="image" src="https://github.com/user-attachments/assets/9ea1542c-7811-4e70-b819-50d597e6651f" />

<img width="1584" height="452" alt="image" src="https://github.com/user-attachments/assets/24418f65-afe6-4aab-bd53-adf0dd94a81c" />
