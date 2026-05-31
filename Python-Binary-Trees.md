Source: https://www.w3schools.com/python/python_dsa_binarytrees.asp
<img width="1314" height="602" alt="image" src="https://github.com/user-attachments/assets/50231866-6578-429a-9995-a382cb7d2266" />
<img width="1928" height="642" alt="image" src="https://github.com/user-attachments/assets/30abb21d-73d8-4276-aeac-5ba371f126e4" />
<img width="2000" height="960" alt="image" src="https://github.com/user-attachments/assets/9eb0d364-6336-4c40-ba51-11cccb0b5537" />
<img width="902" height="232" alt="image" src="https://github.com/user-attachments/assets/44e4fe9f-c546-4e1e-9a12-eeeec8f601df" />

```python
class TreeNode:
  def __init__(self, data):
    self.data = data
    self.left = None
    self.right = None

root = TreeNode('R')
nodeA = TreeNode('A')
nodeB = TreeNode('B')
nodeC = TreeNode('C')
nodeD = TreeNode('D')
nodeE = TreeNode('E')
nodeF = TreeNode('F')
nodeG = TreeNode('G')

root.left = nodeA
root.right = nodeB

nodeA.left = nodeC
nodeA.right = nodeD

nodeB.left = nodeE
nodeB.right = nodeF

nodeF.left = nodeG
# Test
print("root.right.left.data:", root.right.left.data)

```
<img width="804" height="236" alt="image" src="https://github.com/user-attachments/assets/f4f7f602-bcbd-4e96-b50c-b570bbc51230" />

# Explanation of Binary Tree implementation Code: Start
<img width="1800" height="934" alt="image" src="https://github.com/user-attachments/assets/9ee949a5-6ca0-4c76-ab94-7cae8f171b5a" />
<img width="1540" height="900" alt="image" src="https://github.com/user-attachments/assets/71578e67-1a02-4207-a5f2-ff54bd66feb4" />
<img width="1330" height="998" alt="image" src="https://github.com/user-attachments/assets/45ccc4f6-1619-401d-8f6a-65a83dd13038" />
<img width="1518" height="898" alt="image" src="https://github.com/user-attachments/assets/1b458be1-4ecf-4414-8b3a-bad4ba54d3fc" />
<img width="932" height="568" alt="image" src="https://github.com/user-attachments/assets/6135c10d-e430-4f85-86c7-f31f59a925e1" />
<img width="1342" height="1176" alt="image" src="https://github.com/user-attachments/assets/9371d2c7-95c5-4a25-a329-de79a1bf9683" />
<img width="1326" height="1206" alt="image" src="https://github.com/user-attachments/assets/aa0a2b67-1849-49fb-b381-2c556cb306cf" />
<img width="1086" height="1142" alt="image" src="https://github.com/user-attachments/assets/47b80911-93e9-4db2-ac28-b0cf4ff8d76a" />
<img width="1190" height="562" alt="image" src="https://github.com/user-attachments/assets/2126422e-c69c-44a0-a3bc-a51cd19ffbc4" />
<img width="1108" height="1074" alt="image" src="https://github.com/user-attachments/assets/9ec11b78-00de-407a-bcb2-75acb247a332" />
<img width="1918" height="1022" alt="image" src="https://github.com/user-attachments/assets/8efb235e-40a2-47fc-b917-d2a4910ff34e" />
<img width="1562" height="1066" alt="image" src="https://github.com/user-attachments/assets/28f67e42-833a-4203-b8bd-4d9f6e962dc2" />
<img width="1746" height="1148" alt="image" src="https://github.com/user-attachments/assets/fabb6a8a-cd89-4eef-bd28-51d40557f061" />
<img width="1058" height="580" alt="image" src="https://github.com/user-attachments/assets/bc308306-880d-4ba4-bbad-be03228f3b73" />
<img width="1512" height="1040" alt="image" src="https://github.com/user-attachments/assets/b3aed4c3-7525-475e-907a-d1640084e11b" />
<img width="1536" height="780" alt="image" src="https://github.com/user-attachments/assets/8915cea9-2e18-47c1-84d6-76b2567bae76" />
<img width="1264" height="426" alt="image" src="https://github.com/user-attachments/assets/a1a58f54-eaf6-491e-89f2-b6510d0aeab9" />

