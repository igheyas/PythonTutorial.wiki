Source: https://www.w3schools.com/python/python_ref_set.asp
<img width="1178" height="390" alt="image" src="https://github.com/user-attachments/assets/598949d7-1253-4ff7-98cd-1225879d651f" />
<img width="2014" height="1122" alt="image" src="https://github.com/user-attachments/assets/f56d2f5a-e827-460a-9bff-443539ee58cb" />
<img width="1746" height="484" alt="image" src="https://github.com/user-attachments/assets/b1944f70-72ab-48ed-9770-10bedae54044" />

# Python Set add() Method

<img width="1182" height="532" alt="image" src="https://github.com/user-attachments/assets/e45a4726-a5ed-4f0f-9d0b-ee1287f4eac5" />

```python
fruits = {"apple", "banana", "cherry"}

fruits.add("orange")

print(fruits)
```
<img width="1880" height="324" alt="image" src="https://github.com/user-attachments/assets/ed956708-71ca-4b06-9d95-f49da4ac3641" />

<img width="1486" height="1206" alt="image" src="https://github.com/user-attachments/assets/8cbcf0bb-081e-48c9-8e88-9bb759475c08" />

```python
fruits = {"apple", "banana", "cherry"}

fruits.add("apple")

print(fruits)
```

<img width="1784" height="320" alt="image" src="https://github.com/user-attachments/assets/2360c2db-e116-4c3f-a4ed-1f22db1e4b82" />

# Python Set clear() Method
<img width="1256" height="572" alt="image" src="https://github.com/user-attachments/assets/452fc935-31ff-49d0-a9a1-e611238f910f" />

```python
fruits = {"apple", "banana", "cherry"}

fruits.clear()

print(fruits)
```
<img width="1476" height="338" alt="image" src="https://github.com/user-attachments/assets/f7f96772-00ad-4e89-82e0-b222f3bc71cb" />
<img width="1150" height="664" alt="image" src="https://github.com/user-attachments/assets/d936378b-d030-4b6e-834d-1f255c0bb3ad" />

# Python Set copy() Method
<img width="1288" height="538" alt="image" src="https://github.com/user-attachments/assets/02b85f62-c74c-42fa-b959-60837949c77a" />

```python
fruits = {"apple", "banana", "cherry"}

x = fruits.copy()

print(x)
```
<img width="1748" height="380" alt="image" src="https://github.com/user-attachments/assets/913debe4-3f7a-4f12-9358-aede064bbeb0" />
<img width="890" height="684" alt="image" src="https://github.com/user-attachments/assets/141aa8e6-638f-44bd-b7e5-65e963220e84" />

# Python Set difference() Method
<img width="1294" height="514" alt="image" src="https://github.com/user-attachments/assets/54fc37c3-6cbd-4df2-a850-eb5129718c3b" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

z = x.difference(y)

print(z)
```
<img width="1628" height="358" alt="image" src="https://github.com/user-attachments/assets/73aa85c7-11b1-4a69-ab4f-31cca6afadf4" />
<img width="1316" height="406" alt="image" src="https://github.com/user-attachments/assets/85bbe9c4-177f-41ca-984d-afb070cd3ed9" />

<img width="1568" height="982" alt="image" src="https://github.com/user-attachments/assets/2df5020c-11a5-4ac5-903d-c21cdf83fbbb" />
<img width="1410" height="562" alt="image" src="https://github.com/user-attachments/assets/158bea4f-2b54-4751-9504-e89ee53b41bc" />
<img width="794" height="342" alt="image" src="https://github.com/user-attachments/assets/325bc03b-e365-45be-810a-0489a9b38efb" />

```python
a = {"apple", "banana", "cherry"}
b = {"google", "microsoft", "apple"}

myset = a - b

print(myset)

