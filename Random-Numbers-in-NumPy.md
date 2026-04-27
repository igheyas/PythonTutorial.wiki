Source: https://www.w3schools.com/python/numpy/numpy_random.asp

<img width="1724" height="1134" alt="image" src="https://github.com/user-attachments/assets/c158d457-9dfe-4903-9ea5-d47e9426242e" />

```python
from numpy import random

x = random.randint(100)

print(x)
```

<img width="784" height="286" alt="image" src="https://github.com/user-attachments/assets/c8c6e1ea-3316-451c-83ec-1b5581115b23" />
<img width="1768" height="750" alt="image" src="https://github.com/user-attachments/assets/013542dc-aa0f-4539-865b-c4cf970d46ee" />
<img width="1686" height="700" alt="image" src="https://github.com/user-attachments/assets/6d05c248-91be-400c-a1fc-7b6deae9148c" />
<img width="1142" height="380" alt="image" src="https://github.com/user-attachments/assets/7211604f-7335-487b-b38a-275f8fb18aa2" />
<img width="1548" height="818" alt="image" src="https://github.com/user-attachments/assets/8ab57072-6b3c-4015-bf07-3d44ca09cbd9" />
<img width="1850" height="854" alt="image" src="https://github.com/user-attachments/assets/eb7b1841-dbfd-471f-a5ed-c4ac9a1bbe44" />
<img width="1990" height="968" alt="image" src="https://github.com/user-attachments/assets/a359d296-179d-4e99-866b-267d9b5b7218" />
<img width="1532" height="680" alt="image" src="https://github.com/user-attachments/assets/12132ad0-d90c-47f0-b617-ec2d1b6c737e" />
<img width="1734" height="846" alt="image" src="https://github.com/user-attachments/assets/76a8a3fe-7682-4c10-a1fd-2834ea581484" />
<img width="858" height="128" alt="image" src="https://github.com/user-attachments/assets/9bf71280-d209-4815-915b-49bbf6893c55" />

<img width="1240" height="350" alt="image" src="https://github.com/user-attachments/assets/bb45b1b6-d7e0-40c6-a4aa-0443ed5432fe" />

```python
from numpy import random

x = random.rand()

print(x)
```
<img width="702" height="274" alt="image" src="https://github.com/user-attachments/assets/21932c1e-956a-409f-9f4d-743702c393c2" />

<img width="1472" height="556" alt="image" src="https://github.com/user-attachments/assets/bc8a7fa5-32cd-4b96-92c4-9c46e2c91f8c" />

```python
from numpy import random

x=random.randint(100, size=(5))

print(x)
```
<img width="888" height="284" alt="image" src="https://github.com/user-attachments/assets/d0d81952-9289-4fbc-9ce3-f77ae4939933" />

<img width="1076" height="182" alt="image" src="https://github.com/user-attachments/assets/3683890e-713c-48ab-ae55-887cbeb5d296" />

```python
from numpy import random

x = random.randint(100, size=(3, 5))

print(x)

```

<img width="786" height="336" alt="image" src="https://github.com/user-attachments/assets/995a811b-fb89-4032-92ef-6dc814b6684c" />
<img width="890" height="368" alt="image" src="https://github.com/user-attachments/assets/561c8d0a-d319-4fe4-af18-2f33605f4af6" />

```python

from numpy import random

x = random.rand(5)

print(x)
```
<img width="994" height="284" alt="image" src="https://github.com/user-attachments/assets/49c49f12-9700-429a-8a34-1ae4a2d7c1ee" />
<img width="882" height="164" alt="image" src="https://github.com/user-attachments/assets/1a72c365-2a13-454c-813d-106dcfc77439" />

```python
from numpy import random

x = random.rand(3, 5)

print(x)

```
<img width="1040" height="336" alt="image" src="https://github.com/user-attachments/assets/a9a57a13-d505-4c8d-9c89-2a1527587604" />

In rand values always between 0 and 1--so no need to specify maximum value and like randint, you don't need to specify size like size-(3,5). You will just say: random.rand(3,5)


aaaaaaaaaaaaaaaaaaaa


<img width="1288" height="454" alt="image" src="https://github.com/user-attachments/assets/0fd19210-ad90-46be-b064-1f2e3ebfae3e" />

```python
from numpy import random

x = random.choice([3, 5, 7, 9])

print(x)
```
<img width="710" height="288" alt="image" src="https://github.com/user-attachments/assets/46cac044-c4f3-4b38-a745-9612e29c6d5c" />

<img width="1108" height="344" alt="image" src="https://github.com/user-attachments/assets/70b512d6-aee8-4933-b63d-a5b2dfcdc7d1" />

```python
from numpy import random

x = random.choice([3, 5, 7, 9], size=(3, 5))

print(x)
```

<img width="996" height="336" alt="image" src="https://github.com/user-attachments/assets/9fba1e69-6807-4142-a1b1-1dbdcee5b45c" />