# Explanation of Binary Tree implementation Code:End

# Types of Binary Trees
<img width="1992" height="926" alt="image" src="https://github.com/user-attachments/assets/21fde546-1220-4e92-a4db-d59cbb69d7d6" />

# Explanation: Start of Binary Tree Types


<img width="1592" height="1050" alt="image" src="https://github.com/user-attachments/assets/9439a0fe-e081-4b95-add6-1b2990068bb2" />
<img width="1408" height="814" alt="image" src="https://github.com/user-attachments/assets/9673a5a8-5a7f-4301-955d-a5454b361508" />
<img width="1354" height="392" alt="image" src="https://github.com/user-attachments/assets/8dba3953-9184-4b58-9e67-7f77861fa348" />
<img width="1500" height="450" alt="image" src="https://github.com/user-attachments/assets/14468348-eeae-41bf-b186-1b0a52ebe08f" />
<img width="1416" height="654" alt="image" src="https://github.com/user-attachments/assets/f38742c4-05a9-47c5-824b-c042b3926219" />
<img width="1466" height="650" alt="image" src="https://github.com/user-attachments/assets/d14e9537-0086-4be3-9e6d-b5d06f730c9c" />

# Explanation: End of Binary Tree Types
<img width="1914" height="1060" alt="image" src="https://github.com/user-attachments/assets/fadb8db3-8311-42fd-b907-31bd96ae463c" />

# Pre-order Traversal of Binary Trees
<img width="1996" height="564" alt="image" src="https://github.com/user-attachments/assets/b088d1bd-0a42-4672-8ce6-1efaa3a84ac6" />

# Explanation: start: Pre-order Traversal of Binary trees
<img width="1638" height="892" alt="image" src="https://github.com/user-attachments/assets/d78f287d-a3ec-4340-a5b0-2ec90d8562b0" />
<img width="1174" height="976" alt="image" src="https://github.com/user-attachments/assets/c6535f99-a3cf-4930-b675-d0b97aeae288" />
<img width="1384" height="534" alt="image" src="https://github.com/user-attachments/assets/04bc81da-7fa3-464c-8eed-f0282f792929" />
<img width="1758" height="1022" alt="image" src="https://github.com/user-attachments/assets/66b9d235-7da6-4976-a71d-bec388ec95ee" />
<img width="1778" height="1086" alt="image" src="https://github.com/user-attachments/assets/95baeac4-a8c1-4686-bc97-93c18ea3c588" />
<img width="1382" height="762" alt="image" src="https://github.com/user-attachments/assets/64d5dfba-5778-40ec-97a5-cc7fcab0c2e5" />
<img width="1244" height="762" alt="image" src="https://github.com/user-attachments/assets/a60e7976-7223-4da5-b760-12f22e787e86" />

# Explanation: End: Pre-order Traversal of Binary Trees

