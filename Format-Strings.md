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

# Operator: E

```python
#Use "E" to convert a number into scientific number format (with an upper-case E):

txt = f"We have {5:E} chickens."

print(txt)

```
<img width="1852" height="376" alt="image" src="https://github.com/user-attachments/assets/df0f4f64-8dcc-471e-b6ff-dbfd53301b82" />

# Operator: f

```python
#Use "f" to convert a number into a fixed point number, default with 6 decimals, but use a period followed by a number to specify the number of decimals:

txt = f"The price is {45:.2f} dollars."
print(txt)

#without the ".2" inside the placeholder, this number will be displayed like this:

txt = f"The price is {45:f} dollars."
print(txt)
```
<img width="1850" height="550" alt="image" src="https://github.com/user-attachments/assets/f1d58c31-337c-4011-bf00-ac64f6361b8b" />

# Operator: F

```python
#Use "F" to convert a number into a fixed point number, but display inf and nan as INF and NAN:

x = float('inf')

txt = f"The price is {x:F} dollars."
print(txt)

#same example, but with a lower case f:

txt = f"The price is {x:f} dollars."
print(txt)
```
<img width="1814" height="580" alt="image" src="https://github.com/user-attachments/assets/4fe5b64f-129e-4d9b-bcd6-75bb1f78398c" />
<img width="1692" height="970" alt="image" src="https://github.com/user-attachments/assets/19bfc067-4e0a-42fb-8d28-300f799b87c6" />
<img width="1368" height="792" alt="image" src="https://github.com/user-attachments/assets/61aa8168-3bd5-4195-92b4-7fb49b23a9ee" />
<img width="1396" height="942" alt="image" src="https://github.com/user-attachments/assets/16b07053-202b-40ad-ae1e-257246cd8415" />
<img width="1274" height="1020" alt="image" src="https://github.com/user-attachments/assets/09f2e65e-9e6f-447e-8d5a-35b7890d3962" />
<img width="1224" height="1030" alt="image" src="https://github.com/user-attachments/assets/f6d65faa-fd38-4a65-aeca-ab4b6d8f582d" />
<img width="1522" height="1036" alt="image" src="https://github.com/user-attachments/assets/ec5ca262-2be1-4fd2-b8bd-871a96e79732" />
<img width="1312" height="954" alt="image" src="https://github.com/user-attachments/assets/ec0d6465-971c-48ac-a915-50abf9af7d0b" />
<img width="1498" height="760" alt="image" src="https://github.com/user-attachments/assets/a257cd55-cd8b-469f-b8eb-66c180035b10" />
<img width="1672" height="836" alt="image" src="https://github.com/user-attachments/assets/2e9ca8c3-2398-45d4-851e-f25a57658f3b" />
<img width="1350" height="1068" alt="image" src="https://github.com/user-attachments/assets/7b7aaed5-21b7-42ea-a6ab-3484a93b7780" />
<img width="1172" height="942" alt="image" src="https://github.com/user-attachments/assets/978a841b-3911-4494-9450-53328af7f3bf" />
<img width="1522" height="1100" alt="image" src="https://github.com/user-attachments/assets/c03ef7bb-29cf-4525-84e7-5eabb32958b5" />
<img width="1660" height="1078" alt="image" src="https://github.com/user-attachments/assets/3d6a014a-0341-49ba-ba4a-923ae7ecb643" />

# Operator: O
```python
#Use "o" to convert the number into octal format:

txt = f"The octal version of 10 is {10:o}"

print(txt)

```

<img width="1790" height="286" alt="image" src="https://github.com/user-attachments/assets/b08017b5-1c43-4afa-82be-343eccfd6284" />

<img width="1892" height="664" alt="image" src="https://github.com/user-attachments/assets/0b27f59a-0c76-4289-9784-486b349d8236" />

<img width="1120" height="568" alt="image" src="https://github.com/user-attachments/assets/c41ca1a1-532e-4077-9198-1cd0bf1f4c69" />

<img width="1600" height="888" alt="image" src="https://github.com/user-attachments/assets/7ac91d4b-371d-4a11-9e4d-0c868425cc0b" />

<img width="1278" height="584" alt="image" src="https://github.com/user-attachments/assets/993d0c20-5a5b-4306-baaf-577418acd12c" />

<img width="1048" height="402" alt="image" src="https://github.com/user-attachments/assets/b832b72f-81cf-4829-a84a-9f1d7fe70048" />
<img width="1392" height="806" alt="image" src="https://github.com/user-attachments/assets/33e6520a-e139-4cee-bb16-55b3277050d5" />
<img width="1028" height="708" alt="image" src="https://github.com/user-attachments/assets/10c9d6b5-66fa-41fa-80c6-513cc6cf28de" />

# Operator: x

