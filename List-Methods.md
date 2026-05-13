Source:https://www.w3schools.com/python/python_lists_methods.asp
<img width="1124" height="486" alt="image" src="https://github.com/user-attachments/assets/94cf1c33-ffa4-44b6-a410-b7727e36cd08" />
<img width="1518" height="886" alt="image" src="https://github.com/user-attachments/assets/b1f88ac2-da17-4c10-81a6-3d581eeab384" />

#Append method
<img width="1302" height="568" alt="image" src="https://github.com/user-attachments/assets/5d42f64f-5dda-4943-8699-e5faa7ef67f7" />

```python
fruits = ['apple', 'banana', 'cherry']
fruits.append("orange")
```
<img width="952" height="218" alt="image" src="https://github.com/user-attachments/assets/ef7fd1e6-959f-4cb1-bb07-5f40de82ead5" />
<img width="1858" height="1134" alt="image" src="https://github.com/user-attachments/assets/919d0d8e-a68d-4f7a-b556-5c660d3a35a1" />

```python
a = ["apple", "banana", "cherry"]
b = ["Ford", "BMW", "Volvo"]
a.append(b)
```
<img width="1052" height="252" alt="image" src="https://github.com/user-attachments/assets/f0f623c3-c7a7-4627-8a82-8aabe3738a79" />

# clear() method
<img width="1176" height="508" alt="image" src="https://github.com/user-attachments/assets/b5827368-84c6-46ca-82aa-768f54ce1d16" />

```python
fruits = ['apple', 'banana', 'cherry', 'orange']

fruits.clear()
print(fruits)
```
<img width="878" height="234" alt="image" src="https://github.com/user-attachments/assets/a9c3653f-1eea-4d8d-a61d-d3b614cf4f62" />
<img width="890" height="676" alt="image" src="https://github.com/user-attachments/assets/4028631e-46fe-4ed4-accb-032460415b04" />

# Copy method
<img width="1218" height="546" alt="image" src="https://github.com/user-attachments/assets/165aef22-49d2-4e63-9da8-22cfe43fbe7d" />

```python
fruits = ['apple', 'banana', 'cherry', 'orange']

x = fruits.copy()
print(x)
```

<img width="1746" height="322" alt="image" src="https://github.com/user-attachments/assets/85dbfaa1-905a-41b7-ac6c-c9fbe2260103" />

<img width="1146" height="688" alt="image" src="https://github.com/user-attachments/assets/d0477c34-ea2c-4cfd-afbc-c72c039d3776" />

# count() method
<img width="1430" height="506" alt="image" src="https://github.com/user-attachments/assets/68f3f961-835a-4806-a041-285c762bfc8f" />

```python
fruits = ['apple', 'banana', 'cherry']

x = fruits.count("cherry")
print(x)
```
<img width="942" height="290" alt="image" src="https://github.com/user-attachments/assets/627806e5-c41b-43ac-bdfe-0a8009137d95" />


<img width="1958" height="1140" alt="image" src="https://github.com/user-attachments/assets/d5e71029-25ae-425f-ad15-12968b999f57" />

```python
fruits = ['apple', 'banana', 'cherry']

x = fruits.count("cherry")
```
<img width="1560" height="480" alt="image" src="https://github.com/user-attachments/assets/b0760357-14a7-4054-8063-077368202f84" />
<img width="1822" height="1132" alt="image" src="https://github.com/user-attachments/assets/6740f04a-8b52-4242-a5be-382572e6bd96" />

```python
points = [1, 4, 2, 9, 7, 8, 9, 3, 1]

x = points.count(9)
print(x)
```
<img width="1488" height="366" alt="image" src="https://github.com/user-attachments/assets/333fa373-80fb-4bc7-8bed-afe20b885138" />

# Extend method
<img width="1148" height="600" alt="image" src="https://github.com/user-attachments/assets/1f9eb3ca-db24-4330-9aae-44a01c1cf153" />

```python
fruits = ['apple', 'banana', 'cherry']

cars = ['Ford', 'BMW', 'Volvo']

fruits.extend(cars)
```
<img width="2164" height="518" alt="image" src="https://github.com/user-attachments/assets/22cbc30c-25fe-4e8b-aeef-e9c4cda25f28" />
<img width="1714" height="1136" alt="image" src="https://github.com/user-attachments/assets/51f4f249-9018-4224-92dd-4a191e6fe157" />