<img width="1180" height="642" alt="image" src="https://github.com/user-attachments/assets/46676225-ebfc-4bbe-84df-18c6398453a5" />
<img width="1994" height="1194" alt="image" src="https://github.com/user-attachments/assets/01b71608-5aa9-48fb-ab4d-17fd12fa4089" />
<img width="1950" height="652" alt="image" src="https://github.com/user-attachments/assets/58d0449f-65cb-48dd-907e-06dcb48ae759" />
# Explanation of the above code: pre-order Binary Search (Start)
<img width="1602" height="524" alt="image" src="https://github.com/user-attachments/assets/f51e284f-8473-46d4-b730-a597450b7cde" />
<img width="1256" height="658" alt="image" src="https://github.com/user-attachments/assets/da076e35-37f3-4b45-b1c9-11a8f6d7857c" />
<img width="1594" height="998" alt="image" src="https://github.com/user-attachments/assets/9b3f0ea3-41da-420a-baa7-6b2ea67df2bd" />
<img width="1252" height="734" alt="image" src="https://github.com/user-attachments/assets/bf3cca57-b1ae-4b23-ae3d-03c4e17858f0" />
<img width="1432" height="984" alt="image" src="https://github.com/user-attachments/assets/2ea82836-1bfd-4d37-a55d-a06d3bd2161c" />
<img width="1018" height="974" alt="image" src="https://github.com/user-attachments/assets/f9969dc3-7f70-486e-abf3-7979efb49f10" />
<img width="896" height="796" alt="image" src="https://github.com/user-attachments/assets/cbc7bca7-2608-4d0d-a241-26d765676221" />
<img width="1496" height="288" alt="image" src="https://github.com/user-attachments/assets/37a2015a-8891-46b7-a05f-a80a9b0a5f4a" />
<img width="1370" height="954" alt="image" src="https://github.com/user-attachments/assets/d454feec-5def-4d79-8cf6-b08e1bd5798e" />
<img width="1210" height="986" alt="image" src="https://github.com/user-attachments/assets/4baf5564-09ee-423a-8d39-395b90d96da6" />
<img width="1394" height="728" alt="image" src="https://github.com/user-attachments/assets/178729cc-93ec-4f29-a514-8fac40beff16" />
<img width="1452" height="982" alt="image" src="https://github.com/user-attachments/assets/c45bfbe8-f22d-4f5e-836e-df9d21265ed9" />
<img width="960" height="808" alt="image" src="https://github.com/user-attachments/assets/2aaf287d-e13c-4c9d-b2e9-eecdd965e63b" />
<img width="1372" height="1028" alt="image" src="https://github.com/user-attachments/assets/e39b2a86-fb69-4ac1-8de6-078aafd31200" />
<img width="1000" height="742" alt="image" src="https://github.com/user-attachments/assets/8d065ec8-67d1-4109-aa77-422ca2031e22" />

# Explanation of the above code: pre-order Binary Search (End)

```python
class TreeNode:
  def __init__(self, data):
    self.data = data
    self.left = None
    self.right = None

def preOrderTraversal(node):
  if node is None:
    return
  print(node.data, end=", ")
  preOrderTraversal(node.left)
  preOrderTraversal(node.right)

root = TreeNode('R')
nodeA = TreeNode('A')
nodeB = TreeNode('B')
nodeC = TreeNode('C')
nodeD = TreeNode('D')
nodeE = TreeNode('E')
nodeF = TreeNode('F')
nodeG = TreeNode('G')

root.left = nodeA
root.right = nodeB

nodeA.left = nodeC
nodeA.right = nodeD

nodeB.left = nodeE
nodeB.right = nodeF

nodeF.left = nodeG

# Traverse
preOrderTraversal(root)


```

# Explanation of the above code

<img width="1378" height="1114" alt="image" src="https://github.com/user-attachments/assets/2cc2e865-e369-4251-882e-50daeb4d613c" />
<img width="2016" height="1126" alt="image" src="https://github.com/user-attachments/assets/30ec89bf-a528-4b21-bcd9-d132e4c80a1d" />
<img width="1304" height="760" alt="image" src="https://github.com/user-attachments/assets/3dda73eb-1ac5-4f20-bc1e-52488451cff5" />
<img width="1044" height="698" alt="image" src="https://github.com/user-attachments/assets/f32fbcb2-6ca7-417d-a979-1682cdca1754" />


<img width="1484" height="1306" alt="image" src="https://github.com/user-attachments/assets/133819a2-bcfd-4196-8283-7a6b198f3e43" />
<img width="1166" height="948" alt="image" src="https://github.com/user-attachments/assets/3eb1141d-f726-4d08-94f9-c52e61214b4a" />
<img width="1256" height="1104" alt="image" src="https://github.com/user-attachments/assets/d407ba01-c4d9-46eb-94bf-c0ecd13918e5" />
<img width="1260" height="954" alt="image" src="https://github.com/user-attachments/assets/39b3620b-5944-48f8-aae6-9c1face4ee73" />
<img width="1150" height="1070" alt="image" src="https://github.com/user-attachments/assets/b974582c-17a6-4478-943b-564d6fa02011" />
<img width="1270" height="762" alt="image" src="https://github.com/user-attachments/assets/83ee8295-b653-4cd5-a932-f600a67b7afb" />
<img width="1102" height="930" alt="image" src="https://github.com/user-attachments/assets/5249e123-b851-40e9-9274-1a04be8a045f" />

