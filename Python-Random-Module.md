Source: https://www.w3schools.com/python/module_random.asp
<img width="1562" height="1230" alt="image" src="https://github.com/user-attachments/assets/354acf6b-250a-49e2-8fb2-579f093d1562" />
<img width="1932" height="1028" alt="image" src="https://github.com/user-attachments/assets/7dd76257-279a-491c-a6c0-37b45804f469" />


# Python Random seed() Method
<img width="1292" height="506" alt="image" src="https://github.com/user-attachments/assets/1b02d6a6-8910-457b-bba4-7071468e7a43" />

```python
import random

random.seed(10)
print(random.random())

#the generator creates a random number based on the seed value, so if the seed value is 10, you will always get 0.5714025946899135 as the first random number.
```
<img width="1942" height="396" alt="image" src="https://github.com/user-attachments/assets/865a0258-55ea-452f-8e8d-f950dc57b60c" />

<img width="1814" height="740" alt="image" src="https://github.com/user-attachments/assets/df76cb66-c498-488c-b125-b41846575b26" />
<img width="1776" height="754" alt="image" src="https://github.com/user-attachments/assets/ced0c8cb-8300-408b-8cac-011de40a1b9b" />

# More Examples
<img width="1880" height="366" alt="image" src="https://github.com/user-attachments/assets/2d0b11c6-254f-42f9-9c20-035171429855" />

```python
import random

random.seed(10)
print(random.random())

random.seed(10)
print(random.random())
```
<img width="2032" height="472" alt="image" src="https://github.com/user-attachments/assets/43b0aa35-c929-4bea-a782-191c5f607987" />

# Python Random randrange() Method
<img width="1542" height="508" alt="image" src="https://github.com/user-attachments/assets/e1dcaeee-53d1-4fe8-b520-88de9baa97b8" />

```python
import random

print(random.randrange(3, 9))
```
<img width="962" height="206" alt="image" src="https://github.com/user-attachments/assets/5ecb70a9-ec2d-4dd8-953d-7108f5bf801e" />
<img width="2074" height="1072" alt="image" src="https://github.com/user-attachments/assets/560762a4-a84f-45ab-8659-5ab4db2b2b08" />

# Python Random randint() Method
<img width="1426" height="512" alt="image" src="https://github.com/user-attachments/assets/ba598938-9489-4173-844a-45f6d29d6cb0" />

```python
import random

print(random.randint(3, 9))
```
<img width="1428" height="342" alt="image" src="https://github.com/user-attachments/assets/f153fa82-788c-4297-b2ad-3dc38ea51f95" />
<img width="1940" height="1110" alt="image" src="https://github.com/user-attachments/assets/9d7d0aa2-a4f8-4dfb-9e9a-5d60130ce018" />

# Python Random choice() Method

<img width="1622" height="524" alt="image" src="https://github.com/user-attachments/assets/2acdabd4-2d63-4634-8c5d-1e47fb023b12" />

```python
import random

mylist = ["apple", "banana", "cherry"]

print(random.choice(mylist))

```
<img width="1472" height="354" alt="image" src="https://github.com/user-attachments/assets/6aa375fa-621b-4a7f-8ddf-fc79adc393c9" />
<img width="1850" height="1132" alt="image" src="https://github.com/user-attachments/assets/27e8d16a-7957-4fff-b12a-df64751b34b2" />
<img width="836" height="200" alt="image" src="https://github.com/user-attachments/assets/27f1a22c-0eec-4e84-acd0-c5214e5b0b7b" />

```python
import random

x = "WELCOME"

print(random.choice(x))
```
<img width="1648" height="406" alt="image" src="https://github.com/user-attachments/assets/e8522d2c-fce3-4e29-b5a2-66650f1cac95" />

# Python Random choices() Method

<img width="2070" height="592" alt="image" src="https://github.com/user-attachments/assets/fcf02526-7382-4cbd-be14-55671910b06f" />

```python
import random

mylist = ["apple", "banana", "cherry"]

print(random.choices(mylist, weights = [10, 1, 1], k = 14))
```
<img width="2482" height="520" alt="image" src="https://github.com/user-attachments/assets/e69128ff-372b-4269-a59a-29dec0ee9a1c" />
<img width="1616" height="608" alt="image" src="https://github.com/user-attachments/assets/2a68928e-b4d4-4afa-a521-c75b2b468c31" />
<img width="2070" height="666" alt="image" src="https://github.com/user-attachments/assets/36f421cb-b218-449a-9ae8-2b69b82d52f6" />

# Python Random shuffle() Method
<img width="1378" height="506" alt="image" src="https://github.com/user-attachments/assets/65ca5c40-e0e6-47cc-8cb9-e5c63a78e1d8" />

```python
import random

mylist = ["apple", "banana", "cherry"]
random.shuffle(mylist)

print(mylist)
```
<img width="1712" height="342" alt="image" src="https://github.com/user-attachments/assets/e5e73df1-84f7-428b-b5f3-867f2a70c144" />
<img width="1850" height="714" alt="image" src="https://github.com/user-attachments/assets/d73837ce-b18c-4c3f-9f1a-be236cca266e" />
<img width="1940" height="534" alt="image" src="https://github.com/user-attachments/assets/9c52ebde-f1eb-4a06-8d98-cf34042f4062" />

# Python Random sample() Method
<img width="1460" height="506" alt="image" src="https://github.com/user-attachments/assets/6d9da2ce-9bb2-4c3e-a4b8-9a5cf09a866f" />

```python
import random

mylist = ["apple", "banana", "cherry"]

print(random.sample(mylist, k=2))

```
<img width="1550" height="254" alt="image" src="https://github.com/user-attachments/assets/540d02c9-f8ef-460f-96c7-be87b10042cd" />
<img width="1664" height="752" alt="image" src="https://github.com/user-attachments/assets/94d32234-fa5f-47b2-a7cb-ae70f183b7a7" />
<img width="1678" height="376" alt="image" src="https://github.com/user-attachments/assets/da8f0a04-e64e-41ec-8c78-bc496f484655" />

# Python Random random() Method
<img width="1444" height="490" alt="image" src="https://github.com/user-attachments/assets/dfb6ba4f-32c7-45da-abfe-28dbf2b31523" />

```python
import random

print(random.random())

```
<img width="1532" height="336" alt="image" src="https://github.com/user-attachments/assets/6c422e3b-c181-42bd-9e80-020717b723d7" />
<img width="1714" height="688" alt="image" src="https://github.com/user-attachments/assets/560c2c8d-7ce3-462d-aa1d-0325ff23bd76" />

# Python Random uniform() Method
<img width="1330" height="546" alt="image" src="https://github.com/user-attachments/assets/ed603f29-b449-41d4-a08f-647351e0cbe7" />

```python
import random

print(random.uniform(20, 60))
```
<img width="1870" height="338" alt="image" src="https://github.com/user-attachments/assets/1efb6719-a9f7-4766-9343-c7de4d2a8ecd" />
<img width="1906" height="844" alt="image" src="https://github.com/user-attachments/assets/6204d13f-3f36-4b81-8569-90eabeb6c65f" />
