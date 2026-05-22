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

# Bitwise AND

```python
print(6 & 2 + 1)

"""
Bitwise AND has a lower precedence than addition, and we need to calculate the addition first.
The calculation above reads 6 & 3 = 2

More explanation:
The & operator compares each bit and set it to 1 if both are 1, otherwise it is set to 0:

6 = 0000000000000110
3 = 0000000000000011
--------------------
2 = 0000000000000010
====================

Decimal numbers and their binary values:
0 = 0000000000000000
1 = 0000000000000001
2 = 0000000000000010
3 = 0000000000000011
4 = 0000000000000100
5 = 0000000000000101
6 = 0000000000000110
7 = 0000000000000111
"""

```
<img width="1632" height="1032" alt="image" src="https://github.com/user-attachments/assets/4de9c61b-4c57-42f2-96b1-40e2b031aa7b" />

# Bitwise XOR
```python
print(6 ^ 2 + 1)

"""
Bitwise XOR has a lower precedence than addition, and we need to calculate the addition first.
The calculation above reads 6 ^ 3 = 5

More explanation:
The ^ operator compares each bit and set it to 1 if only one is 1, otherwise (if both are 1 or both are 0) it is set to 0:

6 = 0000000000000110
3 = 0000000000000011
--------------------
5 = 0000000000000101
====================

Decimal numbers and their binary values:
0 = 0000000000000000
1 = 0000000000000001
2 = 0000000000000010
3 = 0000000000000011
4 = 0000000000000100
5 = 0000000000000101
6 = 0000000000000110
7 = 0000000000000111
"""

```
<img width="1710" height="1086" alt="image" src="https://github.com/user-attachments/assets/ebd194a0-8c8f-4f71-84e9-ce94962c51e8" />

# Bitwise OR

```python
print(6 | 2 + 1)

"""
Bitwise OR has a lower precedence than addition, and we need to calculate the addition first.
The calculation above reads 6 | 3 = 7

More explanation:
The | operator compares each bit and set it to 1 if one or both is 1, otherwise it is set to 0:

6 = 0000000000000110
3 = 0000000000000011
--------------------
7 = 0000000000000111
====================

Decimal numbers and their binary values:
0 = 0000000000000000
1 = 0000000000000001
2 = 0000000000000010
3 = 0000000000000011
4 = 0000000000000100
5 = 0000000000000101
6 = 0000000000000110
7 = 0000000000000111
"""

```
<img width="1426" height="1010" alt="image" src="https://github.com/user-attachments/assets/7c38c0a6-d4a2-4453-99bc-5e6c42413fb3" />

# Comparison, Identity, and Membership Operators

```python
print(5 == 4 + 1)

"""
The "like" comparison has a lower precedence than addition, and we need to calculate the addition first.
The calculation above reads 5 == 5 = True
"""

```
<img width="1666" height="534" alt="image" src="https://github.com/user-attachments/assets/df289cd4-72ae-47b6-b071-ec440495903b" />

# Logical Not

```python
print(not 5 == 5)

"""
The logical NOT operator has a lower precedence than "like" comparison, and we need to calculate the comparison first.
The calculation above reads: not True = False
"""
```
<img width="1652" height="392" alt="image" src="https://github.com/user-attachments/assets/16bf9170-8a41-4b71-aedc-9cd5226ea2e0" />

# AND operator
```python
print(1 or 2 and 3)

"""
The and operator has a higher precedence than or, and we need to calculate the and expression first.
The calculation above reads: 1 or 3 = 1
"""
```
<img width="1276" height="458" alt="image" src="https://github.com/user-attachments/assets/cb58ab59-d6bd-44dd-a377-9c5ed1b68590" />

<img width="1602" height="1092" alt="image" src="https://github.com/user-attachments/assets/1042d684-3b89-48d9-acc5-afb0c7cab354" />
<img width="1204" height="822" alt="image" src="https://github.com/user-attachments/assets/627e4b12-23fd-48d4-8bfe-5a247ee4d42a" />
<img width="1036" height="652" alt="image" src="https://github.com/user-attachments/assets/4c24735e-920b-4b02-bebb-ce59c6b596bf" />
<img width="1060" height="1008" alt="image" src="https://github.com/user-attachments/assets/d4dbb6f7-07da-450b-b38a-8be908d7d02f" />
<img width="1300" height="582" alt="image" src="https://github.com/user-attachments/assets/fb50569e-18d4-4c3f-b28f-827e826a00fa" />
<img width="1136" height="954" alt="image" src="https://github.com/user-attachments/assets/f85cde52-5124-41bf-99f4-000de5b23209" />
<img width="1008" height="506" alt="image" src="https://github.com/user-attachments/assets/379e18e2-32ed-4e03-adb7-20017ba65aa2" />
<img width="1564" height="822" alt="image" src="https://github.com/user-attachments/assets/b765c05f-7083-4947-b15d-e897e7915178" />

# OR Operator

```python
print(4 or 5 + 10 or 8)

"""
The or operator has a lower precedence than addition, and we need to calculate the addition first.
The calculation above reads: 4 or 15 or 8 = 4
"""
```
<img width="1362" height="436" alt="image" src="https://github.com/user-attachments/assets/aae39987-a5c5-404c-994e-d4476081bd5f" />
<img width="1696" height="1002" alt="image" src="https://github.com/user-attachments/assets/90c6fdb5-7e8a-456f-a820-aae1f41466ec" />
<img width="1404" height="952" alt="image" src="https://github.com/user-attachments/assets/5b225fd7-920e-4c4a-acd7-deef46abedba" />
<img width="1324" height="934" alt="image" src="https://github.com/user-attachments/assets/db793b36-41f1-49ce-a3c6-a747dc88e3ac" />
<img width="1412" height="594" alt="image" src="https://github.com/user-attachments/assets/84743875-635d-4fca-b43a-982990975dc5" />
<img width="1150" height="1090" alt="image" src="https://github.com/user-attachments/assets/3afe70f7-6b82-4849-b828-f57d6348ce5c" />
<img width="790" height="770" alt="image" src="https://github.com/user-attachments/assets/d02d2c04-255d-4374-b453-1146ea5c693e" />
