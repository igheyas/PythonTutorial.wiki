[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-Reference)


Source: https://www.w3schools.com/python/python_ref_string.asp
<img width="1764" height="1252" alt="image" src="https://github.com/user-attachments/assets/9022e951-8db9-4dca-82d7-ade2b2c33467" />
<img width="1748" height="1180" alt="image" src="https://github.com/user-attachments/assets/56e5c4c0-6a00-4826-ae26-dbdd314f5760" />
<img width="1846" height="1234" alt="image" src="https://github.com/user-attachments/assets/14600675-e310-4bcb-aa50-d4bcc99c6460" />

# Python String capitalize() Method
<img width="1298" height="438" alt="image" src="https://github.com/user-attachments/assets/b001f0b0-f877-4c78-8b78-1ff19c3cefb9" />

```python
txt = "hello, and welcome to my world."

x = txt.capitalize()

print (x)
```
<img width="1834" height="324" alt="image" src="https://github.com/user-attachments/assets/d971d8af-4222-4845-867f-2edeeec08735" />
<img width="1482" height="904" alt="image" src="https://github.com/user-attachments/assets/d9cbe48a-ff57-4edb-935d-5ea8a0c949b9" />

```python
txt = "python is FUN!"

x = txt.capitalize()

print (x)
```
<img width="1592" height="234" alt="image" src="https://github.com/user-attachments/assets/2794bf15-7f6e-464d-b706-06dbab5c5798" />
<img width="782" height="190" alt="image" src="https://github.com/user-attachments/assets/8275d8ff-45e0-4c5c-9b6f-388f3a60a9c9" />

```python
txt = "36 is my age."

x = txt.capitalize()

print (x)
```
<img width="1836" height="440" alt="image" src="https://github.com/user-attachments/assets/699d63ca-2794-4066-9ab3-5ed9e5c7bc34" />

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

# Python String casefold() Method
<img width="1514" height="624" alt="image" src="https://github.com/user-attachments/assets/9ab12920-b706-4deb-a57c-ccd1c1ea097b" />

```python
txt = "Hello, And Welcome To My World!"

x = txt.casefold()

print(x)
```
<img width="1780" height="430" alt="image" src="https://github.com/user-attachments/assets/550024b4-f0c1-4aa2-8bd4-e4dcb6ef37fe" />
<img width="1878" height="1044" alt="image" src="https://github.com/user-attachments/assets/59cc4279-86e5-4f05-8709-a93215366734" />

# Python String center() Method
<img width="1626" height="668" alt="image" src="https://github.com/user-attachments/assets/6ee473e7-fdea-451d-9475-76aac001f9fb" />

```python
txt = "banana"

x = txt.center(20)

print(x)
```
<img width="1602" height="450" alt="image" src="https://github.com/user-attachments/assets/12839038-709c-4f46-b297-d23896e937d8" />
<img width="1908" height="1204" alt="image" src="https://github.com/user-attachments/assets/624e89b6-8c92-4ada-91af-d7595011b6df" />
<img width="904" height="250" alt="image" src="https://github.com/user-attachments/assets/d45fdd53-ff6d-4511-988c-06931132f0b0" />

```python
txt = "banana"

x = txt.center(20, "O")

print(x)
```
<img width="1630" height="438" alt="image" src="https://github.com/user-attachments/assets/85cb558e-543e-4f67-8685-86e03f70f619" />

# Python String count() Method
<img width="1342" height="642" alt="image" src="https://github.com/user-attachments/assets/7063c9e3-d3ac-46d5-aaa2-cc0f0fd48e48" />

```python
txt = "I love apples, apple are my favorite fruit"

x = txt.count("apple")

print(x)
```
<img width="1412" height="464" alt="image" src="https://github.com/user-attachments/assets/3af88222-c537-41e1-82af-0d349bd2139a" />
<img width="1868" height="1078" alt="image" src="https://github.com/user-attachments/assets/54527cde-8630-49b6-9bb0-36f1fd165b37" />
<img width="870" height="416" alt="image" src="https://github.com/user-attachments/assets/27575cac-a508-4d5a-b358-9080fc47a356" />

```python
txt = "I love apples, apple are my favorite fruit"

x = txt.count("apple", 10, 24)

print(x)
```
<img width="1372" height="388" alt="image" src="https://github.com/user-attachments/assets/27c22364-d561-4528-a03f-2a28f1bd7d11" />

# Python String encode() Method

<img width="1366" height="648" alt="image" src="https://github.com/user-attachments/assets/8bd5f4cf-201e-4fc9-b179-32bb9d6302a0" />

```python
txt = "My name is Ståle"

x = txt.encode()

print(x)
```
<img width="1720" height="478" alt="image" src="https://github.com/user-attachments/assets/fb8e8cdb-e891-411d-ac0c-c7b5f4a2c569" />
<img width="1934" height="764" alt="image" src="https://github.com/user-attachments/assets/da96aec7-d292-4ac1-bce6-9142ccccf81c" />
<img width="1802" height="972" alt="image" src="https://github.com/user-attachments/assets/cd12d18c-35c4-4c6c-8389-193f54f2a9c1" />
<img width="1782" height="484" alt="image" src="https://github.com/user-attachments/assets/70f2c603-2474-4946-b891-5f861438adf8" />

```python
txt = "My name is Ståle"

print(txt.encode(encoding="ascii",errors="backslashreplace"))
print(txt.encode(encoding="ascii",errors="ignore"))
print(txt.encode(encoding="ascii",errors="namereplace"))
print(txt.encode(encoding="ascii",errors="replace"))
print(txt.encode(encoding="ascii",errors="xmlcharrefreplace"))
```
<img width="2256" height="614" alt="image" src="https://github.com/user-attachments/assets/6115958c-6464-4e91-a1ad-991d662c0ea5" />

# Python String endswith() Method

<img width="1536" height="648" alt="image" src="https://github.com/user-attachments/assets/2d7db3ac-441b-4f0a-9656-f79274eb1fb5" />

```python
txt = "Hello, welcome to my world."

x = txt.endswith(".")

print(x)
```
<img width="1482" height="382" alt="image" src="https://github.com/user-attachments/assets/86ba3574-2f20-4a1c-8358-613e3132b0d7" />
<img width="1922" height="1204" alt="image" src="https://github.com/user-attachments/assets/fe0332e0-26d9-4d30-8edf-ba1957d23c55" />
<img width="1150" height="424" alt="image" src="https://github.com/user-attachments/assets/f6102250-2587-4dc8-a8c7-9c2be5e3ab02" />

```python
txt = "Hello, welcome to my world."

x = txt.endswith("my world.")

print(x)
```
<img width="1476" height="340" alt="image" src="https://github.com/user-attachments/assets/1542c334-c160-4a31-a921-d27561c979af" />
<img width="1104" height="266" alt="image" src="https://github.com/user-attachments/assets/4e73b16d-f57e-449b-950a-757c20fc3a62" />

