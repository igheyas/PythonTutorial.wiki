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

# Operator:>

```python
#To demonstrate, we insert the number 8 to set the available space for the value to 8 characters.

#Use ">" to right-align the value:

txt = f"We have {49:>8} chickens."
print(txt)

```
<img width="1768" height="392" alt="image" src="https://github.com/user-attachments/assets/5bdbfd1a-e09b-4ebe-8f39-4657c92c4dba" />

# Operator:^

```python
#To demonstrate, we insert the number 8 to set the available space for the value to 8 characters.

#Use "^" to center-align the value:

txt = f"We have {49:^8} chickens."
print(txt)

```
<img width="1786" height="474" alt="image" src="https://github.com/user-attachments/assets/7a6b0187-158a-47eb-9f84-0b04061b14b9" />

# Operator:=

```python
#To demonstrate, we insert the number 8 to specify the available space for the value.

#Use "=" to place the plus/minus sign at the left most position:

txt = f"The temperature is {-5:=8} degrees celsius."

print(txt)
```
<img width="2034" height="474" alt="image" src="https://github.com/user-attachments/assets/09e175ba-577d-493c-b5fd-27e21d622ddf" />


# Operator: +

```python
#Use "+" to always indicate if the number is positive or negative:

txt = f"The temperature is between {-3:+} and {7:+} degrees celsius."

print(txt)
```
<img width="2262" height="454" alt="image" src="https://github.com/user-attachments/assets/b6a7d8f9-7e17-4df2-814a-5e19aa46761c" />

# Operator: -

```python
#Use "-" to always indicate if the number is negative (positive numbers are displayed without any sign):

txt = f"The temperature is between {-3:-} and {7:-} degrees celsius."

print(txt)

```
<img width="2236" height="382" alt="image" src="https://github.com/user-attachments/assets/ec64cdc9-4b77-4901-a224-a38b78337d4c" />

# Operator:

```python
#Use " " (a space) to insert a space before positive numbers and a minus sign before negative numbers:

txt = f"The temperature is between {-3: } and {7: } degrees celsius."

print(txt)

```
<img width="2274" height="358" alt="image" src="https://github.com/user-attachments/assets/a0fbaa75-f2f5-4563-aec8-e7f7e2079f02" />

# Operator: ","

```python
#Use "," to add a comma as a thousand separator:

txt = f"The universe is {13800000000:,} years old."

print(txt)
```

<img width="2110" height="366" alt="image" src="https://github.com/user-attachments/assets/2f541250-8ef0-4591-9296-0175587463bf" />

# Operator: b

```python
#Use "b" to convert the number into binary format:

txt = f"The binary version of 5 is {5:b}"

print(txt)

```
<img width="1770" height="402" alt="image" src="https://github.com/user-attachments/assets/42618aa5-5317-412b-bc17-441b6ae7b9be" />
<img width="1910" height="1174" alt="image" src="https://github.com/user-attachments/assets/0258d78b-a3db-446c-8548-d0a72f69388b" />
<img width="1694" height="1222" alt="image" src="https://github.com/user-attachments/assets/0798a59c-9f9d-4aaa-953c-953440a77e7f" />
<img width="1342" height="1042" alt="image" src="https://github.com/user-attachments/assets/89bc2feb-7aee-499e-9a05-5d23cf99e023" />
<img width="1112" height="1314" alt="image" src="https://github.com/user-attachments/assets/3a6d0ae4-dfc7-4e93-a78d-94f8b7374c73" />
<img width="836" height="282" alt="image" src="https://github.com/user-attachments/assets/30c50560-66d8-409c-a0b4-5da83c910d5c" />

# Operator: e

```python
#Use "e" to convert a number into scientific number format (with a lower-case e):

txt = f"We have {5:e} chickens."

print(txt)

```
<img width="1776" height="386" alt="image" src="https://github.com/user-attachments/assets/cbbaef80-3b9f-48d6-ae53-d16a7e7dfdc1" />
<img width="1792" height="1190" alt="image" src="https://github.com/user-attachments/assets/4437533c-a95e-4b37-9104-453e3acf5e47" />
<img width="1352" height="1196" alt="image" src="https://github.com/user-attachments/assets/deb99263-fa3e-45f3-bbda-668e29d9fed8" />
<img width="1278" height="1192" alt="image" src="https://github.com/user-attachments/assets/569550eb-24e9-4b6e-b100-e25c5bc2fd2e" />
<img width="1420" height="846" alt="image" src="https://github.com/user-attachments/assets/eb15079c-45a6-403a-9973-498f598b5a8f" />
<img width="1586" height="822" alt="image" src="https://github.com/user-attachments/assets/6dc311f1-4c2f-480e-ba81-d27c542b99b5" />
