Source: https://www.w3schools.com/python/python_datetime.asp
<img width="1370" height="770" alt="image" src="https://github.com/user-attachments/assets/83137ea3-1b96-45a9-8bcb-5cc5b116b8f5" />

```python
import datetime

x = datetime.datetime.now()
print(x)

```
<img width="808" height="254" alt="image" src="https://github.com/user-attachments/assets/c72a2ad1-faab-4406-9492-50208c7ad3e4" />
<img width="1642" height="854" alt="image" src="https://github.com/user-attachments/assets/b9a235d3-3106-4f12-9480-0c44dfe2ce85" />
<img width="1292" height="456" alt="image" src="https://github.com/user-attachments/assets/e351bc8c-23e8-4c91-8873-455437d48cd4" />

<img width="1558" height="628" alt="image" src="https://github.com/user-attachments/assets/68ae6f4a-23d7-4441-89aa-206101ec0a88" />
<img width="1600" height="544" alt="image" src="https://github.com/user-attachments/assets/83a66185-2ddb-40ca-bab3-4fc4af7500db" />
<img width="1572" height="996" alt="image" src="https://github.com/user-attachments/assets/dc61456a-4039-4c87-a53b-ab88e7ad3ed4" />
<img width="1650" height="990" alt="image" src="https://github.com/user-attachments/assets/8b86ef5b-86c9-440b-978b-d22b772c2828" />
<img width="1564" height="808" alt="image" src="https://github.com/user-attachments/assets/cfa2b1a1-a9a2-410a-8eac-d560750dbb35" />
<img width="1666" height="954" alt="image" src="https://github.com/user-attachments/assets/dbce1ee6-4d50-47dc-8118-18b70acbd18b" />
<img width="1150" height="740" alt="image" src="https://github.com/user-attachments/assets/e3626b06-3431-4342-b3d7-cd998c028128" />
<img width="1336" height="1034" alt="image" src="https://github.com/user-attachments/assets/c6dc7af5-4c40-4ec1-a8f3-1bb3324b696d" />
<img width="1378" height="908" alt="image" src="https://github.com/user-attachments/assets/5e86d0e8-f4ea-42e8-9458-5841c8f59844" />
<img width="1260" height="664" alt="image" src="https://github.com/user-attachments/assets/727463d2-4ae0-4ef0-ad0b-901020f291fd" />
<img width="1120" height="702" alt="image" src="https://github.com/user-attachments/assets/cf94c798-4117-4cac-8ff9-249b58eb302a" />

# Date Output
<img width="1548" height="778" alt="image" src="https://github.com/user-attachments/assets/bd5f04fc-c764-4c65-9750-659a5083fa57" />

```python
import datetime

x = datetime.datetime.now()

print(x.year)
print(x.strftime("%A"))

```
<img width="680" height="364" alt="image" src="https://github.com/user-attachments/assets/fbe7b76f-94e9-461b-96b4-f68d4d18c384" />

# Creating Date Objects
<img width="1674" height="548" alt="image" src="https://github.com/user-attachments/assets/570f9938-3a8a-4244-aeb5-46184ef1c160" />

```python
import datetime

x = datetime.datetime(2020, 5, 17)

print(x)
```
<img width="1108" height="328" alt="image" src="https://github.com/user-attachments/assets/4899f314-80f3-4bcc-9267-d6baa8790c63" />
<img width="1972" height="204" alt="image" src="https://github.com/user-attachments/assets/2f676842-3c00-4598-af06-618ec26f3da3" />
<img width="1640" height="778" alt="image" src="https://github.com/user-attachments/assets/a845ce18-a588-400c-98c2-0ca4c943b8c4" />
<img width="1604" height="896" alt="image" src="https://github.com/user-attachments/assets/df92a9ee-001d-4e50-a894-59f1c1926f00" />
<img width="1296" height="482" alt="image" src="https://github.com/user-attachments/assets/5ceff69d-2efe-48a5-a51d-a4d1957e4966" />
<img width="1586" height="844" alt="image" src="https://github.com/user-attachments/assets/a918634f-efe3-4a3f-b3ce-a21961957354" />
<img width="1444" height="1034" alt="image" src="https://github.com/user-attachments/assets/9d5094ea-bfba-4a9a-817f-9b7e2432d419" />
<img width="1884" height="792" alt="image" src="https://github.com/user-attachments/assets/c01879a1-472f-486e-920b-55b50e23821f" />
<img width="1382" height="884" alt="image" src="https://github.com/user-attachments/assets/42b69068-8e31-4a88-8708-b6399f472b16" />