```python
txt = "Hello, welcome to my world."

x = txt.endswith("my world.", 5, 11)

print(x)
```
<img width="1478" height="428" alt="image" src="https://github.com/user-attachments/assets/dd5ba2e5-9e77-49d2-82a3-634c589c748e" />
<img width="1330" height="246" alt="image" src="https://github.com/user-attachments/assets/07b4a92e-2bf3-40a0-903a-f22c4ac687aa" />

```python
txt = "Hi, welcome to my castle."

x = txt.endswith(("world.", "castle."))

print(x)

```
<img width="1476" height="448" alt="image" src="https://github.com/user-attachments/assets/4778e75a-b0ad-4d12-a9c8-b816d0466767" />

# Python String expandtabs() Method

<img width="1550" height="608" alt="image" src="https://github.com/user-attachments/assets/da9a3932-cd48-4da2-b5ae-024e699ccb80" />

```python
txt = "H\te\tl\tl\to"

x =  txt.expandtabs(2)

print(x)
```
<img width="1454" height="524" alt="image" src="https://github.com/user-attachments/assets/bb32ab1c-8eb9-4cbe-accc-29159b52db5d" />
<img width="1950" height="1272" alt="image" src="https://github.com/user-attachments/assets/7e83e033-f630-464d-9e53-c4f0dd744f66" />
<img width="800" height="270" alt="image" src="https://github.com/user-attachments/assets/7b50cf31-0e1b-472d-bc6b-0cbbdb25004e" />

```python
txt = "H\te\tl\tl\to"

print(txt)
print(txt.expandtabs())
print(txt.expandtabs(2))
print(txt.expandtabs(4))
print(txt.expandtabs(10))
```
<img width="2054" height="546" alt="image" src="https://github.com/user-attachments/assets/e3561a22-6510-486a-b9e6-8faa6b1be5e3" />

# Python String find() Method

<img width="1396" height="616" alt="image" src="https://github.com/user-attachments/assets/6ba49e77-402f-4997-8226-8de422dda7af" />

```python
txt = "Hello, welcome to my world."

x = txt.find("welcome")

print(x)

```
<img width="1386" height="374" alt="image" src="https://github.com/user-attachments/assets/9e3fb00c-83cd-4fb1-bb67-8cc26cb218ea" />
<img width="1942" height="814" alt="image" src="https://github.com/user-attachments/assets/04d5bf01-d056-40ee-b19c-f3c61fa92163" />
<img width="1868" height="1026" alt="image" src="https://github.com/user-attachments/assets/55d06f62-57f3-477b-9674-20f1680b0032" />
<img width="1146" height="446" alt="image" src="https://github.com/user-attachments/assets/6cc3f2f9-e426-4c16-a154-5e8ffc1da1d0" />

```python
txt = "Hello, welcome to my world."

x = txt.find("e")

print(x)
```
<img width="1878" height="384" alt="image" src="https://github.com/user-attachments/assets/f6076e3c-1123-4e37-bdbe-0bb5d9d1831d" />

<img width="1764" height="258" alt="image" src="https://github.com/user-attachments/assets/b6ff7eca-bd28-488d-af27-ee7c57dc3a1a" />

```python
txt = "Hello, welcome to my world."

x = txt.find("e", 5, 10)

print(x)
```
<img width="1304" height="436" alt="image" src="https://github.com/user-attachments/assets/471678ec-7b1d-45dd-9fee-8213695c5ed7" />

<img width="1704" height="256" alt="image" src="https://github.com/user-attachments/assets/28099981-4473-4a99-8930-16f5dee09a16" />

```python
txt = "Hello, welcome to my world."

print(txt.find("q"))
print(txt.index("q"))
```
<img width="2244" height="618" alt="image" src="https://github.com/user-attachments/assets/f2cc2e79-44c1-45f6-8ff5-19f0ea5ff1f8" />

# Python String format() Method
<img width="1560" height="590" alt="image" src="https://github.com/user-attachments/assets/43fa93c2-faea-4441-b508-75e20f5987f1" />

```python
txt = "For only {price:.2f} dollars!"
print(txt.format(price = 49))
```
<img width="1654" height="364" alt="image" src="https://github.com/user-attachments/assets/494e72f2-6198-4633-81db-85938f13f4de" />

<img width="1924" height="956" alt="image" src="https://github.com/user-attachments/assets/e78b95c4-6369-4dbb-aaf1-fccd43d6d768" />
<img width="1934" height="1060" alt="image" src="https://github.com/user-attachments/assets/4712fa9c-533d-464d-adf4-aff6a97ed287" />
<img width="1042" height="234" alt="image" src="https://github.com/user-attachments/assets/469df7e2-476f-41e4-80da-7ddeffff1889" />

```python
txt1 = "My name is {fname}, I'm {age}".format(fname = "John", age = 36)
txt2 = "My name is {0}, I'm {1}".format("John",36)
txt3 = "My name is {}, I'm {}".format("John",36)
```
<img width="1790" height="572" alt="image" src="https://github.com/user-attachments/assets/7385ca6c-867c-4dba-9050-b254b5a6c2b5" />
<img width="1536" height="1316" alt="image" src="https://github.com/user-attachments/assets/559db29a-1c1e-4f19-bc3c-3698d0ddeb30" />
<img width="702" height="262" alt="image" src="https://github.com/user-attachments/assets/9d87b159-a14f-469b-a832-cf18e30b0d9a" />

```python
#To demonstrate, we insert the number 8 to set the available space for the value to 8 characters.

#Use "<" to left-align the value:

txt = "We have {:<8} chickens."
print(txt.format(49))
```
<img width="1650" height="438" alt="image" src="https://github.com/user-attachments/assets/3c0e53b4-490d-499f-bf6e-1297a19a1608" />

```python
#To demonstrate, we insert the number 8 to set the available space for the value to 8 characters.

#Use ">" to right-align the value:

txt = "We have {:>8} chickens."
print(txt.format(49))

```
<img width="1834" height="496" alt="image" src="https://github.com/user-attachments/assets/3e827f8f-3b8c-4a0a-9ba1-96880dba4932" />

```python
#To demonstrate, we insert the number 8 to set the available space for the value to 8 characters.

#Use "^" to center-align the value:

txt = "We have {:^8} chickens."
print(txt.format(49))

```
<img width="2180" height="578" alt="image" src="https://github.com/user-attachments/assets/fe56ef0c-402a-4ecf-a6a5-103979232fb3" />

```python
#To demonstrate, we insert the number 8 to specify the available space for the value.

#Use "=" to place the plus/minus sign at the left most position:

txt = "The temperature is {:=8} degrees celsius."

print(txt.format(-5))

```
<img width="1792" height="544" alt="image" src="https://github.com/user-attachments/assets/dd347506-0671-4c5e-bc2e-63e993c4463d" />

```python
#Use "+" to always indicate if the number is positive or negative:

txt = "The temperature is between {:+} and {:+} degrees celsius."

print(txt.format(-3, 7))
```
<img width="1964" height="392" alt="image" src="https://github.com/user-attachments/assets/158dcc10-67bf-4cfc-bf5f-82fccf4b69b0" />

