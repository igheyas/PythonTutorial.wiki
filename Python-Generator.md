


~~~~~~~~~~~~~~~~~~~~~LEARNING~~~~~~~~~~~~~~~~~~~~~~~~~~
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


```