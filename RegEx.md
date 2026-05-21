Source: https://www.w3schools.com/python/python_regex.asp

<img width="1462" height="900" alt="image" src="https://github.com/user-attachments/assets/907ff35c-f4c4-4b1f-a4f1-ff2cdbbcf1d5" />
<img width="1572" height="392" alt="image" src="https://github.com/user-attachments/assets/f48dcacf-39ee-46ce-9da4-af8110388176" />
<img width="1240" height="402" alt="image" src="https://github.com/user-attachments/assets/7ba868c9-275e-42c7-bd12-de781e0833d7" />

```python
import re

txt = "The rain in Spain"
x = re.search("^The.*Spain$", txt)
```
<img width="1048" height="290" alt="image" src="https://github.com/user-attachments/assets/60343f25-bf58-43a6-a6ce-e3e131798506" />
<img width="1786" height="480" alt="image" src="https://github.com/user-attachments/assets/794ff8f1-93ae-4953-92b0-8d5bfb26e6ac" />

<img width="1576" height="402" alt="image" src="https://github.com/user-attachments/assets/2cb9df46-8e2a-4ef1-845e-79556dea79ac" />
<img width="1764" height="636" alt="image" src="https://github.com/user-attachments/assets/b01e5b9c-6422-41ad-8b08-51a2a16557dc" />
<img width="1266" height="932" alt="image" src="https://github.com/user-attachments/assets/20038233-aa0e-4ce1-89cb-c272044b588d" />
<img width="1578" height="824" alt="image" src="https://github.com/user-attachments/assets/b57b8817-341c-4ec6-bc6e-eecda07f388b" />
<img width="1462" height="984" alt="image" src="https://github.com/user-attachments/assets/9d9eb572-74bf-4000-acf8-65606500c4b3" />

<img width="1610" height="730" alt="image" src="https://github.com/user-attachments/assets/3aca9942-89c8-4cc7-890a-0bab5030431b" />
<img width="2070" height="1152" alt="image" src="https://github.com/user-attachments/assets/efda2546-93ad-456e-9c64-5415324b0353" />

```python
import re

txt = "The rain in Spain"

#Find all lower case characters alphabetically between "a" and "m":

x = re.findall("[a-m]", txt)
print(x)
```
<img width="1826" height="400" alt="image" src="https://github.com/user-attachments/assets/fcf53755-1e75-4ff8-a14d-a6a652d43399" />

```python
import re

txt = "That will be 59 dollars"

#Find all digit characters:

x = re.findall("\d", txt)
print(x)
```
<img width="1548" height="540" alt="image" src="https://github.com/user-attachments/assets/59f883ef-ade0-4e5a-ae46-f83c279cd689" />

```python
import re

txt = "hello planet"

#Search for a sequence that starts with "he", followed by two (any) characters, and an "o":

x = re.findall("he..o", txt)
print(x)
```
<img width="1622" height="420" alt="image" src="https://github.com/user-attachments/assets/d24d2fe4-bebf-43f5-92b0-7fbb8fb22662" />

```python
import re

txt = "hello planet"

#Check if the string starts with 'hello':

x = re.findall("^hello", txt)
if x:
  print("Yes, the string starts with 'hello'")
else:
  print("No match")

```
<img width="2002" height="424" alt="image" src="https://github.com/user-attachments/assets/aca6e80a-4586-47ed-9354-d0573dd1ec2a" />

```python
import re

txt = "hello planet"

#Check if the string ends with 'planet':

x = re.findall("planet$", txt)
if x:
  print("Yes, the string ends with 'planet'")
else:
  print("No match")

```

<img width="1822" height="424" alt="image" src="https://github.com/user-attachments/assets/04f1104e-0ad6-4a57-b212-291aef14175e" />

```python
import re

txt = "hello planet"

#Search for a sequence that starts with "he", followed by 0 or more  (any) characters, and an "o":

x = re.findall("he.*o", txt)

print(x)
```

<img width="1598" height="492" alt="image" src="https://github.com/user-attachments/assets/05b7bf79-f7a8-4517-81a2-51febfa9f7bd" />

```python
import re

txt = "hello planet"

#Search for a sequence that starts with "he", followed by 0 or more  (any) characters, and an "o":

x = re.findall("he.*o", txt)

print(x)
```
<img width="1454" height="468" alt="image" src="https://github.com/user-attachments/assets/464dccee-78e3-470c-9488-e848f1564266" />

```python
import re

txt = "hello planet"

#Search for a sequence that starts with "he", followed by 0 or 1  (any) character, and an "o":

x = re.findall("he.?o", txt)

print(x)

#This time we got no match, because there were not zero, not one, but two characters between "he" and the "o"
```
<img width="1616" height="548" alt="image" src="https://github.com/user-attachments/assets/7bc34466-8a53-42ad-a8b3-269d954c0ce6" />

```python
import re

txt = "hello planet"

#Search for a sequence that starts with "he", followed excactly 2 (any) characters, and an "o":

x = re.findall("he.{2}o", txt)

print(x)
```
<img width="1638" height="546" alt="image" src="https://github.com/user-attachments/assets/623876c0-d4c0-4c48-9fad-27557eeb131d" />

```python
import re

txt = "The rain in Spain falls mainly in the plain!"

#Check if the string contains either "falls" or "stays":

x = re.findall("falls|stays", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")
```
<img width="1824" height="588" alt="image" src="https://github.com/user-attachments/assets/b3b38f01-d8a1-471d-969d-c59f4c6fd7e2" />