```python
#Use "-" to always indicate if the number is negative (positive numbers are displayed without any sign):

txt = "The temperature is between {:-} and {:-} degrees celsius."

print(txt.format(-3, 7))

```
<img width="2024" height="376" alt="image" src="https://github.com/user-attachments/assets/cc1c2c44-0afb-4fb6-9e0c-8bbe11448ebe" />

```python
#Use " " (a space) to insert a space before positive numbers and a minus sign before negative numbers:

txt = "The temperature is between {: } and {: } degrees celsius."

print(txt.format(-3, 7))

```
<img width="2038" height="338" alt="image" src="https://github.com/user-attachments/assets/402336ca-21a2-4774-8e8e-4a95720ad7d7" />

```python
#Use " " (a space) to insert a space before positive numbers and a minus sign before negative numbers:

txt = "The temperature is between {: } and {: } degrees celsius."

print(txt.format(-3, 7))

```
<img width="1960" height="386" alt="image" src="https://github.com/user-attachments/assets/880611b8-3030-48f3-87d5-4bfde7e5b62b" />

```python
#Use "_" to add a underscore character as a thousand separator:

txt = "The universe is {:_} years old."

print(txt.format(13800000000))
```
<img width="1846" height="348" alt="image" src="https://github.com/user-attachments/assets/af413ea8-9a96-40a0-b41c-79aa12ae902b" />

```python
#Use "b" to convert the number into binary format:

txt = "The binary version of {0} is {0:b}"

print(txt.format(5))
```
<img width="1706" height="368" alt="image" src="https://github.com/user-attachments/assets/45a7a739-e4fc-4334-b783-ae813275eded" />

```python
#Use "d" to convert a number, in this case a binary number, into decimal number format:

txt = "We have {:d} chickens."
print(txt.format(0b101))
```
<img width="1734" height="388" alt="image" src="https://github.com/user-attachments/assets/f447e96c-19b1-48f7-9709-9d0cc2391ffb" />

# :e

```python
#Use "e" to convert a number into scientific number format (with a lower-case e):

txt = "We have {:e} chickens."
print(txt.format(5))
```
<img width="1902" height="342" alt="image" src="https://github.com/user-attachments/assets/79544d2d-d904-49de-bf36-cc300ba441d7" />

# : E

```python
#Use "E" to convert a number into scientific number format (with an upper-case E):

txt = "We have {:E} chickens."
print(txt.format(5))

```
<img width="1632" height="316" alt="image" src="https://github.com/user-attachments/assets/4d59b8de-9a14-495b-ad8f-3f0a93ab52a2" />

# : f

```python
#Use "f" to convert a number into a fixed point number, default with 6 decimals, but use a period followed by a number to specify the number of decimals:

txt = "The price is {:.2f} dollars."
print(txt.format(45))

#without the ".2" inside the placeholder, this number will be displayed like this:

txt = "The price is {:f} dollars."
print(txt.format(45))

```
<img width="1784" height="382" alt="image" src="https://github.com/user-attachments/assets/77a602dd-6570-45ee-8c4b-3706284bc5f2" />

```python
#Use "F" to convert a number into a fixed point number, but display inf and nan as INF and NAN:

x = float('inf')

txt = "The price is {:F} dollars."
print(txt.format(x))

#same example, but with a lower case f:

txt = "The price is {:f} dollars."
print(txt.format(x))

```
<img width="1726" height="480" alt="image" src="https://github.com/user-attachments/assets/f4edac1f-1a51-45c9-920d-1714f5f39095" />

```python
#Use "o" to convert the number into octal format:

txt = "The octal version of {0} is {0:o}"

print(txt.format(10))
```
<img width="1850" height="372" alt="image" src="https://github.com/user-attachments/assets/1179cea4-a75b-4641-a7c3-806d32f56001" />

## Hex Format
```python
#Use "x" to convert the number into Hex format:

txt = "The Hexadecimal version of {0} is {0:x}"

print(txt.format(255))

```

<img width="1810" height="300" alt="image" src="https://github.com/user-attachments/assets/08802171-9a30-46b4-8d17-45f5192fee38" />

## : X
```python
#Use "X" to convert the number into upper-case Hex format:

txt = "The Hexadecimal version of {0} is {0:X}"

print(txt.format(255))

```
<img width="1936" height="472" alt="image" src="https://github.com/user-attachments/assets/425ec103-5933-4ce1-9052-219000223b2d" />

# % format

```python
#Use "%" to convert the number into a percentage format:

txt = "You scored {:%}"
print(txt.format(0.25))

#Or, without any decimals:

txt = "You scored {:.0%}"
print(txt.format(0.25))

```
<img width="1658" height="454" alt="image" src="https://github.com/user-attachments/assets/28ce614a-34e9-4779-8d43-db7507296494" />

# Python String format_map() Method
<img width="1156" height="406" alt="image" src="https://github.com/user-attachments/assets/374708de-df2e-4dbb-a021-5b612243f7b8" />

```python
myvar = {"name" : "Jane", "age" : 36}
txt = "Happy birthday {name} you are now on level {age}!"
print(txt.format_map(myvar))
```

<img width="1872" height="372" alt="image" src="https://github.com/user-attachments/assets/c5da5614-9598-4da1-bc8b-664920a9e379" />

<img width="1798" height="742" alt="image" src="https://github.com/user-attachments/assets/c4b782fb-7aca-41db-840b-ed18cabbf627" />

# Python String index() Method
<img width="1208" height="560" alt="image" src="https://github.com/user-attachments/assets/fcc28875-0f3f-4edc-80eb-f82bf7361f2b" />

```python
txt = "Hello, welcome to my world."

x = txt.index("welcome")

print(x)
```
<img width="1430" height="424" alt="image" src="https://github.com/user-attachments/assets/e6d45fe1-5360-4a51-8257-271b4fcd7c86" />

<img width="1960" height="1230" alt="image" src="https://github.com/user-attachments/assets/9cdbaf83-af2d-450a-93e5-af7f8affad9b" />
<img width="1090" height="400" alt="image" src="https://github.com/user-attachments/assets/f670fa8d-eb9f-4311-8ad8-ca016208e4b3" />

```python
txt = "Hello, welcome to my world."

x = txt.index("e")

print(x)
```
<img width="1710" height="542" alt="image" src="https://github.com/user-attachments/assets/478b3a2c-b1b5-4f7a-be41-0ed3934ce172" />

<img width="1626" height="234" alt="image" src="https://github.com/user-attachments/assets/d5948d0c-5e5a-413d-941c-f8a54e9b2544" />

```python
txt = "Hello, welcome to my world."

x = txt.index("e", 5, 10)

print(x)
```
<img width="1536" height="462" alt="image" src="https://github.com/user-attachments/assets/bf9b4fe7-ebf3-4b4d-993c-5e70718f5ec1" />

<img width="1776" height="218" alt="image" src="https://github.com/user-attachments/assets/2d86429c-ecad-433b-a681-313610487598" />

```python
txt = "Hello, welcome to my world."

print(txt.find("q"))
print(txt.index("q"))
```
<img width="2286" height="524" alt="image" src="https://github.com/user-attachments/assets/85a85362-625a-46f1-b4c0-c7c8f411201e" />

