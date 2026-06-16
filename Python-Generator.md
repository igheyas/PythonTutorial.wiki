[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-Function)

Source: https://www.w3schools.com/python/python_generators.asp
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

<img width="1830" height="438" alt="image" src="https://github.com/user-attachments/assets/2ae70b19-76d9-4afd-bf2b-c64830d0ff65" />

```python
# List comprehension - creates a list
list_comp = [x * x for x in range(5)]
print(list_comp)

# Generator expression - creates a generator
gen_exp = (x * x for x in range(5))
print(gen_exp)
print(list(gen_exp))
```
<img width="2160" height="542" alt="image" src="https://github.com/user-attachments/assets/99a73624-45a5-4f67-8cda-dd0030f6aa49" />
<img width="750" height="204" alt="image" src="https://github.com/user-attachments/assets/4c9e0cbc-9881-44a0-b85b-053dd57e3a35" />

```python
# Calculate sum of squares without creating a list
total = sum(x * x for x in range(10))
print(total)
```
<img width="1762" height="302" alt="image" src="https://github.com/user-attachments/assets/a516617c-f652-4116-a3e0-c06c7376f3ea" />

# Fibonacci Sequence Generator
<img width="1300" height="502" alt="image" src="https://github.com/user-attachments/assets/c90b3508-01a6-4dff-a532-10e60c69653d" />

```python
def fibonacci():
  a, b = 0, 1
  while True:
    yield a
    a, b = b, a + b

# Get first 100 Fibonacci numbers
gen = fibonacci()
for _ in range(100):
  print(next(gen))
```
<img width="1218" height="1028" alt="image" src="https://github.com/user-attachments/assets/5ee63f1c-096a-43aa-b2db-62593778f0c3" />
<img width="1364" height="794" alt="image" src="https://github.com/user-attachments/assets/4df85d32-16ab-48b0-aafa-0dd06951ed58" />
<img width="1666" height="502" alt="image" src="https://github.com/user-attachments/assets/968502ca-0ed7-4564-a656-7bd60e82ee7e" />
<img width="1246" height="448" alt="image" src="https://github.com/user-attachments/assets/3e82233e-07a4-4dce-889f-56dbe04ba3be" />
<img width="1434" height="616" alt="image" src="https://github.com/user-attachments/assets/0c63130d-315e-4c02-b606-c9e8dc66d5fb" />
<img width="1576" height="726" alt="image" src="https://github.com/user-attachments/assets/a880bc62-bdc7-476b-b392-0797f480a939" />
<img width="1606" height="726" alt="image" src="https://github.com/user-attachments/assets/259a837f-fc2f-41a5-903f-3bc6490b9861" />
<img width="1644" height="866" alt="image" src="https://github.com/user-attachments/assets/12223fe2-49c4-4355-919b-a2d4b163ffa0" />
<img width="1530" height="700" alt="image" src="https://github.com/user-attachments/assets/cda7ddfe-b7b1-4324-bd96-afd812b621da" />
<img width="1064" height="434" alt="image" src="https://github.com/user-attachments/assets/b4b40ddb-f86a-4065-9a5d-3e3b65d179fe" />
<img width="1586" height="704" alt="image" src="https://github.com/user-attachments/assets/5ecc26ea-ec09-46a6-a378-85f2d3a1eb0a" />
<img width="1466" height="712" alt="image" src="https://github.com/user-attachments/assets/7eab2ac8-3724-4839-a083-dcb5aef5448f" />
<img width="1658" height="326" alt="image" src="https://github.com/user-attachments/assets/94d990c4-7087-4c5c-9110-0abe4904cdcc" />
<img width="1610" height="856" alt="image" src="https://github.com/user-attachments/assets/48cb0808-e291-4990-9b19-df96bd7bbdb7" />
<img width="1292" height="646" alt="image" src="https://github.com/user-attachments/assets/3c7509cf-fb72-4add-8599-ae77a1a77099" />
<img width="1624" height="750" alt="image" src="https://github.com/user-attachments/assets/04ccb201-7eea-4ed6-b585-4ddbfcad90f2" />
<img width="1626" height="464" alt="image" src="https://github.com/user-attachments/assets/6a330599-3ac2-465e-9dbe-124f8b9b40ed" />
<img width="1506" height="736" alt="image" src="https://github.com/user-attachments/assets/dcd83aae-d4a9-48a8-b8cb-1e7a7db6d756" />
<img width="1390" height="478" alt="image" src="https://github.com/user-attachments/assets/0cdf068a-8a85-403b-8bae-49248ce82f54" />
<img width="1552" height="462" alt="image" src="https://github.com/user-attachments/assets/f5a846f3-0917-4157-92c7-653f9c6d68c3" />
<img width="1598" height="692" alt="image" src="https://github.com/user-attachments/assets/a1a11787-a983-4b67-ba2f-a5111044f9d7" />
<img width="1624" height="686" alt="image" src="https://github.com/user-attachments/assets/d1b2b1a0-84e6-4902-a83c-43c7650bb665" />
<img width="1812" height="748" alt="image" src="https://github.com/user-attachments/assets/76fd2fce-4fc2-4ed3-a713-ccc79ccec8a5" />
<img width="1634" height="240" alt="image" src="https://github.com/user-attachments/assets/e4613509-1a22-4772-9d88-f34bb3c8bc74" />

# Generator Method: send() method
<img width="1190" height="608" alt="image" src="https://github.com/user-attachments/assets/6c4134c8-7833-49d8-9716-631b8ec9112b" />

```python
def echo_generator():
  while True:
    received = yield
    print("Received:", received)

gen = echo_generator()
next(gen) # Prime the generator
gen.send("Hello")
gen.send("World")
```
<img width="1096" height="856" alt="image" src="https://github.com/user-attachments/assets/cc078809-42a5-422a-b2f1-7f89800566f2" />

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