# Flags
<img width="2056" height="1022" alt="image" src="https://github.com/user-attachments/assets/a79ffa06-a4cc-4b4d-8a63-0160454853aa" />

```python
import re

txt = "Åland"

#Find all ASCII matches:
print(re.findall("\w", txt, re.ASCII))

#Without the flag, the example would return all character:
print(re.findall("\w", txt))


#Same result using the shorthand re.A flag:
print(re.findall("\w", txt, re.A))
```
<img width="1776" height="642" alt="image" src="https://github.com/user-attachments/assets/dff96aa6-e9fe-4304-a543-db3ede81e1ca" />

```python
import re

txt = "The rain in Spain"

#Use a case-insensitive search when finding a match for Spain in the text:

print(re.findall("spain", txt, re.DEBUG))
```

<img width="2200" height="852" alt="image" src="https://github.com/user-attachments/assets/6b77e73b-bba8-4cc7-aab9-9897672d34c8" />
<img width="1716" height="726" alt="image" src="https://github.com/user-attachments/assets/ff35670b-30f3-4b39-a980-19efcc45f165" />
<img width="1562" height="812" alt="image" src="https://github.com/user-attachments/assets/d93d0e80-3e0c-402e-a719-255860d3cf4b" />
<img width="1650" height="1044" alt="image" src="https://github.com/user-attachments/assets/6969c009-034e-4f32-b301-e75b4dc1e824" />
<img width="1826" height="1044" alt="image" src="https://github.com/user-attachments/assets/40e7b2ce-66ce-4f9c-a597-df9f82ac6dd4" />
<img width="1698" height="1080" alt="image" src="https://github.com/user-attachments/assets/582d620f-572a-431f-9b58-698888218f3c" />
<img width="1680" height="1084" alt="image" src="https://github.com/user-attachments/assets/2eeb023a-1498-4713-b256-b2a8e6948e40" />
<img width="1490" height="1084" alt="image" src="https://github.com/user-attachments/assets/bc98915c-fc60-436e-b00d-524981a81502" />
<img width="1718" height="692" alt="image" src="https://github.com/user-attachments/assets/59806eb5-aa20-47d9-a2a6-af4a491500c4" />
<img width="1880" height="1040" alt="image" src="https://github.com/user-attachments/assets/8df8e77d-ea95-43ff-888b-42f337aca994" />
<img width="1252" height="852" alt="image" src="https://github.com/user-attachments/assets/93e750b1-3096-4573-af4b-d57c84887b60" />
<img width="1418" height="1202" alt="image" src="https://github.com/user-attachments/assets/07a9c866-2a19-4780-a525-f75d1fe29088" />
<img width="1398" height="934" alt="image" src="https://github.com/user-attachments/assets/692f01a9-ba14-4c07-a368-0f2a949024cb" />
<img width="1098" height="930" alt="image" src="https://github.com/user-attachments/assets/7fb09b81-c450-4040-b7d4-27d35491aacc" />
<img width="1588" height="1058" alt="image" src="https://github.com/user-attachments/assets/0ad5423e-543a-4d5d-98b4-74b7bd22d997" />
<img width="1678" height="666" alt="image" src="https://github.com/user-attachments/assets/2c325c77-cbc3-4bb9-a939-f802314ead6f" />
<img width="1514" height="1062" alt="image" src="https://github.com/user-attachments/assets/bd89a8a0-8afa-411a-89aa-6608144916fd" />
<img width="1146" height="1096" alt="image" src="https://github.com/user-attachments/assets/7db971ee-0dd2-4fb5-80c4-55e734cdacce" />
<img width="1400" height="860" alt="image" src="https://github.com/user-attachments/assets/39338c72-4030-47bd-b5bb-221d42a16fb7" />
<img width="964" height="622" alt="image" src="https://github.com/user-attachments/assets/37131d91-db3e-4568-821b-1802901b3813" />
<img width="1236" height="1120" alt="image" src="https://github.com/user-attachments/assets/828148f9-236c-441b-b11f-8ce9a8dd83ee" />
<img width="968" height="712" alt="image" src="https://github.com/user-attachments/assets/336ddba9-46ea-401b-871d-114543e1dd5d" />
<img width="1344" height="1270" alt="image" src="https://github.com/user-attachments/assets/01af5a19-7fb7-44c4-bbe3-3b55b9cf7ee2" />
<img width="966" height="504" alt="image" src="https://github.com/user-attachments/assets/955beee8-c427-41db-a573-feaeeac14870" />
<img width="1362" height="508" alt="image" src="https://github.com/user-attachments/assets/613b2c9a-2cfc-489d-80dc-c55545656e14" />
<img width="1750" height="876" alt="image" src="https://github.com/user-attachments/assets/0af63ad0-cb2f-47eb-8ae5-0be40de0a4f9" />
<img width="1750" height="1236" alt="image" src="https://github.com/user-attachments/assets/b198ed52-b521-49eb-bc73-4b199d47ef57" />
<img width="1670" height="1042" alt="image" src="https://github.com/user-attachments/assets/d7457954-6d06-4617-9035-17dfe1f1e9c0" />
<img width="1684" height="1084" alt="image" src="https://github.com/user-attachments/assets/2446f252-1534-4f4d-8f07-6bc78375bb01" />
<img width="1062" height="410" alt="image" src="https://github.com/user-attachments/assets/96cb1da4-f5b9-43ba-96b3-47a299c8f419" />
<img width="1708" height="1036" alt="image" src="https://github.com/user-attachments/assets/fdc00eac-7e34-448f-9b52-654d5ee4dc1a" />
<img width="1246" height="782" alt="image" src="https://github.com/user-attachments/assets/7e3ffc2f-6634-44e6-b012-27051c339816" />
<img width="1370" height="1004" alt="image" src="https://github.com/user-attachments/assets/0e48cf60-836b-4cd8-8bdd-85b51c08efc7" />
<img width="1670" height="922" alt="image" src="https://github.com/user-attachments/assets/0f9d9a06-0e6a-4381-ac8a-2581a568f0b9" />
<img width="1156" height="776" alt="image" src="https://github.com/user-attachments/assets/9f59918d-dc5f-4c92-bf3e-0bfd9621b759" />
<img width="1302" height="980" alt="image" src="https://github.com/user-attachments/assets/52b083e1-a0a2-4006-a684-b68de87eed87" />
<img width="1144" height="618" alt="image" src="https://github.com/user-attachments/assets/dee0b915-33db-4ffb-8489-926d1807a450" />

