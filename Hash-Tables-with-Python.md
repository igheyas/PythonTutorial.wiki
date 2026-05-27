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