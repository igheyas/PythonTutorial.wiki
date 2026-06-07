<img width="1826" height="932" alt="image" src="https://github.com/user-attachments/assets/98dd52e4-dfb1-4522-8faf-682b6384042a" />

<img width="1340" height="1418" alt="image" src="https://github.com/user-attachments/assets/18f4f347-66c0-464f-9d14-a09ad9b328cf" />
<img width="1604" height="710" alt="image" src="https://github.com/user-attachments/assets/e1f9f0ef-5749-46bd-ba2b-f49d2d7e5eb8" />
<img width="1660" height="1320" alt="image" src="https://github.com/user-attachments/assets/d3edd711-ae56-4687-bc30-01a4af06322a" />
<img width="2316" height="1388" alt="image" src="https://github.com/user-attachments/assets/5efc3281-7c3d-4793-80e0-fee3f0597f23" />
<img width="1404" height="370" alt="image" src="https://github.com/user-attachments/assets/231dc4fa-1192-4032-801b-63f9fb7c1386" />
<img width="2110" height="1294" alt="image" src="https://github.com/user-attachments/assets/60160562-4ffa-44ee-bf06-f8340627c1b0" />

<img width="2158" height="1280" alt="image" src="https://github.com/user-attachments/assets/1af0e1c2-1bd3-4ead-a14e-ba37aac637cc" />
<img width="2060" height="1092" alt="image" src="https://github.com/user-attachments/assets/a4865bb1-eb91-49dc-80e6-169ddb2facdf" />
<img width="1564" height="1316" alt="image" src="https://github.com/user-attachments/assets/87e811c2-7612-4c24-8a4d-5a9bd3986fc3" />
<img width="560" height="146" alt="image" src="https://github.com/user-attachments/assets/4a7c579f-6aa8-4f04-b2d0-649f2e3eda0a" />
<img width="996" height="1042" alt="image" src="https://github.com/user-attachments/assets/31ecc889-8384-4c08-8fe6-6128ed3a9c91" />
<img width="1730" height="470" alt="image" src="https://github.com/user-attachments/assets/e9e75c56-9cc4-4e55-935a-43cfd808c741" />
<img width="2128" height="1332" alt="image" src="https://github.com/user-attachments/assets/54a4a12f-f405-487e-a696-939e840172ef" />
<img width="1662" height="1038" alt="image" src="https://github.com/user-attachments/assets/811343e4-dce1-40ac-a16e-ad7683d2d7ac" />
<img width="2034" height="1174" alt="image" src="https://github.com/user-attachments/assets/4d0aced1-6619-4f71-b87b-d17a9e0d855f" />
<img width="1842" height="336" alt="image" src="https://github.com/user-attachments/assets/c82d6c9a-b4d5-427e-955d-9a37cca60813" />


# AVL Tree Implementation in Python

```python
class TreeNode:
  def __init__(self, data):
    self.data = data
    self.left = None
    self.right = None
    self.height = 1

def getHeight(node):
  if not node:
    return 0
  return node.height

def getBalance(node):
  if not node:
    return 0
  return getHeight(node.left) - getHeight(node.right)

def rightRotate(y):
  print('Rotate right on node',y.data)
  x = y.left
  T2 = x.right
  x.right = y
  y.left = T2
  y.height = 1 + max(getHeight(y.left), getHeight(y.right))
  x.height = 1 + max(getHeight(x.left), getHeight(x.right))
  return x

def leftRotate(x):
  print('Rotate left on node',x.data)
  y = x.right
  T2 = y.left
  y.left = x
  x.right = T2
  x.height = 1 + max(getHeight(x.left), getHeight(x.right))
  y.height = 1 + max(getHeight(y.left), getHeight(y.right))
  return y

def insert(node, data):
  if not node:
    return TreeNode(data)

  if data < node.data:
    node.left = insert(node.left, data)
  elif data > node.data:
    node.right = insert(node.right, data)

  # Update the balance factor and balance the tree
  node.height = 1 + max(getHeight(node.left), getHeight(node.right))
  balance = getBalance(node)

  # Balancing the tree
  # Left Left
  if balance > 1 and getBalance(node.left) >= 0:
    return rightRotate(node)

  # Left Right
  if balance > 1 and getBalance(node.left) < 0:
    node.left = leftRotate(node.left)
    return rightRotate(node)

  # Right Right
  if balance < -1 and getBalance(node.right) <= 0:
    return leftRotate(node)

  # Right Left
  if balance < -1 and getBalance(node.right) > 0:
    node.right = rightRotate(node.right)
    return leftRotate(node)

  return node

def inOrderTraversal(node):
  if node is None:
    return
  inOrderTraversal(node.left)
  print(node.data, end=", ")
  inOrderTraversal(node.right)

# Inserting nodes
root = None
letters = ['C', 'B', 'E', 'A', 'D', 'H', 'G', 'F']
for letter in letters:
  root = insert(root, letter)

inOrderTraversal(root)

```