```
<img width="1612" height="314" alt="image" src="https://github.com/user-attachments/assets/73b56d4e-d7ce-42bd-a3d1-29c8be24d150" />
<img width="702" height="194" alt="image" src="https://github.com/user-attachments/assets/e94e7a61-c41f-48b0-bac9-94cf50af94e0" />

```python
a = {"apple", "banana", "cherry"}
b = {"google", "microsoft", "apple"}
c = {"cherry", "micra", "bluebird"}

myset = a.difference(b, c)

print(myset)
```
<img width="1704" height="344" alt="image" src="https://github.com/user-attachments/assets/1179db4d-99a1-40c3-8c66-8845b42eca84" />
<img width="844" height="202" alt="image" src="https://github.com/user-attachments/assets/1aecfb93-91bb-42ec-a362-cd6977a947e1" />

```python
a = {"apple", "banana", "cherry"}
b = {"google", "microsoft", "apple"}
c = {"cherry", "micra", "bluebird"}

myset = a - b - c

print(myset)
```
<img width="1490" height="372" alt="image" src="https://github.com/user-attachments/assets/57051294-daf7-4c24-99d9-6e965486cedd" />
<img width="1954" height="200" alt="image" src="https://github.com/user-attachments/assets/7f8fe3e2-61e0-483e-b0d6-dfcfab2fef4a" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

z = y.difference(x)

print(z)
```
<img width="2076" height="378" alt="image" src="https://github.com/user-attachments/assets/6c1efc15-5bda-4549-adea-c9f7086a4831" />

# Python Set difference_update() Method
<img width="1542" height="540" alt="image" src="https://github.com/user-attachments/assets/a82c27d8-5a12-40ca-b2fc-a1c20c01b888" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

x.difference_update(y)

print(x)
```
<img width="1618" height="414" alt="image" src="https://github.com/user-attachments/assets/33f36312-55b1-48ba-a10b-2ca456d8f56f" />

<img width="1988" height="432" alt="image" src="https://github.com/user-attachments/assets/659d6b18-ffdc-433c-89f9-99ab810c634f" />
<img width="1688" height="932" alt="image" src="https://github.com/user-attachments/assets/34bf4b62-7d48-44f8-9da9-db5d778f0449" />
<img width="1442" height="462" alt="image" src="https://github.com/user-attachments/assets/5492221a-6bfe-4c03-b814-f6c30c7721ed" />
<img width="1066" height="372" alt="image" src="https://github.com/user-attachments/assets/4fea4d1b-572c-414a-ab8f-14f58fe242ef" />

```python
a = {"apple", "banana", "cherry"}
b = {"google", "microsoft", "apple"}

a -= b

print(a)

```
<img width="1554" height="378" alt="image" src="https://github.com/user-attachments/assets/edb26a18-a0d6-491a-a0e8-095eaa5e5e20" />
<img width="1042" height="208" alt="image" src="https://github.com/user-attachments/assets/d167b249-cd79-46e8-8578-b852b93b36f0" />

```python
a = {"apple", "banana", "cherry"}
b = {"google", "microsoft", "apple"}
c = {"cherry", "micra", "bluebird"}

a.difference_update(b, c)

print(a)

```
<img width="1470" height="368" alt="image" src="https://github.com/user-attachments/assets/ac00b355-283e-4c46-ac8f-cfa3efee3fe3" />
<img width="888" height="228" alt="image" src="https://github.com/user-attachments/assets/c86d0dca-0e2a-4680-81aa-16c181666852" />

```python
a = {"apple", "banana", "cherry"}
b = {"google", "microsoft", "apple"}
c = {"cherry", "micra", "bluebird"}

a -= b | c

print(myset)
```
<img width="1508" height="340" alt="image" src="https://github.com/user-attachments/assets/c2f0c3dd-08ba-4b3f-b162-fef160bc519a" />

# Python Set discard() Method
<img width="1222" height="462" alt="image" src="https://github.com/user-attachments/assets/99eb5e61-33ca-477b-978c-e86042580f23" />

```python
fruits = {"apple", "banana", "cherry"}