# Python String isalnum() Method
<img width="1392" height="568" alt="image" src="https://github.com/user-attachments/assets/49378566-5ec4-4b23-a6cd-d31970cfc094" />

```python
txt = "Company12"

x = txt.isalnum()

print(x)
```
<img width="1314" height="444" alt="image" src="https://github.com/user-attachments/assets/cc00d84d-f511-4e0b-a25f-4d238137b4a5" />

<img width="1934" height="1208" alt="image" src="https://github.com/user-attachments/assets/dd19b919-8c2e-4949-8b90-5734b7d7a206" />

```python
txt = "Company 12"

x = txt.isalnum()

print(x)
```
<img width="1388" height="336" alt="image" src="https://github.com/user-attachments/assets/88b35564-4117-4d1d-87d6-1ca079cd1b7a" />

# Python String isalpha() Method
<img width="1358" height="560" alt="image" src="https://github.com/user-attachments/assets/63fd9634-35b9-44fe-864f-6a27685eadf8" />

```python
txt = "CompanyX"

x = txt.isalpha()

print(x)
```
<img width="1458" height="394" alt="image" src="https://github.com/user-attachments/assets/5a321e1e-fcbf-4b21-9123-2c85607c9a92" />
<img width="1896" height="1236" alt="image" src="https://github.com/user-attachments/assets/dd8ba898-2cd0-4ced-bb8b-222d2cea6130" />

```python
txt = "Company10"

x = txt.isalpha()

print(x)
```
<img width="1398" height="534" alt="image" src="https://github.com/user-attachments/assets/dff48595-32fe-43b5-ba2a-d3d0fbc15262" />

# Python String isascii() Method
<img width="1304" height="566" alt="image" src="https://github.com/user-attachments/assets/6b9c68a3-4815-4dda-9944-8ef8449e0ae0" />

```python
txt = "Company123"

x = txt.isascii()

print(x)
```
<img width="1470" height="624" alt="image" src="https://github.com/user-attachments/assets/2eac3d68-8317-4537-ba7a-af4c93780a3c" />
<img width="1440" height="828" alt="image" src="https://github.com/user-attachments/assets/05ae5316-84e1-49c8-b9ca-84af509a16b0" />

# Python String isdecimal() Method
<img width="1418" height="564" alt="image" src="https://github.com/user-attachments/assets/d7277a97-5beb-4e12-a452-3b08781c7b2f" />

```python
txt = "1234"

x = txt.isdecimal()

print(x)
```
<img width="1522" height="476" alt="image" src="https://github.com/user-attachments/assets/5a99e678-b5e2-4742-86e9-dc00afcd2b41" />

<img width="1538" height="1240" alt="image" src="https://github.com/user-attachments/assets/749bc2c5-4573-496a-9579-9d14c3135c74" />

```python
a = "\u0030" #unicode for 0
b = "\u0047" #unicode for G

print(a.isdecimal())
print(b.isdecimal())
```
<img width="1392" height="356" alt="image" src="https://github.com/user-attachments/assets/31b58962-586a-41a9-85d8-e43a2ca5150c" />

# Explanation of the above code: start
<img width="1754" height="594" alt="image" src="https://github.com/user-attachments/assets/65848313-f6c8-4766-b293-786c742754ac" />
<img width="1510" height="890" alt="image" src="https://github.com/user-attachments/assets/12696d8a-40e2-47bb-ac5c-652caf2ec0ce" />
<img width="1646" height="816" alt="image" src="https://github.com/user-attachments/assets/5f61e593-ff47-421d-8cf0-367363d6c8b4" />
<img width="1320" height="808" alt="image" src="https://github.com/user-attachments/assets/9bc2bb35-8085-49c6-bf9a-170e4b62071b" />
<img width="1178" height="1014" alt="image" src="https://github.com/user-attachments/assets/5c4a8b08-cd51-40ad-aa27-a5deab013be3" />
<img width="1396" height="706" alt="image" src="https://github.com/user-attachments/assets/b6644821-72fe-4822-9214-b41366de3d06" />
<img width="1676" height="1150" alt="image" src="https://github.com/user-attachments/assets/ccad109a-afa9-44ed-96d9-69fe8ba5e022" />

# Explanation of the above code: end

# Python String isdigit() Method
<img width="1264" height="568" alt="image" src="https://github.com/user-attachments/assets/bfabfef2-f7ba-4d69-9213-d40c8bae645c" />

```python
txt = "50800"

x = txt.isdigit()

print(x)
```
<img width="1334" height="364" alt="image" src="https://github.com/user-attachments/assets/198d2f6c-4efe-4054-81f4-89504b415294" />

<img width="1756" height="1248" alt="image" src="https://github.com/user-attachments/assets/2d2169b4-7b94-48d7-814c-b4557a1f0901" />

```python
a = "\u0030" #unicode for 0
b = "\u00B2" #unicode for ²

print(a.isdigit())
print(b.isdigit())
```
<img width="1452" height="348" alt="image" src="https://github.com/user-attachments/assets/85139e24-a4f6-42d1-bd96-a0b3ea9cf163" />

# Python String isidentifier() Method

<img width="1424" height="562" alt="image" src="https://github.com/user-attachments/assets/fee6118d-36d5-44cf-8650-e91cd5646eee" />

```python
txt = "Demo"

x = txt.isidentifier()

print(x)
```
<img width="1674" height="484" alt="image" src="https://github.com/user-attachments/assets/1d1ba916-96f9-406a-bc2b-a770650c2894" />
<img width="1964" height="1260" alt="image" src="https://github.com/user-attachments/assets/763310c2-4b33-4fa6-ac12-a13ab8838a71" />

```python
a = "MyFolder"
b = "Demo002"
c = "2bring"
d = "my demo"

print(a.isidentifier())
print(b.isidentifier())
print(c.isidentifier())
print(d.isidentifier())
```
<img width="1440" height="460" alt="image" src="https://github.com/user-attachments/assets/6734a122-bf7d-4f92-97ae-9db0e29efb43" />

# Python String islower() Method

<img width="1322" height="568" alt="image" src="https://github.com/user-attachments/assets/ba5e2522-ba92-4388-b07f-5f939d329c3d" />

```python
txt = "hello world!"

x = txt.islower()

print(x)
```
<img width="1312" height="406" alt="image" src="https://github.com/user-attachments/assets/9d5df2e3-284b-4063-9cc8-ad6606dcad68" />
<img width="1832" height="1246" alt="image" src="https://github.com/user-attachments/assets/ed9a223a-cbd2-4ec1-b74c-571227b89410" />

```python
a = "Hello world!"
b = "hello 123"
c = "mynameisPeter"

print(a.islower())
print(b.islower())
print(c.islower())
```
<img width="1466" height="524" alt="image" src="https://github.com/user-attachments/assets/4dca4bfe-b74a-494f-bc34-41ea98a4e618" />

# Python String isnumeric() Method

<img width="1396" height="598" alt="image" src="https://github.com/user-attachments/assets/4530be1d-b518-4cf0-a6e3-15962e55d1c0" />