```python
import re

txt = "The rain in Spain"

#Use a case-insensitive search when finding a match for Spain in the text:
print(re.findall("spain", txt, re.IGNORECASE))


#Same result using the shorthand re.I flag:
print(re.findall("spain", txt, re.I))

```
<img width="1468" height="384" alt="image" src="https://github.com/user-attachments/assets/0356a4fd-7d6a-4232-ace6-5fa72513a3f1" />

```python
import re

txt = """There
aint much
rain in 
Spain"""

#Search for the sequence "ain", at the beginning of a line:
print(re.findall("^ain", txt, re.MULTILINE))

#This example would return no matches without the re.MULTILINE flag, because the ^ character without re.MULTILINE only get a match at the very beginning of the text:
print(re.findall("^ain", txt))


#Same result with the shorthand re.M flag:
print(re.findall("^ain", txt, re.M))
```
<img width="1798" height="690" alt="image" src="https://github.com/user-attachments/assets/d4383400-db70-432e-88a4-bf60fa9c6a7a" />

```python
import re

txt = "Åland"

#Find all UNICODE matches:
print(re.findall("\w", txt, re.UNICODE))


#Same result using the shorthand re.U flag:
print(re.findall("\w", txt, re.U))

```

<img width="1732" height="520" alt="image" src="https://github.com/user-attachments/assets/7e48f501-49be-4e71-8d2b-ed8866250104" />

```python
import re

text = "The rain in Spain falls mainly on the plain"

#Find and return words that contains the phrase "ain":

pattern = """
[A-Za-z]* #starts with any letter
ain+      #contains 'ain'
[a-z]*    #followed by any small letter
"""

print(re.findall(pattern, text, re.VERBOSE))

#The example would return nothing without the re.VERBOSE flag
print(re.findall(pattern, text))


#Same result with the shorthand re.X flag:
print(re.findall(pattern, text, re.X))
```
<img width="2060" height="828" alt="image" src="https://github.com/user-attachments/assets/d7a43349-732a-4135-99fe-2bca5e1d27d7" />
<img width="1712" height="796" alt="image" src="https://github.com/user-attachments/assets/57d8975d-7f80-46e5-913f-d11895488a04" />
<img width="1282" height="808" alt="image" src="https://github.com/user-attachments/assets/f768ec5f-6108-4d95-bbb2-1bde7836c9b7" />
<img width="1658" height="656" alt="image" src="https://github.com/user-attachments/assets/ce0f6a3e-6fa0-48e9-a1b2-18d974a26419" />
<img width="1258" height="616" alt="image" src="https://github.com/user-attachments/assets/99d3f84b-11aa-4da4-ace5-aeed2cecc883" />
<img width="1750" height="936" alt="image" src="https://github.com/user-attachments/assets/90b27258-aabe-4f82-af04-1710eb239ce0" />
<img width="1680" height="616" alt="image" src="https://github.com/user-attachments/assets/f5895330-6aef-4949-86d5-563bc12fe60e" />
<img width="1658" height="606" alt="image" src="https://github.com/user-attachments/assets/e92aece6-460d-4808-a50d-65c6596bbf39" />
<img width="1418" height="774" alt="image" src="https://github.com/user-attachments/assets/6f3b88b2-adb3-47fb-866c-0201790e209e" />
<img width="1372" height="898" alt="image" src="https://github.com/user-attachments/assets/4c6d7ab8-450d-49e1-85ae-34f44e0ee85f" />
<img width="1142" height="564" alt="image" src="https://github.com/user-attachments/assets/b19f34c3-4e64-4e4d-ab4f-ad0056e879a5" />
<img width="1588" height="600" alt="image" src="https://github.com/user-attachments/assets/6e6a2a3d-e2b7-4cc5-a776-f5a1d0279e85" />

<img width="1776" height="230" alt="image" src="https://github.com/user-attachments/assets/00d363d3-41cf-4ca9-9ce8-adb387744006" />

<img width="1844" height="1088" alt="image" src="https://github.com/user-attachments/assets/102caba9-7115-4921-a29a-f07063c32dbe" />

