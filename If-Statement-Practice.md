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
