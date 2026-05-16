Source: https://www.w3schools.com/python/python_recursion.asp
<img width="1996" height="1000" alt="image" src="https://github.com/user-attachments/assets/2deea7ff-5482-446c-8ab2-8c8bedc8cc36" />

```python
def countdown(n):
  if n <= 0:
    print("Done!")
  else:
    print(n)
    countdown(n - 1)

countdown(5)
```
<img width="816" height="540" alt="image" src="https://github.com/user-attachments/assets/107d4ec7-f447-4e9f-b6c3-45a65f92a4e9" />

#Base Case and Recursive Case
<img width="1404" height="652" alt="image" src="https://github.com/user-attachments/assets/b34c6883-fadd-4609-b8ba-f06f8ecc8902" />

```python
def factorial(n):
  # Base case
  if n == 0 or n == 1:
    return 1
  # Recursive case
  else:
    return n * factorial(n - 1)

print(factorial(5))
```
<img width="840" height="432" alt="image" src="https://github.com/user-attachments/assets/b54a4618-920a-40d3-aa53-5ef1ec890689" />
<img width="1548" height="212" alt="image" src="https://github.com/user-attachments/assets/8414ef1e-50a8-4635-940f-c12ddafa44e5" />

# Explanation~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
<img width="1648" height="770" alt="image" src="https://github.com/user-attachments/assets/636e64e6-ba47-45c9-829c-80270c896c96" />
<img width="1328" height="602" alt="image" src="https://github.com/user-attachments/assets/c0cfe109-4931-4551-93aa-01ed2e1e2781" />


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~