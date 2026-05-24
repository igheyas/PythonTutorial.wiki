Source: https://www.w3schools.com/python/python_iterators.asp
<img width="1924" height="872" alt="image" src="https://github.com/user-attachments/assets/72d1c4c4-dda2-43c4-a93b-3303051a7d66" />

# Iterator vs Iterable
<img width="1814" height="536" alt="image" src="https://github.com/user-attachments/assets/423f46dd-7d8e-4bcd-9255-d68b6e6d6ebb" />

```python
mytuple = ("apple", "banana", "cherry")
myit = iter(mytuple)

print(next(myit))
print(next(myit))
print(next(myit))
```
<img width="758" height="368" alt="image" src="https://github.com/user-attachments/assets/371a1bad-3266-4c45-b39f-0045fc5efb87" />
<img width="756" height="616" alt="image" src="https://github.com/user-attachments/assets/a8e7e508-a617-4dfb-b788-f90fcb0c8059" />

<img width="1374" height="330" alt="image" src="https://github.com/user-attachments/assets/40156598-ab6f-4bf6-9920-e684f510a6db" />

```python
mystr = "banana"
myit = iter(mystr)

print(next(myit))
print(next(myit))
print(next(myit))
print(next(myit))
print(next(myit))
print(next(myit))
```
<img width="504" height="566" alt="image" src="https://github.com/user-attachments/assets/f6c0de78-1436-4c8e-8461-5ced3e8da58a" />

# Looping Through an Iterator
<img width="1172" height="480" alt="image" src="https://github.com/user-attachments/assets/f28c200f-f84f-4e62-9718-da501cda7330" />

```python
mytuple = ("apple", "banana", "cherry")

for x in mytuple:
  print(x)
```
<img width="1432" height="344" alt="image" src="https://github.com/user-attachments/assets/e00fbb1b-4410-4aad-be4a-a0d3fa73f000" />
<img width="898" height="234" alt="image" src="https://github.com/user-attachments/assets/fe2fdd0a-815b-42d3-94c1-6302472ae2cc" />

```python
mystr = "banana"

for x in mystr:
  print(x)
```
<img width="1660" height="450" alt="image" src="https://github.com/user-attachments/assets/d290cd0e-749b-49f2-a27e-c9aa9f26703d" />

<img width="1822" height="196" alt="image" src="https://github.com/user-attachments/assets/7ff3af87-b0c3-4d1d-a870-d868e3b4313d" />

# Create an Iterator
<img width="1962" height="812" alt="image" src="https://github.com/user-attachments/assets/7f2c025d-3454-4129-becc-ecd436d03ffc" />

```python
class MyNumbers:
  def __iter__(self):
    self.a = 1
    return self

  def __next__(self):
    x = self.a
    self.a += 1
    return x

myclass = MyNumbers()
myiter = iter(myclass)

print(next(myiter))
print(next(myiter))
print(next(myiter))
print(next(myiter))
print(next(myiter))
```
<img width="1488" height="828" alt="image" src="https://github.com/user-attachments/assets/64c6ff52-6c7c-4d70-b1b2-7068b34e777a" />
<img width="1640" height="754" alt="image" src="https://github.com/user-attachments/assets/be9e7355-c0d7-45b0-bc81-30588b7fc7f4" />

<img width="1256" height="476" alt="image" src="https://github.com/user-attachments/assets/f08ae0a4-bc8f-40ff-8774-b3315673d5dc" />
<img width="1502" height="494" alt="image" src="https://github.com/user-attachments/assets/7eeb4ade-5c71-408c-80aa-3138408a32d2" />
<img width="1376" height="494" alt="image" src="https://github.com/user-attachments/assets/97b5d50b-d8e5-4f5d-a9b5-dd878996d3d4" />
<img width="1150" height="728" alt="image" src="https://github.com/user-attachments/assets/b8daca11-4821-4095-aeda-49c0cc580448" />
<img width="688" height="844" alt="image" src="https://github.com/user-attachments/assets/59157b39-fb3c-46c3-95ff-ae5a2053cd69" />
<img width="1610" height="962" alt="image" src="https://github.com/user-attachments/assets/8b7b5d68-9e57-49e5-bd28-0194c44caba7" />
<img width="1488" height="452" alt="image" src="https://github.com/user-attachments/assets/231ea5c3-e004-41c7-b5da-7eddfad4c5da" />
<img width="1604" height="674" alt="image" src="https://github.com/user-attachments/assets/06161678-e938-4e92-8365-acacae1b0cf2" />
<img width="1176" height="644" alt="image" src="https://github.com/user-attachments/assets/bd42ea9d-c709-4c02-8061-b9e5ecffa90b" />

# StopIteration
<img width="1948" height="682" alt="image" src="https://github.com/user-attachments/assets/999d48ed-8b02-4dfe-917c-a182ce6a8c91" />

```python
class MyNumbers:
  def __iter__(self):
    self.a = 1
    return self

  def __next__(self):
    if self.a <= 20:
      x = self.a
      self.a += 1
      return x
    else:
      raise StopIteration

myclass = MyNumbers()
myiter = iter(myclass)

for x in myiter:
  print(x)
```
<img width="1362" height="1358" alt="image" src="https://github.com/user-attachments/assets/f2d6d14c-7670-4bbc-9a65-6de8a3eae024" />


<img width="1796" height="900" alt="image" src="https://github.com/user-attachments/assets/08df8092-0d0f-420b-9625-43c92332bc63" />

```python
# Iterator — built manually using a CLASS
class MyNumbers:
    def __iter__(self):
        self.a = 1
        return self
    def __next__(self):
        x = self.a
        self.a += 1
        return x

myiter = iter(MyNumbers())
next(myiter)  → 1
next(myiter)  → 2

```

<img width="1366" height="242" alt="image" src="https://github.com/user-attachments/assets/42b8faa4-64d7-4ea9-a3d1-6545562ab3bd" />

```python
# Same thing as above — but using generator!
def my_numbers():
    a = 1
    while True:
        yield a
        a += 1

gen = my_numbers()
next(gen)  → 1
next(gen)  → 2
```
<img width="1498" height="766" alt="image" src="https://github.com/user-attachments/assets/e5e48dc0-bd9e-4829-90fd-5309ff422e8f" />
<img width="996" height="858" alt="image" src="https://github.com/user-attachments/assets/cdd7520e-554e-4f36-8ca7-aec6e29298f8" />
<img width="608" height="94" alt="image" src="https://github.com/user-attachments/assets/41c4c115-35f1-4803-84b8-7592d0854e68" />

```python
# Iterator — verbose, manual state
class Counter:
    def __iter__(self):
        self.n = 0
        return self
    def __next__(self):
        self.n += 1
        return self.n

# Generator — concise, automatic state
def counter():
    n = 0
    while True:
        n += 1
        yield n
```
<img width="1172" height="282" alt="image" src="https://github.com/user-attachments/assets/ea2b9128-1985-45d6-b54a-7ce4b395b061" />

```python
# Way 1 — class based iterator
class MyIter:
    def __iter__(self): ...
    def __next__(self): ...

# Way 2 — generator function
def my_gen():
    yield 1
    yield 2

# Way 3 — generator expression
gen = (x**2 for x in range(5))
```
<img width="1406" height="624" alt="image" src="https://github.com/user-attachments/assets/c74a715d-fb15-474d-947c-b4d217bc1fe1" />
