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