# Step-by-Step Explanation of the above code:

<img width="1808" height="1150" alt="image" src="https://github.com/user-attachments/assets/264e9588-dea5-473b-a097-53bbcbece6a0" />
<img width="2058" height="1350" alt="image" src="https://github.com/user-attachments/assets/b8f93b42-b655-44d6-b829-5e769d276ba1" />
<img width="1332" height="470" alt="image" src="https://github.com/user-attachments/assets/9d3b4eef-a814-4a2c-bb2c-86465861d519" />

## explanation by CP: Start
<img width="1796" height="754" alt="image" src="https://github.com/user-attachments/assets/b5141873-a0a5-4c1a-975e-ccd92e756870" />
<img width="1642" height="1012" alt="image" src="https://github.com/user-attachments/assets/f5d79d30-2c75-49c9-8b6a-0c3904bc4143" />
<img width="1488" height="1078" alt="image" src="https://github.com/user-attachments/assets/77f46278-7dfd-4fa7-8464-896544e773ac" />
<img width="1504" height="874" alt="image" src="https://github.com/user-attachments/assets/ab6d5ae4-b7fc-414f-b263-cde65dadaffb" />
<img width="1686" height="750" alt="image" src="https://github.com/user-attachments/assets/802064b4-8271-4c35-9336-52dbfb4d10ef" />

<img width="1636" height="918" alt="image" src="https://github.com/user-attachments/assets/aeb5d687-bdcf-466e-9e11-574e1eb8ef21" />
<img width="1576" height="404" alt="image" src="https://github.com/user-attachments/assets/1f628c7d-c5c5-40f5-830e-d56b61b1d0b3" />

## Explanation by CP: End

<img width="1868" height="436" alt="image" src="https://github.com/user-attachments/assets/1af362ce-28b5-44b9-8124-b4450738d40c" />
<img width="766" height="310" alt="image" src="https://github.com/user-attachments/assets/39186faa-23cd-48ab-8002-3d5e53cbf665" />

# Explanation: self.height=1 : Start
<img width="1806" height="664" alt="image" src="https://github.com/user-attachments/assets/57949a3d-19a8-4bea-9f19-6ee3a1bf4da9" />
<img width="1774" height="680" alt="image" src="https://github.com/user-attachments/assets/d1f81dba-b432-4824-872b-f727bebd4504" />
<img width="1644" height="744" alt="image" src="https://github.com/user-attachments/assets/32a0d71b-a9b1-458b-a1e5-8f52f22d45ae" />
<img width="1234" height="606" alt="image" src="https://github.com/user-attachments/assets/66ec9463-fe8c-4926-80af-7ff0c2b6d293" />
<img width="1368" height="1064" alt="image" src="https://github.com/user-attachments/assets/ba7db499-d6fb-4b0f-b8e3-59eef3233ba5" />
<img width="752" height="314" alt="image" src="https://github.com/user-attachments/assets/67dd5f87-4800-4220-a728-f49e4e54c4eb" />
<img width="1308" height="1046" alt="image" src="https://github.com/user-attachments/assets/3074dd76-9bba-452d-a31a-e2647abad2dc" />

# Explanation: self.height=1 : End


