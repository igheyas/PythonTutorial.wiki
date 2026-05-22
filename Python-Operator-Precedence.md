Source: https://www.w3schools.com/python/python_operators_precedence.asp
<img width="1864" height="814" alt="image" src="https://github.com/user-attachments/assets/dbf05ed3-c2e4-4e3b-be25-f9a67e96dba0" />

```python
print((6 + 3) - (6 + 3))

"""
Parenthesis have the highest precedence, and need to be evaluated first.
The calculation above reads 9 - 9 = 0
"""

```
<img width="1426" height="368" alt="image" src="https://github.com/user-attachments/assets/9ceae595-e63b-4869-a4e3-2b76ebab2225" />

<img width="1794" height="296" alt="image" src="https://github.com/user-attachments/assets/41b29198-98c2-48f4-847e-ddabc670b74e" />

```python
print(100 + 5 * 3)

"""
Multiplication has higher precedence than addition, and needs to be evaluated first.
The calculation above reads 100 + 15 = 115
"""

```
<img width="1338" height="350" alt="image" src="https://github.com/user-attachments/assets/82d75a53-3afe-4815-88c1-920345b5a5c6" />
<img width="1944" height="1216" alt="image" src="https://github.com/user-attachments/assets/1df660fa-731d-4e11-b5be-0291b0e72559" />
<img width="1826" height="492" alt="image" src="https://github.com/user-attachments/assets/330beede-ba8e-4960-b7fe-debfa822eb16" />

# Operator: ()

```python
print((6 + 3) - (6 + 3))

"""
Parenthesis have the highest precedence, and need to be evaluated first.
The calculation above reads 9 - 9 = 0
"""

```
<img width="1754" height="416" alt="image" src="https://github.com/user-attachments/assets/f169bcc9-6d0d-489d-8b56-4ce4de468a7e" />

# Operator: **

```python
print(100 - 3 ** 3)

"""
Exponentiation has higher precedence than subtraction, and needs to be evaluated first.
The calculation above reads 100 - 27 = 73
"""

```
<img width="1378" height="438" alt="image" src="https://github.com/user-attachments/assets/f03fe8b3-13ab-4f85-b79e-c1efb76bfa5a" />

# Operator: +x  -x  ~x | Unary plus, unary minus, and bitwise NOT

```python
print(100 + ~3)

"""
Bitwise NOT has higher precedence than addition, and needs to be evaluated first.
The calculation above reads 100 + -4 = 96
"""
```
<img width="1502" height="344" alt="image" src="https://github.com/user-attachments/assets/066cd9f1-2476-4e2a-896f-2a1285b22ba1" />

<img width="1878" height="700" alt="image" src="https://github.com/user-attachments/assets/80549648-74fb-4e2d-afbc-01be5bf9d693" />
<img width="1330" height="772" alt="image" src="https://github.com/user-attachments/assets/3e0993b0-6514-49e8-85b0-ebfcecda373c" />
<img width="1412" height="988" alt="image" src="https://github.com/user-attachments/assets/71819e82-cba8-41b8-8cef-ae1b3c5c2096" />
<img width="1254" height="972" alt="image" src="https://github.com/user-attachments/assets/92568ee0-84f6-4edf-9da5-958cbdd28aea" />
<img width="1940" height="614" alt="image" src="https://github.com/user-attachments/assets/0173f1b9-03ea-49dd-820a-149ee8417cf2" />

<img width="1298" height="790" alt="image" src="https://github.com/user-attachments/assets/4107ae6c-a5de-46d7-b0e5-fe0ec2c1904a" />
<img width="1216" height="722" alt="image" src="https://github.com/user-attachments/assets/de6f6ff3-ecc9-44f7-a736-6b69f32d99c2" />

# Operator: Multiplication, division, floor division, and modulus

```python
print(100 + 5 * 3)

"""
Multiplication has higher precedence than addition, and needs to be evaluated first.
The calculation above reads 100 + 15 = 115
"""

```
<img width="1396" height="504" alt="image" src="https://github.com/user-attachments/assets/03241d11-d20f-4944-8fff-e4355e459cd3" />

# Addition and subtraction

```python
print(100 - 5 * 3)

"""
Subtraction has a lower precedence than multiplication, and we need to calculate the multiplication first.
The calculation above reads 100 - 15 = 85
"""

```
<img width="1292" height="328" alt="image" src="https://github.com/user-attachments/assets/daba1285-2176-49d9-b5bd-41045bcffbb9" />

# Bitwise left and right shifts

```python
print(8 >> 4 - 2)

"""
Bitwise right shift has a lower precedence than subtraction, and we need to calculate the subtraction first.
The calculation above reads 8 >> 2 = 2

More explanation:
The >> operator moves each bit the specified number of times to the right. Empty holes at the left are filled with 0's.

If you move each bit 2 times to the right, 8 becomes 2:
 8 = 0000000000001000
becomes
 2 = 0000000000000010

Decimal numbers and their binary values:
 0 = 0000000000000000
 1 = 0000000000000001
 2 = 0000000000000010
 3 = 0000000000000011
 4 = 0000000000000100
 5 = 0000000000000101
 6 = 0000000000000110
 7 = 0000000000000111
 8 = 0000000000001000
 9 = 0000000000001001
10 = 0000000000001010
11 = 0000000000001011
12 = 0000000000001100
"""
```
<img width="1588" height="1150" alt="image" src="https://github.com/user-attachments/assets/b59fd3d0-34a4-4b23-a700-61baf5c49f35" />
<img width="1598" height="1050" alt="image" src="https://github.com/user-attachments/assets/11e76d60-73b4-48c0-8cc8-f184b8f036a3" />
<img width="1558" height="1012" alt="image" src="https://github.com/user-attachments/assets/9f7ea9c7-b93c-4144-a433-5f8d04cdc6c3" />

<img width="1634" height="718" alt="image" src="https://github.com/user-attachments/assets/a5c24975-5462-4adc-a49b-ba3a160ee598" />
<img width="1338" height="1048" alt="image" src="https://github.com/user-attachments/assets/5aff530d-a0f3-4f8f-950e-5dc8406fbb87" />
<img width="1440" height="906" alt="image" src="https://github.com/user-attachments/assets/dcbd95d6-788a-4cee-ba3b-6aa0c5444f0e" />

<img width="1246" height="1068" alt="image" src="https://github.com/user-attachments/assets/c1d5bdf8-4f2f-4a1e-85c0-4846d8cc089d" />
<img width="886" height="294" alt="image" src="https://github.com/user-attachments/assets/362e43aa-4e07-485a-a398-271643dcee7a" />
