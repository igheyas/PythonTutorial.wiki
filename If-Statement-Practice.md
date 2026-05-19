# Teacher G

```python
import re

text = "Call me at 555-123-4567 and 041-777-5533 tomorrow."

# The pattern: 3 digits, a hyphen, 3 digits, a hyphen, 4 digits
pattern = r"\d\d\d-\d\d\d-\d\d\d\d"

# Search the text for the pattern
match = re.findall(pattern, text)
print(match)
print(type(match))

if match:
    print("Found a phone number:", match)  # .group() extracts the matched text
else:
    print("No match found.")
```
<img width="1290" height="494" alt="image" src="https://github.com/user-attachments/assets/310fd51e-1b44-4fa3-97a9-2c08e1604787" />

<img width="1772" height="824" alt="image" src="https://github.com/user-attachments/assets/9485fb2e-5cc4-4779-bcec-2b0f331ec570" />
<img width="1714" height="258" alt="image" src="https://github.com/user-attachments/assets/c6a3520b-dd16-4f1d-a09e-10b7b6bfa8c4" />

```python
# The non-Pythonic way (avoid this):
if len(matches) > 0:
    print("Found matches!")
```
<img width="1602" height="228" alt="image" src="https://github.com/user-attachments/assets/2fcbed4c-0d12-44ff-9522-b2ca06841d83" />

```python
# Works for strings
if username:  # True if string is NOT empty

# Works for lists
if shopping_cart:  # True if cart has items

# Works for dictionaries
if user_data:  # True if dictionary has keys
```
<img width="1554" height="110" alt="image" src="https://github.com/user-attachments/assets/984f6fb4-b7d6-4d0e-9d78-1c5c22446018" />

# Teacher CL
<img width="1358" height="528" alt="image" src="https://github.com/user-attachments/assets/84124982-be33-478c-a84b-07c1375c89a4" />
<img width="1358" height="528" alt="image" src="https://github.com/user-attachments/assets/84124982-be33-478c-a84b-07c1375c89a4" />
<img width="1502" height="638" alt="image" src="https://github.com/user-attachments/assets/5612cd3d-a291-4ad6-b242-38115daa0433" />
<img width="464" height="78" alt="image" src="https://github.com/user-attachments/assets/10d37a5c-6e3a-4810-8eaa-e0578f5dce33" />

<img width="1346" height="1040" alt="image" src="https://github.com/user-attachments/assets/2d234342-28f1-4266-829c-b92e13ea1b50" />
<img width="1820" height="992" alt="image" src="https://github.com/user-attachments/assets/64fd47d4-4f45-45ec-9f98-dff001bdb541" />
<img width="1278" height="632" alt="image" src="https://github.com/user-attachments/assets/10f3d714-7fc5-4bfa-b83c-b4f39aa5e730" />
<img width="1416" height="1136" alt="image" src="https://github.com/user-attachments/assets/33eb63bc-83a4-4d30-9986-43d33eedac92" />
<img width="944" height="586" alt="image" src="https://github.com/user-attachments/assets/e38866e2-dbb7-498f-8f59-fd8bc34e6bb7" />
<img width="1290" height="584" alt="image" src="https://github.com/user-attachments/assets/fdc79d63-22bb-4cdc-b105-55107bc8cdac" />
<img width="1112" height="522" alt="image" src="https://github.com/user-attachments/assets/9cdfaba0-6a33-4695-a6f8-ab7b818139f1" />
<img width="1344" height="1056" alt="image" src="https://github.com/user-attachments/assets/8275a462-3042-4c8f-8cc5-beee46abfb3d" />
<img width="1638" height="808" alt="image" src="https://github.com/user-attachments/assets/2439e580-dfe8-46f4-ae41-82b1d3e8ba78" />