fruits.discard("banana")

print(fruits)
```
<img width="1566" height="446" alt="image" src="https://github.com/user-attachments/assets/c60eab36-51d6-478b-a37d-dcf4839723ea" />
<img width="1886" height="844" alt="image" src="https://github.com/user-attachments/assets/ac043724-dc73-4020-87b0-ea7d9b2db8f5" />

# Python Set intersection() Method
<img width="1234" height="452" alt="image" src="https://github.com/user-attachments/assets/58c04806-db4c-4e3a-bca9-921814d5d03a" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

z = x.intersection(y)

print(z)
```
<img width="1450" height="322" alt="image" src="https://github.com/user-attachments/assets/46d7527b-6e5f-4f5d-a4d4-9671da13d4f8" />
<img width="1636" height="332" alt="image" src="https://github.com/user-attachments/assets/cfe3442c-87bc-4706-9ff2-caca252e3cd5" />
<img width="1324" height="920" alt="image" src="https://github.com/user-attachments/assets/638d9de8-c3dc-40f0-b14d-d397e14113ad" />
<img width="1160" height="324" alt="image" src="https://github.com/user-attachments/assets/82314d3b-97f0-4b48-9b35-1d4c2f0cf141" />
<img width="850" height="330" alt="image" src="https://github.com/user-attachments/assets/b7f2009f-c46e-4a44-b49e-c6b6d99f708e" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

z = x & y

print(z)
```
<img width="1458" height="376" alt="image" src="https://github.com/user-attachments/assets/c2c4362e-fd22-46ce-a1e4-9ce063e91dec" />
<img width="816" height="168" alt="image" src="https://github.com/user-attachments/assets/a6802d05-b38e-4c95-a7cf-2cb7f25d73c7" />

```python
x = {"a", "b", "c"}
y = {"c", "d", "e"}
z = {"f", "g", "c"}

result = x.intersection(y, z)

print(result)
```
<img width="1576" height="324" alt="image" src="https://github.com/user-attachments/assets/435e0e78-6dbb-45ba-94d2-0f2a3ff7a5d7" />
<img width="664" height="186" alt="image" src="https://github.com/user-attachments/assets/cf5d0bf6-efc3-4f8b-94e9-8d3fb0f21056" />

```python
x = {"a", "b", "c"}
y = {"c", "d", "e"}
z = {"f", "g", "c"}

result = x & y & z

print(result)
```
<img width="1006" height="310" alt="image" src="https://github.com/user-attachments/assets/8e66b2d2-e32f-4bd8-bc22-593cc8bce8b3" />

# Python Set intersection_update() Method
<img width="1388" height="486" alt="image" src="https://github.com/user-attachments/assets/d99a917e-9b6d-4adc-aa38-864a89d407a4" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

x.intersection_update(y)

print(x)
```
<img width="1620" height="354" alt="image" src="https://github.com/user-attachments/assets/068bb797-afd6-42e2-928c-85d86bff97cd" />
<img width="1888" height="418" alt="image" src="https://github.com/user-attachments/assets/b1eed4ff-b1e4-465f-80be-42e36c291d11" />
<img width="1754" height="1302" alt="image" src="https://github.com/user-attachments/assets/778215ac-cec1-46f8-9ca5-d2762597092c" />
<img width="952" height="344" alt="image" src="https://github.com/user-attachments/assets/fcd49c9e-dc5f-427e-9abc-e34fe9bad10d" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

x &= y

print(x)
```
<img width="1568" height="318" alt="image" src="https://github.com/user-attachments/assets/1f4daf83-2fa3-4ce4-a3da-2e864be65ea9" />

<img width="908" height="188" alt="image" src="https://github.com/user-attachments/assets/d0540d7c-91ef-4abc-a22d-516f0e3ee5f4" />

```python
x = {"a", "b", "c"}
y = {"c", "d", "e"}
z = {"f", "g", "c"}

x.intersection_update(y, z)

