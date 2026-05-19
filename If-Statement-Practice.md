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
<img width="1690" height="790" alt="image" src="https://github.com/user-attachments/assets/87d0a031-97a8-4788-8dc1-cf920537ce81" />
<img width="1386" height="734" alt="image" src="https://github.com/user-attachments/assets/a627ed4b-f5bc-4918-9a6d-fa8461fd9ab2" />
<img width="1118" height="496" alt="image" src="https://github.com/user-attachments/assets/efaa3e0b-dd9a-44db-8e7f-6e759d2d1267" />
<img width="1866" height="856" alt="image" src="https://github.com/user-attachments/assets/7919652c-42c4-40ae-b68c-50ed2e24aff8" />
<img width="1256" height="478" alt="image" src="https://github.com/user-attachments/assets/bfc218b3-d924-427a-a489-65b019d18d43" />
<img width="1426" height="678" alt="image" src="https://github.com/user-attachments/assets/c9e84b7b-de60-4dfc-9e92-9c9fa8a9a3f6" />
<img width="1354" height="504" alt="image" src="https://github.com/user-attachments/assets/782d18a0-b1e1-42ca-873b-354d7484eff3" />
<img width="1306" height="794" alt="image" src="https://github.com/user-attachments/assets/76a0ff4b-c5c0-4fec-bc90-a0523be87849" />
<img width="1182" height="234" alt="image" src="https://github.com/user-attachments/assets/cba9df37-b01d-47c5-9925-2b5bf6bb77b2" />

Note: you can use more than one dot

```python
import re
re.search(r"a..c", "abdcm hbc ttty amc")
```
<img width="886" height="196" alt="image" src="https://github.com/user-attachments/assets/fe0ea329-4f38-45b8-87fe-7b2125c7102b" />
<img width="1662" height="816" alt="image" src="https://github.com/user-attachments/assets/e91ba93b-b3ab-416f-8761-22d0613ecdbf" />
<img width="1154" height="630" alt="image" src="https://github.com/user-attachments/assets/16479fe1-ba74-497e-a694-9ac605fb370c" />
<img width="1326" height="518" alt="image" src="https://github.com/user-attachments/assets/4dc41e96-b1fd-499e-90cc-49ab664e95c9" />
<img width="1496" height="604" alt="image" src="https://github.com/user-attachments/assets/a7dd7b78-0564-4daf-9955-178c0fdb7b37" />
<img width="1452" height="594" alt="image" src="https://github.com/user-attachments/assets/5dfe6fb2-72c7-47fc-8e93-c2b9d67ad647" />
<img width="1606" height="878" alt="image" src="https://github.com/user-attachments/assets/0333f5a5-24a3-489b-b88e-7c3d3434a98f" />
<img width="1504" height="1014" alt="image" src="https://github.com/user-attachments/assets/996f9bcd-c36b-4d71-92b6-4a853397cff1" />
<img width="1540" height="742" alt="image" src="https://github.com/user-attachments/assets/7a90fb2a-7590-40cc-98dc-03f0b67c3c8a" />
<img width="1584" height="590" alt="image" src="https://github.com/user-attachments/assets/fd9baf2c-79a5-4724-a5bc-42502dcb1765" />
<img width="1354" height="890" alt="image" src="https://github.com/user-attachments/assets/2ee7f64a-c2c1-495a-bb3d-1c7157104ee1" />
<img width="1294" height="214" alt="image" src="https://github.com/user-attachments/assets/770d4837-3820-4104-a7b7-f62cbd6c14f9" />
<img width="1760" height="796" alt="image" src="https://github.com/user-attachments/assets/c1c5b7e3-caee-41eb-b20e-9b3ca058386b" />

```python
re.search(pattern, string)
```
<img width="700" height="132" alt="image" src="https://github.com/user-attachments/assets/e79d5fc1-d83d-4487-a113-54380529369a" />

```python
import re

text = "My name is Emil and Emil is 25"

result = re.search(r"Emil", text)
print(result)
→ <re.Match object; span=(11, 15), match='Emil'>
```
<img width="1386" height="248" alt="image" src="https://github.com/user-attachments/assets/9c2f9c36-6132-460b-99ac-888a7d2a845f" />

```python
# Outcome 1 — match found
result = re.search(r"Emil", "My name is Emil")
print(result)          → <re.Match object...>
print(result.group())  → "Emil"   ✅

# Outcome 2 — no match
result = re.search(r"John", "My name is Emil")
print(result)          → None   ❌

# Outcome 3 — checking safely
result = re.search(r"Emil", "My name is Emil")
if result:
    print("Found:", result.group())
else:
    print("Not found")
```
<img width="706" height="110" alt="image" src="https://github.com/user-attachments/assets/9b9dbf23-2236-4435-a76f-3893614557cd" />