# Generator send method Learning
## Teacher G:
<img width="1838" height="1086" alt="image" src="https://github.com/user-attachments/assets/a0739641-711e-40dd-93f8-89717c00902e" />

<img width="1584" height="602" alt="image" src="https://github.com/user-attachments/assets/c3a0a195-2f18-4b35-b68f-da3ed00b9c47" />
<img width="1860" height="962" alt="image" src="https://github.com/user-attachments/assets/93573d3f-22b0-4cdc-9ec9-62627f9fff70" />

```python
gen = echo_generator()
next(gen)  # Prime the generator
```
<img width="1850" height="590" alt="image" src="https://github.com/user-attachments/assets/b05ea257-dab8-403d-af03-80df9f92b2dc" />

```python
gen.send("Hello")
```
<img width="1494" height="462" alt="image" src="https://github.com/user-attachments/assets/5f69c79b-cb3e-44db-806f-ba9307c61a99" />

```python
print("Received:", "Hello")  # Prints: Received: Hello
```
<img width="1584" height="498" alt="image" src="https://github.com/user-attachments/assets/55bb1566-90b8-42f1-a435-860807365fc2" />

```python
gen.send("World")
```
<img width="1316" height="510" alt="image" src="https://github.com/user-attachments/assets/acb8dfc7-9a04-4904-8f15-e787c5d53287" />
<img width="1672" height="356" alt="image" src="https://github.com/user-attachments/assets/8a52033f-5a6a-4c0a-b6fd-b414bea89d7b" />

```python
def bank_account():
    balance = 0
    while True:
        # Pushes out the current balance, pauses, and waits for a transaction amount
        transaction = yield balance 
        
        if transaction is not None:
            balance += transaction

atm = bank_account()
print(next(atm))     # Output: 0  (Primed, shows initial balance)

print(atm.send(50))  # Sent 50. Balance is now 50. Output: 50
print(atm.send(20))  # Sent 20. Balance is now 70. Output: 70
print(atm.send(-10)) # Sent -10. Balance is now 60. Output: 60
```

<img width="1510" height="188" alt="image" src="https://github.com/user-attachments/assets/b41a62dd-ce2c-41b4-81fa-a847cd5a73c3" />

# Teacher: CL
<img width="1838" height="1110" alt="image" src="https://github.com/user-attachments/assets/f7cce98c-24f1-45bc-9d7f-4983f6b24a8d" />
<img width="1208" height="664" alt="image" src="https://github.com/user-attachments/assets/6e1ac93e-04d4-4efa-9789-2420a331970c" />
<img width="1418" height="832" alt="image" src="https://github.com/user-attachments/assets/55400d1a-4936-4dbb-bcd3-1754abd658d7" />
<img width="1346" height="906" alt="image" src="https://github.com/user-attachments/assets/0adf74dc-83ec-4f2a-ba47-0e61ed7094b8" />
<img width="1532" height="838" alt="image" src="https://github.com/user-attachments/assets/387a9615-c3b9-42b2-a493-b509e8f27a5e" />

<img width="1268" height="688" alt="image" src="https://github.com/user-attachments/assets/ba7a2e92-0f0c-4dbb-bb2d-b85d4a306e1b" />

```python
def accumulator():
    total = 0
    while True:
        value = yield total    # yields current total, receives new value
        total += value

gen = accumulator()
next(gen)              # prime

gen.send(10)   → 10   # total = 0 + 10
gen.send(20)   → 30   # total = 10 + 20
gen.send(5)    → 35   # total = 30 + 5
```
<img width="1346" height="658" alt="image" src="https://github.com/user-attachments/assets/3cfecd76-749e-4179-b678-a10331451b91" />

# Teacher CP
<img width="1828" height="1134" alt="image" src="https://github.com/user-attachments/assets/1b76f326-6438-4bfa-b1a4-b7986d98693d" />

<img width="1760" height="502" alt="image" src="https://github.com/user-attachments/assets/d6e2aaf7-9542-4afc-8185-7c580583fc3a" />
<img width="1274" height="876" alt="image" src="https://github.com/user-attachments/assets/1f3c01da-b728-4c7e-ae66-d7e6ee1b073e" />
<img width="1290" height="956" alt="image" src="https://github.com/user-attachments/assets/e5d1e9d6-a710-4fd6-8b71-314079745cb0" />
<img width="1560" height="810" alt="image" src="https://github.com/user-attachments/assets/dafb0fda-4bda-49d9-9fd5-e51893ede051" />
<img width="1620" height="1164" alt="image" src="https://github.com/user-attachments/assets/5c7025e8-d64a-4371-a87b-385a15ce36bb" />
<img width="1620" height="778" alt="image" src="https://github.com/user-attachments/assets/b2b118e2-4e1b-4fad-9529-c154e27bf603" />
<img width="1648" height="506" alt="image" src="https://github.com/user-attachments/assets/dc84024c-1ea7-4e9d-9c69-0cfbeff6668d" />
<img width="1618" height="992" alt="image" src="https://github.com/user-attachments/assets/898c82a6-34f2-437f-ad3e-305905caac87" />
<img width="1232" height="746" alt="image" src="https://github.com/user-attachments/assets/87a36ba3-b888-495b-816c-904dba445562" />