print(x)
``` 
<img width="1414" height="360" alt="image" src="https://github.com/user-attachments/assets/ebd1bee6-1101-485b-9a99-765e4fb30d86" />

<img width="662" height="180" alt="image" src="https://github.com/user-attachments/assets/e243b580-b4aa-4ec0-b3f4-08e891cfe34f" />

```python
x = {"a", "b", "c"}
y = {"c", "d", "e"}
z = {"f", "g", "c"}

x &= y & z

print(result)
```
<img width="1392" height="430" alt="image" src="https://github.com/user-attachments/assets/1d81b2df-bf7a-414c-bb47-581cf744d8bf" />

# Python Set isdisjoint() Method
<img width="1094" height="458" alt="image" src="https://github.com/user-attachments/assets/85db2770-9d0e-4a51-babd-5808714c64e2" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "facebook"}

z = x.isdisjoint(y)

print(z)
```
<img width="1454" height="484" alt="image" src="https://github.com/user-attachments/assets/4573870f-8a46-4753-806c-6c08c4429a82" />
<img width="1632" height="894" alt="image" src="https://github.com/user-attachments/assets/49e55905-3221-4f17-82be-5335d677ffa9" />
<img width="882" height="256" alt="image" src="https://github.com/user-attachments/assets/a8216445-6f8f-4f93-8b2b-4177d48b2e6a" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

z = x.isdisjoint(y)

print(z)
```
<img width="1412" height="456" alt="image" src="https://github.com/user-attachments/assets/580586c4-b568-432a-a94c-c975d0c936f6" />

# Python Set issubset() Method
<img width="1126" height="480" alt="image" src="https://github.com/user-attachments/assets/837034b9-7e4d-4dd9-af63-bde9e3899cef" />

```python
x = {"a", "b", "c"}
y = {"f", "e", "d", "c", "b", "a"}

z = x.issubset(y)

print(z)

```
<img width="1366" height="448" alt="image" src="https://github.com/user-attachments/assets/76a41c96-8279-4043-b3f3-0f945381db4f" />
<img width="1596" height="948" alt="image" src="https://github.com/user-attachments/assets/2315d0f7-284c-4dc6-a6ff-adc48459ba99" />
<img width="754" height="340" alt="image" src="https://github.com/user-attachments/assets/31dfbff6-9dff-422e-8c91-ebe4d92955c1" />

```python
x = {"a", "b", "c"}
y = {"f", "e", "d", "c", "b", "a"}

z = x <= y

print(z)
```
<img width="1396" height="460" alt="image" src="https://github.com/user-attachments/assets/d3a042c2-89a5-4742-88d7-c4f05388c087" />

<img width="874" height="238" alt="image" src="https://github.com/user-attachments/assets/a1a6cbd6-e4f6-442a-a8a3-d580610743ed" />

```python
x = {"a", "b", "c"}
y = {"f", "e", "d", "c", "b"}

z = x.issubset(y)

print(z)
```
<img width="1688" height="494" alt="image" src="https://github.com/user-attachments/assets/ecb8fcb4-d3bc-463f-8de1-762f540270a1" />

# Python Set issuperset() Method
<img width="1112" height="474" alt="image" src="https://github.com/user-attachments/assets/c0300357-eec5-4b7a-838a-cf827da21052" />

```python
x = {"f", "e", "d", "c", "b", "a"}
y = {"a", "b", "c"}

z = x.issuperset(y)

print(z)

```
<img width="1368" height="426" alt="image" src="https://github.com/user-attachments/assets/3ac99a8a-d7b0-4f2c-b034-74f852af6d31" />

<img width="1798" height="968" alt="image" src="https://github.com/user-attachments/assets/309c76c5-51e1-4863-a2cf-7d0293891272" />
<img width="798" height="304" alt="image" src="https://github.com/user-attachments/assets/2549a20c-32c0-4631-ae5e-dbc03b11f6df" />

```python
x = {"f", "e", "d", "c", "b", "a"}
y = {"a", "b", "c"}

