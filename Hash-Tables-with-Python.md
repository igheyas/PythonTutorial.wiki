Source: https://www.w3schools.com/python/python_dsa_hashtables.asp
<img width="1938" height="1066" alt="image" src="https://github.com/user-attachments/assets/1a053fb0-cc7e-462d-8b55-a3939cd1660b" />
<img width="1858" height="604" alt="image" src="https://github.com/user-attachments/assets/71b5e199-39c3-467f-8adf-0b579dbae97e" />
<img width="1970" height="688" alt="image" src="https://github.com/user-attachments/assets/fa5c240e-739d-42d7-8739-a763c70d2936" />
# Explanation: Start
<img width="1906" height="736" alt="image" src="https://github.com/user-attachments/assets/5fa192da-2471-4819-b9fa-868d2b26ccac" />
<img width="1742" height="672" alt="image" src="https://github.com/user-attachments/assets/318a1f62-3baf-4825-b049-de53163a0377" />
<img width="1690" height="670" alt="image" src="https://github.com/user-attachments/assets/443a3e3f-d514-4d51-887b-eacd8de65d93" />
<img width="1750" height="652" alt="image" src="https://github.com/user-attachments/assets/71d6353a-c934-4e4f-9087-d212f5bba876" />
<img width="1792" height="990" alt="image" src="https://github.com/user-attachments/assets/8afbe49a-a3ec-4903-a06d-dd315f440c65" />
<img width="1472" height="606" alt="image" src="https://github.com/user-attachments/assets/3243c3df-1c77-4b9a-b874-6ab00e3bd43e" />
# End of explanation

<img width="1794" height="216" alt="image" src="https://github.com/user-attachments/assets/39e5a541-4130-4674-a408-abe148971c6d" />

```python
def hash_function(value):
  sum_of_chars = 0
  for char in value:
    sum_of_chars += ord(char)

  return sum_of_chars % 10

print("'Bob' has hash code:", hash_function('Bob'))

```
<img width="1844" height="412" alt="image" src="https://github.com/user-attachments/assets/6e1f16d6-7a77-415f-b213-57cf7c335e44" />

# Explanation of the above code
<img width="1802" height="714" alt="image" src="https://github.com/user-attachments/assets/0e62e236-b0a5-4f97-b148-4ffa28ebc5f6" />
<img width="1724" height="840" alt="image" src="https://github.com/user-attachments/assets/483c7ae5-4fc8-4ec2-8f63-979b335d39a4" />
<img width="1596" height="444" alt="image" src="https://github.com/user-attachments/assets/185a3fe5-6ed1-4e4b-9f6d-0cae4c0215f2" />
<img width="1586" height="448" alt="image" src="https://github.com/user-attachments/assets/535f8dad-c28e-4d2b-95fb-e0fd6b3da4c6" />
<img width="1198" height="900" alt="image" src="https://github.com/user-attachments/assets/7e8fed72-4f2f-406d-8dbb-2172e97cb86b" />

<img width="1400" height="350" alt="image" src="https://github.com/user-attachments/assets/70cc7f8b-3dbd-4d72-ade5-90285c1b4390" />

# End of the above code

<img width="2014" height="884" alt="image" src="https://github.com/user-attachments/assets/5a47bced-2f53-4dd6-a9c6-262c8ec082c0" />

# Step 3: Inserting an Element
<img width="1086" height="444" alt="image" src="https://github.com/user-attachments/assets/bad3b89f-344f-4797-a3fd-fb3d304b36dc" />

```python
def add(name):
  index = hash_function(name)
  my_list[index] = name

add('Bob')
print(my_list)
```
<img width="2302" height="732" alt="image" src="https://github.com/user-attachments/assets/3137a1ee-8bf9-485d-abff-011a04bc3e48" />
<img width="1848" height="1032" alt="image" src="https://github.com/user-attachments/assets/21732b01-825b-4a07-9e77-6bdf0d096de0" />
<img width="2382" height="872" alt="image" src="https://github.com/user-attachments/assets/e3da029c-319e-4a6e-af66-7e10148bbdb7" />
<img width="1480" height="416" alt="image" src="https://github.com/user-attachments/assets/3570372b-e829-4164-b7f9-506c6f08c599" />

# Step 4: Looking up a name
<img width="2062" height="406" alt="image" src="https://github.com/user-attachments/assets/6e7332e6-944c-456a-8c31-8052421a3641" />

```python
def contains(name):
  index = hash_function(name)
  return my_list[index] == name

print("'Pete' is in the Hash Table:", contains('Pete'))
```
<img width="1870" height="820" alt="image" src="https://github.com/user-attachments/assets/dad8528f-22d3-4d46-a3fa-e965ffc9be82" />
<img width="2000" height="202" alt="image" src="https://github.com/user-attachments/assets/20bbf7a9-c1e7-44ad-9e14-eec3221c793c" />

# Step 5: Handling collisions
<img width="2038" height="1214" alt="image" src="https://github.com/user-attachments/assets/3e967596-be51-4353-b199-41a4d5ed1d1f" />
<img width="1156" height="248" alt="image" src="https://github.com/user-attachments/assets/fd3675bd-86b0-420b-972b-a0b920d7c850" />
<img width="1120" height="544" alt="image" src="https://github.com/user-attachments/assets/13c6991d-2d14-4a21-afe4-e768e1207524" />

```python
my_list = [
  [],
  [],
  [],
  [],
  [],
  [],
  [],
  [],
  [],
  []
]

def hash_function(value):
  sum_of_chars = 0
  for char in value:
    sum_of_chars += ord(char)

  return sum_of_chars % 10

def add(name):
  index = hash_function(name)
  my_list[index].append(name)

def contains(name):
  index = hash_function(name)
  return my_list[index] == name

add('Bob')
add('Pete')
add('Jones')
add('Lisa')
add('Siri')
add('Stuart')
print(my_list)
```
<img width="2408" height="1162" alt="image" src="https://github.com/user-attachments/assets/feb29f87-97dc-4801-9e97-f5655daccb97" />
<img width="1984" height="938" alt="image" src="https://github.com/user-attachments/assets/ef3d57da-ccd6-460b-833e-59b3e6c1a445" />
<img width="1890" height="972" alt="image" src="https://github.com/user-attachments/assets/fa9a73a0-3310-4903-9a90-925524471f2f" />
