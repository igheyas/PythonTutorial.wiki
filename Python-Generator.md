
<img width="1842" height="558" alt="image" src="https://github.com/user-attachments/assets/a015fa8e-5a54-45ab-a485-078ca362d2e6" />

```python
def my_generator():
  yield 1
  yield 2
  yield 3

for value in my_generator():
  print(value)
```
<img width="810" height="406" alt="image" src="https://github.com/user-attachments/assets/58a0b5c3-3d81-4a8c-8f03-cc1a559bd096" />
<img width="1226" height="284" alt="image" src="https://github.com/user-attachments/assets/97b236dc-f3d9-444a-9ed3-5002aa509845" />

# The Yield Keyword
<img width="1994" height="518" alt="image" src="https://github.com/user-attachments/assets/835d11fc-df7d-4e36-a8f6-f8aacc58c551" />

```python
def count_up_to(n):
  count = 1
  while count <= n:
    yield count
    count += 1

for num in count_up_to(5):
  print(num)
```

<img width="620" height="516" alt="image" src="https://github.com/user-attachments/assets/d8a39ad8-a2b5-4e5e-92db-f3303544989d" />
<img width="1514" height="168" alt="image" src="https://github.com/user-attachments/assets/a55a3443-0987-4cb0-835b-527e99e8a025" />

# Generators Saves Memory
<img width="1684" height="534" alt="image" src="https://github.com/user-attachments/assets/e479f351-0783-48e8-bddc-91a43c55e05d" />

```python
def large_sequence(n):
  for i in range(n):
    yield i

# This doesn't create a million numbers in memory
gen = large_sequence(1000000)
print(next(gen))
print(next(gen))
print(next(gen))
```
<img width="1550" height="620" alt="image" src="https://github.com/user-attachments/assets/c0cff0c9-c61d-4401-ba7d-ede500b36dd4" />

#Using next() with Generators
<img width="1116" height="362" alt="image" src="https://github.com/user-attachments/assets/210beeba-4c48-4856-84bd-be85c83551e4" />

```python
def simple_gen():
  yield "Emil"
  yield "Tobias"
  yield "Linus"

gen = simple_gen()
print(next(gen))
print(next(gen))
print(next(gen))
```
<img width="1564" height="416" alt="image" src="https://github.com/user-attachments/assets/54c935c9-a28a-458c-9ac1-0ce311efe9d1" />
<img width="1726" height="282" alt="image" src="https://github.com/user-attachments/assets/4cb164cd-e3e4-41dd-b3bd-d8a86e2ae18a" />

```python
def simple_gen():
  yield 1
  yield 2

gen = simple_gen()
print(next(gen))
print(next(gen))
print(next(gen)) # This will raise StopIteration
```
<img width="1868" height="442" alt="image" src="https://github.com/user-attachments/assets/6a1eff23-2ea0-47a0-865d-cce2d103bf3f" />

# Generator Expressions

# LEARNING
# Teacher: G
<img width="1784" height="714" alt="image" src="https://github.com/user-attachments/assets/7758ce2d-846b-4761-8ef0-3e325883bfdc" />
<img width="1648" height="550" alt="image" src="https://github.com/user-attachments/assets/a6bce851-9eb6-4714-ba6a-bb0c61ce1330" />
<img width="846" height="206" alt="image" src="https://github.com/user-attachments/assets/fec3c967-823f-42a1-b3a7-af4602d09bc1" />

```python
def donut_chef():
    print("Cooking donut #1...")
    yield "🍩 Glazed Donut"
    
    print("Cooking donut #2...")
    yield "🍩 Chocolate Donut"
    
    print("Cooking donut #3...")
    yield "🍩 Jelly Donut"
```
# 1. Create the generator object
chef = donut_chef() 
print("Chef is ready, but hasn't started cooking yet.")

```
<img width="1462" height="382" alt="image" src="https://github.com/user-attachments/assets/95c0ce07-9e5e-4158-b58f-0c129f89b156" />

```python
# 2. Ask for the first donut
print(next(chef))

# 3. Ask for the second donut
print(next(chef))
```
<img width="1540" height="778" alt="image" src="https://github.com/user-attachments/assets/9093491d-a438-4951-9d7b-cd477d343728" />
<img width="1780" height="284" alt="image" src="https://github.com/user-attachments/assets/d049313e-2c65-44e4-b078-d04e7508f2db" />

```python
for donut in donut_chef():
    print(f"I am eating the {donut}")
```
<img width="1384" height="252" alt="image" src="https://github.com/user-attachments/assets/2c744c00-4cf2-4444-a6d9-1ebeaf036191" />

```python
def get_numbers():
    numbers = []
    for i in range(1000000):
        numbers.append(i)
    return numbers  # Crashes or slows down because 1 million numbers eat up RAM