# End of Explanation of the Above Code
# In-Order Traversal of Binary Node vs Pre-order Traversal of Binary Tree
<img width="1794" height="674" alt="image" src="https://github.com/user-attachments/assets/58e3844b-84b1-4346-98ec-7b32a8161f6c" />
<img width="1732" height="602" alt="image" src="https://github.com/user-attachments/assets/e1a18b7a-c435-4f65-95ed-eb0cc018208c" />
<img width="1704" height="684" alt="image" src="https://github.com/user-attachments/assets/49296128-7c49-42de-aad5-f9dcc76abdf6" />
<img width="1276" height="656" alt="image" src="https://github.com/user-attachments/assets/b2dcfafd-5688-46b3-924c-c660f8e94191" />
<img width="1606" height="848" alt="image" src="https://github.com/user-attachments/assets/975333db-6236-44b7-8228-5651dec3442a" />
<img width="1734" height="920" alt="image" src="https://github.com/user-attachments/assets/b77885b6-8ecb-4daf-8bf2-70a89e921f3a" />
<img width="1334" height="712" alt="image" src="https://github.com/user-attachments/assets/b07e5741-6b5d-4dc7-932e-04b03fe98010" />
<img width="1380" height="672" alt="image" src="https://github.com/user-attachments/assets/d82e7aec-5c0d-46a9-9d60-43ed4d7a9a1c" />
<img width="1354" height="556" alt="image" src="https://github.com/user-attachments/assets/0c43a2bc-0a8b-4dd6-b294-ed612243c1f9" />
<img width="1636" height="642" alt="image" src="https://github.com/user-attachments/assets/7ee49729-d68f-4eac-a214-e7a6da644ff3" />

# In-Order Traversal of Binary Search
<img width="1986" height="814" alt="image" src="https://github.com/user-attachments/assets/d517f224-89bd-4d74-a722-9e75ed4272e4" />

```python
def inOrderTraversal(node):
  if node is None:
    return
  inOrderTraversal(node.left)
  print(node.data, end=", ")
  inOrderTraversal(node.right)
```
<img width="1952" height="616" alt="image" src="https://github.com/user-attachments/assets/3d69bff7-678f-44d6-9ae9-074a7e113811" />

```python
class TreeNode:
  def __init__(self, data):
    self.data = data
    self.left = None
    self.right = None

def inOrderTraversal(node):
  if node is None:
    return
  inOrderTraversal(node.left)
  print(node.data, end=", ")
  inOrderTraversal(node.right)
    
root = TreeNode('R')
nodeA = TreeNode('A')
nodeB = TreeNode('B')
nodeC = TreeNode('C')
nodeD = TreeNode('D')
nodeE = TreeNode('E')
nodeF = TreeNode('F')
nodeG = TreeNode('G')

root.left = nodeA
root.right = nodeB

nodeA.left = nodeC
nodeA.right = nodeD

nodeB.left = nodeE
nodeB.right = nodeF

nodeF.left = nodeG

# Traverse
inOrderTraversal(root)

```
<img width="1972" height="1324" alt="image" src="https://github.com/user-attachments/assets/553a18a2-5f08-4cea-979a-29e59982403f" />
<img width="1970" height="1052" alt="image" src="https://github.com/user-attachments/assets/c22b1c56-f9c1-41d7-9682-242a2270acf9" />
<img width="1596" height="842" alt="image" src="https://github.com/user-attachments/assets/1597e9e7-c8ef-49af-9315-81352689b0c5" />
<img width="1654" height="1042" alt="image" src="https://github.com/user-attachments/assets/8f406f43-1929-43b6-a549-b44ae089bee4" />
<img width="1014" height="652" alt="image" src="https://github.com/user-attachments/assets/f33a2c93-2b20-4c1a-acb6-bae24dafeb7a" />
<img width="1616" height="576" alt="image" src="https://github.com/user-attachments/assets/465dacd5-cd7f-4ac9-bce8-f437697081c2" />