# The strftime() Method
<img width="1758" height="552" alt="image" src="https://github.com/user-attachments/assets/17fdd19f-2731-489d-927f-055540c7b4a2" />

```python
import datetime

x = datetime.datetime(2018, 6, 1)

print(x.strftime("%B"))
```
<img width="1492" height="380" alt="image" src="https://github.com/user-attachments/assets/11369541-efd6-4e69-adb8-d23864416f90" />

<img width="1906" height="1042" alt="image" src="https://github.com/user-attachments/assets/2a04bcff-f256-44c0-aa91-09029d6109ac" />
<img width="1892" height="1242" alt="image" src="https://github.com/user-attachments/assets/3615803d-20c8-4b15-962d-1bf83c752670" />
<img width="1862" height="558" alt="image" src="https://github.com/user-attachments/assets/bf3bba3f-299c-4e4d-9cb1-69bcaa026c3f" />

# Operator: %a

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%a"))

```
<img width="1386" height="254" alt="image" src="https://github.com/user-attachments/assets/23406567-2400-46b5-9651-f91c5b4e3e30" />

# Operator: %A

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%A"))
```
<img width="1396" height="242" alt="image" src="https://github.com/user-attachments/assets/342c0161-3462-4d0d-9c15-3e5ee4faa305" />

# Operator: %w

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%w"))
```
<img width="1600" height="286" alt="image" src="https://github.com/user-attachments/assets/3c6e1a1c-12f4-4a19-8be1-760228dd3de2" />

# Operator:%d
```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%d"))
```
<img width="1560" height="332" alt="image" src="https://github.com/user-attachments/assets/4d6985dc-7be0-4554-85c9-4b216928adc8" />
# Operator: %b

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%b"))

```
<img width="1374" height="340" alt="image" src="https://github.com/user-attachments/assets/bb237c47-02ae-4605-8af7-b3cb0e61ae2f" />

# Operator: %B
```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%B"))
```
<img width="1326" height="322" alt="image" src="https://github.com/user-attachments/assets/0cb7a7bf-bca0-49dc-9ed8-24fadc1811e0" />

# Operator: %m

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%m"))
```
<img width="1508" height="414" alt="image" src="https://github.com/user-attachments/assets/858743cc-be0a-4345-9b2a-73a656bda147" />

# Operator: %y

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%y"))
```
<img width="1304" height="312" alt="image" src="https://github.com/user-attachments/assets/cbc40d01-af01-4b29-b2ec-f3746bb6373f" />


# Operator: %Y

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%Y"))
```
<img width="1348" height="318" alt="image" src="https://github.com/user-attachments/assets/1e12ac76-bcfc-48a7-8410-9c06ffa7e44b" />

# Operator: %H

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%H"))
```
<img width="1466" height="316" alt="image" src="https://github.com/user-attachments/assets/f94151b5-5d70-4a90-83cc-f4ecc495c4c5" />

# Operator: %I

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%I"))
```
<img width="1500" height="394" alt="image" src="https://github.com/user-attachments/assets/de6fbe86-cf61-4c65-aecf-089d128e6ac7" />

# Operator: %p

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%p"))
```
<img width="1496" height="362" alt="image" src="https://github.com/user-attachments/assets/a649f0b2-457a-4bfd-b6db-ea8d5bc1cb25" />

# Operator: %M

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%M"))
```
<img width="1532" height="300" alt="image" src="https://github.com/user-attachments/assets/2d43039b-1b3a-4bc9-81d1-cc09b64989dc" />

# Operator: %S

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%S"))
```
<img width="1346" height="422" alt="image" src="https://github.com/user-attachments/assets/48194b7d-2ff6-4852-a01c-91186b3b5f40" />

