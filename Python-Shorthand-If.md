[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-If-Statement)

Source:https://www.w3schools.com/python/python_if_shorthand.asp
<img width="1782" height="694" alt="image" src="https://github.com/user-attachments/assets/2df7b8dd-5f31-4dd5-9db3-7d37806b799b" />

```python
a = 5
b = 2
if a > b: print("a is greater than b")
```
<img width="794" height="234" alt="image" src="https://github.com/user-attachments/assets/9f97d3ee-a9e3-4b6c-b16f-186184cd813f" />
<img width="1004" height="152" alt="image" src="https://github.com/user-attachments/assets/655f9a2d-a34a-44c7-9a1f-149dcfb4e4c7" />
<img width="1658" height="482" alt="image" src="https://github.com/user-attachments/assets/0db922ff-74dd-4dc1-abb7-b65370f49aab" />

```python
a = 2
b = 330
print("A") if a > b else print("B")
```
<img width="760" height="230" alt="image" src="https://github.com/user-attachments/assets/10b43d28-60fc-4655-9ac6-836296b7ab2f" />
<img width="1204" height="174" alt="image" src="https://github.com/user-attachments/assets/84c1d6bf-9260-4a9e-a1ff-998ff81446d4" />
<img width="1230" height="346" alt="image" src="https://github.com/user-attachments/assets/f8d496b0-9eee-4123-afbc-a2f03dd23318" />

```python
a = 10
b = 20
bigger = a if a > b else b
print("Bigger is", bigger)
```
<img width="676" height="240" alt="image" src="https://github.com/user-attachments/assets/06f42538-455d-486a-9749-6c941923d2db" />
<img width="1212" height="654" alt="image" src="https://github.com/user-attachments/assets/32f0aba5-c4fb-4f0a-92af-520bf9ddf012" />

```python
a = 330
b = 330
print("A") if a > b else print("=") if a == b else print("B")

```
<img width="1106" height="292" alt="image" src="https://github.com/user-attachments/assets/1e543ffc-a318-48bc-b3f1-8ad7103fe022" />

```python
x = 15
y = 20
max_value = x if x > y else y
print("Maximum value:", max_value)
```
<img width="908" height="332" alt="image" src="https://github.com/user-attachments/assets/a9e7be53-24fd-45fc-8828-4ed93d691a96" />
<img width="1742" height="944" alt="image" src="https://github.com/user-attachments/assets/f5139960-f1c7-43f9-8d86-d22367403695" />

```python
if condition:
    result = value_if_true
else:
    result = value_if_false
```
<img width="532" height="114" alt="image" src="https://github.com/user-attachments/assets/c426dbec-5819-4eae-86d9-464b00945009" />

```python
result = value_if_true if condition else value_if_false
```
<img width="1362" height="318" alt="image" src="https://github.com/user-attachments/assets/d7140d0d-de6a-4d57-b4b9-f3433295da7e" />

```python
score = 85

if score >= 50:
    grade = "Pass"
else:
    grade = "Fail"

print(grade)  # Output: Pass
```
<img width="596" height="106" alt="image" src="https://github.com/user-attachments/assets/d70d1bb9-8182-4174-a9ce-6e4d32038f0a" />

```python
score = 85

grade = "Pass" if score >= 50 else "Fail"

print(grade)  # Output: Pass
```
<img width="1664" height="534" alt="image" src="https://github.com/user-attachments/assets/9643fd74-e90e-49d9-8b98-cb8c93c7d9e0" />
<img width="1618" height="708" alt="image" src="https://github.com/user-attachments/assets/6f55dcbb-1e01-4992-b6e1-5a1afba13089" />
<img width="590" height="202" alt="image" src="https://github.com/user-attachments/assets/7f1139ad-eef4-44f7-9456-0ae91cae0e95" />

```python
username = ""
display_name = username if username else "Guest"
print("Welcome,", display_name)
```
<img width="2034" height="690" alt="image" src="https://github.com/user-attachments/assets/a1d00442-e6b1-44cb-8150-2dbc3bc41912" />
