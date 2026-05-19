Source: https://www.w3schools.com/python/python_regex.asp


# Learning
<img width="1778" height="980" alt="image" src="https://github.com/user-attachments/assets/c6f88f24-e27a-4878-88fe-d28f6cdc95e6" />

```python

import re

text = "Call me at 555-123-4567 tomorrow."

# The pattern: 3 digits, a hyphen, 3 digits, a hyphen, 4 digits
pattern = r"\d\d\d-\d\d\d-\d\d\d\d"

# Search the text for the pattern
match = re.search(pattern, text)

if match:
    print("Found a phone number:", match.group())  # .group() extracts the matched text
else:
    print("No match found.")
```
<img width="1406" height="1202" alt="image" src="https://github.com/user-attachments/assets/50377234-acc6-4a74-844b-1a2919f77663" />
<img width="1758" height="622" alt="image" src="https://github.com/user-attachments/assets/02a85110-7c80-40e3-85ac-db6b7d2c4e02" />
<img width="1580" height="716" alt="image" src="https://github.com/user-attachments/assets/33608bfb-9704-49c0-a1a7-adc305a1d0cf" />
<img width="1462" height="508" alt="image" src="https://github.com/user-attachments/assets/84398159-1d8e-4f28-a5bf-4dab2ad3b8f9" />
<img width="1602" height="254" alt="image" src="https://github.com/user-attachments/assets/555fafbc-0b51-42b5-b818-cdb5362b3e4d" />

```python
# Old way: r"\d\d\d-\d\d\d-\d\d\d\d"
# New way:
pattern = r"\d{3}-\d{3}-\d{4}"
```
<img width="1934" height="456" alt="image" src="https://github.com/user-attachments/assets/39b0f814-ea2c-4cbd-9005-3825af7b38a4" />

```python
text = "The elements are ordered 10, 25, 30, and 99."

# Find all groups of 1 or more digits
numbers = re.findall(r"\d+", text)

print(numbers)  # Output: ['10', '25', '30', '99']
```
<img width="1630" height="278" alt="image" src="https://github.com/user-attachments/assets/b10a3b2e-abb0-45e0-8c12-1dcb441514b3" />
<img width="1630" height="278" alt="image" src="https://github.com/user-attachments/assets/d38c4901-b55c-45b8-a68d-5bbe62de8f59" />

```python
text = "Words,  separated; by... stuff."

# Split whenever there is a non-word character (\W is the opposite of \w)
words = re.split(r"\W+", text)

print(words)  # Output: ['Words', 'separated', 'by', 'stuff', '']
```
<img width="1598" height="266" alt="image" src="https://github.com/user-attachments/assets/33482a77-0154-47e9-a36b-c3af741eaa48" />

```python
text = "My password is secret123 and his is password555"

# Replace any sequence of letters and digits with [REDACTED]
clean_text = re.sub(r"\w+\d+", "[REDACTED]", text)

print(clean_text)  # Output: My password is [REDACTED] and his is [REDACTED]
```
<img width="1662" height="372" alt="image" src="https://github.com/user-attachments/assets/fa5fe18a-9210-4c69-8622-71f7ee8dc46f" />

<img width="1474" height="924" alt="image" src="https://github.com/user-attachments/assets/c779c2f3-8b0c-4c0a-a144-062d6a710893" />

<img width="1730" height="586" alt="image" src="https://github.com/user-attachments/assets/3d381fc0-7a17-43f7-831e-a1de253d3887" />
<img width="1854" height="716" alt="image" src="https://github.com/user-attachments/assets/419f0195-5236-45ff-9c32-e4b95b3b0d94" />


```python
import re

text = "Call me at 555-123-4567 tomorrow."

# The pattern: 3 digits, a hyphen, 3 digits, a hyphen, 4 digits
pattern = r"\d\d\d-\d\d\d-\d\d\d\d"

# Search the text for the pattern
match = re.search(pattern, text)
print(match)
if match:
    print("Found a phone number:", match.group())  # .group() extracts the matched text
else:
    print("No match found.")
```
<img width="1492" height="594" alt="image" src="https://github.com/user-attachments/assets/9847757a-0bf2-4ff0-bc8f-7e06cecd9504" />
<img width="1502" height="1086" alt="image" src="https://github.com/user-attachments/assets/96859480-5e65-4ab6-9719-c666bae1887e" />
<img width="1598" height="536" alt="image" src="https://github.com/user-attachments/assets/e6766200-5046-4b99-8b22-c75b13eb7e00" />

```python
import re

text = "Call me at 555-123-4567 and 041-777-553 tomorrow."

# Cleaned up pattern using quantifiers: 
# \d{3,4} means "match between 3 and 4 digits" so it catches both numbers!
pattern = r"\d{3}-\d{3}-\d{3,4}"

# re.findall returns a standard Python list
matches = re.findall(pattern, text)

# A non-empty list evaluates to True!
if matches:
    print("Found phone numbers:", matches) 
    
    print("\nPrinting them one by one:")
    for num in matches:
        print(num)
else:
    print("No match found.")
```
<img width="1324" height="928" alt="image" src="https://github.com/user-attachments/assets/0573b586-325f-45f6-b9f2-60a65d2ae6e9" />
<img width="1284" height="568" alt="image" src="https://github.com/user-attachments/assets/86edf0ab-3d7b-4746-90bb-73ea0426c9ee" />