```python
import re

txt = "The rain in Spain"

#Check if the string starts with "The":

x = re.findall("\AThe", txt)

print(x)

if x:
  print("Yes, there is a match!")
else:
  print("No match")
```
<img width="1666" height="620" alt="image" src="https://github.com/user-attachments/assets/6f6ba8e1-e475-453e-b633-879d6baca06c" />


```python
import re

txt = "The rain in Spain"

#Check if "ain" is present at the beginning of a WORD:

x = re.findall(r"\bain", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")

```
<img width="1720" height="536" alt="image" src="https://github.com/user-attachments/assets/c300e00a-67bf-4208-af96-ec617bee2a89" />

<img width="1880" height="1018" alt="image" src="https://github.com/user-attachments/assets/da34af60-e1cb-4840-9c50-a2bc5fc90d49" />
<img width="1418" height="970" alt="image" src="https://github.com/user-attachments/assets/62a31423-1318-477c-bb4f-7261f9ed18db" />
<img width="1326" height="794" alt="image" src="https://github.com/user-attachments/assets/b0f7c30e-c2c9-40cf-9214-8841a0252964" />
<img width="1308" height="936" alt="image" src="https://github.com/user-attachments/assets/a4e25a96-61a2-48a9-9dd0-1121e14804da" />
<img width="1050" height="764" alt="image" src="https://github.com/user-attachments/assets/118f2c8c-ea9e-4633-bb8e-d0b5e7d9b1d4" />
<img width="1500" height="626" alt="image" src="https://github.com/user-attachments/assets/84ef89c2-86f3-4ed8-a276-700af88a1cd4" />
<img width="1640" height="768" alt="image" src="https://github.com/user-attachments/assets/97760891-1c73-4d1e-b41b-34f82a25d6c1" />
<img width="1672" height="756" alt="image" src="https://github.com/user-attachments/assets/c3649ada-614a-44e9-b416-9e0928811544" />
<img width="1368" height="896" alt="image" src="https://github.com/user-attachments/assets/ee196ffc-4c80-47a9-bee2-d9784f5aa7ea" />
<img width="878" height="384" alt="image" src="https://github.com/user-attachments/assets/2f3a9117-4a0a-48c0-990e-71e042c004b7" />

```python
import re

txt = """There
aint much
rain in 
Spain"""

#Search for the sequence "ain", at the beginning of a line:
print(re.findall("^ain", txt, re.MULTILINE))

#This example would return no matches without the re.MULTILINE flag, because the ^ character without re.MULTILINE only get a match at the very beginning of the text:
print(re.findall("^ain", txt))


#Same result with the shorthand re.M flag:
print(re.findall("^ain", txt, re.M))

```
<img width="2082" height="784" alt="image" src="https://github.com/user-attachments/assets/a16e28a1-4d34-4a71-bdb8-94a217abe7ea" />

```python
import re

txt = """There aint much rain in Spain"""

#Search for the sequence "ain", at the beginning of a line:
print(re.findall("^ain", txt, re.MULTILINE))

#This example would return no matches without the re.MULTILINE flag, because the ^ character without re.MULTILINE only get a match at the very beginning of the text:
print(re.findall("^ain", txt))


#Same result with the shorthand re.M flag:
print(re.findall("^ain", txt, re.M))

```
<img width="2092" height="652" alt="image" src="https://github.com/user-attachments/assets/61c8d7e0-269a-4bd7-8d42-24fbc2ca307e" />

# Unicode Example

```python

txt = "Åland"

#Find all UNICODE matches:
print(re.findall("\w", txt, re.UNICODE))


#Same result using the shorthand re.U flag:
print(re.findall("\w", txt, re.U))
```
<img width="1736" height="522" alt="image" src="https://github.com/user-attachments/assets/9f7c8fca-3add-4190-8696-dd975bdf66c5" />

# Special Sequences \B

```python
import re

txt = "The rain in Spain"

#Check if "ain" is present, but NOT at the beginning of a word:

x = re.findall(r"\Bain", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")

```

<img width="1912" height="648" alt="image" src="https://github.com/user-attachments/assets/8014ccba-a0a3-41a0-9156-d202577364e3" />

# Special Sequences: r"ain\B"


```python
import re

txt = "The rain in Spain"

#Check if "ain" is present, but NOT at the end of a word:

x = re.findall(r"ain\B", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")
```
<img width="1590" height="560" alt="image" src="https://github.com/user-attachments/assets/1de818b1-2f2a-4daa-a913-3148d99698fb" />

# Specual Sequence \d

```python
import re

txt = "The rain in Spain"

#Check if the string contains any digits (numbers from 0-9):

x = re.findall("\d", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")
```
<img width="1384" height="580" alt="image" src="https://github.com/user-attachments/assets/acc55f3d-4225-4c6d-a9cc-54ab78162d6d" />

# Special Sequence \D

```python
import re

txt = "The rain in Spain"

#Return a match at every no-digit character:

x = re.findall("\D", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")
```
<img width="2474" height="578" alt="image" src="https://github.com/user-attachments/assets/06088e79-600f-44bb-8d4d-d23af86f0fad" />

# Special sequence \s

```python
import re

txt = "The rain in Spain"

#Return a match at every white-space character:

x = re.findall("\s", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")
```
<img width="1880" height="512" alt="image" src="https://github.com/user-attachments/assets/a8c4edd9-59f1-4ecd-864f-5d3f5fe1ef38" />

