Source:https://www.w3schools.com/python/python_strings.asp

<img width="1612" height="880" alt="image" src="https://github.com/user-attachments/assets/e94c8a37-9efa-4389-88db-151754ac28f5" />

```python
#You can use double or single quotes:

print("Hello")
print('Hello')

```
<img width="1496" height="312" alt="image" src="https://github.com/user-attachments/assets/944f1d0f-716f-40aa-8b27-6cb7f771b574" />

# Quotes inside Quotes
<img width="1652" height="404" alt="image" src="https://github.com/user-attachments/assets/ecd9cd71-c8a3-4bc3-aef8-14a20945c1c1" />
<img width="1594" height="330" alt="image" src="https://github.com/user-attachments/assets/a45f717c-e912-4d61-b0b8-66f3013a1b85" />

```python
print("It's alright")
print("He is called 'Johnny'")
print('He is called "Johnny"')
```
<img width="1692" height="266" alt="image" src="https://github.com/user-attachments/assets/24b8da33-47ff-4d4b-aeb6-6bd1e302e38b" />

# Assign String to a Variable
<img width="1738" height="404" alt="image" src="https://github.com/user-attachments/assets/69024c8d-570b-4d42-9160-6b0dda28b557" />

```python
a = "Hello"
print(a)
```
<img width="1854" height="250" alt="image" src="https://github.com/user-attachments/assets/5b009677-719e-4778-bb10-fefe43e30670" />

# Multiline Strings
<img width="1126" height="444" alt="image" src="https://github.com/user-attachments/assets/f10d888f-c7d7-4a88-9141-f0b12e801ec0" />

```python
a = """Lorem ipsum dolor sit amet,
consectetur adipiscing elit,
sed do eiusmod tempor incididunt
ut labore et dolore magna aliqua."""
print(a)

```
<img width="1806" height="338" alt="image" src="https://github.com/user-attachments/assets/c8be295a-c0ea-48d8-a638-9136df5a930f" />
<img width="654" height="242" alt="image" src="https://github.com/user-attachments/assets/fa24d187-523e-4a7d-a462-5d1f140d680d" />

```python
a = '''Lorem ipsum dolor sit amet,
consectetur adipiscing elit,
sed do eiusmod tempor incididunt
ut labore et dolore magna aliqua.'''
print(a)
```
<img width="1834" height="368" alt="image" src="https://github.com/user-attachments/assets/6d74116e-a088-4d3d-a69d-62af789c383b" />
<img width="1268" height="160" alt="image" src="https://github.com/user-attachments/assets/4293bb51-80f0-41ac-8971-d72e2bcef555" />

# Strings are Arrays
<img width="1744" height="648" alt="image" src="https://github.com/user-attachments/assets/ba528d55-7434-4791-9a28-c72d7fe0e7cb" />

```python
a = "Hello, World!"
print(a[1])

```
<img width="1462" height="336" alt="image" src="https://github.com/user-attachments/assets/06f6ed36-f35a-4e44-b6fc-3723beab5a65" />

#Looping Through a String
<img width="1502" height="466" alt="image" src="https://github.com/user-attachments/assets/49566a8b-4c67-4cd7-9bb3-8bc13fe1c2b4" />

```python
for x in "banana":
  print(x) 

```
<img width="1656" height="428" alt="image" src="https://github.com/user-attachments/assets/21966e2d-3446-4232-bb8c-effbe412be9b" />

# String Length
<img width="1200" height="444" alt="image" src="https://github.com/user-attachments/assets/c5c4dd19-0084-4e3a-ba3d-d403aa150943" />

```python
a = "Hello, World!"
print(len(a))

```
<img width="1390" height="176" alt="image" src="https://github.com/user-attachments/assets/2c25d6cc-13ea-4edf-819d-5d4ff7bd2ad6" />

# Check String

<img width="1514" height="468" alt="image" src="https://github.com/user-attachments/assets/aa55fbd6-5263-4641-92f9-369006f6f48d" />

```python
txt = "The best things in life are free!"
print("free" in txt)
```
<img width="1430" height="328" alt="image" src="https://github.com/user-attachments/assets/299f1bb7-2d53-487f-9e09-347ab2795e8a" />
<img width="954" height="344" alt="image" src="https://github.com/user-attachments/assets/96b0bcbd-6f9f-4d49-bf04-2f505f6a40bb" />

```python
txt = "The best things in life are free!"
if "free" in txt:
  print("Yes, 'free' is present.")
```
<img width="1656" height="208" alt="image" src="https://github.com/user-attachments/assets/91f478ad-951d-497b-8b90-53c592f6dd57" />

# Check If Not
<img width="1590" height="430" alt="image" src="https://github.com/user-attachments/assets/c4a80664-f1a7-4179-86ca-3b175f90af60" />

```python
txt = "The best things in life are free!"
print("expensive" not in txt)

```
<img width="1318" height="236" alt="image" src="https://github.com/user-attachments/assets/476abc02-3b28-4812-bdef-078325845f67" />
<img width="836" height="346" alt="image" src="https://github.com/user-attachments/assets/a1dbc12c-487b-4d68-8fc0-8f90aef59300" />

```python
txt = "The best things in life are free!"
if "expensive" not in txt:
  print("No, 'expensive' is NOT present.")

```
<img width="1744" height="364" alt="image" src="https://github.com/user-attachments/assets/21ee0fd7-656b-4bbd-90a4-be7ee04b8a77" />