```python
#Use "x" to convert the number into Hex format:

txt = f"The Hexadecimal version of 255 is {255:x}"

print(txt)
```
<img width="1950" height="314" alt="image" src="https://github.com/user-attachments/assets/b610be1a-8811-4bc2-800a-8bc6d42fd47c" />
<img width="1784" height="1192" alt="image" src="https://github.com/user-attachments/assets/ee8d05a4-ccb5-4a2f-a65d-f1feca4def1e" />
<img width="1284" height="606" alt="image" src="https://github.com/user-attachments/assets/49db40f2-8e06-4431-841c-1ae8ac09c20d" />
<img width="1084" height="832" alt="image" src="https://github.com/user-attachments/assets/b0cf1dfc-6829-417a-96c0-54a4a6f36bbc" />
<img width="1300" height="1108" alt="image" src="https://github.com/user-attachments/assets/8214ba02-8b88-4e56-859f-2ea5fd9ead58" />
<img width="1218" height="976" alt="image" src="https://github.com/user-attachments/assets/54b60549-386c-4511-a9ca-b3de8ba5cd16" />
<img width="1554" height="670" alt="image" src="https://github.com/user-attachments/assets/40fa9d99-b550-4e39-8ca1-ab618d58af98" />
<img width="1070" height="774" alt="image" src="https://github.com/user-attachments/assets/8251dc10-9450-423f-ac7e-2c439cc86cf6" />

# Operator: X format

```python
#Use "X" to convert the number into upper-case Hex format:

txt = f"The Hexadecimal version of 255 is {255:X}"

print(txt)

```
<img width="1990" height="348" alt="image" src="https://github.com/user-attachments/assets/2d621033-53c7-4338-a061-fed969072275" />

# Operator: %

```python
#Use "%" to convert the number into a percentage format:

txt = f"You scored {0.25:%}"
print(txt)

#Or, without any decimals:

txt = f"You scored {0.25:.0%}"
print(txt)
```
<img width="1790" height="524" alt="image" src="https://github.com/user-attachments/assets/6c912c90-90e7-4972-a7b4-4aaa52814b4d" />

# String Format
<img width="1908" height="824" alt="image" src="https://github.com/user-attachments/assets/f6e26526-6d2b-470f-a082-d9f42d8b1861" />
<img width="1908" height="824" alt="image" src="https://github.com/user-attachments/assets/f6e26526-6d2b-470f-a082-d9f42d8b1861" />

```python
price = 49
txt = "The price is {} dollars"
print(txt.format(price))
```
<img width="1696" height="302" alt="image" src="https://github.com/user-attachments/assets/01c52101-3a9b-4621-a441-ba1d6e1e3583" />
<img width="1466" height="502" alt="image" src="https://github.com/user-attachments/assets/336c0fda-b619-454d-a09d-187e60998e8c" />

```python
price = 49
txt = "The price is {:.2f} dollars"
print(txt.format(price))

```
<img width="1684" height="268" alt="image" src="https://github.com/user-attachments/assets/e6083b12-a3c4-438e-9fd1-15c5451fc4ca" />
<img width="1608" height="656" alt="image" src="https://github.com/user-attachments/assets/249ca0c2-92ed-4e91-a304-c492db9dc2a3" />
<img width="790" height="270" alt="image" src="https://github.com/user-attachments/assets/7bc621ae-0e67-4d98-9ef3-c13dbdab23a9" />

```python
quantity = 3
itemno = 567
price = 49
myorder = "I want {} pieces of item number {} for {:.2f} dollars."
print(myorder.format(quantity, itemno, price))

```
<img width="2294" height="436" alt="image" src="https://github.com/user-attachments/assets/d3603ebf-5337-4795-9d79-350a3ea14fba" />

# Index Numbers
<img width="1980" height="782" alt="image" src="https://github.com/user-attachments/assets/fdb53b8e-9929-4bf2-a7e1-b19d58f233c0" />

```python
quantity = 3
itemno = 567
price = 49
myorder = "I want {0} pieces of item number {1} for {2:.2f} dollars."
print(myorder.format(quantity, itemno, price))
```
<img width="2234" height="360" alt="image" src="https://github.com/user-attachments/assets/6a0c2468-25df-475e-a120-1632e696e620" />

<img width="1608" height="304" alt="image" src="https://github.com/user-attachments/assets/27b83166-0187-4c2f-8065-4f25439fcd70" />

```python
age = 36
name = "John"
txt = "His name is {1}. {1} is {0} years old."
print(txt.format(age, name))
```
<img width="2056" height="292" alt="image" src="https://github.com/user-attachments/assets/f5fe8726-7d4b-4780-a8af-3b00b9aa88de" />

# Named Indexes
<img width="1958" height="618" alt="image" src="https://github.com/user-attachments/assets/a3bc74c6-f47c-4d97-b03a-468f064c7caf" />

```python
myorder = "I have a {carname}, it is a {model}."
print(myorder.format(carname = "Ford", model = "Mustang"))

```
<img width="1974" height="286" alt="image" src="https://github.com/user-attachments/assets/6e8e061d-3fe1-433b-a47e-7f6d3866cafe" />
<img width="1974" height="286" alt="image" src="https://github.com/user-attachments/assets/6e8e061d-3fe1-433b-a47e-7f6d3866cafe" />