# Teacher CH
<img width="1988" height="1104" alt="image" src="https://github.com/user-attachments/assets/af99649e-7341-44a0-a91c-21a742ae17a1" />
<img width="1086" height="1162" alt="image" src="https://github.com/user-attachments/assets/2601cfbb-0923-409d-be50-3037841acd12" />
<img width="1014" height="812" alt="image" src="https://github.com/user-attachments/assets/42092e5b-77d0-4da6-a48a-4eb6d6b4dd5c" />
<img width="1176" height="800" alt="image" src="https://github.com/user-attachments/assets/af7b29d3-60be-48b8-b279-37c0925bc1db" />
<img width="782" height="638" alt="image" src="https://github.com/user-attachments/assets/9c580643-6699-47d8-8999-9abf6d9e3cd0" />
<img width="838" height="780" alt="image" src="https://github.com/user-attachments/assets/427458c7-b8f6-4a0b-960f-756528f36793" />
<img width="794" height="1040" alt="image" src="https://github.com/user-attachments/assets/987c6e06-1c06-4432-8ed9-aff2d71d881b" />
<img width="1060" height="888" alt="image" src="https://github.com/user-attachments/assets/56c17dc3-f1b9-4fca-9131-069a987116e3" />
<img width="960" height="1072" alt="image" src="https://github.com/user-attachments/assets/d2c6dc11-b71f-493b-9f15-0b487b562765" />
<img width="1206" height="922" alt="image" src="https://github.com/user-attachments/assets/279fc623-50cc-43df-9263-f28e2e6ed151" />
<img width="778" height="716" alt="image" src="https://github.com/user-attachments/assets/aeec4100-9c64-4274-8bbd-83f684abc3a7" />
<img width="838" height="910" alt="image" src="https://github.com/user-attachments/assets/6dfb3848-9ac1-4097-aef5-cccd7b3062c2" />
<img width="968" height="742" alt="image" src="https://github.com/user-attachments/assets/9e482dfc-e6ca-40bc-b9c8-e3caefe0ca42" />
<img width="1290" height="1024" alt="image" src="https://github.com/user-attachments/assets/e50d3650-3562-44a8-b155-0bc8a053e6ed" />
<img width="1162" height="586" alt="image" src="https://github.com/user-attachments/assets/3ac4fb04-7721-4aa4-a6a0-29c885df68b5" />
<img width="1042" height="852" alt="image" src="https://github.com/user-attachments/assets/cc7005fd-1940-40fb-b4c4-68627e7f67d7" />
<img width="868" height="822" alt="image" src="https://github.com/user-attachments/assets/a9e46809-4658-4150-8bd2-ad055eefe574" />
<img width="1336" height="1052" alt="image" src="https://github.com/user-attachments/assets/39589810-bcd9-4700-a77c-b5b075c9d11f" />
<img width="1368" height="1170" alt="image" src="https://github.com/user-attachments/assets/8ad24141-bef3-46b6-9d38-7c2fa064920e" />
<img width="1390" height="834" alt="image" src="https://github.com/user-attachments/assets/08495379-8f17-455f-804a-2653c2eb4871" />
<img width="744" height="796" alt="image" src="https://github.com/user-attachments/assets/87d0a5c2-f32c-466d-9b75-765107b5267e" />
<img width="934" height="658" alt="image" src="https://github.com/user-attachments/assets/e5cb395d-2c68-48e5-99b4-e65eb9900380" />
<img width="1286" height="1132" alt="image" src="https://github.com/user-attachments/assets/510bbc9f-c550-4d5f-9edc-f1813453cf4c" />
<img width="1160" height="1036" alt="image" src="https://github.com/user-attachments/assets/8039d1ea-0275-4020-8397-3452c2312d3c" />
<img width="1040" height="960" alt="image" src="https://github.com/user-attachments/assets/9cc0dccf-5817-4128-8356-a5226a7e0a20" />
<img width="950" height="656" alt="image" src="https://github.com/user-attachments/assets/fedc5636-5a55-4beb-8531-8dc18becd000" />

# Close Method
<img width="870" height="388" alt="image" src="https://github.com/user-attachments/assets/e51834a8-adaa-47c3-b0b4-0c105a3ad920" />

```python
def my_gen():
  try:
    yield 1
    yield 2
    yield 3
  finally:
    print("Generator closed")

gen = my_gen()
print(next(gen))
gen.close()
```
<img width="808" height="646" alt="image" src="https://github.com/user-attachments/assets/2fc17d11-a7a8-4397-a45a-15a4b1d113bb" />

# Learning--Close method
## Teacher: G
<img width="1524" height="804" alt="image" src="https://github.com/user-attachments/assets/f86acbed-f674-4ccb-b652-efb478244b27" />
<img width="1514" height="550" alt="image" src="https://github.com/user-attachments/assets/98794fbc-9a3e-4794-bd42-51210b79a7d2" />
<img width="1474" height="940" alt="image" src="https://github.com/user-attachments/assets/df7ee70f-ee0b-4ed3-924f-e72be9105c81" />
<img width="1510" height="564" alt="image" src="https://github.com/user-attachments/assets/f7e105f4-c6c0-429d-852e-f0cce63e4ff6" />
<img width="1600" height="712" alt="image" src="https://github.com/user-attachments/assets/cfc97f21-627e-4667-873d-3235aa7d36f3" />
<img width="1546" height="688" alt="image" src="https://github.com/user-attachments/assets/ab657150-266f-4a16-b025-a430b374e2e3" />
<img width="1674" height="768" alt="image" src="https://github.com/user-attachments/assets/0648fe5a-d903-4b42-9633-62a7f768ab91" />