```python
txt = "565543"

x = txt.isnumeric()

print(x)
```
<img width="1448" height="472" alt="image" src="https://github.com/user-attachments/assets/561daa85-6df0-4427-bea2-e65a8526269a" />
<img width="1912" height="1118" alt="image" src="https://github.com/user-attachments/assets/0d3e506c-1a5a-401f-9461-21a82b5c5a74" />
<img width="662" height="230" alt="image" src="https://github.com/user-attachments/assets/17b179ff-86a3-4276-96a0-7902f0a16a91" />

```python
a = "\u0030" #unicode for 0
b = "\u00B2" #unicode for &sup2;
c = "10km2"
d = "-1"
e = "1.5"

print(a.isnumeric())
print(b.isnumeric())
print(c.isnumeric())
print(d.isnumeric())
print(e.isnumeric())
```
<img width="1568" height="748" alt="image" src="https://github.com/user-attachments/assets/6c8729d2-f2a5-4c75-8ada-5d65c6fa630c" />

# Python String isprintable() Method

<img width="1348" height="598" alt="image" src="https://github.com/user-attachments/assets/40920d79-967d-44b6-8f2f-beacc4b31481" />

```python
txt = "Hello! Are you #1?"

x = txt.isprintable()

print(x)
```
<img width="1304" height="406" alt="image" src="https://github.com/user-attachments/assets/5629f0d4-cf43-4ec3-aab3-3c3ffd63eb4f" />
<img width="1614" height="1240" alt="image" src="https://github.com/user-attachments/assets/189619e0-cd9e-4fe5-b6bf-5880cda759cf" />

```python
txt = "Hello!\nAre you #1?"

x = txt.isprintable()

print(x)
```
<img width="1502" height="422" alt="image" src="https://github.com/user-attachments/assets/d327f086-886c-4bd4-9805-103c1970014f" />

# Python String isspace() Method

<img width="1294" height="566" alt="image" src="https://github.com/user-attachments/assets/15d2a05c-08fb-41eb-9baf-c5ba5d4a721e" />

```python
txt = "   "

x = txt.isspace()

print(x)
```
<img width="1818" height="1162" alt="image" src="https://github.com/user-attachments/assets/193d572a-c807-45cd-ab17-cccf43846580" />

```python
txt = "   s   "

x = txt.isspace()

print(x)
```
<img width="1532" height="536" alt="image" src="https://github.com/user-attachments/assets/ce43e267-ba38-4098-860d-4da10eb45949" />

# Python String isupper() Method

<img width="1366" height="572" alt="image" src="https://github.com/user-attachments/assets/fd3ca099-4f55-4df1-b189-f6be01f00811" />

```python
txt = "THIS IS NOW!"

x = txt.isupper()

print(x)

```
<img width="1594" height="446" alt="image" src="https://github.com/user-attachments/assets/ad866fe3-2bef-4a50-a73c-ee4aaecdf63b" />

<img width="1754" height="1212" alt="image" src="https://github.com/user-attachments/assets/5f6c8284-163e-44ec-b4d2-bd01207dd2c8" />

```python
a = "Hello World!"
b = "hello 123"
c = "MY NAME IS PETER"

print(a.isupper())
print(b.isupper())
print(c.isupper())
```
<img width="1530" height="492" alt="image" src="https://github.com/user-attachments/assets/80097f96-0497-4f3b-85df-ca0e9de73e8d" />

# Python String join() Method

<img width="1182" height="562" alt="image" src="https://github.com/user-attachments/assets/3ed0e555-6287-4f03-a2d0-f0464c9c58e6" />

```python
myTuple = ("John", "Peter", "Vicky")

x = "#".join(myTuple)

print(x)
```
<img width="1588" height="380" alt="image" src="https://github.com/user-attachments/assets/dfb6fd9e-a8c1-4eaa-9bfe-afc088db9339" />
<img width="1620" height="1080" alt="image" src="https://github.com/user-attachments/assets/d0b9b5ce-cbb0-42fd-b526-a6fd588024c7" />
<img width="1276" height="226" alt="image" src="https://github.com/user-attachments/assets/b85208e6-51e8-4e3c-87f1-cfefda255e8c" />

```python
myDict = {"name": "John", "country": "Norway"}
mySeparator = "TEST"

x = mySeparator.join(myDict)

print(x)
```
<img width="1552" height="306" alt="image" src="https://github.com/user-attachments/assets/671d74e4-7c17-46e7-a929-472996168980" />
<img width="1624" height="186" alt="image" src="https://github.com/user-attachments/assets/39cc0679-906a-4fdd-a5a4-3293982c5531" />

# Python String ljust() Method
<img width="1328" height="570" alt="image" src="https://github.com/user-attachments/assets/8efdbd53-438d-4711-bee7-3b7d52e5dc8e" />

```python
txt = "banana"

x = txt.ljust(20)

print(x, "is my favorite fruit.")
```
<img width="2046" height="516" alt="image" src="https://github.com/user-attachments/assets/40c45220-685a-41b8-8b44-cc53cfb6d3c5" />
<img width="1838" height="1180" alt="image" src="https://github.com/user-attachments/assets/dc1111b2-c702-4f54-b894-19029b4b87a0" />
<img width="734" height="356" alt="image" src="https://github.com/user-attachments/assets/9c111aab-869a-4ec0-a1ba-0ceee85062cd" />

```python
txt = "banana"

x = txt.ljust(20, "O")

print(x)
```

<img width="1776" height="418" alt="image" src="https://github.com/user-attachments/assets/088fcd60-338e-4205-95d9-d910ac8297f0" />

# Python String lower() Method
<img width="1218" height="560" alt="image" src="https://github.com/user-attachments/assets/0303f8c8-90f1-4ffd-bc9c-b2be1093e9fe" />

```python
txt = "Hello my FRIENDS"

x = txt.lower()

print(x)
```
<img width="1640" height="468" alt="image" src="https://github.com/user-attachments/assets/bf5e29d0-bc98-462a-adda-0a9f96fa042f" />
<img width="1360" height="850" alt="image" src="https://github.com/user-attachments/assets/f10279f5-0436-4598-bb58-2f5a4a93fe91" />

# Python String lstrip() Method

<img width="1292" height="582" alt="image" src="https://github.com/user-attachments/assets/1587072e-d9e6-4fd3-b4e7-ed81b774ee33" />

```python
txt = "     banana     "

x = txt.lstrip()

print("of all fruits", x, "is my favorite")
```
<img width="2004" height="486" alt="image" src="https://github.com/user-attachments/assets/79990888-81c6-4c09-a682-bcb5e2619133" />
<img width="1882" height="962" alt="image" src="https://github.com/user-attachments/assets/ada0dfb2-0821-4543-bf4d-d3027f7a8f95" />
<img width="804" height="388" alt="image" src="https://github.com/user-attachments/assets/f6001368-464d-4d8f-9cad-def980e4a200" />

