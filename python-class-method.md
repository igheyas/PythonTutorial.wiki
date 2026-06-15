Source: https://www.w3schools.com/python/python_class_methods.asp

[Back](https://github.com/igheyas/PythonTutorial/wiki/Object-Oriented-Programming)

<img width="1462" height="636" alt="image" src="https://github.com/user-attachments/assets/11de2111-4685-4013-b601-696dedaddfd2" />

```python
class Person:
  def __init__(self, name):
    self.name = name

  def greet(self):
    print("Hello, my name is " + self.name)

p1 = Person("Emil")
p1.greet()
```
<img width="750" height="370" alt="image" src="https://github.com/user-attachments/assets/2646e47e-b86b-4ed8-a847-ba29ec778349" />
<img width="1132" height="190" alt="image" src="https://github.com/user-attachments/assets/c45efdd5-e992-4918-b442-dcf57cf9b267" />
<img width="782" height="352" alt="image" src="https://github.com/user-attachments/assets/7160d013-a6e8-4e01-a81b-74343bb9c889" />

```python
class Calculator:
  def add(self, a, b):
    return a + b

  def multiply(self, a, b):
    return a * b

calc = Calculator()
print(calc.add(5, 3))
print(calc.multiply(4, 7))
```
<img width="624" height="428" alt="image" src="https://github.com/user-attachments/assets/895c5599-1d37-457f-a900-1202fbd22005" />
<img width="984" height="372" alt="image" src="https://github.com/user-attachments/assets/140242e2-c889-4d23-b06c-1368a30df0c9" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.age = age

  def get_info(self):
    return f"{self.name} is {self.age} years old"

p1 = Person("Tobias", 28)
print(p1.get_info())
```
<img width="834" height="368" alt="image" src="https://github.com/user-attachments/assets/ad603918-de07-4eb8-8b25-cee25398527d" />
<img width="800" height="372" alt="image" src="https://github.com/user-attachments/assets/179bbc01-c837-4067-b0d9-1c61381f5c7b" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.age = age

  def celebrate_birthday(self):
    self.age += 1
    print(f"Happy birthday! You are now {self.age}")

p1 = Person("Linus", 25)
p1.celebrate_birthday()
p1.celebrate_birthday()
```
<img width="872" height="498" alt="image" src="https://github.com/user-attachments/assets/e5709c8a-7e84-43e2-8e16-227d4adabba2" />

<img width="1242" height="352" alt="image" src="https://github.com/user-attachments/assets/c2da982e-02a6-4263-8c77-cc01882d1dc0" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.age = age

p1 = Person("Emil", 36)
print(p1)
```
<img width="1904" height="336" alt="image" src="https://github.com/user-attachments/assets/cba4396d-ed6a-4e51-b0ba-e50d7f7f6b58" />
<img width="714" height="156" alt="image" src="https://github.com/user-attachments/assets/998fa62a-7d89-4ed9-8b0a-1dcf68849d90" />

```python
class Person:
  def __init__(self, name, age):
    self.name = name
    self.age = age

  def __str__(self):
    return f"{self.name} ({self.age})"

p1 = Person("Tobias", 36)
print(p1)
```
<img width="756" height="394" alt="image" src="https://github.com/user-attachments/assets/2a28b26f-4d6b-4eb7-ae55-895375771aa2" />
<img width="1648" height="948" alt="image" src="https://github.com/user-attachments/assets/6427402b-08b9-4e0b-a149-ebc7b31aa387" />
<img width="1442" height="690" alt="image" src="https://github.com/user-attachments/assets/8d51b48c-286f-4a9d-9d07-c91c22e8aa22" />
<img width="1132" height="634" alt="image" src="https://github.com/user-attachments/assets/2adc7c6a-22df-4838-aa6b-1531bc38209e" />
<img width="1448" height="432" alt="image" src="https://github.com/user-attachments/assets/19898fb3-5450-45aa-9c08-467fc4bc84be" />
<img width="1728" height="754" alt="image" src="https://github.com/user-attachments/assets/95a2bfc8-ee16-4431-b50e-cad01043afd7" />
<img width="1290" height="334" alt="image" src="https://github.com/user-attachments/assets/91f2762f-ca01-4245-8fb7-ff0206b10fae" />
<img width="710" height="376" alt="image" src="https://github.com/user-attachments/assets/aec12efc-f014-4058-91f1-9c3510e010bf" />

```python
class Playlist:
  def __init__(self, name):
    self.name = name
    self.songs = []

  def add_song(self, song):
    self.songs.append(song)
    print(f"Added: {song}")

  def remove_song(self, song):
    if song in self.songs:
      self.songs.remove(song)
      print(f"Removed: {song}")

  def show_songs(self):
    print(f"Playlist '{self.name}':")
    for song in self.songs:
      print(f"- {song}")

my_playlist = Playlist("Favorites")
my_playlist.add_song("Bohemian Rhapsody")
my_playlist.add_song("Stairway to Heaven")
my_playlist.show_songs()
```
<img width="878" height="902" alt="image" src="https://github.com/user-attachments/assets/92a99bef-163d-43ff-952a-976c01340328" />
<img width="836" height="396" alt="image" src="https://github.com/user-attachments/assets/90092bf8-ca36-48e6-80f5-75699dd41722" />

```python
class Person:
  def __init__(self, name):
    self.name = name

  def greet(self):
    print("Hello!")

p1 = Person("Emil")

del Person.greet

p1.greet() # This will cause an error
```
<img width="1216" height="686" alt="image" src="https://github.com/user-attachments/assets/487d689e-bcf0-4652-904b-382ec550d3f7" />
