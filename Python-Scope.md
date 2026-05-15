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

# Global Scope
<img width="1772" height="568" alt="image" src="https://github.com/user-attachments/assets/4ba62b24-de6d-4006-8f07-46eb2312fe8e" />

```python
x = 300

def myfunc():
  print(x)

myfunc()

print(x)
```
<img width="570" height="372" alt="image" src="https://github.com/user-attachments/assets/d3870a91-c438-4114-a066-41afe05672f2" />
<img width="720" height="336" alt="image" src="https://github.com/user-attachments/assets/a78ece92-a50a-4a35-93e9-b61a227b40a5" />