```python
txt = ",,,,,ssaaww.....banana"

x = txt.lstrip(",.asw")

print(x)
```
<img width="1462" height="374" alt="image" src="https://github.com/user-attachments/assets/136d47e5-88ec-4639-ba1e-1a5e4429b43f" />
# Python String maketrans() Method
<img width="1744" height="568" alt="image" src="https://github.com/user-attachments/assets/0eaa83df-2f21-4319-8d3f-41d5d7e50754" />

```python
txt = "Hello Sam!"
mytable = str.maketrans("S", "P")
print(txt.translate(mytable))
```
<img width="1502" height="406" alt="image" src="https://github.com/user-attachments/assets/5c6878a5-5955-4592-bb2e-d961fe32e2d9" />
<img width="1980" height="714" alt="image" src="https://github.com/user-attachments/assets/8ae9fa79-031b-481c-89bb-5b8b06b48a95" />
<img width="1940" height="946" alt="image" src="https://github.com/user-attachments/assets/4f975256-facf-4dbf-ad3f-6cabee644890" />

```python
txt = "Hi Sam!"
x = "mSa"
y = "eJo"
mytable = str.maketrans(x, y)
print(txt.translate(mytable))
```
<img width="1664" height="506" alt="image" src="https://github.com/user-attachments/assets/3ee1c65d-6a47-4935-87a5-c2db869d475e" />
<img width="1676" height="250" alt="image" src="https://github.com/user-attachments/assets/3cd384f0-b0ea-4090-ae2b-65f9b4599047" />

```python
txt = "Good night Sam!"
x = "mSa"
y = "eJo"
z = "odnght"
mytable = str.maketrans(x, y, z)
print(txt.translate(mytable))

```
<img width="1494" height="560" alt="image" src="https://github.com/user-attachments/assets/24aaa696-4954-44f9-ab9c-d97983cfbb8b" />
<img width="1520" height="230" alt="image" src="https://github.com/user-attachments/assets/3a8b8078-a6d3-4232-8891-fce7690c08d7" />

```python
txt = "Good night Sam!"
x = "mSa"
y = "eJo"
z = "odnght"
print(str.maketrans(x, y, z))
```
<img width="2374" height="502" alt="image" src="https://github.com/user-attachments/assets/7eed09f8-82c4-461b-bf9d-d0798bbf4a27" />

# Python String partition() Method

<img width="1376" height="758" alt="image" src="https://github.com/user-attachments/assets/891d7cf3-0373-4a20-a270-2f9b9dfa1e38" />

```python
txt = "I could eat bananas all day"

x = txt.partition("bananas")

print(x)
```
<img width="1956" height="442" alt="image" src="https://github.com/user-attachments/assets/cbd4607c-b1d4-4733-bf01-1a9069f25e26" />
<img width="1948" height="982" alt="image" src="https://github.com/user-attachments/assets/56b23a17-2752-402e-bbb8-aa0483f00cdb" />
<img width="1968" height="778" alt="image" src="https://github.com/user-attachments/assets/fee4216a-d689-4054-ad70-4e6f9b089a64" />

```python
txt = "I could eat bananas all day"

x = txt.partition("apples")

print(x)
```
<img width="2156" height="498" alt="image" src="https://github.com/user-attachments/assets/e5418e6f-a498-4c2b-bc68-eae63407feef" />

# Python String replace() Method

<img width="1476" height="550" alt="image" src="https://github.com/user-attachments/assets/09d965f8-0e3c-4783-aa27-3f7fb348f7fc" />

```python
txt = "I like bananas"

x = txt.replace("bananas", "apples")

print(x)
```
<img width="1470" height="412" alt="image" src="https://github.com/user-attachments/assets/ab8d39a7-e8bb-4ce5-a977-e0fbd22140e0" />
<img width="1640" height="754" alt="image" src="https://github.com/user-attachments/assets/893d1727-3a36-4565-b5a2-6d4cc08c5fa0" />
<img width="1998" height="956" alt="image" src="https://github.com/user-attachments/assets/034b8bf3-67ec-4a79-933d-cb15e51f0e0f" />

```python
txt = "one one was a race horse, two two was one too."

x = txt.replace("one", "three")

print(x)
```
<img width="2172" height="512" alt="image" src="https://github.com/user-attachments/assets/20215b85-6a46-4eda-9636-e02a68f159b2" />
<img width="816" height="222" alt="image" src="https://github.com/user-attachments/assets/13df2a1e-688a-4bc9-bbd9-a142cef2d36a" />

```python
txt = "one one was a race horse, two two was one too."

x = txt.replace("one", "three", 2)

print(x)
```
<img width="2160" height="538" alt="image" src="https://github.com/user-attachments/assets/039ee11e-ed80-416a-b5c6-56da65b56052" />

# Python String rfind() Method

<img width="1384" height="552" alt="image" src="https://github.com/user-attachments/assets/e1807362-01e2-476b-8d89-7908661491df" />

```python
txt = "Mi casa, su casa."

x = txt.rfind("casa")

print(x)
```
<img width="1490" height="440" alt="image" src="https://github.com/user-attachments/assets/cb39408a-1c86-4ff2-8906-0670dfd051c3" />
<img width="1828" height="1198" alt="image" src="https://github.com/user-attachments/assets/e012b746-1a0e-4a78-ac99-014696eac5c9" />
<img width="962" height="324" alt="image" src="https://github.com/user-attachments/assets/83c32c5f-4438-4830-bb0a-cb14d49c5f27" />

```python
txt = "Hello, welcome to my world."

x = txt.rfind("e")

print(x)
```
<img width="1408" height="346" alt="image" src="https://github.com/user-attachments/assets/227b962f-f276-4539-a9ea-5e1d2db20761" />
<img width="1752" height="226" alt="image" src="https://github.com/user-attachments/assets/98ba88a5-7c97-496c-8ef9-c8b1016d9d83" />

```python
txt = "Hello, welcome to my world."

x = txt.rfind("e", 5, 10)

print(x)
```
<img width="1514" height="422" alt="image" src="https://github.com/user-attachments/assets/7a1c63bc-4084-4fc0-8902-23f7e0203e74" />
<img width="1594" height="246" alt="image" src="https://github.com/user-attachments/assets/da73bb8c-39cd-45e5-a8a9-a4127844e7ea" />

```python
txt = "Hello, welcome to my world."

print(txt.rfind("q"))
print(txt.rindex("q"))
```
<img width="2296" height="518" alt="image" src="https://github.com/user-attachments/assets/4cf382a2-9451-4272-a8b6-de9967a422c4" />

# Python String rindex() Method

<img width="1458" height="582" alt="image" src="https://github.com/user-attachments/assets/47b8d54c-2d7e-478b-858e-6ae2fccaf57a" />

```python
txt = "Mi casa, su casa."

x = txt.rindex("casa")

print(x)
```
<img width="1434" height="416" alt="image" src="https://github.com/user-attachments/assets/9a63e1ac-52c7-4b79-b7c6-bf24845a6345" />
<img width="1888" height="1180" alt="image" src="https://github.com/user-attachments/assets/208a54a1-6735-44ac-99e2-19513c97e94f" />
<img width="1004" height="384" alt="image" src="https://github.com/user-attachments/assets/5dd63caa-895d-4a5b-9a0f-f4802cd63c4d" />