```python
class TreeNode:
  def __init__(self, data):
    self.data = data
    self.left = None
    self.right = None
    self.height = 1

def getHeight(node):
  if not node:
    return 0
  return node.height

def getBalance(node):
  if not node:
    return 0
  return getHeight(node.left) - getHeight(node.right)

def rightRotate(y):
  print('Rotate right on node',y.data)
  x = y.left
  T2 = x.right
  x.right = y
  y.left = T2
  y.height = 1 + max(getHeight(y.left), getHeight(y.right))
  x.height = 1 + max(getHeight(x.left), getHeight(x.right))
  return x

def leftRotate(x):
  print('Rotate left on node',x.data)
  y = x.right
  T2 = y.left
  y.left = x
  x.right = T2
  x.height = 1 + max(getHeight(x.left), getHeight(x.right))
  y.height = 1 + max(getHeight(y.left), getHeight(y.right))
  return y

def insert(node, data):
  if not node:
    return TreeNode(data)

  if data < node.data:
    node.left = insert(node.left, data)
  elif data > node.data:
    node.right = insert(node.right, data)

  # Update the balance factor and balance the tree
  node.height = 1 + max(getHeight(node.left), getHeight(node.right))
  balance = getBalance(node)

  # Balancing the tree
  # Left Left
  if balance > 1 and getBalance(node.left) >= 0:
    return rightRotate(node)

  # Left Right
  if balance > 1 and getBalance(node.left) < 0:
    node.left = leftRotate(node.left)
    return rightRotate(node)

  # Right Right
  if balance < -1 and getBalance(node.right) <= 0:
    return leftRotate(node)

  # Right Left
  if balance < -1 and getBalance(node.right) > 0:
    node.right = rightRotate(node.right)
    return leftRotate(node)

  return node

def inOrderTraversal(node):
  if node is None:
    return
  inOrderTraversal(node.left)
  print(node.data, end=", ")
  inOrderTraversal(node.right)

# Inserting nodes
root = None
letters = ['C', 'B', 'E', 'A', 'D', 'H', 'G', 'F']
for letter in letters:
  root = insert(root, letter)

inOrderTraversal(root)
```

## GetHeight()--is the function outside the class: Start
<img width="1866" height="656" alt="image" src="https://github.com/user-attachments/assets/8b96b6c6-fff4-451d-90a5-17e237d46b42" />
<img width="1720" height="840" alt="image" src="https://github.com/user-attachments/assets/bdff12b4-71d3-4559-a2ec-b3430fbafde9" />
<img width="1598" height="930" alt="image" src="https://github.com/user-attachments/assets/ba35c269-fd4b-40c3-9e1d-a6bb88c121d0" />
<img width="1536" height="534" alt="image" src="https://github.com/user-attachments/assets/8f2b142d-2279-48ed-bf08-9937725193ae" />
<img width="1710" height="916" alt="image" src="https://github.com/user-attachments/assets/042c3adc-b565-429b-9f7a-e109899d6f28" />
<img width="1056" height="432" alt="image" src="https://github.com/user-attachments/assets/301067e1-42a5-457a-905b-7d41585142e9" />

#GetHeight()--is the function outside the class: End

# How getHeight return Height: Start
<img width="2060" height="1024" alt="image" src="https://github.com/user-attachments/assets/36932e6f-6f0c-422e-bebf-f5a608ed105c" />
<img width="1158" height="694" alt="image" src="https://github.com/user-attachments/assets/e5071894-d8e8-452a-82cf-241139771a3e" />
<img width="1550" height="356" alt="image" src="https://github.com/user-attachments/assets/b5a8dbca-fea3-45f2-9255-84477ae1697d" />
<img width="1676" height="1036" alt="image" src="https://github.com/user-attachments/assets/d14c3ff1-6bcd-4cb2-9b29-9e426f17524b" />
<img width="1654" height="632" alt="image" src="https://github.com/user-attachments/assets/01d70e71-f6db-445b-99bb-68e12d4a0279" />
<img width="1280" height="790" alt="image" src="https://github.com/user-attachments/assets/be58c4c7-59a7-44f1-8ff4-2ca82af1092f" />
<img width="1608" height="1078" alt="image" src="https://github.com/user-attachments/assets/78abce88-46ba-4fa0-8f17-69165b0de86f" />

# How getHeight return Height:End

<img width="1910" height="890" alt="image" src="https://github.com/user-attachments/assets/e6afbeb2-ecde-432e-b197-0136551c7ac2" />

<img width="1980" height="860" alt="image" src="https://github.com/user-attachments/assets/18f523f7-16fe-4c9f-bbf9-d3ba4d46b652" />