# Special Sequence: \S

```python
import re

txt = "The rain in Spain"

#Return a match at every NON white-space character:

x = re.findall("\S", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")

```
<img width="2294" height="538" alt="image" src="https://github.com/user-attachments/assets/e66a6cd2-c657-45a0-916a-101f2314502f" />

# Special Sequence: \w

```python
import re

txt = "The rain in Spain"

#Return a match at every word character (characters from a to Z, digits from 0-9, and the underscore _ character):

x = re.findall("\w", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")

```
<img width="2242" height="564" alt="image" src="https://github.com/user-attachments/assets/e70fbd57-6817-4f3e-a376-ea38a4c00d62" />

# Special Sequence: \W

```python
import re

txt = "The rain in Spain"

#Return a match at every NON word character (characters NOT between a and Z. Like "!", "?" white-space etc.):

x = re.findall("\W", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")

```
<img width="2032" height="516" alt="image" src="https://github.com/user-attachments/assets/8995ea62-718b-4d70-9b21-d587adbc848d" />

# Special Sequence: \Z

```python
import re

txt = "The rain in Spain"

#Check if the string ends with "Spain":

x = re.findall("Spain\Z", txt)

print(x)

if x:
  print("Yes, there is a match!")
else:
  print("No match")
```
<img width="1788" height="534" alt="image" src="https://github.com/user-attachments/assets/7a044bfe-3d46-4e22-9083-b13c3865dde8" />

# Sets
<img width="1788" height="836" alt="image" src="https://github.com/user-attachments/assets/427d14a7-2bbd-47e8-972b-0d7976eab48a" />

# Sets [arn]
```python
import re

txt = "The rain in Spain"

#Check if the string has any a, r, or n characters:

x = re.findall("[arn]", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")
```
<img width="1732" height="590" alt="image" src="https://github.com/user-attachments/assets/764c814d-42b2-4c63-b679-1f7e187d81e0" />

# Sets [a-n]

```python
import re

txt = "The rain in Spain"

#Check if the string has any characters between a and n:

x = re.findall("[a-n]", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")
```
<img width="2050" height="608" alt="image" src="https://github.com/user-attachments/assets/f6fa0538-92e7-4e38-a675-196c49f1b355" />

# Sets[^arn]

```python
import re

txt = "The rain in Spain"

#Check if the string has other characters than a, r, or n:

x = re.findall("[^arn]", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")

```
<img width="2148" height="446" alt="image" src="https://github.com/user-attachments/assets/05b7cf29-7769-4b82-b9bb-d22d0a352883" />

# Set [0123]

```python
import re

txt = "The rain in Spain"

#Check if the string has any 0, 1, 2, or 3 digits:

x = re.findall("[0123]", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")
```
<img width="1522" height="562" alt="image" src="https://github.com/user-attachments/assets/141c47cb-7d14-4226-9c9c-76e2a2a65476" />

# Sets [0-9]

```python
import re

txt = "8 times before 11:45 AM"

#Check if the string has any digits:

x = re.findall("[0-9]", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")
```
<img width="1748" height="484" alt="image" src="https://github.com/user-attachments/assets/2426e5a3-5d11-489c-8e8a-f8a982debb95" />

# Set [0-5][0-9]

```python
import re

txt = "8 times before 11:45 AM"

#Check if the string has any two-digit numbers, from 00 to 59:

x = re.findall("[0-5][0-9]", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")
```
<img width="1750" height="520" alt="image" src="https://github.com/user-attachments/assets/b52ac8e6-8b12-441f-9cc2-2709460a39ed" />

# Set [a-zA-Z]

```python
import re

txt = "8 times before 11:45 AM"

#Check if the string has any characters from a to z lower case, and A to Z upper case:

x = re.findall("[a-zA-Z]", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")
```
<img width="2382" height="512" alt="image" src="https://github.com/user-attachments/assets/691d6b2a-0fcb-4142-9f43-f40e7038e476" />

```python
import re

txt = "8 times before 11:45 AM"

#Check if the string has any + characters:

x = re.findall("[+]", txt)

print(x)

if x:
  print("Yes, there is at least one match!")
else:
  print("No match")

```
<img width="1492" height="516" alt="image" src="https://github.com/user-attachments/assets/6b4c6c06-75b2-4795-a021-c68a517c231d" />

# The findall() Function
<img width="792" height="336" alt="image" src="https://github.com/user-attachments/assets/021c84f7-d512-490e-85b6-ee57dbab8e46" />

```python
import re

txt = "The rain in Spain"
x = re.findall("ai", txt)
print(x)
```
<img width="746" height="332" alt="image" src="https://github.com/user-attachments/assets/a815ef49-6651-4bd9-9add-de5c0fc8d2ef" />
<img width="912" height="338" alt="image" src="https://github.com/user-attachments/assets/56b58560-6bb2-4609-b8b2-9b761c8af9a9" />

```python
import re

txt = "The rain in Spain"
x = re.findall("Portugal", txt)
print(x)

```
<img width="914" height="292" alt="image" src="https://github.com/user-attachments/assets/18428f98-85eb-4fb6-84ed-5da08f375c5b" />

# The search() Function
<img width="1266" height="428" alt="image" src="https://github.com/user-attachments/assets/c84abff0-5e4f-417c-b01d-e703b96b0ff8" />