## Teacher CH
<img width="1024" height="538" alt="image" src="https://github.com/user-attachments/assets/a9c11f33-a424-442f-a14e-d128ba0418d5" />
<img width="1834" height="496" alt="image" src="https://github.com/user-attachments/assets/f891a4e5-cf93-4bbc-ba27-8152b5c0dc39" />
<img width="1502" height="868" alt="image" src="https://github.com/user-attachments/assets/76ce55f3-da7d-4d56-bfb6-37afa7a69aa3" />
<img width="1354" height="878" alt="image" src="https://github.com/user-attachments/assets/eab285f8-252c-4b53-ae2e-9117c4ee1437" />
<img width="808" height="626" alt="image" src="https://github.com/user-attachments/assets/0a3fbe1e-5a8f-49d1-bb2f-aebb6b5656c7" />
<img width="904" height="790" alt="image" src="https://github.com/user-attachments/assets/249e604b-f973-4cb4-ace3-b59fdd91ae34" />
<img width="874" height="720" alt="image" src="https://github.com/user-attachments/assets/c37713b1-8e0b-46ba-bd61-12c13f5182fe" />
<img width="1074" height="822" alt="image" src="https://github.com/user-attachments/assets/9ede698f-5ed0-49f0-bcd8-7015e3b956d3" />
<img width="912" height="642" alt="image" src="https://github.com/user-attachments/assets/8920452a-e808-4650-8969-6f9131bec249" />
<img width="1374" height="1068" alt="image" src="https://github.com/user-attachments/assets/f6e8ec35-985b-4f1b-94f6-975d08228115" />
<img width="1048" height="776" alt="image" src="https://github.com/user-attachments/assets/c569fcc9-e2dd-47b6-ba2d-c4b9109482ff" />
<img width="702" height="682" alt="image" src="https://github.com/user-attachments/assets/b3aff671-2d95-4cb0-8ead-5f5b256beb43" />
<img width="898" height="972" alt="image" src="https://github.com/user-attachments/assets/309db879-9a1f-41e1-b7c3-6bdca0de0187" />
<img width="900" height="886" alt="image" src="https://github.com/user-attachments/assets/395b49a3-6a9d-4da4-80d0-199be50f0a07" />
<img width="1020" height="718" alt="image" src="https://github.com/user-attachments/assets/50efe26c-0647-463a-8070-3fc36e55c7da" />
<img width="630" height="316" alt="image" src="https://github.com/user-attachments/assets/c46cefc5-2e87-4fe2-8b0d-30ef65f96662" />
<img width="1028" height="764" alt="image" src="https://github.com/user-attachments/assets/29009997-aa51-4f15-ad39-7f933d1215d7" />
<img width="970" height="1078" alt="image" src="https://github.com/user-attachments/assets/d22e2f07-de73-4a6a-89e6-230d4918a54c" />
<img width="798" height="882" alt="image" src="https://github.com/user-attachments/assets/d89f959b-6c47-4fc0-b7e6-3301da40d3de" />
<img width="970" height="864" alt="image" src="https://github.com/user-attachments/assets/74f0a04a-e1db-460d-9086-754cf47a2f8b" />
<img width="1094" height="1218" alt="image" src="https://github.com/user-attachments/assets/b41dcc8a-3615-4d08-9d0d-47a0a67a8f5e" />
<img width="1782" height="998" alt="image" src="https://github.com/user-attachments/assets/e0ae18db-9e46-4828-b5a4-89c722664e92" />
<img width="1446" height="1168" alt="image" src="https://github.com/user-attachments/assets/b8628fb6-16d7-43ea-b428-96210295908d" />
<img width="1234" height="998" alt="image" src="https://github.com/user-attachments/assets/c1287e68-c1a5-46f4-92a3-4e7c159f364c" />
<img width="1028" height="786" alt="image" src="https://github.com/user-attachments/assets/b4a69359-f37a-4cb8-9822-73110bdd58aa" />
<img width="1400" height="692" alt="image" src="https://github.com/user-attachments/assets/bbf9cfb3-5ffe-4122-acec-928649d61f13" />
<img width="1296" height="930" alt="image" src="https://github.com/user-attachments/assets/63ee0e14-7dad-4b84-a43f-48d5bc944fcb" />
<img width="998" height="862" alt="image" src="https://github.com/user-attachments/assets/a01fca10-f0ad-423c-8227-11f1d5eea5bb" />
<img width="1300" height="552" alt="image" src="https://github.com/user-attachments/assets/1352bd4e-6885-4c73-82b8-217f1203761f" />
<img width="1856" height="974" alt="image" src="https://github.com/user-attachments/assets/18c2e430-de2d-4043-a9d3-8211e8039a97" />
<img width="1144" height="922" alt="image" src="https://github.com/user-attachments/assets/c8166056-65a5-45fc-a1e2-22d9b8969f90" />
<img width="838" height="670" alt="image" src="https://github.com/user-attachments/assets/536c9df9-9c81-4578-a4bd-7714d7d14025" />
<img width="1024" height="842" alt="image" src="https://github.com/user-attachments/assets/526e1aeb-20b1-4c1e-9b92-9f70013dc518" />
<img width="1292" height="956" alt="image" src="https://github.com/user-attachments/assets/433a9068-25c6-4f86-a954-fc66399014e7" />
<img width="898" height="676" alt="image" src="https://github.com/user-attachments/assets/31cf4eb0-b65f-459c-b746-75861a99d3f4" />
<img width="1338" height="1052" alt="image" src="https://github.com/user-attachments/assets/980cf1fb-7fbc-4968-ab09-5112963c60ce" />
<img width="964" height="928" alt="image" src="https://github.com/user-attachments/assets/e73ac9cc-e352-4fd7-89e2-5b005e619885" />
<img width="1016" height="642" alt="image" src="https://github.com/user-attachments/assets/969e52d6-3fa6-40c7-ab2c-e020a36b0049" />
<img width="1422" height="872" alt="image" src="https://github.com/user-attachments/assets/f2a541f8-9817-4f78-b59b-16c16ce807e5" />
<img width="746" height="904" alt="image" src="https://github.com/user-attachments/assets/1a3ffc9c-48e8-4ea5-9bbb-5641a32bb176" />
<img width="1270" height="1152" alt="image" src="https://github.com/user-attachments/assets/c7b1ba19-065f-4ca4-b360-7990ec52d7de" />
<img width="1208" height="998" alt="image" src="https://github.com/user-attachments/assets/8527b4fa-f466-4afd-bb0d-b44bef22f4b3" />
<img width="818" height="730" alt="image" src="https://github.com/user-attachments/assets/5f314c1e-9f8f-49ff-99e4-c46c12f91c16" />
<img width="932" height="504" alt="image" src="https://github.com/user-attachments/assets/03eaaf2a-1f9f-404f-8a6e-0f515b117f5e" />
<img width="766" height="754" alt="image" src="https://github.com/user-attachments/assets/ce59398b-57bf-4e14-9394-af7998242868" />
<img width="1402" height="628" alt="image" src="https://github.com/user-attachments/assets/424b5978-f391-4d65-ae3f-0d1e7262c3e0" />
<img width="1184" height="714" alt="image" src="https://github.com/user-attachments/assets/b2dc01d9-91d6-464a-9e31-3d7752fa3333" />
<img width="812" height="430" alt="image" src="https://github.com/user-attachments/assets/18abf131-953c-4b0d-86e1-374ccc05c6ab" />
<img width="1102" height="1006" alt="image" src="https://github.com/user-attachments/assets/79ecda30-aa02-4174-87c1-db7bf3aa1e1e" />
<img width="960" height="774" alt="image" src="https://github.com/user-attachments/assets/4b5ebcea-5181-41a6-8883-bef4c1fde517" />
<img width="756" height="892" alt="image" src="https://github.com/user-attachments/assets/58be2604-9fdd-4ff4-9814-e4ddaf4688c1" />
<img width="830" height="720" alt="image" src="https://github.com/user-attachments/assets/411c0770-6c7e-441b-9d51-c7c87f68b3f6" />
<img width="1080" height="958" alt="image" src="https://github.com/user-attachments/assets/29ae85a9-e947-4be6-be72-5f60f4bef826" />
<img width="1500" height="1208" alt="image" src="https://github.com/user-attachments/assets/0e6c1336-d77e-435a-af6c-0842ec4d08a4" />
<img width="902" height="738" alt="image" src="https://github.com/user-attachments/assets/7a89ed17-dc2e-4954-9afb-b080bd478a88" />
<img width="1212" height="808" alt="image" src="https://github.com/user-attachments/assets/d6d8ba35-abd8-4af7-bc01-8c67e59b39ac" />
<img width="1104" height="742" alt="image" src="https://github.com/user-attachments/assets/eca6c583-b092-4000-ad92-c70ca72b64e8" />