# BuildingBlock: getBalance function:
<img width="1350" height="306" alt="image" src="https://github.com/user-attachments/assets/deb34196-c8a8-4ddd-b5fb-cdf14c6570ef" />
<img width="1758" height="342" alt="image" src="https://github.com/user-attachments/assets/2902c8a2-ad25-48ba-b029-813df4767993" />
<img width="1700" height="964" alt="image" src="https://github.com/user-attachments/assets/416f2ac0-aa64-4a31-bc0a-ff1c63dae835" />
<img width="1606" height="1168" alt="image" src="https://github.com/user-attachments/assets/88c96998-f188-40c7-af35-097d43e7d72a" />
<img width="1654" height="866" alt="image" src="https://github.com/user-attachments/assets/28b9f29d-264a-4408-9fcc-8690c4cca52f" />
<img width="1524" height="736" alt="image" src="https://github.com/user-attachments/assets/777ddbbe-9f29-4dd0-a440-4216a6b84876" />
<img width="1582" height="842" alt="image" src="https://github.com/user-attachments/assets/01c377cc-abd3-440a-b689-c00838e9ffed" />
<img width="1250" height="532" alt="image" src="https://github.com/user-attachments/assets/93359c4b-31fd-4b60-86b5-01e5ef56a2fd" />

<img width="1940" height="1380" alt="image" src="https://github.com/user-attachments/assets/b01f13d6-6953-49fe-9ac8-872c3754ad79" />

<img width="1334" height="1244" alt="image" src="https://github.com/user-attachments/assets/71f37c20-9fe2-417d-99ee-a0467d753c57" />
<img width="1888" height="1410" alt="image" src="https://github.com/user-attachments/assets/0ae04285-1e79-469d-82e2-62bde1a2e5a1" />
<img width="1846" height="842" alt="image" src="https://github.com/user-attachments/assets/27ee3ab5-69d4-401d-8762-020bcbeb9336" />
<img width="1912" height="882" alt="image" src="https://github.com/user-attachments/assets/989651fc-ff38-4b55-b99d-398007369538" />
<img width="1358" height="1312" alt="image" src="https://github.com/user-attachments/assets/5bf1b23e-4df8-4c5f-8ae3-308c8a67a4a6" />
<img width="1684" height="804" alt="image" src="https://github.com/user-attachments/assets/022e37ef-48f0-4210-8516-88baf35d5ae7" />
<img width="1312" height="1104" alt="image" src="https://github.com/user-attachments/assets/55d6e98e-d747-4225-915f-666a068179f1" />

# Insert function
<img width="1594" height="746" alt="image" src="https://github.com/user-attachments/assets/fb442285-c4be-41a8-99c8-1eebc6a7756c" />
<img width="1912" height="860" alt="image" src="https://github.com/user-attachments/assets/936a09b2-2d22-4f9b-bcf2-541891e5255c" />

<img width="1988" height="944" alt="image" src="https://github.com/user-attachments/assets/1701fd49-6ed8-4dad-91b5-cd9b7d648555" />
<img width="1880" height="1168" alt="image" src="https://github.com/user-attachments/assets/09fcc69f-f25b-4f2d-8c57-09987a716ee1" />
<img width="2062" height="950" alt="image" src="https://github.com/user-attachments/assets/c859dfde-3132-456e-9556-3e7ce449c865" />
<img width="1882" height="434" alt="image" src="https://github.com/user-attachments/assets/75ad45d9-29c6-4e76-a503-ba6d3149dd06" />
<img width="1984" height="1026" alt="image" src="https://github.com/user-attachments/assets/f0140ed3-ea34-4f3d-be4a-2ae922d64913" />
<img width="1536" height="434" alt="image" src="https://github.com/user-attachments/assets/c439fdeb-b770-4676-86cf-362e448d47cd" />
<img width="1810" height="884" alt="image" src="https://github.com/user-attachments/assets/93ae80cd-1dde-4c49-8794-3cf99a5bc46b" />
<img width="1882" height="854" alt="image" src="https://github.com/user-attachments/assets/50a0150a-03c2-4d2b-973f-27d34c17f761" />
<img width="1958" height="1406" alt="image" src="https://github.com/user-attachments/assets/aeb062e6-94bd-4436-b6f3-d1ca30d25c01" />
<img width="2036" height="1246" alt="image" src="https://github.com/user-attachments/assets/988f4c87-6f44-469d-a7af-190e50744e41" />

<img width="2038" height="594" alt="image" src="https://github.com/user-attachments/assets/b5b6e91a-cddc-4e87-ac16-a7668be84650" />

