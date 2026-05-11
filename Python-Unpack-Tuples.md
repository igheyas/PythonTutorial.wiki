Source: https://www.w3schools.com/python/python_tuples_unpack.asp

<img width="1314" height="694" alt="image" src="https://github.com/user-attachments/assets/fa4e339c-fa95-4785-8130-dd9bdc1f81aa" />

```python
fruits = ("apple", "banana", "cherry")

print(fruits)
```
<img width="1466" height="324" alt="image" src="https://github.com/user-attachments/assets/5016ec06-05ee-4288-9355-1bff29322442" />

```python
fruits = ("apple", "banana", "cherry")

(green, yellow, red) = fruits

print(green)
print(yellow)
print(red)
```
<img width="606" height="380" alt="image" src="https://github.com/user-attachments/assets/8548e980-1786-482b-9f7b-2a48a56e90e0" />
<img width="1742" height="668" alt="image" src="https://github.com/user-attachments/assets/0559e5d2-3ca7-403c-a1e2-e2b163aeb786" />
<img width="1246" height="840" alt="image" src="https://github.com/user-attachments/assets/5fa1d38f-fc62-43c4-b51e-6757552600a0" />
<img width="1674" height="926" alt="image" src="https://github.com/user-attachments/assets/a734d58a-f2d0-46b5-bf8e-928d88f82643" />
<img width="1622" height="988" alt="image" src="https://github.com/user-attachments/assets/3b0009a2-e9c7-48d9-9b89-5fc8f8db6eac" />
<img width="1606" height="966" alt="image" src="https://github.com/user-attachments/assets/f4e3f3ef-9beb-456a-ad68-05f9564d53b2" />
<img width="1392" height="878" alt="image" src="https://github.com/user-attachments/assets/a045bcb9-3c00-42ce-bf16-86570ad25952" />
<img width="1968" height="222" alt="image" src="https://github.com/user-attachments/assets/ac4e7510-c043-477c-bee4-7358d265ccf2" />
<img width="1970" height="452" alt="image" src="https://github.com/user-attachments/assets/819e8739-6c6e-4837-a09d-d79bc2af0b3a" />

```python
fruits = ("apple", "banana", "cherry", "strawberry", "raspberry")

(green, yellow, *red) = fruits

print(green)
print(yellow)
print(red)
```
<img width="964" height="368" alt="image" src="https://github.com/user-attachments/assets/67a2151d-0408-408f-ae8c-7c2abe2ba6b2" />
<img width="1976" height="336" alt="image" src="https://github.com/user-attachments/assets/00018c72-21b9-4c79-b321-0e6679de6fe4" />

```python
fruits = ("apple", "mango", "papaya", "pineapple", "cherry")

(green, *tropic, red) = fruits

print(green)
print(tropic)
print(red)
```
<img width="912" height="368" alt="image" src="https://github.com/user-attachments/assets/3dec8ac6-6483-468f-8440-a66d947bb7cd" />
