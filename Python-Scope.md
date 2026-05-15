Source:https://www.w3schools.com/python/python_scope.asp
<img width="1846" height="1018" alt="image" src="https://github.com/user-attachments/assets/a7118c61-df32-4db9-966e-3c708e7a8359" />

```python
def myfunc():
  x = 300
  print(x)

myfunc()
```
<img width="504" height="240" alt="image" src="https://github.com/user-attachments/assets/8ebd66f1-6846-4861-9680-20cbf519eb3b" />
# Function Inside Function
<img width="1936" height="486" alt="image" src="https://github.com/user-attachments/assets/99b94701-08a4-421b-ad4f-b90fdbd59b49" />

```python
def myfunc():
  x = 300
  def myinnerfunc():
    print(x)
  myinnerfunc()

myfunc()
```
<img width="456" height="304" alt="image" src="https://github.com/user-attachments/assets/8ac33da0-ef60-4fb9-bc4a-354701d0ddca" />