```python
txt = "Hello, welcome to my world."

x = txt.rindex("e")

print(x)
```
<img width="1372" height="284" alt="image" src="https://github.com/user-attachments/assets/120019bb-1a64-4cae-9c2a-292cbb7d04b8" />
<img width="1544" height="226" alt="image" src="https://github.com/user-attachments/assets/346e051c-f187-47f5-b46d-0b2599ee3bae" />

```python
txt = "Hello, welcome to my world."

x = txt.rindex("e", 5, 10)

print(x)
```
<img width="2294" height="598" alt="image" src="https://github.com/user-attachments/assets/92c972c8-c61a-42ec-ae54-7e3d1ec2dfbb" />

# Python String rjust() Method

<img width="1382" height="572" alt="image" src="https://github.com/user-attachments/assets/9619b726-16ce-4f5b-8061-d54658ffb16e" />

```python
txt = "banana"

x = txt.rjust(20)

print(x, "is my favorite fruit.")
```
<img width="1998" height="406" alt="image" src="https://github.com/user-attachments/assets/060cc95c-a41c-4555-8106-33758230c96c" />
<img width="2108" height="1176" alt="image" src="https://github.com/user-attachments/assets/9b5bdd21-b0d6-447a-be41-d58ad21f2b60" />
<img width="964" height="362" alt="image" src="https://github.com/user-attachments/assets/2705aae8-d34a-4e67-bdb8-21485075261a" />

```python
txt = "banana"

x = txt.rjust(20, "O")

print(x)
```
<img width="1630" height="364" alt="image" src="https://github.com/user-attachments/assets/1079738f-b816-4638-84df-20fd7758ea86" />

# Python String rpartition() Method

<img width="1550" height="782" alt="image" src="https://github.com/user-attachments/assets/2cad678a-e3ed-49ca-b3f7-b5495be7ca0f" />

```python
txt = "I could eat bananas all day, bananas are my favorite fruit"

x = txt.rpartition("bananas")

print(x)
```
<img width="2308" height="498" alt="image" src="https://github.com/user-attachments/assets/9ec77f05-9dba-4643-8d3e-3c09f85d067c" />
<img width="1968" height="1150" alt="image" src="https://github.com/user-attachments/assets/f0d43d6a-eb53-49a2-b484-b55fc004fa33" />
<img width="1968" height="416" alt="image" src="https://github.com/user-attachments/assets/9831fc82-ac5e-464f-be7a-c52033796541" />

```python
txt = "I could eat bananas all day, bananas are my favorite fruit"

x = txt.rpartition("apples")

print(x)
```
<img width="2306" height="490" alt="image" src="https://github.com/user-attachments/assets/34867b89-0884-49d8-be50-351e27e47200" />

# Python String rsplit() Method
<img width="1422" height="530" alt="image" src="https://github.com/user-attachments/assets/ec1a8e29-65f3-45e9-8c0e-4fdc0e612b31" />

```python
txt = "apple, banana, cherry"

x = txt.rsplit(", ")

print(x)
```
<img width="1852" height="372" alt="image" src="https://github.com/user-attachments/assets/972e3676-a61e-456c-a18d-97a6e3778121" />
<img width="1840" height="836" alt="image" src="https://github.com/user-attachments/assets/102dcc7e-c794-41ec-a4e7-cfa3c4e2e1ff" />
<img width="1922" height="878" alt="image" src="https://github.com/user-attachments/assets/b3daf082-b428-4de0-91ab-fcf819f90686" />

```python
txt = "apple, banana, cherry"

# setting the maxsplit parameter to 1, will return a list with 2 elements!
x = txt.rsplit(", ", 1)

print(x)
```
<img width="1786" height="508" alt="image" src="https://github.com/user-attachments/assets/274acb64-45fd-4264-b6a4-65856c00c43b" />

# Python String rstrip() Method

<img width="1392" height="542" alt="image" src="https://github.com/user-attachments/assets/463844d3-e92d-49ea-aa39-a427489d8336" />

```python
txt = "     banana     "

x = txt.rstrip()

print("of all fruits", x, "is my favorite")
```
<img width="2290" height="398" alt="image" src="https://github.com/user-attachments/assets/8b11a0e6-2efe-4a4c-8f8b-c4af37426425" />
<img width="1948" height="1280" alt="image" src="https://github.com/user-attachments/assets/4d358ef7-e4e8-4502-8130-aedccfb5ea5f" />

```python
txt = "banana,,,,,ssqqqww....."

x = txt.rstrip(",.qsw")

print(x)
```
<img width="1810" height="432" alt="image" src="https://github.com/user-attachments/assets/45d82059-2ed1-4bca-a0c6-65cf7f37bf6c" />

# Python String splitlines() Method
<img width="1396" height="534" alt="image" src="https://github.com/user-attachments/assets/999129e9-580f-4965-bab2-95b9478719d2" />

```python
txt = "Thank you for the music\nWelcome to the jungle"

x = txt.splitlines()

print(x)
```
<img width="2204" height="466" alt="image" src="https://github.com/user-attachments/assets/2ce3d975-a2b5-4de5-bff9-24ce8924eb2b" />
<img width="1946" height="900" alt="image" src="https://github.com/user-attachments/assets/b8a08ae8-afe0-4b7b-8b36-51d2a8541135" />
<img width="798" height="366" alt="image" src="https://github.com/user-attachments/assets/94fb3737-4ccd-43c3-bae5-b0a768dfa78a" />

```python
txt = "Thank you for the music\nWelcome to the jungle"

x = txt.splitlines(True)

print(x)
```
<img width="2168" height="308" alt="image" src="https://github.com/user-attachments/assets/952e00ff-ef02-4c4d-b83b-e098c6d43231" />

# Python String startswith() Method
<img width="1476" height="544" alt="image" src="https://github.com/user-attachments/assets/a53e28fb-0610-417f-9655-ae8d57121a99" />

```python
txt = "Hello, welcome to my world."

x = txt.startswith("Hello")

print(x)
```
<img width="1462" height="292" alt="image" src="https://github.com/user-attachments/assets/5f6095cc-7d25-4eb6-b3f7-fee124df7925" />
<img width="1958" height="1054" alt="image" src="https://github.com/user-attachments/assets/94f41541-93c0-44be-aec1-3e4e881a7049" />
<img width="1222" height="394" alt="image" src="https://github.com/user-attachments/assets/a5b8302e-b720-4670-875a-35b1b665dc76" />

```python
txt = "Hello, welcome to my world."

x = txt.startswith("wel", 7, 20)

print(x)
```
<img width="1812" height="358" alt="image" src="https://github.com/user-attachments/assets/8e28506a-5dbc-4688-a4b0-5d6863726653" />
<img width="908" height="250" alt="image" src="https://github.com/user-attachments/assets/8b52f976-502e-494c-a91b-af65de4d431b" />