# Understanding Generator Function: Teacher: CP: Start
<img width="1566" height="974" alt="image" src="https://github.com/user-attachments/assets/36eb439a-b6de-4831-a6a4-7eb103bcedd3" />
<img width="1156" height="390" alt="image" src="https://github.com/user-attachments/assets/47b5d6be-96d6-44c3-9433-e2076c4b3869" />
<img width="1452" height="690" alt="image" src="https://github.com/user-attachments/assets/e5cdde4c-876b-4358-abf2-4a78b4a8d8ec" />
<img width="1618" height="826" alt="image" src="https://github.com/user-attachments/assets/b7f0d497-5f59-45de-8839-72f086123a90" />
<img width="1608" height="872" alt="image" src="https://github.com/user-attachments/assets/40b6551f-8d2c-45e6-9333-271d263efaa8" />

<img width="642" height="354" alt="image" src="https://github.com/user-attachments/assets/e1df204d-678e-4502-ae67-437c954503ce" />
<img width="1046" height="470" alt="image" src="https://github.com/user-attachments/assets/72a0ce62-85bb-4f6e-9937-43bde79468d0" />
<img width="1822" height="870" alt="image" src="https://github.com/user-attachments/assets/30ef7bba-e57c-4b4c-84ca-eb81b1a44a16" />
<img width="1452" height="708" alt="image" src="https://github.com/user-attachments/assets/6da5dc15-1bb3-41e1-a4c5-33bfd3dc25be" />

```python
def demo():
    print("A")
    yield 1
    print("B")
    yield 2
    print("C")

```
<img width="556" height="98" alt="image" src="https://github.com/user-attachments/assets/5b8b0047-0619-4789-90d2-067efa435f58" />

```python
g = demo()

next(g)

```
<img width="700" height="632" alt="image" src="https://github.com/user-attachments/assets/e7cb05ca-92cc-41ef-84e4-2db9f4a46345" />
<img width="1194" height="738" alt="image" src="https://github.com/user-attachments/assets/be3e309b-c4c4-46a8-ba1d-c389d96f776b" />
<img width="1206" height="528" alt="image" src="https://github.com/user-attachments/assets/9cc61aed-15a0-45cf-bcb2-20e6ac060b1c" />
<img width="652" height="248" alt="image" src="https://github.com/user-attachments/assets/4cdf2d19-c16a-4944-bfa8-faa11769060e" />
<img width="1564" height="1024" alt="image" src="https://github.com/user-attachments/assets/fca6d3ac-3f45-4a1d-b24a-930ceaf78677" />
<img width="1644" height="834" alt="image" src="https://github.com/user-attachments/assets/3e759138-5db4-4b84-81a2-54613291cdf6" />
<img width="958" height="262" alt="image" src="https://github.com/user-attachments/assets/7da20847-5834-41c0-8700-901e88fa8706" />
<img width="1538" height="332" alt="image" src="https://github.com/user-attachments/assets/c6d0c32e-1f5d-45c3-a8ae-79d692b04396" />
<img width="1820" height="604" alt="image" src="https://github.com/user-attachments/assets/b5c0a5dd-b15a-418e-be6f-bd7f28e73082" />
<img width="1574" height="584" alt="image" src="https://github.com/user-attachments/assets/edcf17b1-8334-4db1-864b-763e20523e50" />
<img width="1364" height="788" alt="image" src="https://github.com/user-attachments/assets/34176347-e7c4-4c1f-bf7a-508bb5b72a54" />
<img width="1042" height="210" alt="image" src="https://github.com/user-attachments/assets/e879f92c-286c-4012-8ba2-79e6ac0077f6" />

