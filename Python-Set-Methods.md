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
