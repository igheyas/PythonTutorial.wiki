Source: https://www.w3schools.com/python/python_try_except.asp
<img width="1666" height="620" alt="image" src="https://github.com/user-attachments/assets/a8764579-2787-4eee-8401-ffba59652661" />
<img width="1696" height="648" alt="image" src="https://github.com/user-attachments/assets/e195ba49-f87b-49f3-a54b-a2859944349a" />

# Exception Handling
<img width="1528" height="526" alt="image" src="https://github.com/user-attachments/assets/b56c8a6e-6b62-49af-9baa-33ccc04031e8" />

```python
try:
  print(x)
except:
  print("An exception occurred")
```

<img width="1860" height="448" alt="image" src="https://github.com/user-attachments/assets/dafece37-28a3-48c7-9d90-8af6f345e01b" />
<img width="1064" height="480" alt="image" src="https://github.com/user-attachments/assets/092f27b6-1f12-4796-ac56-0c2144aeeb2d" />

# Many Exceptions
<img width="1724" height="396" alt="image" src="https://github.com/user-attachments/assets/dcd9a42c-9b9c-4930-a7d6-30270436e51c" />

```python
try:
  print(x)
except NameError:
  print("Variable x is not defined")
except:
  print("Something else went wrong")
```
<img width="1972" height="306" alt="image" src="https://github.com/user-attachments/assets/c768af4c-deac-4dea-9f93-f883339467ca" />

# Else
<img width="1760" height="402" alt="image" src="https://github.com/user-attachments/assets/fd8c05fa-8e3b-4b03-9c80-6995e301aaf0" />

```python
#The try block does not raise any errors, so the else block is executed:

try:
  print("Hello")
except:
  print("Something went wrong")
else:
  print("Nothing went wrong")
```
<img width="1676" height="528" alt="image" src="https://github.com/user-attachments/assets/c36abc72-b552-4ae0-954b-d553b15f25bb" />
<img width="1938" height="540" alt="image" src="https://github.com/user-attachments/assets/0e0dfb7d-9cd2-407d-abf4-0891de474f12" />
<img width="1076" height="630" alt="image" src="https://github.com/user-attachments/assets/3aaeafa9-bda9-41fb-b6d7-898d1fb9d3a7" />
<img width="1554" height="742" alt="image" src="https://github.com/user-attachments/assets/0eea6dd3-6572-4178-979e-d7f875f43733" />
<img width="1170" height="96" alt="image" src="https://github.com/user-attachments/assets/23b9be93-a92d-42a8-9181-259663ec424f" />

```python
try:
    print(x)               # ← x not defined → NameError!
except:
    print("Something went wrong")   # ← runs! ✅
else:
    print("Nothing went wrong")     # ← SKIPPED — error occurred!
```
<img width="1218" height="816" alt="image" src="https://github.com/user-attachments/assets/4b30cf79-fdf1-4ce4-980c-52510ab564b4" />
<img width="478" height="68" alt="image" src="https://github.com/user-attachments/assets/8ba8532d-fbb1-4158-ac93-1a0523e8f414" />

```python
try:
    result = 10 / 2        # no error
except ZeroDivisionError:
    print("Cannot divide by zero!")   # skipped
else:
    print("Result:", result)          # ✅ runs → "Result: 5.0"
finally:
    print("Always runs!")             # ✅ always runs
```
<img width="690" height="348" alt="image" src="https://github.com/user-attachments/assets/5891c357-20c5-4366-a5f4-a4c5f0514a86" />

```python
try:
    result = 10 / 0        # ZeroDivisionError!
except ZeroDivisionError:
    print("Cannot divide by zero!")   # ✅ runs
else:
    print("Result:", result)          # skipped
finally:
    print("Always runs!")             # ✅ always runs
```
<img width="818" height="394" alt="image" src="https://github.com/user-attachments/assets/257d1667-741a-4d7f-ab84-005c5f5b8caf" />

```python
try:
    f = open("data.txt")
    data = f.read()
except FileNotFoundError:
    print("File not found!")
else:
    print("File read successfully!")   # only runs if file opened fine
    process(data)                      # safe to use data here!
finally:
    f.close()                          # always close file!

```
<img width="1700" height="756" alt="image" src="https://github.com/user-attachments/assets/bf4cc98b-72a8-45b9-958e-6293962ed426" />