```python
import re

txt = "The rain in Spain"
x = re.search("\s", txt)

print("The first white-space character is located in position:", x.start())
```
<img width="1330" height="450" alt="image" src="https://github.com/user-attachments/assets/404cf8ab-576e-46a2-bfc1-f095ffe90238" />

```python
import re

txt = "The rain in Spain"
x = re.search("\s", txt)

print("The first white-space character is located in position:", x.start()) 

```
<img width="2102" height="424" alt="image" src="https://github.com/user-attachments/assets/84add99f-6ee0-4540-83cc-489f40773619" />
<img width="770" height="288" alt="image" src="https://github.com/user-attachments/assets/b6df0188-7273-4df5-87b1-21c3f8bec904" />

<img width="1370" height="440" alt="image" src="https://github.com/user-attachments/assets/b4ff22c4-7e95-4f53-bb37-249cf2732ae9" />

<img width="1562" height="752" alt="image" src="https://github.com/user-attachments/assets/b9ea514f-d67d-441e-9310-62683a99c080" />

```python
x = re.search("\s", txt)

```
<img width="1578" height="928" alt="image" src="https://github.com/user-attachments/assets/053d35a0-0e05-4525-a02b-a0b3e16a3070" />
<img width="1378" height="970" alt="image" src="https://github.com/user-attachments/assets/91924e34-e00b-42dc-a8a1-fdad7b1cd778" />

```python
x = re.search(r"\s", txt)

```
<img width="1206" height="314" alt="image" src="https://github.com/user-attachments/assets/b5931e45-a6c9-4f92-b2f8-fdc7f02ad984" />
<img width="1174" height="506" alt="image" src="https://github.com/user-attachments/assets/ebe38183-ea54-44b9-b741-dc87d17960c1" />

```python
x = re.search(r"\s", txt)

```
<img width="1434" height="1038" alt="image" src="https://github.com/user-attachments/assets/4887acfb-640f-4205-9d6d-887928a02bd3" />

```python
import re

txt = "The rain in Spain"
x = re.search("Portugal", txt)
print(x)
```
<img width="808" height="262" alt="image" src="https://github.com/user-attachments/assets/94ee70a1-165a-495a-8d9f-5eac2fcdafbe" />
<img width="612" height="270" alt="image" src="https://github.com/user-attachments/assets/967c5325-7cbd-45e6-9c5e-f3fc91e5cd16" />

# Split function
<img width="1000" height="338" alt="image" src="https://github.com/user-attachments/assets/bbae566a-122c-4bb8-bf65-892e266c8420" />

```python
import re

txt = "The rain in Spain"
x = re.split("\s", txt)
print(x)
```
<img width="694" height="262" alt="image" src="https://github.com/user-attachments/assets/d0c2502a-c150-4f0d-924f-d9a6a5937bd7" />
<img width="1182" height="258" alt="image" src="https://github.com/user-attachments/assets/a9926dee-36ff-4e9e-ab91-6c19d075a234" />

```python
import re

txt = "The rain in Spain"
x = re.split("\s", txt, 1)
print(x)
```
<img width="592" height="258" alt="image" src="https://github.com/user-attachments/assets/abb2b701-995f-488a-a3e0-41f7f7346426" />

# The Sub() function
<img width="872" height="354" alt="image" src="https://github.com/user-attachments/assets/65f0af3a-391c-499b-a4cf-db7fcc47aa2f" />

```python
import re

txt = "The rain in Spain"
x = re.sub(r"\s", "9", txt)
print(x)
```
<img width="938" height="282" alt="image" src="https://github.com/user-attachments/assets/c0e530f3-8b76-4f25-beca-15e1d4326324" />
<img width="1148" height="272" alt="image" src="https://github.com/user-attachments/assets/15bff04e-c30e-4bc4-9412-13919afe1464" />

```python
import re

txt = "The rain in Spain"
x = re.sub(r"\s", "9", txt, 2)
print(x)
```
<img width="584" height="260" alt="image" src="https://github.com/user-attachments/assets/61e4d9b7-e984-4375-98bd-e04f5f946f6d" />

# Match Object
<img width="1158" height="534" alt="image" src="https://github.com/user-attachments/assets/e43ebfe7-342e-41ea-9da6-b91ec9b6c6bb" />

```python
import re

txt = "The rain in Spain"
x = re.search("ai", txt)
print(x) #this will print an object
```
<img width="888" height="284" alt="image" src="https://github.com/user-attachments/assets/76c343ad-a249-4f76-ba1a-7c1907282147" />
<img width="1574" height="492" alt="image" src="https://github.com/user-attachments/assets/b2fc7dbc-5612-480c-ad77-623c0fa0f401" />