```python
def read_lines():
    for line in open("data.txt"):
        yield line

def filter_lines(lines):
    for line in lines:
        if "error" in line:
            yield line

for line in filter_lines(read_lines()):
    print(line)

```
<img width="1256" height="204" alt="image" src="https://github.com/user-attachments/assets/69000cd6-fd12-4ab6-ad44-7d9447dc22dc" />
<img width="1428" height="286" alt="image" src="https://github.com/user-attachments/assets/d80e745b-de2f-4de1-997c-5810489bb4e0" />

```python
def squares(n):
    for i in range(n):
        yield i * i

```
<img width="1018" height="512" alt="image" src="https://github.com/user-attachments/assets/ca2ad7c3-65d5-4fa8-a4f4-fbb7d1cf47de" />
<img width="1688" height="588" alt="image" src="https://github.com/user-attachments/assets/cd25e488-d47c-44cc-91a9-8b541bc40df1" />

```python
[x * x for x in range(5)]

```
<img width="648" height="100" alt="image" src="https://github.com/user-attachments/assets/f703d8b2-9d6b-4edc-a7db-7e75af50b910" />

```python
(x * x for x in range(5))

```
<img width="1292" height="400" alt="image" src="https://github.com/user-attachments/assets/3b35c0b6-7a1b-4f9c-bb6a-685b9c904015" />

```python
g = (x * 2 for x in range(3))

```
<img width="378" height="132" alt="image" src="https://github.com/user-attachments/assets/af921e58-8004-479f-b826-15b94b8596e3" />

```python
next(g)   # 0
next(g)   # 2
next(g)   # 4

```
<img width="1248" height="592" alt="image" src="https://github.com/user-attachments/assets/10271bdb-ce78-4013-ac45-71b7f888b6af" />

```python
result = sum(x*x for x in range(1_000_000))

```
<img width="1242" height="180" alt="image" src="https://github.com/user-attachments/assets/455bd3b1-92b0-458d-b3aa-b0498ec814eb" />

<img width="1570" height="880" alt="image" src="https://github.com/user-attachments/assets/afafba87-1288-475b-b994-82246089b97a" />

```python
def my_gen():
    yield 1
    yield 2

g = my_gen()

```
<img width="544" height="110" alt="image" src="https://github.com/user-attachments/assets/afd33ef8-5891-4c48-9b49-aada1c8607ae" />

```python
next(g)  # gives 1
next(g)  # gives 2
next(g)  # ??? 

```
<img width="1156" height="512" alt="image" src="https://github.com/user-attachments/assets/e74530cf-509d-498d-89b8-9e0d334dbb26" />
<img width="928" height="208" alt="image" src="https://github.com/user-attachments/assets/7e646645-d102-4daa-90e1-584cd1905927" />

```python
for x in my_gen():
    print(x)

```
<img width="1510" height="636" alt="image" src="https://github.com/user-attachments/assets/00dd96d1-f0ba-4a65-baed-c6263a738139" />

```python
g = my_gen()
print(next(g))
print(next(g))
print(next(g))  # This will show StopIteration

```
<img width="1080" height="560" alt="image" src="https://github.com/user-attachments/assets/c52cd687-535c-4528-b445-d1397c8243a0" />
<img width="1468" height="544" alt="image" src="https://github.com/user-attachments/assets/8e81356d-ba4f-4006-aa02-bc73da3bdfcc" />

```python
python
def my_range(n):
    i = 0
    while i < n:
        yield i
        i += 1
```
<img width="1112" height="484" alt="image" src="https://github.com/user-attachments/assets/6db8dc44-0a38-47f3-8e59-e3c3a9094690" />

```python
for num in my_range(5):
    print(num)

```
<img width="1576" height="498" alt="image" src="https://github.com/user-attachments/assets/90cfa2cf-e4da-44a3-bdb1-a532125e7e00" />
<img width="1222" height="780" alt="image" src="https://github.com/user-attachments/assets/cf21515e-3218-49c3-9df6-aff76be26b36" />
<img width="1598" height="278" alt="image" src="https://github.com/user-attachments/assets/80492eda-51d8-496d-b7f6-2602256a170f" />

```python
range(start, stop, step)

```
<img width="762" height="500" alt="image" src="https://github.com/user-attachments/assets/0c5d9653-48e8-4556-97c0-6bf8f210abd5" />

```python
def my_range(start, stop, step=1):
    i = start
    if step > 0:
        while i < stop:
            yield i
            i += step
    else:
        while i > stop:
            yield i
            i += step
```
<img width="1204" height="590" alt="image" src="https://github.com/user-attachments/assets/964a2080-b740-47fc-bf52-7ba2ef360eee" />
<img width="1548" height="910" alt="image" src="https://github.com/user-attachments/assets/ec03ecb9-ac72-4876-bad2-ec41889af930" />
<img width="1516" height="800" alt="image" src="https://github.com/user-attachments/assets/f894971b-358e-4df6-9c78-42a82650803b" />
<img width="1470" height="536" alt="image" src="https://github.com/user-attachments/assets/a7d30b80-514d-46aa-89db-30faefb94c9d" />
<img width="1544" height="524" alt="image" src="https://github.com/user-attachments/assets/03e500cd-9d19-40b6-8731-76fe4d7b2931" />
<img width="1524" height="206" alt="image" src="https://github.com/user-attachments/assets/dd280997-b364-415f-aa74-475c59b8002d" />

```python
yield x   # gives x to the caller

```
<img width="494" height="114" alt="image" src="https://github.com/user-attachments/assets/d35908cc-fcc4-4f6a-bf57-52fc43ceab8b" />

```python
value = yield x

```
<img width="1164" height="544" alt="image" src="https://github.com/user-attachments/assets/aafc4695-337c-42bc-b616-3c28db600fbe" />

