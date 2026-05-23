Source: https://www.w3schools.com/python/python_strings_format.asp
<img width="1566" height="676" alt="image" src="https://github.com/user-attachments/assets/fbdabe14-c6dc-40da-abf9-a6198cc9f80f" />

```python
age = 36
#This will produce an error:
txt = "My name is John, I am " + age
print(txt) 
```
<img width="2358" height="374" alt="image" src="https://github.com/user-attachments/assets/beaafc30-8e2e-4fcf-a816-ca59640f10d2" />

<img width="1394" height="168" alt="image" src="https://github.com/user-attachments/assets/07c6f2e7-a539-4e65-9c41-6443b6146a46" />

# F-strings
<img width="1952" height="584" alt="image" src="https://github.com/user-attachments/assets/fadf48aa-29ce-4a27-a887-c860ebb9795e" />

```python
age = 36
txt = f"My name is John, I am {age}"
print(txt)

```
<img width="2054" height="194" alt="image" src="https://github.com/user-attachments/assets/ac712866-d98f-4168-afa1-58d3009859cd" />

#Placeholders and Modifiers
<img width="1556" height="436" alt="image" src="https://github.com/user-attachments/assets/9414d5f5-7b28-489a-95ef-d15803f54403" />

```python
price = 59
txt = f"The price is {price} dollars"
print(txt)

```
<img width="1652" height="182" alt="image" src="https://github.com/user-attachments/assets/6a0c95a3-b75d-4860-88c8-5e7b6d2a1dba" />
<img width="1858" height="482" alt="image" src="https://github.com/user-attachments/assets/33b7f9b7-40d9-4580-8fcc-e15997975a6f" />

```python
price = 59
txt = f"The price is {price:.2f} dollars"
print(txt)
```
<img width="1788" height="218" alt="image" src="https://github.com/user-attachments/assets/f1725c2f-2148-4754-bd17-f56d922b2f63" />

<img width="1050" height="354" alt="image" src="https://github.com/user-attachments/assets/96468262-dc4f-467b-b576-e988abb19320" />

```python
txt = f"The price is {20 * 59} dollars"
print(txt)
```
<img width="1680" height="188" alt="image" src="https://github.com/user-attachments/assets/e7ea880c-a01f-4d59-ba0d-72c960286be9" />

