Source: https://www.w3schools.com/python/python_ref_string.asp

# Python String Methods
# Python String split() Method
<img width="1394" height="504" alt="image" src="https://github.com/user-attachments/assets/8eb82efe-36ee-484f-b9cd-1be44b22f664" />

```python
txt = "welcome to the jungle"

x = txt.split()

print(x)
```
<img width="1770" height="332" alt="image" src="https://github.com/user-attachments/assets/a00600b1-c782-492c-b370-cda3dddde6f8" />
<img width="1636" height="760" alt="image" src="https://github.com/user-attachments/assets/e44b8904-85d3-4886-b5f4-c81fe1791fc3" />
<img width="1948" height="768" alt="image" src="https://github.com/user-attachments/assets/57f6e5d2-a921-4e3b-8b07-4a5e235e6ec4" />

```python
txt = "hello, my name is Peter, I am 26 years old"

x = txt.split(", ")

print(x)
```
<img width="2052" height="306" alt="image" src="https://github.com/user-attachments/assets/527e8726-349e-4e61-9d2e-3d8a9ceb40e5" />
<img width="788" height="212" alt="image" src="https://github.com/user-attachments/assets/0fc7cdd6-23ec-4d68-9be9-7b4d871e2d95" />

```python
txt = "apple#banana#cherry#orange"

x = txt.split("#")

print(x)
```
<img width="1926" height="348" alt="image" src="https://github.com/user-attachments/assets/c16f84fc-6bc2-41ff-9f4a-08bc043e2a87" />
<img width="864" height="194" alt="image" src="https://github.com/user-attachments/assets/d48d1ba3-d30b-43ec-a8c4-96e35c33ccaa" />

```python
txt = "apple#banana#cherry#orange"

# setting the maxsplit parameter to 1, will return a list with 2 elements!
x = txt.split("#", 1)

print(x)
```
<img width="1806" height="446" alt="image" src="https://github.com/user-attachments/assets/8603f98b-d72d-4831-8edd-5e9bdf9f296e" />