z = x >= y

print(z)
```
<img width="1396" height="454" alt="image" src="https://github.com/user-attachments/assets/1808cf65-bd15-4034-b8c5-460a0fcc2800" />
<img width="812" height="238" alt="image" src="https://github.com/user-attachments/assets/6bb3c0e2-f4e2-4b25-b8bf-9bc7e5d6448a" />

```python
x = {"f", "e", "d", "c", "b"}
y = {"a", "b", "c"}

z = x.issuperset(y)

print(z)
```
<img width="1506" height="428" alt="image" src="https://github.com/user-attachments/assets/6295ed86-cea3-4745-be99-a7ddc40b94f6" />

# Python Set pop() Method
<img width="892" height="456" alt="image" src="https://github.com/user-attachments/assets/4e45ef1a-90f4-4ab3-8f9d-c0a32de62b87" />

```python
fruits = {"apple", "banana", "cherry"}

fruits.pop()

print(fruits)
```
<img width="1650" height="522" alt="image" src="https://github.com/user-attachments/assets/691ee17b-a077-41b6-98c2-1ad778e853dc" />

<img width="1160" height="992" alt="image" src="https://github.com/user-attachments/assets/9c60cebc-7d49-4ce8-b009-01ad5facf225" />

```python
fruits = {"apple", "banana", "cherry"}

x = fruits.pop()

print(x)
```
<img width="1440" height="538" alt="image" src="https://github.com/user-attachments/assets/e75dcfde-e42c-4dbd-abcd-a6a5fcf3d8d5" />
<img width="882" height="254" alt="image" src="https://github.com/user-attachments/assets/63106131-0e01-4701-9484-65ba7addd5e1" />

# Python Set remove() Method
<img width="990" height="468" alt="image" src="https://github.com/user-attachments/assets/a8d9c105-da78-4e2b-af33-f027efa06c2a" />

```python
fruits = {"apple", "banana", "cherry"}

fruits.remove("banana")

print(fruits)
```
<img width="1598" height="424" alt="image" src="https://github.com/user-attachments/assets/c632761c-69bd-487a-9f63-d720e491aff8" />
<img width="1820" height="820" alt="image" src="https://github.com/user-attachments/assets/d0b280f3-16f9-490f-b84b-dbb3fda1fef4" />

# Python Set symmetric_difference() Method

<img width="1482" height="460" alt="image" src="https://github.com/user-attachments/assets/1e89d1b5-5d7b-4e35-98ef-ab2048d015cf" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

z = x.symmetric_difference(y)

print(z)
```
<img width="1960" height="572" alt="image" src="https://github.com/user-attachments/assets/7907da12-5707-429e-a1e5-ac4c1f418599" />
<img width="1696" height="1302" alt="image" src="https://github.com/user-attachments/assets/ef233bdf-067e-4232-a273-16435419cc79" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

z = x ^ y

print(z)
```
<img width="1970" height="506" alt="image" src="https://github.com/user-attachments/assets/f989b515-028e-4bd8-a3da-ac07cb57d76a" />

# Python Set symmetric_difference_update() Method

<img width="1668" height="492" alt="image" src="https://github.com/user-attachments/assets/a4c4667a-5a99-4495-a745-1edfafae0759" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

x.symmetric_difference_update(y)

print(x)
```
<img width="1940" height="592" alt="image" src="https://github.com/user-attachments/assets/47fc9387-2c69-49a0-ac06-0532363a1040" />
<img width="1820" height="1092" alt="image" src="https://github.com/user-attachments/assets/edd5107e-83bc-4e71-a648-f28354ac57df" />
<img width="968" height="196" alt="image" src="https://github.com/user-attachments/assets/e5c81ab4-0c3d-4d2f-994a-a84ed00e6563" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

x ^= y