```python
def minValueNode(node):
  current = node
  while current.left is not None:
    current = current.left
  return current
```

<img width="1772" height="850" alt="image" src="https://github.com/user-attachments/assets/ff879046-4a28-44c3-9451-b138b9765182" />

<img width="1630" height="238" alt="image" src="https://github.com/user-attachments/assets/892c0fe1-95fb-427b-bbcb-a45c53dfd5ce" />


# delete function: Start

```python
def delete(node, data):
  if not node:
    return node

  if data < node.data:
    node.left = delete(node.left, data)
  elif data > node.data:
    node.right = delete(node.right, data)
  else:
    if node.left is None:
      temp = node.right
      node = None
      return temp
    elif node.right is None:
      temp = node.left
      node = None
      return temp

    temp = minValueNode(node.right)
    node.data = temp.data
    node.right = delete(node.right, temp.data)

  return node
```
# Explanation of the delete node function: Start
<img width="1824" height="806" alt="image" src="https://github.com/user-attachments/assets/1e52b7dc-19ed-498e-8c01-918cf15b8cf2" />
<img width="1988" height="798" alt="image" src="https://github.com/user-attachments/assets/d1486d2d-4de7-4702-b78b-a09926f18591" />
<img width="2074" height="1398" alt="image" src="https://github.com/user-attachments/assets/044e45db-91b5-4b1a-b6ed-10747016e202" />
<img width="1696" height="1264" alt="image" src="https://github.com/user-attachments/assets/f92e304b-a8c6-4a37-9c5e-93f6c4720aba" />
<img width="1726" height="928" alt="image" src="https://github.com/user-attachments/assets/ef8a0d40-b790-4e95-ad0d-9db61582fe1b" />
<img width="1872" height="912" alt="image" src="https://github.com/user-attachments/assets/c86720ea-023d-49fa-8fc8-b5d095f3ecc4" />

<img width="1460" height="764" alt="image" src="https://github.com/user-attachments/assets/c35eb69d-abb5-4ba3-9534-ca72a0f0cc9b" />
<img width="1628" height="958" alt="image" src="https://github.com/user-attachments/assets/306e2245-c2f0-4e76-8ca0-289bd3f1394f" />
<img width="1504" height="864" alt="image" src="https://github.com/user-attachments/assets/8f9892aa-cb3f-478f-ac25-e174d2b1907a" />
<img width="1754" height="694" alt="image" src="https://github.com/user-attachments/assets/7f242506-3d5b-490e-aa35-f08c404797d8" />

```python
temp = minValueNode(node.right)
    node.data = temp.data
    node.right = delete(node.right, temp.data)
```

<img width="2016" height="1080" alt="image" src="https://github.com/user-attachments/assets/2b270687-d7af-4162-ad01-01ce53f02d2c" />
<img width="1824" height="734" alt="image" src="https://github.com/user-attachments/assets/3ffb93fd-f8fb-45f0-80d7-7efa9f587dbc" />

# Explanation of the delete function: End

# The logic of the delete function: Start
<img width="1678" height="874" alt="image" src="https://github.com/user-attachments/assets/87cfc4c9-0a56-473f-b9f3-5072c31075e4" />
<img width="1570" height="800" alt="image" src="https://github.com/user-attachments/assets/d4488adb-b06a-49e7-b459-5c35005169e2" />
<img width="1558" height="812" alt="image" src="https://github.com/user-attachments/assets/27847fbe-6620-4d73-a296-deba64aac409" />
<img width="1188" height="372" alt="image" src="https://github.com/user-attachments/assets/743872a7-1506-475d-9971-dd638b91198e" />
<img width="1614" height="830" alt="image" src="https://github.com/user-attachments/assets/37738701-132d-4771-a32b-fd286caa421c" />
<img width="1702" height="862" alt="image" src="https://github.com/user-attachments/assets/860acf2a-09cf-4a42-9781-45643528628d" />
<img width="1724" height="918" alt="image" src="https://github.com/user-attachments/assets/52adad90-eec8-41ee-a662-c22f7eeb9fc6" />
<img width="1512" height="594" alt="image" src="https://github.com/user-attachments/assets/575d8fce-b72f-4a8d-a392-8f66a7d74cbf" />
<img width="1712" height="444" alt="image" src="https://github.com/user-attachments/assets/dfc76a8d-9496-48d7-977d-362a91d2f68c" />

# The logic of the delete function: End