```python
text = "cat bat rat"

# Pattern at START
re.search(r"cat", text)   → match='cat'  ✅

# Pattern in MIDDLE
re.search(r"bat", text)   → match='bat'  ✅

# Pattern at END
re.search(r"rat", text)   → match='rat'  ✅
```
<img width="1322" height="280" alt="image" src="https://github.com/user-attachments/assets/b6e91fa4-a653-4dd8-b03d-ef5374a94577" />

```python
text = "My phone is 07123456789"
result = re.search(r"\d+", text)

result.group()   → "07123456789"   # matched text
result.start()   → 12             # start position
result.end()     → 23             # end position
result.span()    → (12, 23)       # both as tuple
```
<img width="630" height="134" alt="image" src="https://github.com/user-attachments/assets/927124ca-4b2e-49bc-898b-9d78edbba558" />

```python
# Find first number
re.search(r"\d+", "I am 25 and weight 70kg").group()
→ "25"   # first number only!

# Find first email
re.search(r"\w+@\w+\.\w+", "contact me at test@gmail.com please").group()
→ "test@gmail.com"

# Find first word starting with capital
re.search(r"[A-Z]\w+", "hello World how Are you").group()
→ "World"   # first capital word!

# Find first date pattern
re.search(r"\d{2}/\d{2}/\d{4}", "born 15/03/1990 today 19/05/2026").group()
→ "15/03/1990"   # first date!
```

<img width="1426" height="556" alt="image" src="https://github.com/user-attachments/assets/c3b1b04f-cb25-48e2-a284-d97087b1725a" />
<img width="1038" height="160" alt="image" src="https://github.com/user-attachments/assets/b84744e6-63bf-4892-9a85-738b1b919f77" />

```python
# ❌ Dangerous — crashes if no match!
result = re.search(r"John", "My name is Emil")
print(result.group())   # AttributeError: 'NoneType' has no attribute 'group'

# ✅ Safe way:
result = re.search(r"John", "My name is Emil")
if result:
    print(result.group())
else:
    print("Not found")
```
<img width="1726" height="992" alt="image" src="https://github.com/user-attachments/assets/c444b94e-b460-4abe-bdcd-8462d50b85ae" />
<img width="1822" height="1012" alt="image" src="https://github.com/user-attachments/assets/f3d02200-df5d-4593-b8fc-0a7464e6e743" />
<img width="1208" height="630" alt="image" src="https://github.com/user-attachments/assets/1dae8f75-8d96-4cb0-9ff8-a141488890a1" />
<img width="1328" height="830" alt="image" src="https://github.com/user-attachments/assets/5952bfe9-db06-4f94-a0a9-cbcbb38c1538" />
<img width="1254" height="1010" alt="image" src="https://github.com/user-attachments/assets/3f6d5f40-ec55-453d-a7a7-9a8037e88ca3" />
<img width="1428" height="770" alt="image" src="https://github.com/user-attachments/assets/82ffe81f-1d35-4d8c-ba58-24e367f08cad" />
<img width="1854" height="622" alt="image" src="https://github.com/user-attachments/assets/224941b5-df41-40db-9576-3bb966cdf1a1" />
<img width="1424" height="690" alt="image" src="https://github.com/user-attachments/assets/8812d8e6-b90d-487a-af77-adf3c43d1eff" />
<img width="1314" height="724" alt="image" src="https://github.com/user-attachments/assets/9ad8b8de-2cd0-479a-92f9-9624e2c88a5d" />
<img width="1442" height="624" alt="image" src="https://github.com/user-attachments/assets/76a73421-9b43-4021-90ea-dbd5c43c1142" />
<img width="1020" height="396" alt="image" src="https://github.com/user-attachments/assets/d0a8d093-3b62-4d8f-9d11-cc4c839b187b" />
<img width="1386" height="706" alt="image" src="https://github.com/user-attachments/assets/0d08aa4f-f28d-44af-a1e0-90335608d792" />
<img width="1512" height="598" alt="image" src="https://github.com/user-attachments/assets/4cf06c7e-1220-406e-9456-594d663d78fb" />
<img width="1780" height="684" alt="image" src="https://github.com/user-attachments/assets/4ceedcb4-b671-48c7-b8c1-3c69ca577f32" />
<img width="590" height="104" alt="image" src="https://github.com/user-attachments/assets/fafc4e15-767f-4182-825f-c5c6ee972324" />

```python
# UK postcode pattern
re.search(r"[A-Z]{1,2}\d{1,2}", "SW1A 2AA")  → "SW1"

# Password — at least 8 characters
re.search(r"\w{8,}", "mypassword")   → "mypassword" ✅
re.search(r"\w{8,}", "pass")         → None ❌

# Date pattern DD/MM/YYYY
re.search(r"\d{2}/\d{2}/\d{4}", "15/03/1990")  → "15/03/1990" ✅
```
<img width="1352" height="656" alt="image" src="https://github.com/user-attachments/assets/999727d6-0ee3-4278-a5f2-2e1c5520cf02" />