<img width="1202" height="710" alt="image" src="https://github.com/user-attachments/assets/92a24779-6dd2-4b4e-b06f-7a84abd19d94" />
<img width="1034" height="808" alt="image" src="https://github.com/user-attachments/assets/c8d33cd6-f80d-46b0-8af7-fbe2a56304c0" />
<img width="1514" height="1070" alt="image" src="https://github.com/user-attachments/assets/4896e416-0ebf-4d46-becc-7a8ff3b46a1e" />
<img width="998" height="1028" alt="image" src="https://github.com/user-attachments/assets/36b90e89-b734-4100-959b-e93faf2cbc72" />
<img width="712" height="752" alt="image" src="https://github.com/user-attachments/assets/cd1aeeba-1aab-4625-9071-8cebc5a3a2a4" />
<img width="664" height="976" alt="image" src="https://github.com/user-attachments/assets/f32aeadd-e859-4535-9b8d-9d050f289122" />
<img width="588" height="1030" alt="image" src="https://github.com/user-attachments/assets/50dc0160-6265-47a3-8b35-c5fd76465a11" />
<img width="832" height="1042" alt="image" src="https://github.com/user-attachments/assets/44bf11bc-64a1-4438-b429-bd477a26d833" />
<img width="1050" height="1088" alt="image" src="https://github.com/user-attachments/assets/048e134c-d2d4-44bf-86cc-c6aae790156b" />
<img width="938" height="694" alt="image" src="https://github.com/user-attachments/assets/69669342-b330-4d0c-84a3-e710d2fce635" />

# Post order Traversal of Binary Tree
<img width="1972" height="1218" alt="image" src="https://github.com/user-attachments/assets/8e6fe4dc-d308-4254-952f-aa0d3fe2ca50" />
<img width="1894" height="582" alt="image" src="https://github.com/user-attachments/assets/3b3b957f-80a4-47e9-96ee-1d9c67247b16" />

```python
class TreeNode:
  def __init__(self, data):
    self.data = data
    self.left = None
    self.right = None

def postOrderTraversal(node):
  if node is None:
    return
  postOrderTraversal(node.left)
  postOrderTraversal(node.right)
  print(node.data, end=", ")
    
root = TreeNode('R')
nodeA = TreeNode('A')
nodeB = TreeNode('B')
nodeC = TreeNode('C')
nodeD = TreeNode('D')
nodeE = TreeNode('E')
nodeF = TreeNode('F')
nodeG = TreeNode('G')

root.left = nodeA
root.right = nodeB

nodeA.left = nodeC
nodeA.right = nodeD

nodeB.left = nodeE
nodeB.right = nodeF

nodeF.left = nodeG

# Traverse
postOrderTraversal(root)

```
<img width="1858" height="1382" alt="image" src="https://github.com/user-attachments/assets/a420ac68-7c5f-4821-a1ee-a6439eee53fa" />

# Explanation of the above code
<img width="1352" height="788" alt="image" src="https://github.com/user-attachments/assets/cffce6da-9eba-4848-8585-f806df915db5" />
<img width="1142" height="1130" alt="image" src="https://github.com/user-attachments/assets/8bf8e72c-037b-43ed-bcb1-3abbc728f7a7" />
<img width="1498" height="674" alt="image" src="https://github.com/user-attachments/assets/56b977ae-9ddb-4034-b851-416f2e6dd1c4" />
<img width="914" height="728" alt="image" src="https://github.com/user-attachments/assets/13dbf717-9aa9-43d8-8942-6fbb77f082f3" />
<img width="720" height="592" alt="image" src="https://github.com/user-attachments/assets/1673d9ca-f67f-4edc-a75d-4a0e61537e6e" />
<img width="976" height="1032" alt="image" src="https://github.com/user-attachments/assets/d739eafc-69f1-4445-a116-c032175141d4" />
<img width="922" height="1110" alt="image" src="https://github.com/user-attachments/assets/4505bd50-9d2e-47b3-a182-686b47e3962a" />
<img width="1000" height="894" alt="image" src="https://github.com/user-attachments/assets/594314ef-ea79-4b9b-b206-0450ae07a2cc" />
<img width="838" height="1062" alt="image" src="https://github.com/user-attachments/assets/5a690ac0-4fd8-4a2a-a2b8-c401eb40b4ed" />
<img width="1170" height="1174" alt="image" src="https://github.com/user-attachments/assets/0e833592-56a8-4a26-8c47-c6a64f9afb47" />
<img width="1474" height="1048" alt="image" src="https://github.com/user-attachments/assets/d6810611-66d4-45e0-b08f-bce65c688db0" />
<img width="1672" height="482" alt="image" src="https://github.com/user-attachments/assets/7a05f078-ad17-47eb-b77a-0d0bcc87c8a3" />

# End of explanation of the above code