```python
fruits = ['apple', 'banana', 'cherry']

points = (1, 4, 5, 9)

fruits.extend(points)
```
<img width="2056" height="456" alt="image" src="https://github.com/user-attachments/assets/f197c994-3a70-4ccf-b0b2-36a7af77cc37" />

# index() method
<img width="1204" height="528" alt="image" src="https://github.com/user-attachments/assets/8ffa7054-0ae1-4539-961f-b803a9317323" />

```python
fruits = ['apple', 'banana', 'cherry']

x = fruits.index("cherry")
```
<img width="1490" height="384" alt="image" src="https://github.com/user-attachments/assets/39b020d3-9602-453b-b641-48fc64b3c446" />

<img width="1960" height="922" alt="image" src="https://github.com/user-attachments/assets/eb752f4b-6747-4fc0-9d47-636697255426" />
<img width="728" height="340" alt="image" src="https://github.com/user-attachments/assets/4fc5b6f9-301f-498f-8dd0-df7f7540ded4" />

```python
fruits = [4, 55, 64, 32, 16, 32]

x = fruits.index(32)
```
<img width="1452" height="360" alt="image" src="https://github.com/user-attachments/assets/ef5dc6e1-73e0-4664-b084-05c3eb73aed3" />

<img width="946" height="226" alt="image" src="https://github.com/user-attachments/assets/0cd36961-95d9-47c1-93aa-81d82a19baa8" />

```python
fruits = ['apple', 'banana', 'cherry', 'kiwi', 'mango', 'orange', 'cherry']
x = fruits.index("cherry", 4)
print(x)
```
<img width="1348" height="406" alt="image" src="https://github.com/user-attachments/assets/c71ae467-2bec-40e8-89e4-1c1c2b6bb88e" />
<img width="1378" height="198" alt="image" src="https://github.com/user-attachments/assets/a44d2da3-4350-472a-b4b4-1b05191cc570" />

# insert() method
<img width="1112" height="526" alt="image" src="https://github.com/user-attachments/assets/0cbdf1b2-5a94-4568-a8dc-dc5a7c076144" />

```python
fruits = ['apple', 'banana', 'cherry']

fruits.insert(1, "orange")
```
<img width="1906" height="380" alt="image" src="https://github.com/user-attachments/assets/36f8b97f-5c0f-4ff3-ab27-0c4a4babb3be" />
<img width="2022" height="894" alt="image" src="https://github.com/user-attachments/assets/54194add-652a-4823-ae05-a8b6cece923e" />

# pop() method
<img width="1238" height="580" alt="image" src="https://github.com/user-attachments/assets/0050b476-19ac-4093-8890-13ce211fe34f" />
```python
fruits = ['apple', 'banana', 'cherry']

g=fruits.pop(1)
print(g)
print(fruits)
```
<img width="978" height="326" alt="image" src="https://github.com/user-attachments/assets/ec684b2f-a085-41c1-979c-fac8f9a1aed1" />
<img width="2022" height="814" alt="image" src="https://github.com/user-attachments/assets/4dd10b81-dc32-4738-8cbd-8d584bdb85d2" />
<img width="818" height="336" alt="image" src="https://github.com/user-attachments/assets/2e8e597d-3e29-4ea1-9309-cd225cbf363a" />

```python
fruits = ['apple', 'banana', 'cherry']

x = fruits.pop(1)
```
<img width="1542" height="432" alt="image" src="https://github.com/user-attachments/assets/0ba8934a-8601-4419-af5e-70c4caccd56e" />
<img width="764" height="168" alt="image" src="https://github.com/user-attachments/assets/ff5aea8e-3f32-419f-95ff-52e1511b6e7f" />

# remove() method
<img width="1450" height="504" alt="image" src="https://github.com/user-attachments/assets/c3e1e7d1-a724-4409-9734-15e7bef3d1ba" />

```python
fruits = ['apple', 'banana', 'cherry']

fruits.remove("banana")
```
<img width="1576" height="310" alt="image" src="https://github.com/user-attachments/assets/0ee8ef8c-9821-4d01-9fe8-77fdad126dfd" />