```python
txt = "Hi, welcome to my world."

x = txt.startswith(("Hello", "Hi"))

print(x)
```
<img width="1426" height="414" alt="image" src="https://github.com/user-attachments/assets/47afd07b-36b3-45e0-a6c7-980f51c8a314" />

# Python String strip() Method
<img width="1378" height="562" alt="image" src="https://github.com/user-attachments/assets/a68b0581-b1ac-4f13-9695-72f1e73dfba1" />

```python
txt = "     banana     "

x = txt.strip()

print("of all fruits", x, "is my favorite")
```
<img width="1862" height="424" alt="image" src="https://github.com/user-attachments/assets/929dbd64-f308-4bdc-866f-0edd3f9b92e2" />

<img width="1936" height="1074" alt="image" src="https://github.com/user-attachments/assets/3318d3d0-ee38-4f8c-94cb-c22d7d0737c5" />
<img width="916" height="362" alt="image" src="https://github.com/user-attachments/assets/b4a378d8-25ae-4076-972f-c484ce17faee" />

```python
txt = ",,,,,rrttgg.....banana....rrr"

x = txt.strip(",.grt")

print(x)
```
<img width="1428" height="318" alt="image" src="https://github.com/user-attachments/assets/942d0120-4bd6-4219-945c-92fa18fb8f7d" />

# Python String swapcase() Method
<img width="1390" height="546" alt="image" src="https://github.com/user-attachments/assets/81c74f3b-f0c2-4638-803b-7025602a6fa4" />

```python
txt = "Hello My Name Is PETER"

x = txt.swapcase()

print(x)

```
<img width="2068" height="378" alt="image" src="https://github.com/user-attachments/assets/aa3795a0-66fc-425b-b78f-8482f5dd635e" />
<img width="1666" height="764" alt="image" src="https://github.com/user-attachments/assets/b5f8c7e2-2610-4d85-89c5-a0363b4378d5" />

# Python String title() Method
<img width="1264" height="580" alt="image" src="https://github.com/user-attachments/assets/cde464f8-15c9-47ec-a21d-ecb88d709064" />

```python
txt = "Welcome to my world"

x = txt.title()

print(x)
```
<img width="1628" height="396" alt="image" src="https://github.com/user-attachments/assets/f8a808d8-59d3-4c30-b41e-6c2868727226" />
<img width="1788" height="1206" alt="image" src="https://github.com/user-attachments/assets/3852b594-ae41-4c8c-a420-17750af0b7b9" />

```python
txt = "Welcome to my 2nd world"

x = txt.title()

print(x)
```
<img width="1602" height="298" alt="image" src="https://github.com/user-attachments/assets/38eef7f5-f554-41fe-ae74-451c5c6c29b8" />
<img width="1442" height="192" alt="image" src="https://github.com/user-attachments/assets/f7ea251b-0a81-4930-a517-19df82bc7d47" />

```python
txt = "hello b2b2b2 and 3g3g3g"

x = txt.title()

print(x)
```
<img width="1678" height="410" alt="image" src="https://github.com/user-attachments/assets/0186fb19-1231-4c52-91b1-62032189a73a" />

# Python String translate() Method
<img width="1378" height="576" alt="image" src="https://github.com/user-attachments/assets/f6a84be3-24a4-4711-8ad3-b89e8e63f50d" />

```python
#use a dictionary with ascii codes to replace 83 (S) with 80 (P):
mydict = {83:  80}
txt = "Hello Sam!"
print(txt.translate(mydict))
```
<img width="1758" height="512" alt="image" src="https://github.com/user-attachments/assets/81d1d951-3d0a-4303-90bb-c823458c28df" />
<img width="1924" height="1102" alt="image" src="https://github.com/user-attachments/assets/e19c7c6c-c99a-4762-abe1-32a548ccba67" />
<img width="964" height="390" alt="image" src="https://github.com/user-attachments/assets/63bcb7e7-2e64-4771-ab0b-44a5dc4d43a2" />

```python
txt = "Hello Sam!"
mytable = str.maketrans("S", "P")
print(txt.translate(mytable))
```
<img width="1762" height="430" alt="image" src="https://github.com/user-attachments/assets/f2c13064-95d7-424e-8340-5f4f6cf36d17" />
<img width="880" height="216" alt="image" src="https://github.com/user-attachments/assets/a2e7e811-8e6b-481e-851d-5eb45a6f3bd6" />

```python
txt = "Hi Sam!"
x = "mSa"
y = "eJo"
mytable = str.maketrans(x, y)
print(txt.translate(mytable))
```
<img width="1660" height="438" alt="image" src="https://github.com/user-attachments/assets/c3554669-3b5b-42ca-9106-7825114f3be1" />

<img width="1594" height="236" alt="image" src="https://github.com/user-attachments/assets/1cfc1236-d052-4229-a5ae-5d17ca0a5ea4" />

```python
txt = "Good night Sam!"
x = "mSa"
y = "eJo"
z = "odnght"
mytable = str.maketrans(x, y, z)
print(txt.translate(mytable))
```
<img width="1674" height="554" alt="image" src="https://github.com/user-attachments/assets/e3e1968b-6e9d-41f9-91c6-cf10fd707933" />
<img width="1478" height="250" alt="image" src="https://github.com/user-attachments/assets/c4c5ba56-49bb-44f6-8696-e6c0951f30e5" />

```python
txt = "Good night Sam!"
mydict = {109: 101, 83: 74, 97: 111, 111: None, 100: None, 110: None, 103: None, 104: None, 116: None}
print(txt.translate(mydict))
```

# Python String upper() Method
<img width="1512" height="620" alt="image" src="https://github.com/user-attachments/assets/d77f10f8-e4c8-4ff2-b56c-b72e961709db" />

```python
txt = "Hello my friends"

x = txt.upper()

print(x)

```
<img width="1316" height="812" alt="image" src="https://github.com/user-attachments/assets/36da0619-bc7d-40a8-8c61-19101f2ce7f9" />
<img width="936" height="788" alt="image" src="https://github.com/user-attachments/assets/fbe49e4b-1efd-4929-a2a1-a7488fb813b0" />

# Python String zfill() Method
<img width="1204" height="522" alt="image" src="https://github.com/user-attachments/assets/c3e7d119-2b2e-4756-a951-150075551d54" />

```python
txt = "50"

x = txt.zfill(10)

print(x)
```
<img width="1526" height="512" alt="image" src="https://github.com/user-attachments/assets/a7b5db0e-0a0b-420f-8e6c-479ed5c5b3f0" />
<img width="1758" height="1122" alt="image" src="https://github.com/user-attachments/assets/93ef774d-2586-4c89-ae7e-ec12b0c68afa" />
<img width="1042" height="388" alt="image" src="https://github.com/user-attachments/assets/a4dd9159-1348-4072-b9ab-58de405a5594" />

```python
a = "hello"
b = "welcome to the jungle"
c = "10.000"

print(a.zfill(10))
print(b.zfill(10))
print(c.zfill(10))
```
<img width="1706" height="550" alt="image" src="https://github.com/user-attachments/assets/4c0cdac6-5ca0-4854-acdc-dcc6bc478d94" />