```
<img width="1496" height="296" alt="image" src="https://github.com/user-attachments/assets/7906938f-8e23-46a3-bcf0-470a792e628f" />

```python
def get_numbers_gen():
    for i in range(1000000):
        yield i  # Uses almost ZERO memory!
```
<img width="1594" height="386" alt="image" src="https://github.com/user-attachments/assets/e5076001-9c9d-406f-9814-d3e343104419" />

# Teacher: CL

<img width="1484" height="696" alt="image" src="https://github.com/user-attachments/assets/d286cf8f-abbf-4fca-94dc-8d181e1aded4" />

```python
# Normal function — creates ENTIRE list in memory at once!
def get_numbers(n):
    result = []
    for i in range(n):
        result.append(i * 2)
    return result

numbers = get_numbers(1000000)  # stores 1 MILLION values in RAM! 😱
```
<img width="764" height="132" alt="image" src="https://github.com/user-attachments/assets/748f925a-9b52-4515-a86a-3b53948972d0" />

```python
def get_numbers(n):
    for i in range(n):
        yield i * 2         # ← yield instead of return!

numbers = get_numbers(1000000)  # stores NOTHING yet — very efficient! ✅
```
<img width="1334" height="602" alt="image" src="https://github.com/user-attachments/assets/2b518fc0-77a5-4548-8169-bbf7871be5a4" />

```python
def my_generator():
    yield 1
    yield 2
    yield 3

gen = my_generator()

print(next(gen))  → 1   # gets first value
print(next(gen))  → 2   # gets second value
print(next(gen))  → 3   # gets third value
print(next(gen))  → StopIteration error! — no more values
```
<img width="650" height="118" alt="image" src="https://github.com/user-attachments/assets/324fe7a9-d5bb-4cff-a7e2-c25cc608db59" />

```python
def my_generator():
    print("Start")
    yield 1              # pauses here, returns 1
    print("After 1")
    yield 2              # pauses here, returns 2
    print("After 2")
    yield 3              # pauses here, returns 3
    print("Done")

gen = my_generator()

next(gen)  → prints "Start", returns 1
next(gen)  → prints "After 1", returns 2
next(gen)  → prints "After 2", returns 3
next(gen)  → prints "Done", raises StopIteration
```
<img width="1462" height="992" alt="image" src="https://github.com/user-attachments/assets/e36d5d09-0f62-4d19-892b-54b79e9de049" />
<img width="1186" height="254" alt="image" src="https://github.com/user-attachments/assets/0d4b9b6f-b427-46af-aad7-21390f14a290" />

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

for num in countdown(5):
    print(num)
→ 5
  4
  3
  2
  1

```
<img width="692" height="512" alt="image" src="https://github.com/user-attachments/assets/aac6c82c-cf8c-4a73-bb5c-2751b6d1f328" />
<img width="1152" height="214" alt="image" src="https://github.com/user-attachments/assets/e39303d6-7e2f-4c70-87e2-63e1617effd9" />

```python
# List comprehension — stores ALL values immediately
squares_list = [x**2 for x in range(10)]    # uses memory

# Generator expression — produces values one at a time
squares_gen  = (x**2 for x in range(10))    # uses minimal memory
#               ↑ parentheses instead of square brackets!
```
<img width="790" height="134" alt="image" src="https://github.com/user-attachments/assets/c36ec49f-73c9-45d5-8712-ba04403f0d96" />

```python
# Bad — loads entire file into memory
def read_file(filename):
    with open(filename) as f:
        return f.readlines()    # ALL lines in memory!

# Good — reads one line at a time
def read_file(filename):
    with open(filename) as f:
        for line in f:
            yield line          # one line at a time ✅
```
<img width="480" height="114" alt="image" src="https://github.com/user-attachments/assets/a2b0f415-925d-4f34-91d1-2e585be6335a" />

```python
def gen():
    yield 1
    yield 2
    yield 3

list(gen())   → [1, 2, 3]   # converts to list
tuple(gen())  → (1, 2, 3)   # converts to tuple
sum(gen())    → 6            # works directly!
```
<img width="1332" height="784" alt="image" src="https://github.com/user-attachments/assets/6d956c75-7696-414b-b4e7-61f02dc338a8" />

<img width="486" height="102" alt="image" src="https://github.com/user-attachments/assets/b831d6ad-8f10-406b-9690-2e1601c795d0" />
<img width="1232" height="478" alt="image" src="https://github.com/user-attachments/assets/3a54ca09-12b4-464e-a1d7-2fd82ba26cc1" />