```python
import re

txt = "The rain in Spain"
x = re.search(r"\bS\w+", txt)
print(x.span())
```
<img width="634" height="284" alt="image" src="https://github.com/user-attachments/assets/fba24fa6-10c0-40c0-8a6f-e602153edbb9" />
<img width="1576" height="986" alt="image" src="https://github.com/user-attachments/assets/3d59970e-2100-4050-8920-efdd0d5a80f9" />
<img width="1406" height="774" alt="image" src="https://github.com/user-attachments/assets/b24490f4-b3b0-42ba-97be-ad84af939acb" />
<img width="868" height="656" alt="image" src="https://github.com/user-attachments/assets/0da8ecbf-eeb5-4471-8b60-b7cf8074a09b" />
<img width="1586" height="910" alt="image" src="https://github.com/user-attachments/assets/ce1098c2-1e83-42c4-923f-785c6cb2c8bb" />
<img width="1248" height="700" alt="image" src="https://github.com/user-attachments/assets/9eb3c717-e78e-41e4-b8fe-14ae5473b236" />
<img width="1338" height="878" alt="image" src="https://github.com/user-attachments/assets/9d9d619f-86ac-4b52-8647-2080a6a8c0da" />
<img width="1514" height="1102" alt="image" src="https://github.com/user-attachments/assets/4885f9b0-5f00-41c6-8f82-53f89d2da538" />
<img width="520" height="170" alt="image" src="https://github.com/user-attachments/assets/3742e002-de47-4a51-aaeb-0a1249f4fb48" />

```python
import re

txt = "The rain in Spain"
x = re.search(r"\bS\w+", txt)
print(x.string)
```
<img width="694" height="284" alt="image" src="https://github.com/user-attachments/assets/f6811fc4-497b-4678-9854-f8b42724bc5a" />
<img width="966" height="232" alt="image" src="https://github.com/user-attachments/assets/a5437a92-cbad-408a-bb79-964115faa36c" />

```python
import re

txt = "The rain in Spain"
x = re.search(r"\bS\w+", txt)
print(x.group())
```
<img width="694" height="266" alt="image" src="https://github.com/user-attachments/assets/53816cd9-a964-43b5-aed0-372fa520b4cb" />
<img width="1134" height="214" alt="image" src="https://github.com/user-attachments/assets/624a5594-2bc2-44e6-acdc-0d733ac24f50" />

# Learning~~~~~~~~~~~~~~~~~~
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

# Teacher CH:
<img width="1774" height="922" alt="image" src="https://github.com/user-attachments/assets/7b64b0bf-ea55-49ae-b32f-5b95046f0802" />
<img width="804" height="760" alt="image" src="https://github.com/user-attachments/assets/00351195-8f41-49aa-95ef-cc5865a074a8" />
<img width="712" height="452" alt="image" src="https://github.com/user-attachments/assets/75e937aa-80ca-4524-8764-6cf7359d9d8e" />
<img width="756" height="132" alt="image" src="https://github.com/user-attachments/assets/584ed8dd-07fb-456d-b857-c29ed9d62dab" />

```python
import re

text = "My age is 40"

result = re.search("40", text)

print(result)
```
<img width="714" height="460" alt="image" src="https://github.com/user-attachments/assets/1039303e-9ece-4b55-aec2-5457756f8f07" />
<img width="714" height="460" alt="image" src="https://github.com/user-attachments/assets/1039303e-9ece-4b55-aec2-5457756f8f07" />
<img width="898" height="350" alt="image" src="https://github.com/user-attachments/assets/b5aa1520-7b3f-4d06-b246-8cebc5cbac19" />
<img width="812" height="182" alt="image" src="https://github.com/user-attachments/assets/76542752-96a1-4940-a8aa-b1b654730f7c" />

```python
print(result.group())
```
<img width="978" height="250" alt="image" src="https://github.com/user-attachments/assets/674543ff-95b9-4f18-98b2-55ffde5ffa6e" />
<img width="1400" height="818" alt="image" src="https://github.com/user-attachments/assets/7e1935c2-df01-4ee9-9393-ae7c4dfe2be7" />
<img width="1196" height="472" alt="image" src="https://github.com/user-attachments/assets/ae054007-bd59-40eb-a589-9bc04304beda" />

```python
import re

text = "abc 123 xyz 456"

print(re.findall(r"\d", text))
```
<img width="1066" height="276" alt="image" src="https://github.com/user-attachments/assets/f0ba0b35-8dda-42c5-bb66-cfdc05ef79f9" />
<img width="1262" height="946" alt="image" src="https://github.com/user-attachments/assets/f870e91c-856e-4764-9800-a01fbc622262" />
<img width="1096" height="968" alt="image" src="https://github.com/user-attachments/assets/45c57db0-efee-402b-b932-1874405d0802" />
<img width="1276" height="848" alt="image" src="https://github.com/user-attachments/assets/59de0e4c-f7fd-454e-b942-29344bf6f1c0" />
<img width="540" height="160" alt="image" src="https://github.com/user-attachments/assets/08cc36b1-f267-42b0-98fb-23cf9782b353" />

```python
text = "Hello 123"

print(re.findall(r"\w", text))
```
<img width="836" height="286" alt="image" src="https://github.com/user-attachments/assets/4b7d061d-2fbb-4008-ba4c-1a078312430e" />
<img width="1394" height="794" alt="image" src="https://github.com/user-attachments/assets/349cef3b-e1b9-431e-badb-6ceaeb78d1de" />
<img width="486" height="174" alt="image" src="https://github.com/user-attachments/assets/a3044987-bcb6-4b40-a753-0e591d5417ef" />