# Operator: %f

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%f"))
```
<img width="1364" height="330" alt="image" src="https://github.com/user-attachments/assets/49e4d45c-7e10-44c2-a2c9-80e95fa7a0b5" />

# Operator: %j

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%j"))

```
<img width="1676" height="258" alt="image" src="https://github.com/user-attachments/assets/596d2d6a-53ae-4f64-93b4-f2dd0d6f4e9a" />

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%U"))
```
<img width="710" height="274" alt="image" src="https://github.com/user-attachments/assets/619ea148-765d-48cd-96b2-186f8f600c9f" />
<img width="1690" height="1114" alt="image" src="https://github.com/user-attachments/assets/0b057d3c-fc40-432c-8994-b7be09817e49" />
<img width="1282" height="682" alt="image" src="https://github.com/user-attachments/assets/01b85535-e72d-4e52-abe1-016db2199df2" />
<img width="1278" height="1074" alt="image" src="https://github.com/user-attachments/assets/a15dad1a-1ddd-400b-88e0-a1cdfc13f4cf" />
<img width="1934" height="926" alt="image" src="https://github.com/user-attachments/assets/4912f455-8d7c-4df8-bea7-d912280d9db6" />
<img width="1882" height="1064" alt="image" src="https://github.com/user-attachments/assets/78ea4b2f-8b07-430b-b4ef-418d44d44a59" />
<img width="1244" height="798" alt="image" src="https://github.com/user-attachments/assets/13f9ba11-0c39-4378-aa4c-b2b01c087541" />
<img width="1306" height="1124" alt="image" src="https://github.com/user-attachments/assets/4390dce6-f79c-4bc9-b836-f4254ddcb81a" />
<img width="1410" height="882" alt="image" src="https://github.com/user-attachments/assets/a5d0c2af-f8d9-4d27-bb8d-92f7c17948bd" />

# Operator: %W

```python
import datetime

x = datetime.datetime(2018, 5, 31)

print(x.strftime("%W"))
```
<img width="1456" height="438" alt="image" src="https://github.com/user-attachments/assets/eb1556a8-f2bc-43d8-b73a-8a51820c408a" />

# Operator: %c

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%c"))
```
<img width="676" height="304" alt="image" src="https://github.com/user-attachments/assets/bd343281-c4cb-47ca-842b-8ac9d7603673" />

# Operator: %x

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%x"))
```
<img width="712" height="280" alt="image" src="https://github.com/user-attachments/assets/e2faab08-0d1b-44c5-ba4a-b8dac5c5c5ba" />

# Operator: %X

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%X"))
```
<img width="628" height="290" alt="image" src="https://github.com/user-attachments/assets/c9d14927-f8f7-4dc7-afae-e82a6cc31cd1" />

Operator: %%

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%%"))
```
<img width="1352" height="370" alt="image" src="https://github.com/user-attachments/assets/355a001f-2096-4bab-8142-bcc02e46bb61" />

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%G"))
```
<img width="1382" height="424" alt="image" src="https://github.com/user-attachments/assets/78135ba0-ecd3-4d56-bf92-0e6f9a043103" />

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%u"))
```
<img width="646" height="272" alt="image" src="https://github.com/user-attachments/assets/66dfed46-a53d-426e-9576-22db5c4a3267" />
<img width="1738" height="1042" alt="image" src="https://github.com/user-attachments/assets/bb04a826-da86-449c-a2d2-84c83a9ad49e" />
<img width="1364" height="754" alt="image" src="https://github.com/user-attachments/assets/25e691b2-203d-47fc-bb23-49650bf80d51" />

# Operator: %V

```python
import datetime

x = datetime.datetime.now()

print(x.strftime("%V"))
```
<img width="610" height="256" alt="image" src="https://github.com/user-attachments/assets/3b58dc11-aee0-4792-86c0-843dd2075a30" />
<img width="1728" height="1170" alt="image" src="https://github.com/user-attachments/assets/b8929109-16d4-4e9e-b217-248ad5b1b8c4" />
<img width="1380" height="1142" alt="image" src="https://github.com/user-attachments/assets/1db1f0c9-8926-458d-8b5b-b80b854be8e2" />
<img width="1584" height="728" alt="image" src="https://github.com/user-attachments/assets/69ce9fd4-7114-40a0-b5cb-977e6010abb1" />
<img width="1480" height="730" alt="image" src="https://github.com/user-attachments/assets/8ae5a5bd-3439-4704-becc-ccbb985c4f9b" />