<img width="1938" height="824" alt="image" src="https://github.com/user-attachments/assets/090830df-804c-4303-bf19-2a0c187d563e" />

# reverse() method
<img width="1142" height="494" alt="image" src="https://github.com/user-attachments/assets/a2828320-a583-4dc3-b7dc-ac170739be24" />

```python
fruits = ['apple', 'banana', 'cherry']

fruits.reverse()
```
<img width="1850" height="498" alt="image" src="https://github.com/user-attachments/assets/ce05f383-2920-4f54-90a9-8f86b52663d9" />
<img width="1062" height="654" alt="image" src="https://github.com/user-attachments/assets/018411df-4adf-465e-b8a8-0ee8ee49dfb3" />

# sort() method
<img width="1156" height="512" alt="image" src="https://github.com/user-attachments/assets/37039831-3baf-4421-9ee0-46312e91837f" />

```python
cars = ['Ford', 'BMW', 'Volvo']

cars.sort()
```
<img width="1702" height="306" alt="image" src="https://github.com/user-attachments/assets/bd30a764-2f9e-4683-bab3-5aa6be1f12ec" />
<img width="2020" height="972" alt="image" src="https://github.com/user-attachments/assets/5d3357df-a966-4167-bb1f-82533039332f" />
<img width="692" height="314" alt="image" src="https://github.com/user-attachments/assets/1a23bb27-b4c4-47f1-a9df-dd430fba2f30" />

```python
cars = ['Ford', 'BMW', 'Volvo']

cars.sort(reverse=True)
```
<img width="1606" height="306" alt="image" src="https://github.com/user-attachments/assets/80ff999b-60a2-485b-b274-172f74cdbd46" />
<img width="822" height="196" alt="image" src="https://github.com/user-attachments/assets/ffb2d66a-e156-4f46-b343-d3157e24e4ca" />

```python
# A function that returns the length of the value:
def myFunc(e):
  return len(e)

cars = ['Ford', 'Mitsubishi', 'BMW', 'VW']

cars.sort(key=myFunc)
```
<img width="1964" height="384" alt="image" src="https://github.com/user-attachments/assets/12a05c8e-2e34-4b1d-a682-d9f6167128a6" />

Note: 'e' can be replaced with anything.

<img width="2014" height="558" alt="image" src="https://github.com/user-attachments/assets/5e41abc4-e04b-45a3-99fd-bdd157cd6ae6" />
<img width="1044" height="204" alt="image" src="https://github.com/user-attachments/assets/8b6dbe46-164c-428c-8c5e-ae2e58f7282d" />

```python
# A function that returns the length of the value:
def myFunc(e):
  return len(e)

cars = ['Ford', 'Mitsubishi', 'BMW', 'VW']

cars.sort(reverse=True, key=myFunc)
```
<img width="1220" height="396" alt="image" src="https://github.com/user-attachments/assets/d0fa921b-8cc4-41b4-b818-f5fc1fbd53b4" />


```python
def myFunc(e):
  return e['year']

cars = [
  {'car': 'Ford', 'year': 2005},
  {'car': 'Mitsubishi', 'year': 2000},
  {'car': 'BMW', 'year': 2019},
  {'car': 'VW', 'year': 2011}
]

cars.sort(key=myFunc)
```
<img width="2552" height="536" alt="image" src="https://github.com/user-attachments/assets/3427ce9e-4a29-46fa-90fe-06845a859c4d" />
<img width="1242" height="634" alt="image" src="https://github.com/user-attachments/assets/f7b66587-442f-41f9-9c04-3379431c237f" />
<img width="1784" height="1056" alt="image" src="https://github.com/user-attachments/assets/7858c14e-cc8c-4670-b74f-273762179fd6" />
<img width="1734" height="822" alt="image" src="https://github.com/user-attachments/assets/d0217aa0-ac17-4863-a9fe-2c3a670e7ac2" />
<img width="1356" height="630" alt="image" src="https://github.com/user-attachments/assets/fc1aac90-d564-4c3b-a260-2439148a12e2" />
<img width="1548" height="932" alt="image" src="https://github.com/user-attachments/assets/e4e1573b-f390-47f6-93ec-35b8869f703e" />
<img width="1596" height="352" alt="image" src="https://github.com/user-attachments/assets/a69b93aa-cbc3-47b5-9a87-09458c1cdb5c" />