```python
text = "111 22 3333"

print(re.findall(r"\d{2}", text))
```
<img width="960" height="932" alt="image" src="https://github.com/user-attachments/assets/3a4602ca-db07-4da3-963c-b70f1be51efe" />
<img width="1176" height="764" alt="image" src="https://github.com/user-attachments/assets/6a9fbdff-2f1c-4aae-9cf2-db207affcdc1" />
<img width="864" height="878" alt="image" src="https://github.com/user-attachments/assets/dc041197-38ce-4147-87ba-74c46e786257" />
<img width="1228" height="908" alt="image" src="https://github.com/user-attachments/assets/b73e181e-d4fc-49c9-8170-2fa5c8668e66" />
<img width="1212" height="904" alt="image" src="https://github.com/user-attachments/assets/f12d6131-3818-4193-a91d-732c7af87c4b" />
<img width="716" height="904" alt="image" src="https://github.com/user-attachments/assets/c0235829-887a-49a1-a3ec-e72d6bc27f17" />
<img width="926" height="858" alt="image" src="https://github.com/user-attachments/assets/133f3f92-573e-4b95-bf68-4d52b0dff288" />
<img width="618" height="142" alt="image" src="https://github.com/user-attachments/assets/84b4ea83-ae65-45cd-a760-67afa7f6c111" />

```python
text = "apple,banana;orange"

print(re.split(r"[,;]", text))
```
<img width="762" height="292" alt="image" src="https://github.com/user-attachments/assets/86f11d88-772c-4e9b-8f56-69e7c803ad33" />

```python
text = "My number is 12345"

print(re.sub(r"\d", "*", text))
```
<img width="658" height="262" alt="image" src="https://github.com/user-attachments/assets/25e7f421-d2a2-444f-9c9e-9163ae4ff047" />
<img width="590" height="348" alt="image" src="https://github.com/user-attachments/assets/9624e13a-0bcc-4b25-a158-9883fbd94202" />

```python
text = "2026-05-18"

match = re.search(r"(\d{4})-(\d{2})-(\d{2})", text)

print(match.group(1))
print(match.group(2))
print(match.group(3))
```
<img width="816" height="478" alt="image" src="https://github.com/user-attachments/assets/b1a64e6b-ccbc-42eb-9e47-dec2e9ee281b" />
<img width="830" height="982" alt="image" src="https://github.com/user-attachments/assets/850eddb7-4cf8-4c88-baf4-a479f0a4ba2e" />
<img width="1084" height="1142" alt="image" src="https://github.com/user-attachments/assets/b087195d-9f10-4ed9-b7fc-0317b70b5997" />
<img width="1290" height="914" alt="image" src="https://github.com/user-attachments/assets/9ec5d824-5b5e-47de-9620-b1068f4ccb70" />
<img width="854" height="1000" alt="image" src="https://github.com/user-attachments/assets/e9ff6114-0d79-4d5f-8131-91e084b6bb85" />
<img width="702" height="890" alt="image" src="https://github.com/user-attachments/assets/43d64d04-a36a-4f95-bb42-e266b3663886" />
<img width="1270" height="926" alt="image" src="https://github.com/user-attachments/assets/d605979a-d1fa-4286-82e4-3be458ae54b5" />
<img width="1124" height="1156" alt="image" src="https://github.com/user-attachments/assets/b52c61ac-555c-4047-8988-881cffdf3ede" />
<img width="1644" height="1220" alt="image" src="https://github.com/user-attachments/assets/1343ed92-5c76-4439-b730-61058852cf2c" />
<img width="1220" height="976" alt="image" src="https://github.com/user-attachments/assets/e6a7e4ef-336b-490d-9e78-638af4ddac9a" />
<img width="1202" height="876" alt="image" src="https://github.com/user-attachments/assets/e434f072-71fc-4b67-b3d5-b390b77856b7" />
<img width="1720" height="620" alt="image" src="https://github.com/user-attachments/assets/4265066d-b0ae-4096-af47-d50ffdc6fa59" />

<img width="1660" height="904" alt="image" src="https://github.com/user-attachments/assets/a5f1c575-c55a-4eaa-b9ab-13da17c468b6" />

<img width="1422" height="988" alt="image" src="https://github.com/user-attachments/assets/8b7b2649-b2e5-49d6-a31e-f3be1c9ead46" />
<img width="1252" height="1232" alt="image" src="https://github.com/user-attachments/assets/4f8fb88d-bf8c-43eb-b735-be596da8348a" />
<img width="1432" height="782" alt="image" src="https://github.com/user-attachments/assets/eb585331-3ed6-48b4-9881-f2cce1c382c6" />
<img width="1446" height="792" alt="image" src="https://github.com/user-attachments/assets/fe889777-b920-414a-9cd7-f57d05a308dd" />
<img width="1774" height="688" alt="image" src="https://github.com/user-attachments/assets/bef18344-4f70-43a9-922f-c0eaeae16d5d" />
<img width="900" height="526" alt="image" src="https://github.com/user-attachments/assets/177ec03a-7918-43f4-a42c-e4a812944f4f" />
<img width="1604" height="548" alt="image" src="https://github.com/user-attachments/assets/5ceaa2cd-c64d-469b-a892-c8be3e94d84b" />
<img width="1730" height="870" alt="image" src="https://github.com/user-attachments/assets/a4a99f66-465e-4b09-9341-b78d2a889be5" />
<img width="1200" height="852" alt="image" src="https://github.com/user-attachments/assets/bd906336-d786-4fc2-a167-d012e3df1907" />
<img width="1244" height="900" alt="image" src="https://github.com/user-attachments/assets/a80b41ee-cc9d-4203-a112-0439280c651e" />
<img width="1668" height="920" alt="image" src="https://github.com/user-attachments/assets/d538ec3b-a21e-4c07-a701-5be0e3338fd4" />