```python
def greeter():
    name = yield "What is your name?"
    yield f"Hello, {name}!"

```
<img width="540" height="84" alt="image" src="https://github.com/user-attachments/assets/b2b97cd6-93c6-4779-8922-c5625c703008" />

```python
g = greeter()

print(next(g))        # → "What is your name?"
print(g.send("Iffat"))  # → "Hello, Iffat!"

```
<img width="1116" height="622" alt="image" src="https://github.com/user-attachments/assets/75634497-7caa-4fda-bd24-f8886aa6d846" />
<img width="1204" height="952" alt="image" src="https://github.com/user-attachments/assets/74f758b0-ce28-468a-ba79-ae2a92b026b2" />

<img width="1402" height="126" alt="image" src="https://github.com/user-attachments/assets/9c1b18f9-c2ea-47c9-a472-2f7b0a2865e6" />

```python
def running_average():
    total = 0
    count = 0
    avg = None
    while True:
        number = yield avg
        total += number
        count += 1
        avg = total / count

```
<img width="434" height="104" alt="image" src="https://github.com/user-attachments/assets/15aa964e-b582-402c-9890-b43e4a66365e" />

```python
g = running_average()

next(g)          # Start the generator → yields None

print(g.send(10))  # → 10.0
print(g.send(20))  # → 15.0
print(g.send(30))  # → 20.0

```
<img width="850" height="440" alt="image" src="https://github.com/user-attachments/assets/1f8de2ba-c20f-4c2d-802b-a82eb63c7a19" />
<img width="1656" height="564" alt="image" src="https://github.com/user-attachments/assets/3e6381f7-7e7c-4dde-9b82-4727e92de2bf" />
<img width="1614" height="604" alt="image" src="https://github.com/user-attachments/assets/726041a4-986e-4b65-8100-b0be10d758b1" />
<img width="1238" height="642" alt="image" src="https://github.com/user-attachments/assets/2c848ec8-862d-4127-8a61-35037fc1c5e9" />
<img width="1692" height="956" alt="image" src="https://github.com/user-attachments/assets/e685c18a-c4bb-40d5-a8f4-c95062e0c5d0" />
<img width="1544" height="430" alt="image" src="https://github.com/user-attachments/assets/66f6a84c-eee2-46ba-b486-4d3037186823" />
<img width="1720" height="1014" alt="image" src="https://github.com/user-attachments/assets/e3c3e3b2-1be5-4420-9221-eae9a709b235" />
<img width="1824" height="1118" alt="image" src="https://github.com/user-attachments/assets/7377df01-e907-4fdc-8eb5-cd9e6661697c" />
<img width="1550" height="928" alt="image" src="https://github.com/user-attachments/assets/d46ed4bf-f425-4d25-bdba-7fd9bf42e6fa" />
<img width="1588" height="944" alt="image" src="https://github.com/user-attachments/assets/e18c9cbf-f679-4e68-946f-487038653ab2" />
<img width="1446" height="296" alt="image" src="https://github.com/user-attachments/assets/afd46d93-1b70-4cd4-9a3d-540407b47f58" />
<img width="1790" height="874" alt="image" src="https://github.com/user-attachments/assets/1a394fc3-dcbb-43fb-a779-4d1959b3e065" />

```python
GeneratorExit

```
<img width="1184" height="386" alt="image" src="https://github.com/user-attachments/assets/5775b993-e55c-4cd2-b5b4-466bdd511596" />
<img width="786" height="276" alt="image" src="https://github.com/user-attachments/assets/645ae1f5-b4e9-4d5e-b80b-956ace80dbcb" />

```python
def my_gen():
    try:
        yield 1
        yield 2
        yield 3
    finally:
        print("Cleaning up… generator is closing.")

```
<img width="754" height="160" alt="image" src="https://github.com/user-attachments/assets/abc738da-9778-4cce-be29-1fad2525b8e7" />

```python
g = my_gen()

print(next(g))   # 1
print(next(g))   # 2

g.close()        # triggers cleanup

```
<img width="1548" height="850" alt="image" src="https://github.com/user-attachments/assets/533edf95-5747-4c6d-afc4-0af0776aab15" />
<img width="1146" height="604" alt="image" src="https://github.com/user-attachments/assets/3c9405ce-8f8a-4ec5-bab7-725e2a59f892" />

```python
def read_file(path):
    f = open(path)
    try:
        for line in f:
            yield line
    finally:
        f.close()

```
<img width="460" height="96" alt="image" src="https://github.com/user-attachments/assets/12b28cb6-6078-4c92-a0e2-b36dc6bbed06" />

```python
g = read_file("data.txt")
next(g)
g.close()
```
<img width="1562" height="924" alt="image" src="https://github.com/user-attachments/assets/53dd76dc-f675-48d3-8429-8a8cba8866e4" />
<img width="1606" height="286" alt="image" src="https://github.com/user-attachments/assets/61164f6b-5087-482a-a110-62ea10a86756" />
<img width="1722" height="834" alt="image" src="https://github.com/user-attachments/assets/fb1130ab-c398-4b7d-bbe6-deb2089e323a" />
<img width="1338" height="246" alt="image" src="https://github.com/user-attachments/assets/261de905-7266-40c5-8e90-a9507ac75bdc" />

```python
g.throw(ValueError("oops"))

```
<img width="1702" height="752" alt="image" src="https://github.com/user-attachments/assets/f3ac0948-5d91-4742-ab8c-07c0e18447a8" />
<img width="1274" height="218" alt="image" src="https://github.com/user-attachments/assets/e4e5ad84-dd23-4664-adf2-537af02d79bf" />

```python
def demo():
    try:
        yield "ready"
    except ValueError:
        yield "caught a ValueError"
    yield "done"

```
<img width="558" height="122" alt="image" src="https://github.com/user-attachments/assets/205e9be9-b732-4536-b058-31335ff89327" />