print(x)
```
<img width="1920" height="340" alt="image" src="https://github.com/user-attachments/assets/bacba962-4963-4154-9059-86f5702897e5" />

# Python Set union() Method
<img width="1146" height="520" alt="image" src="https://github.com/user-attachments/assets/a935d920-01d5-4b37-9b21-afa66e1ed556" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

z = x.union(y)

print(z)
```
<img width="1992" height="476" alt="image" src="https://github.com/user-attachments/assets/bae6fa41-e1bb-4da1-a6d3-810c9e35166d" />
<img width="1514" height="812" alt="image" src="https://github.com/user-attachments/assets/ecde2a06-dd5d-4952-baf9-33be5f578177" />
<img width="1146" height="998" alt="image" src="https://github.com/user-attachments/assets/a64c5d6b-2890-48cc-abde-ca42d3a0ffe2" />
<img width="824" height="344" alt="image" src="https://github.com/user-attachments/assets/1728bb60-4224-4c71-a3d2-092977c41818" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

z = x | y

print(z)
```
<img width="2046" height="486" alt="image" src="https://github.com/user-attachments/assets/5d9aabb8-7e98-4ca2-ab3e-916c6f608775" />
<img width="686" height="200" alt="image" src="https://github.com/user-attachments/assets/53ec5343-6738-440e-8cca-4aa404e4f49c" />

```python
x = {"a", "b", "c"}
y = {"f", "d", "a"}
z = {"c", "d", "e"}

result = x.union(y, z)

print(result)
```
<img width="1994" height="358" alt="image" src="https://github.com/user-attachments/assets/785c06ec-eb5f-4aa7-a0ee-336f87cbc487" />
<img width="758" height="186" alt="image" src="https://github.com/user-attachments/assets/9d1cd789-ea4f-41a2-bc89-f331d04b0bf5" />

```python
x = {"a", "b", "c"}
y = {"c", "d", "e"}
z = {"f", "g", "c"}

result = x | y | z

print(result)
```
<img width="1748" height="480" alt="image" src="https://github.com/user-attachments/assets/69812f68-b31d-4faf-9057-c1af8f99a1ee" />

# Python Set update() Method

<img width="1094" height="446" alt="image" src="https://github.com/user-attachments/assets/43553d9b-3682-43c9-9b7a-0a552919beac" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

x.update(y)

print(x)
```
<img width="2086" height="454" alt="image" src="https://github.com/user-attachments/assets/01812662-ecf2-4187-ba23-4176252c5389" />
<img width="1552" height="322" alt="image" src="https://github.com/user-attachments/assets/c4b9f183-481a-48c3-b320-d56580738bfb" />
<img width="1604" height="1258" alt="image" src="https://github.com/user-attachments/assets/bf5482d3-4b05-4702-90cb-b65ef36f10df" />
<img width="698" height="364" alt="image" src="https://github.com/user-attachments/assets/344ff2d8-8033-4e2a-a829-b3033edf840b" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}

x |= y

print(x)
```
<img width="2124" height="458" alt="image" src="https://github.com/user-attachments/assets/503e6368-ec2a-4894-bc84-cb26c0008cf6" />
<img width="696" height="196" alt="image" src="https://github.com/user-attachments/assets/8c3c1f9d-d108-430e-aa23-92c3028e3800" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}
z = {"cherry", "micra", "bluebird"}

x.update(y, z)

print(x)

```
<img width="2330" height="588" alt="image" src="https://github.com/user-attachments/assets/fccb6e25-2a26-42c7-9a51-c28495ee55ed" />
<img width="702" height="214" alt="image" src="https://github.com/user-attachments/assets/86e4319b-5e97-4653-aadd-9a3059bf48be" />

```python
x = {"apple", "banana", "cherry"}
y = {"google", "microsoft", "apple"}
z = {"cherry", "micra", "bluebird"}

x |= y | z

print(x)
```
<img width="678" height="244" alt="image" src="https://github.com/user-attachments/assets/ca41e2b7-dfd7-4cad-b7ff-467e71175c35" />
