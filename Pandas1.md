Source:  https://www.datacamp.com/tutorial/pandas
<img width="1612" height="1026" alt="image" src="https://github.com/user-attachments/assets/adfc2edd-adba-4fba-b0a1-b7b1d82be728" />
<img width="1594" height="768" alt="image" src="https://github.com/user-attachments/assets/c5b12600-c44a-4b3c-bce4-181815d16ce3" />
<img width="1224" height="186" alt="image" src="https://github.com/user-attachments/assets/af152d92-63eb-455f-9b29-9f4c2108ece5" />
<img width="1572" height="788" alt="image" src="https://github.com/user-attachments/assets/491ab3be-7119-49b5-aae9-9c7f2ad37e76" />
<img width="1484" height="572" alt="image" src="https://github.com/user-attachments/assets/d8da6928-ec7c-453d-943e-05c72b9d46ba" />
<img width="1678" height="616" alt="image" src="https://github.com/user-attachments/assets/d18b6db1-6276-4867-8734-fbe9a7fa2ba9" />
<img width="1550" height="624" alt="image" src="https://github.com/user-attachments/assets/6d22d0d1-2023-4d4a-a232-d39c49592284" />
```python
df = pd.read_csv("diabetes.txt", sep="\s")
```
<img width="1510" height="262" alt="image" src="https://github.com/user-attachments/assets/e4d0ffaf-e730-4874-b111-775cef164b18" />

```python

df = pd.read_excel('diabetes.xlsx')
```
<img width="1552" height="586" alt="image" src="https://github.com/user-attachments/assets/c787aeee-d2e2-4b56-803b-defd4f486a02" />
<img width="1588" height="364" alt="image" src="https://github.com/user-attachments/assets/cc174363-aff3-4e80-986c-b3d810a90c01" />

```python
# Extracting the second sheet since Python uses 0-indexing
df = pd.read_excel('diabetes_multi.xlsx', sheet_name=1)
```
<img width="1612" height="748" alt="image" src="https://github.com/user-attachments/assets/bebee48c-4731-4049-afee-7e0961941b52" />
<img width="1432" height="786" alt="image" src="https://github.com/user-attachments/assets/0bad0a0b-f480-431d-80a1-0e1bdfeee5ee" />
<img width="1492" height="668" alt="image" src="https://github.com/user-attachments/assets/a3552995-bd80-4b02-980f-a2de47685e68" />
<img width="1516" height="656" alt="image" src="https://github.com/user-attachments/assets/63cf06b4-cabb-44ec-a7bc-342db44905bf" />

<img width="1522" height="678" alt="image" src="https://github.com/user-attachments/assets/fd7023d8-12af-4d47-af1a-192d1c1e56ca" />

```python
df.to_csv("diabetes_out.csv", index=False)
```
<img width="1378" height="802" alt="image" src="https://github.com/user-attachments/assets/60795a6d-a760-44d3-8c53-7cecf2a9501a" />
<img width="1518" height="586" alt="image" src="https://github.com/user-attachments/assets/a1386fb6-c1df-4410-9170-354c392e4f8c" />
<img width="1434" height="296" alt="image" src="https://github.com/user-attachments/assets/f23d5140-4baf-4f45-81dc-bd35de86d8e5" />

```python
df.to_csv('diabetes_out.txt', header=df.columns, index=None, sep=' ')
```
<img width="1408" height="704" alt="image" src="https://github.com/user-attachments/assets/7c35b649-915d-4197-91b4-1a1461e45de3" />
<img width="1480" height="400" alt="image" src="https://github.com/user-attachments/assets/34aa525d-61f1-4c30-8e41-978488d47b8f" />
<img width="1424" height="624" alt="image" src="https://github.com/user-attachments/assets/7af68329-ff0c-48ad-8a6d-c5bbadaee060" />

# Viewing Data
<img width="1448" height="682" alt="image" src="https://github.com/user-attachments/assets/159331c3-41c8-43f2-b6f2-a4a3ef8472e1" />

```python
df.head()
```
<img width="1294" height="812" alt="image" src="https://github.com/user-attachments/assets/0938e68a-c3f5-4349-957a-fdc0ed70d71f" />

```python
df.tail(n = 10)
```
<img width="1276" height="694" alt="image" src="https://github.com/user-attachments/assets/a939cff0-89ce-452e-a1b3-02cb1a60744f" />
<img width="1322" height="682" alt="image" src="https://github.com/user-attachments/assets/a5a280fe-e638-40b0-b563-9e8f306e2366" />