```python
g = demo()

print(next(g))                 # → "ready"
print(g.throw(ValueError))     # → "caught a ValueError"
print(next(g))                 # → "done"

```
<img width="1282" height="530" alt="image" src="https://github.com/user-attachments/assets/13760b5d-8ad2-49ee-9b16-779d70589bc8" />
<img width="1482" height="1012" alt="image" src="https://github.com/user-attachments/assets/130cb45d-72bd-44b0-9c48-c103babce75f" />
<img width="1454" height="200" alt="image" src="https://github.com/user-attachments/assets/088db34b-2ce3-4b33-a2c6-73dcd37249f8" />

```python
def processor():
    total = 0
    try:
        while True:
            try:
                x = yield total
                total += x
            except ZeroDivisionError:
                yield "cannot divide by zero"
    finally:
        print("processor shutting down")

```
<img width="400" height="124" alt="image" src="https://github.com/user-attachments/assets/110c3096-5c18-4ae5-978b-280b18c35f9d" />

```python
g = processor()
print(next(g))          # start → 0
print(g.send(10))       # → 10
print(g.send(5))        # → 15
print(g.throw(ZeroDivisionError))  # → "cannot divide by zero"
g.close()               # → prints "processor shutting down"

```
<img width="1598" height="644" alt="image" src="https://github.com/user-attachments/assets/32ec4128-433a-41c5-9b8e-f8a531c32519" />

```python
def gen():
    yield 1
    yield 2

```
<img width="382" height="104" alt="image" src="https://github.com/user-attachments/assets/a9378465-2d9e-4aa6-a8f0-72a86acc9d50" />

```python
g = gen()
next(g)                 # → 1
g.throw(ValueError)     # → ValueError (not caught)

```
<img width="1478" height="1000" alt="image" src="https://github.com/user-attachments/assets/b4253c5a-1ed7-4c63-98b5-ffcb535274ae" />
<img width="1582" height="774" alt="image" src="https://github.com/user-attachments/assets/193eea13-4c68-4d3d-b2db-91255a0c9c29" />
<img width="1632" height="1120" alt="image" src="https://github.com/user-attachments/assets/de837672-31f8-483e-b9b6-27a7ce103bb7" />
<img width="1784" height="916" alt="image" src="https://github.com/user-attachments/assets/7ced9b37-eb14-4b4e-b143-5f08c6f93e87" />
<img width="1586" height="966" alt="image" src="https://github.com/user-attachments/assets/2f474c41-6026-40fc-ba25-ec87d5b26aaa" />
<img width="1510" height="482" alt="image" src="https://github.com/user-attachments/assets/706cc546-ffe4-4914-a989-cfc017b45904" />
<img width="1302" height="264" alt="image" src="https://github.com/user-attachments/assets/243b0f1d-6e87-4764-80a9-23d760856c87" />

```python
def processor():
    total = 0
    try:
        while True:
            try:
                x = yield total
                total += x
            except ZeroDivisionError:
                yield "cannot divide by zero"
    finally:
        print("processor shutting down")

```
<img width="498" height="152" alt="image" src="https://github.com/user-attachments/assets/76bc4365-eced-4258-a737-bff7b6cfa8a5" />

```python
g = processor()

print(next(g))          # prints 0
print(g.send(10))       # prints 10
print(g.send(5))        # prints 15
print(g.throw(ZeroDivisionError))  # prints "cannot divide by zero"
g.close()               # prints "processor shutting down"

```
<img width="1588" height="738" alt="image" src="https://github.com/user-attachments/assets/30e5279c-e97e-4fb7-b091-4a0140a68cc1" />
<img width="1674" height="944" alt="image" src="https://github.com/user-attachments/assets/d1a3c7d7-0f00-4741-95bb-ca38e074b290" />
<img width="1544" height="1070" alt="image" src="https://github.com/user-attachments/assets/311d23cf-8880-4785-aadb-aa85c113bead" />
<img width="1660" height="312" alt="image" src="https://github.com/user-attachments/assets/bddda8e3-9695-4adf-9a38-33ece4047526" />
<img width="1492" height="872" alt="image" src="https://github.com/user-attachments/assets/091ab593-201a-4279-8f56-7961ffb045e9" />

```python
def processor():
    total = 0
    try:
        while True:
            try:
                x = yield total
                total += x
            except ZeroDivisionError:
                yield "cannot divide by zero"
    finally:
        print("processor shutting down")

```
<img width="1102" height="418" alt="image" src="https://github.com/user-attachments/assets/bf6e4068-8a35-42ff-8605-cf5063152eb9" />

```python
g = processor()
print(next(g))

```
<img width="1028" height="492" alt="image" src="https://github.com/user-attachments/assets/0ff9c869-3008-4ef6-820f-0611350530ef" />

```python
print(g.send(10))

```
<img width="906" height="536" alt="image" src="https://github.com/user-attachments/assets/074eb7bd-60c7-48b0-889a-57aefea90448" />

```python
print(g.send(5))

```
<img width="746" height="492" alt="image" src="https://github.com/user-attachments/assets/db69d5f5-1004-48ba-8ff4-9cb35205a8da" />

```python
print(g.throw(ZeroDivisionError))

```
<img width="1322" height="624" alt="image" src="https://github.com/user-attachments/assets/18d4e582-15ae-4ffd-8c77-9ff527d6bb57" />

```python
g.close()

```
<img width="1116" height="372" alt="image" src="https://github.com/user-attachments/assets/61935263-2e81-4e5c-b69b-b86b987ea732" />

<img width="1434" height="836" alt="image" src="https://github.com/user-attachments/assets/06cf1479-3324-4ff7-8df3-fa268d455f80" />
<img width="1728" height="906" alt="image" src="https://github.com/user-attachments/assets/af699259-2ee2-44da-b715-d5a0483c81d3" />


# Understanding Generator Function: Teacher: CP: End

