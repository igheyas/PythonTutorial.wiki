Source: https://www.w3schools.com/python/python_dsa_binarysearchtrees.asp
<img width="2026" height="692" alt="image" src="https://github.com/user-attachments/assets/7af3fba0-7c64-444c-ad1c-ced71787e2b0" />
<img width="1932" height="578" alt="image" src="https://github.com/user-attachments/assets/29257721-d3ea-4e23-93ed-83734f1765f8" />
# Traversal of a Binary Search Tree
<img width="2048" height="856" alt="image" src="https://github.com/user-attachments/assets/a52a7ca4-8d22-416b-bb63-43d9116b45c0" />


# Binary Tree vs Binary search Tree
<img width="1928" height="644" alt="image" src="https://github.com/user-attachments/assets/f8db63e0-1643-4b13-8dc6-55466fa7bd28" />
<img width="1852" height="1254" alt="image" src="https://github.com/user-attachments/assets/351bf690-25f6-4524-a943-bba7dd062e6b" />
<img width="1700" height="1104" alt="image" src="https://github.com/user-attachments/assets/1352e5e2-22c7-4501-a321-6fc6d7df7383" />
<img width="1710" height="780" alt="image" src="https://github.com/user-attachments/assets/9050a3df-50a5-4d0c-a127-5d804cfc9b42" />
<img width="1660" height="580" alt="image" src="https://github.com/user-attachments/assets/5b38c2b9-681e-4c0e-ae74-acf09d7054da" />
<img width="1714" height="930" alt="image" src="https://github.com/user-attachments/assets/9cb55bdc-d08d-45b2-b622-17c3270b0c0c" />

# End of Binary Tree vs Binary Search Tree

<img width="986" height="230" alt="image" src="https://github.com/user-attachments/assets/a640d220-24f5-4d79-9d09-a4cf4f07c315" />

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

root = TreeNode(13)
node7 = TreeNode(7)
node15 = TreeNode(15)
node3 = TreeNode(3)
node8 = TreeNode(8)
node14 = TreeNode(14)
node19 = TreeNode(19)
node18 = TreeNode(18)

root.left = node7
root.right = node15

node7.left = node3
node7.right = node8

node15.left = node14
node15.right = node19

node19.left = node18

# Traverse
inOrderTraversal(root)
```
<img width="2016" height="1312" alt="image" src="https://github.com/user-attachments/assets/9d932e26-c353-46ef-8da0-ffb518236a54" />
<img width="1946" height="264" alt="image" src="https://github.com/user-attachments/assets/8e23d58f-6ce5-40c1-951f-c25ff3f3ebf4" />

# Explanation of the above code: Start
```python
def inOrderTraversal(node):
  if node is None:
    return
  inOrderTraversal(node.left)
  print(node.data, end=", ")
  inOrderTraversal(node.right)

```

My note: Here inOrderTraversal(node) is a function. Inside the function it calls the same function twice. First for all left nodes. The n it says to print the current node. Then it travels all right nodes by calling the function again. Every time the function is called, the node inside the function becomes the current node and it prints the current node. After printing left node, it prints the root node. Then it prints right nodes.

## Teacher: CL
<img width="1568" height="714" alt="image" src="https://github.com/user-attachments/assets/1363f47d-d830-496f-bb11-1b2887bd1338" />
<img width="1120" height="422" alt="image" src="https://github.com/user-attachments/assets/a9873875-1fe4-492f-b3ff-035e73d24f06" />
<img width="1452" height="930" alt="image" src="https://github.com/user-attachments/assets/f4995b96-f894-4f87-8f62-da94c2f6950a" />
<img width="1410" height="966" alt="image" src="https://github.com/user-attachments/assets/d5ae0930-bf66-41b3-895b-e7eb5dd7b862" />
<img width="1298" height="340" alt="image" src="https://github.com/user-attachments/assets/d1983dcd-5efb-429c-b941-ddffe328d792" />

<img width="1662" height="920" alt="image" src="https://github.com/user-attachments/assets/190d352b-986c-4c84-a37d-4f3b409a9d16" />
<img width="1556" height="1016" alt="image" src="https://github.com/user-attachments/assets/1489cf91-cb7b-41e5-b508-b1c2d3e245c8" />

## Teacher CP
<img width="1690" height="760" alt="image" src="https://github.com/user-attachments/assets/ef3e7054-6229-41b6-848f-d988afa5a4ce" />
<img width="1726" height="1058" alt="image" src="https://github.com/user-attachments/assets/61f5cfe3-91b3-49e8-96ba-3e747130809e" />
<img width="1712" height="898" alt="image" src="https://github.com/user-attachments/assets/4fb6a7da-2fba-45bb-81ae-7a77709399f5" />
<img width="1640" height="824" alt="image" src="https://github.com/user-attachments/assets/356b24ba-9144-4bd0-884b-ea256b8b43e7" />
<img width="1652" height="912" alt="image" src="https://github.com/user-attachments/assets/4cc75a68-0cc8-426e-9834-b5d116e3f873" />
<img width="1592" height="1022" alt="image" src="https://github.com/user-attachments/assets/2fa50fba-24b9-4fb5-bfb4-df709f3a1c8e" />
<img width="1314" height="1132" alt="image" src="https://github.com/user-attachments/assets/8be63520-5f01-4c71-9dc8-d980b8cb1496" />
<img width="1350" height="918" alt="image" src="https://github.com/user-attachments/assets/73a2fb8f-cc6e-4910-a45d-7cecc498e1d8" />
<img width="1676" height="1128" alt="image" src="https://github.com/user-attachments/assets/a18e7146-c8b6-45c4-9d4b-e66ddb848540" />
<img width="1058" height="964" alt="image" src="https://github.com/user-attachments/assets/6110322e-79c3-43fe-a22f-c405f8ae57da" />
<img width="1600" height="1102" alt="image" src="https://github.com/user-attachments/assets/cc4ab90f-cbaf-4d26-82da-fdfc6d9c0f3d" />
<img width="1560" height="690" alt="image" src="https://github.com/user-attachments/assets/4be76a9e-44b9-4c01-8fb0-61d572f1a91f" />
<img width="1532" height="790" alt="image" src="https://github.com/user-attachments/assets/11fd3cd6-72b9-4a9d-a7d5-b5254946b804" />
<img width="1426" height="808" alt="image" src="https://github.com/user-attachments/assets/4f4a0f39-2a4a-4241-b1a1-56a55f308b6b" />
<img width="1398" height="790" alt="image" src="https://github.com/user-attachments/assets/98b84409-1459-49a5-9f22-e8523c0abe96" />
<img width="1478" height="832" alt="image" src="https://github.com/user-attachments/assets/7e6ccea7-01dc-425f-92e4-8a6fa711277c" />
<img width="1518" height="824" alt="image" src="https://github.com/user-attachments/assets/2fe6566a-cf8d-47c6-90ad-28b7ae922223" />
<img width="1098" height="1020" alt="image" src="https://github.com/user-attachments/assets/308b76f7-8562-42aa-9cf5-41116f5fffb9" />
<img width="1110" height="702" alt="image" src="https://github.com/user-attachments/assets/f63cf138-c6ff-45c2-a24d-e3cdd6e24cce" />
<img width="1748" height="802" alt="image" src="https://github.com/user-attachments/assets/6d144a72-d7b9-4ff0-843d-2b8fae3ff10c" />
<img width="1716" height="1086" alt="image" src="https://github.com/user-attachments/assets/45f973fe-9607-4b19-bfb4-dbe8ae0d708c" />
<img width="1834" height="862" alt="image" src="https://github.com/user-attachments/assets/9d225574-38d2-41c3-aee4-28033fede0ca" />
<img width="1424" height="656" alt="image" src="https://github.com/user-attachments/assets/6cc34c39-3505-4d88-9d05-33682503159c" />
<img width="1610" height="918" alt="image" src="https://github.com/user-attachments/assets/a922f4f2-37b2-442c-9d46-8e7f5acd7199" />
<img width="1242" height="866" alt="image" src="https://github.com/user-attachments/assets/985bc06b-a317-4edf-af2c-55557b245108" />
<img width="1760" height="882" alt="image" src="https://github.com/user-attachments/assets/bde6cca9-cf9f-47e7-93a7-a2c058bfa2a0" />
<img width="1244" height="1126" alt="image" src="https://github.com/user-attachments/assets/0fb6b3de-febb-4898-984b-d46dc5db8599" />
<img width="1156" height="594" alt="image" src="https://github.com/user-attachments/assets/c339a356-571a-45b4-b965-c3d02b155b8e" />
<img width="1384" height="1110" alt="image" src="https://github.com/user-attachments/assets/84ebe211-83c6-41c8-aacc-723be98cfada" />
<img width="838" height="240" alt="image" src="https://github.com/user-attachments/assets/f75cf40d-f0aa-41a7-9ce4-6b49e9da00e0" />

# Explanation of the above code: end

# Search for a Value in a BST
<img width="2014" height="1112" alt="image" src="https://github.com/user-attachments/assets/a5733dc2-fc80-407b-a0f8-f465925c7e77" />

<img width="1020" height="242" alt="image" src="https://github.com/user-attachments/assets/b4fc6116-1091-4858-8840-ba688e52c6c5" />

```python
class TreeNode:
  def __init__(self, data):
    self.data = data
    self.left = None
    self.right = None

def search(node, target):
  if node is None:
    return None
  elif node.data == target:
    return node
  elif target < node.data:
    return search(node.left, target)
  else:
    return search(node.right, target)

root = TreeNode(13)
node7 = TreeNode(7)
node15 = TreeNode(15)
node3 = TreeNode(3)
node8 = TreeNode(8)
node14 = TreeNode(14)
node19 = TreeNode(19)
node18 = TreeNode(18)

root.left = node7
root.right = node15

node7.left = node3
node7.right = node8

node15.left = node14
node15.right = node19

node19.left = node18

# Search for a value
result = search(root, 13)
if result:
  print(f"Found the node with value: {result.data}")
else:
  print("Value not found in the BST.")

```
<img width="1790" height="1374" alt="image" src="https://github.com/user-attachments/assets/3cc2bf14-acb8-4827-93a7-f3688886e2a8" />

<img width="1812" height="376" alt="image" src="https://github.com/user-attachments/assets/8676fd79-8736-4477-9e52-a5079ac6e32d" />
<img width="610" height="126" alt="image" src="https://github.com/user-attachments/assets/4b907661-7e34-4125-82dc-2b116f47bc40" />

```python
class TreeNode:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None

def search(node, target, path="Root"):
    if node is None:
        print(f"{target} not found in the tree.")
        return None

    print(f"Checking {path} node with value: {node.data}")

    if node.data == target:
        print(f"✅ Found {target} at {path} node.")
        return node
    elif target < node.data:
        return search(node.left, target, path + " -> Left")
    else:
        return search(node.right, target, path + " -> Right")

# Build the BST
root = TreeNode(13)
node7 = TreeNode(7)
node15 = TreeNode(15)
node3 = TreeNode(3)
node8 = TreeNode(8)
node14 = TreeNode(14)
node19 = TreeNode(19)
node18 = TreeNode(18)

root.left = node7
root.right = node15

node7.left = node3
node7.right = node8

node15.left = node14
node15.right = node19

node19.left = node18

# Search for a value
result = search(root, 18)
if result:
    print(f"\nFound the node with value: {result.data}")
else:
    print("\nValue not found in the BST.")

```
<img width="1122" height="276" alt="image" src="https://github.com/user-attachments/assets/3bdda18d-c5e5-496b-bda9-cc4f2138ac70" />

# Explanation of the above code: start
<img width="1458" height="1050" alt="image" src="https://github.com/user-attachments/assets/6fa0bbeb-bbe5-4b83-992b-948273ff23ed" />
<img width="744" height="846" alt="image" src="https://github.com/user-attachments/assets/7071d5c7-a2e3-43b2-b41b-2fb24e8e3540" />
<img width="1090" height="292" alt="image" src="https://github.com/user-attachments/assets/ce72e6fd-94f3-4259-bff3-57d3f10030aa" />
<img width="1568" height="428" alt="image" src="https://github.com/user-attachments/assets/495b01f0-58ae-47bd-b182-ab3e86e98253" />
<img width="1694" height="938" alt="image" src="https://github.com/user-attachments/assets/ac24d755-3077-4dfb-ab0f-ac5e921b02e4" />
<img width="1234" height="118" alt="image" src="https://github.com/user-attachments/assets/b521fc39-4283-4199-acfb-d63aca1e45e8" />
<img width="1532" height="322" alt="image" src="https://github.com/user-attachments/assets/5aefa953-2acb-4935-bce1-41a8c236d0e0" />
<img width="1288" height="870" alt="image" src="https://github.com/user-attachments/assets/5ba99f5e-8c1a-44ff-96a3-5ff5f18fdada" />
<img width="1118" height="870" alt="image" src="https://github.com/user-attachments/assets/b53fae5b-f126-4aca-adc7-ad139c6f54b0" />
<img width="1130" height="1200" alt="image" src="https://github.com/user-attachments/assets/311fb08d-7271-40ac-805f-ff0fd3416a29" />
<img width="1574" height="718" alt="image" src="https://github.com/user-attachments/assets/ee82a12d-63e5-408c-84ae-001cda3e48be" />
<img width="1540" height="1060" alt="image" src="https://github.com/user-attachments/assets/afb48049-9847-4695-a33a-cadeda7f7680" />
<img width="1332" height="558" alt="image" src="https://github.com/user-attachments/assets/5dd7e475-e989-4938-a114-a2cbf77297fd" />
<img width="1618" height="1078" alt="image" src="https://github.com/user-attachments/assets/795b02ca-2fb4-490f-b1ce-81d51da6e3ec" />
<img width="1342" height="938" alt="image" src="https://github.com/user-attachments/assets/b4f588e8-25c5-420e-a244-d7d1ff701d80" />
<img width="1400" height="1042" alt="image" src="https://github.com/user-attachments/assets/d41b57a2-ccfc-41d0-aa9c-836c96198b82" />
<img width="1298" height="1036" alt="image" src="https://github.com/user-attachments/assets/779a2453-db19-488d-8988-df5aa2318828" />
<img width="1430" height="940" alt="image" src="https://github.com/user-attachments/assets/7fbad81c-e9a1-4d7b-84e7-b9c7a43c4747" />
<img width="1264" height="808" alt="image" src="https://github.com/user-attachments/assets/f0205df7-da8b-4117-97e7-baa6409abf55" />

# End of the code explanation
<img width="2012" height="1092" alt="image" src="https://github.com/user-attachments/assets/09bfd221-213a-4d21-85b7-db732fe71b77" />
<img width="1990" height="336" alt="image" src="https://github.com/user-attachments/assets/a18ba55b-bc33-47bf-ac74-dcd509d0382c" />

# Insert a node in a BST
<img width="2016" height="1200" alt="image" src="https://github.com/user-attachments/assets/e3db6ded-f8b3-494c-abf1-031d029119ea" />

```python
class TreeNode:
  def __init__(self, data):
    self.data = data
    self.left = None
    self.right = None

def insert(node, data):
  if node is None:
    return TreeNode(data)
  else:
    if data < node.data:
      node.left = insert(node.left, data)
    elif data > node.data:
      node.right = insert(node.right, data)
    return node

def inOrderTraversal(node):
  if node is None:
    return
  inOrderTraversal(node.left)
  print(node.data, end=", ")
  inOrderTraversal(node.right)

root = TreeNode(13)
node7 = TreeNode(7)
node15 = TreeNode(15)
node3 = TreeNode(3)
node8 = TreeNode(8)
node14 = TreeNode(14)
node19 = TreeNode(19)
node18 = TreeNode(18)

root.left = node7
root.right = node15

node7.left = node3
node7.right = node8

node15.left = node14
node15.right = node19

node19.left = node18

# Inserting new value into the BST
insert(root, 10)

# Traverse
inOrderTraversal(root)

```
<img width="1772" height="1450" alt="image" src="https://github.com/user-attachments/assets/c07cf341-72ce-4f48-9e01-41dbb6aaacb2" />

# Explanation of the above Insert Code
<img width="1632" height="558" alt="image" src="https://github.com/user-attachments/assets/40abd64f-0252-4725-a473-8bf5086e0953" />
<img width="1308" height="980" alt="image" src="https://github.com/user-attachments/assets/793d8d05-7282-43a6-89c7-9ec483a8c239" />
<img width="1590" height="892" alt="image" src="https://github.com/user-attachments/assets/2865b659-bf97-4f4f-8f33-96ca3743ae22" />
<img width="1596" height="824" alt="image" src="https://github.com/user-attachments/assets/7320df65-7f56-42ee-82e6-a561f1d1b491" />
<img width="1418" height="390" alt="image" src="https://github.com/user-attachments/assets/7c8bccf4-5d9f-4009-9475-4ab72f4970fb" />
<img width="1226" height="1144" alt="image" src="https://github.com/user-attachments/assets/c9f76b15-6666-4af8-a55d-bc706332fd9d" />
<img width="1104" height="592" alt="image" src="https://github.com/user-attachments/assets/54c275bd-4dd2-4ed8-968d-c47976915d16" />
<img width="1582" height="832" alt="image" src="https://github.com/user-attachments/assets/c1073d4c-87d1-44ec-9285-ae5f7fd2098c" />
<img width="1558" height="856" alt="image" src="https://github.com/user-attachments/assets/d5fff1ae-f510-4773-96f2-2fc9c18be3fd" />
<img width="1264" height="962" alt="image" src="https://github.com/user-attachments/assets/7543535f-d9ab-4f14-89c1-6bbb8bd7f0f2" />
<img width="960" height="748" alt="image" src="https://github.com/user-attachments/assets/95651904-eecb-4fb7-a964-02c71abfe714" />
<img width="1260" height="1066" alt="image" src="https://github.com/user-attachments/assets/550b38b8-4cb3-42ed-8c7e-9cf30a6c8633" />
<img width="1362" height="328" alt="image" src="https://github.com/user-attachments/assets/975980d6-2efd-491b-ac58-0fa651e38364" />
<img width="1844" height="776" alt="image" src="https://github.com/user-attachments/assets/3cfa6b70-dd21-4f37-ab6c-482da141c80b" />
<img width="1670" height="876" alt="image" src="https://github.com/user-attachments/assets/9a65f15c-b1cb-4fbb-b0a9-1e29e2727048" />
<img width="1352" height="846" alt="image" src="https://github.com/user-attachments/assets/8533c4fd-9686-4afb-91f6-be723e39bf99" />
<img width="1254" height="700" alt="image" src="https://github.com/user-attachments/assets/47b0dc24-d11c-4590-95b1-c081a225ee53" />
<img width="1104" height="590" alt="image" src="https://github.com/user-attachments/assets/33c8e9e7-358a-4aa8-a9a8-622d78f6e201" />
<img width="1482" height="646" alt="image" src="https://github.com/user-attachments/assets/9ad2831d-c39f-4e23-894a-040ce43b5249" />
<img width="1690" height="928" alt="image" src="https://github.com/user-attachments/assets/04709c54-a8cb-4c36-89af-31e2f0a25b0b" />
<img width="1206" height="916" alt="image" src="https://github.com/user-attachments/assets/93793db6-3a62-486a-a8ff-2c025b8b5f81" />
<img width="1754" height="582" alt="image" src="https://github.com/user-attachments/assets/41ce6108-5816-4c4f-a782-fc8d63a69453" />
<img width="1878" height="814" alt="image" src="https://github.com/user-attachments/assets/f1173c27-2dce-4ed7-8787-f44e0179d28c" />
<img width="1394" height="870" alt="image" src="https://github.com/user-attachments/assets/31e13477-a621-45b5-83cc-247a8c1cb340" />
<img width="1366" height="1058" alt="image" src="https://github.com/user-attachments/assets/28790201-bfe8-4b2b-809d-7cd3ac11e41a" />
<img width="1080" height="174" alt="image" src="https://github.com/user-attachments/assets/fe1746a5-f0c4-4c52-b9da-39607d1e957a" />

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

# Build the exact tree
root = TreeNode(13)
node7 = TreeNode(7)
node15 = TreeNode(15)
node3 = TreeNode(3)
node8 = TreeNode(8)
node14 = TreeNode(14)
node19 = TreeNode(19)
node10 = TreeNode(10)
node18 = TreeNode(18)

root.left = node7
root.right = node15

node7.left = node3
node7.right = node8

node8.right = node10
node10.right = node18

node15.left = node14
node15.right = node19

print("In-order traversal:")
inOrderTraversal(root)


```

<img width="1388" height="476" alt="image" src="https://github.com/user-attachments/assets/aa8c86fb-f054-4678-83c5-e93240d961a4" />

<img width="1350" height="786" alt="image" src="https://github.com/user-attachments/assets/184d8223-dffb-40de-9835-5a200fba2bc8" />
<img width="1190" height="890" alt="image" src="https://github.com/user-attachments/assets/d8ac1d20-5b3e-4603-aa35-8f17e28d6792" />

<img width="1210" height="1014" alt="image" src="https://github.com/user-attachments/assets/3c2b1c3a-1b12-4789-92aa-3f23b0e62a99" />
<img width="1434" height="1148" alt="image" src="https://github.com/user-attachments/assets/e0fad604-a7f9-4d18-81fb-b1aacc479568" />
<img width="1412" height="1144" alt="image" src="https://github.com/user-attachments/assets/912f986b-dec6-4072-83b6-bc33f9f685fc" />
<img width="1250" height="1072" alt="image" src="https://github.com/user-attachments/assets/cc541193-79ff-4729-9dee-3623e7d83946" />
<img width="1214" height="1088" alt="image" src="https://github.com/user-attachments/assets/ff46ec54-8750-4ec3-935f-5a98769a0b90" />
<img width="1286" height="632" alt="image" src="https://github.com/user-attachments/assets/4a87d71a-5c25-4030-afb5-a36f06485ed1" />

<img width="1318" height="1010" alt="image" src="https://github.com/user-attachments/assets/cac79fd3-1f4e-490c-992e-04d4b2ab783f" />
<img width="1608" height="934" alt="image" src="https://github.com/user-attachments/assets/53b663d8-2ace-4b36-8c57-f0d96cb159fd" />
<img width="1770" height="946" alt="image" src="https://github.com/user-attachments/assets/421c50df-72e7-4831-b4c8-85100bb3fdd4" />

<img width="1244" height="834" alt="image" src="https://github.com/user-attachments/assets/296cb065-7444-470e-bcad-c3c6c1051ec4" />
<img width="1604" height="714" alt="image" src="https://github.com/user-attachments/assets/8aa90be6-5919-408b-9e68-0d4ddf3b2db6" />
<img width="1714" height="1238" alt="image" src="https://github.com/user-attachments/assets/83ac35f1-0492-4ea5-b75e-f504fdd7b217" />
<img width="1288" height="852" alt="image" src="https://github.com/user-attachments/assets/18e679b3-865b-466f-a490-5afb8e01899a" />

# End: explanation of the Node Insert Code

# Find The Lowest Value in a BST Subtree
<img width="2044" height="938" alt="image" src="https://github.com/user-attachments/assets/25bf8852-81a7-4f8f-b0b6-a158596d0f74" />
<img width="1902" height="628" alt="image" src="https://github.com/user-attachments/assets/49359759-d331-4504-aaf0-63824082e1ee" />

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

def minValueNode(node):
  current = node
  while current.left is not None:
    current = current.left
  return current

root = TreeNode(13)
node7 = TreeNode(7)
node15 = TreeNode(15)
node3 = TreeNode(3)
node8 = TreeNode(8)
node14 = TreeNode(14)
node19 = TreeNode(19)
node18 = TreeNode(18)

root.left = node7
root.right = node15

node7.left = node3
node7.right = node8

node15.left = node14
node15.right = node19

node19.left = node18

# Traverse
inOrderTraversal(root)

# Find Lowest
print("\nLowest value:",minValueNode(root).data)

```
# Explanation of the above Code: Finding the Lowest Value in a BST
<img width="1968" height="1466" alt="image" src="https://github.com/user-attachments/assets/1d660e5d-1d85-465e-99c3-7352d919277d" />
<img width="1714" height="634" alt="image" src="https://github.com/user-attachments/assets/240bcfb5-e5d8-4995-8ab6-f46d56752a02" />
<img width="1368" height="802" alt="image" src="https://github.com/user-attachments/assets/0d18fd01-0536-49a6-9c37-b0ee5bd8dadc" />
<img width="1340" height="698" alt="image" src="https://github.com/user-attachments/assets/a33eca04-29cc-4c0a-a628-29def4da176d" />
<img width="1270" height="1138" alt="image" src="https://github.com/user-attachments/assets/ef64eff0-853b-4a4d-89e2-139c3f082836" />
<img width="1306" height="1000" alt="image" src="https://github.com/user-attachments/assets/6fbe889e-63c4-4341-a6cc-7005156e58cd" />
<img width="1182" height="892" alt="image" src="https://github.com/user-attachments/assets/559d78ed-8b30-4938-a0c9-a6b3f0efeaf0" />
<img width="1248" height="1140" alt="image" src="https://github.com/user-attachments/assets/225eb670-e2f1-49ad-961e-4670694f8353" />
<img width="1242" height="684" alt="image" src="https://github.com/user-attachments/assets/faef5a4c-e4bc-4a76-8830-e5b99b925fd9" />
<img width="1444" height="824" alt="image" src="https://github.com/user-attachments/assets/e23a5d08-c1a4-4596-bae7-ea85a076e89d" />
<img width="1530" height="1162" alt="image" src="https://github.com/user-attachments/assets/6eb334a9-a20e-4c50-93a5-fd7b54fefed1" />
<img width="1328" height="846" alt="image" src="https://github.com/user-attachments/assets/740f0e7a-629a-47c2-8a8a-870ce1f62791" />
#Explanation of the above Code: Finding the Lowest Value in a BST: End

# Delete a Node in a BST
<img width="2044" height="1122" alt="image" src="https://github.com/user-attachments/assets/0c790af3-d56a-44b7-bf16-ddb3e433c315" />

```python
def delete(node, data):
  if not node:
    return None

  if data < node.data:
    node.left = delete(node.left, data)
  elif data > node.data:
    node.right = delete(node.right, data)
  else:
    # Node with only one child or no child
    if not node.left:
      temp = node.right
      node = None
      return temp
    elif not node.right:
      temp = node.left
      node = None
      return temp

    # Node with two children, get the in-order successor
    node.data = minValueNode(node.right).data
    node.right = delete(node.right, node.data)

  return node

# Delete node 15
delete(root,15)

```
<img width="2064" height="684" alt="image" src="https://github.com/user-attachments/assets/911fd032-7703-4363-ae1b-3219a023c408" />

# Full Code: Deletion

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

def minValueNode(node):
    current = node
    while current.left is not None:
        current = current.left
    return current

def delete(node, data):
    if not node:
        return None

    if data < node.data:
        node.left = delete(node.left, data)
    elif data > node.data:
        node.right = delete(node.right, data)
    else:
        # Node with only one child or no child
        if not node.left:
            temp = node.right
            node = None
            return temp
        elif not node.right:
            temp = node.left
            node = None
            return temp

        # Node with two children, get the in-order successor
        node.data = minValueNode(node.right).data
        node.right = delete(node.right, node.data)

    return node

root = TreeNode(13)
node7 = TreeNode(7)
node15 = TreeNode(15)
node3 = TreeNode(3)
node8 = TreeNode(8)
node14 = TreeNode(14)
node19 = TreeNode(19)
node18 = TreeNode(18)

root.left = node7
root.right = node15

node7.left = node3
node7.right = node8

node15.left = node14
node15.right = node19

node19.left = node18

# Traverse
inOrderTraversal(root)

# Delete node 15
delete(root,15)

# Traverse
print() # Creates a new line
inOrderTraversal(root)

```
<img width="718" height="256" alt="image" src="https://github.com/user-attachments/assets/f30ddbc4-73b8-470e-9930-ab2371924dcc" />

# Explanation of the Deletion Code: Start
<img width="1812" height="822" alt="image" src="https://github.com/user-attachments/assets/da4dc199-add8-4d24-934a-07c7e9c4846c" />

<img width="1730" height="1056" alt="image" src="https://github.com/user-attachments/assets/7b39cb74-5443-4a69-9cb4-9bdbc242967a" />
<img width="984" height="270" alt="image" src="https://github.com/user-attachments/assets/85478fa1-cec9-4393-9525-fb0a7bd0c633" />
<img width="1670" height="1246" alt="image" src="https://github.com/user-attachments/assets/89f134af-457b-4666-82c2-9bca749d6d4a" />
<img width="1474" height="912" alt="image" src="https://github.com/user-attachments/assets/baf81911-91c4-495b-84a0-7185d1d1408e" />
<img width="1382" height="1104" alt="image" src="https://github.com/user-attachments/assets/eec34cc3-ac5b-4df5-8f2e-cb1042b563ea" />
<img width="1064" height="846" alt="image" src="https://github.com/user-attachments/assets/4dfb5ec9-31f7-494e-bd59-3db0e1ecea05" />
<img width="1220" height="846" alt="image" src="https://github.com/user-attachments/assets/846a3074-17b9-4804-a356-18fa77317380" />
<img width="1126" height="698" alt="image" src="https://github.com/user-attachments/assets/3982144c-cefd-4510-a64c-ad2a41763c7e" />
<img width="1754" height="1144" alt="image" src="https://github.com/user-attachments/assets/810b2f38-74e5-467d-97af-01a911630cce" />
<img width="1250" height="736" alt="image" src="https://github.com/user-attachments/assets/1d91ee10-7dc9-437f-92c0-523048808879" />
<img width="1470" height="950" alt="image" src="https://github.com/user-attachments/assets/67f1f233-2b45-4787-91ab-dfa2877db7e7" />
<img width="1116" height="1122" alt="image" src="https://github.com/user-attachments/assets/b15e3efa-4bdd-4c21-93c5-01d18e5b6df5" />
<img width="1044" height="838" alt="image" src="https://github.com/user-attachments/assets/d21e5e4d-2ed3-46c1-9ee2-99c34217c0a3" />
<img width="1134" height="900" alt="image" src="https://github.com/user-attachments/assets/de1f5e4d-8a31-417a-8596-618bf87cc841" />

# Explanation of the Deletion Code: End

# Step-by-step Explanation of Deletion code: Start
<img width="1656" height="712" alt="image" src="https://github.com/user-attachments/assets/0f19b6b5-4998-47aa-98f1-6b807d11fd34" />
<img width="1154" height="1114" alt="image" src="https://github.com/user-attachments/assets/d49e4e66-8120-4bb1-88f3-c412b8939489" />
<img width="1462" height="1124" alt="image" src="https://github.com/user-attachments/assets/c2d5069d-52da-4c1b-abd6-cd3ed8c1dd2a" />
### 2nd Step
<img width="1518" height="980" alt="image" src="https://github.com/user-attachments/assets/8c30bfb8-f63a-4daa-aac8-a0e283eddb68" />
<img width="1346" height="1002" alt="image" src="https://github.com/user-attachments/assets/b4c5d5e6-5bc3-43e0-aa56-399131b81029" />
<img width="1368" height="1018" alt="image" src="https://github.com/user-attachments/assets/75652427-250b-4506-b4d4-050a26c4fb00" />
<img width="1348" height="990" alt="image" src="https://github.com/user-attachments/assets/6bd9ba18-0575-46b4-97c1-2d4413ee004d" />
<img width="1606" height="1250" alt="image" src="https://github.com/user-attachments/assets/dae4a774-9dba-4101-ae38-6f58a96eac1f" />

<img width="1662" height="784" alt="image" src="https://github.com/user-attachments/assets/18cbf77a-8cdc-4374-92c1-1a62624889c5" />
<img width="1580" height="970" alt="image" src="https://github.com/user-attachments/assets/91b3fbbf-ef07-49c7-ad85-7548a045834a" />
<img width="1268" height="762" alt="image" src="https://github.com/user-attachments/assets/61269274-6d64-4c2a-b547-8c2761f54555" />
<img width="1172" height="950" alt="image" src="https://github.com/user-attachments/assets/47cc2ea0-fabe-43f9-ac90-4f3a8b2b5921" />
<img width="1570" height="548" alt="image" src="https://github.com/user-attachments/assets/2f9ec5fe-f4b0-4a39-9b66-ad264d466bbc" />
<img width="1290" height="1036" alt="image" src="https://github.com/user-attachments/assets/ce5fb162-6830-4b2c-9919-252755bf6a60" />
<img width="1512" height="1164" alt="image" src="https://github.com/user-attachments/assets/a1de41d4-53b8-469d-a490-a181507d8152" />
<img width="1564" height="494" alt="image" src="https://github.com/user-attachments/assets/5d312e9e-5fd6-469a-b7b8-e1c31799d8a7" />
<img width="1142" height="946" alt="image" src="https://github.com/user-attachments/assets/0ef209e6-72d7-4adb-98ff-e22ffb6ae0d2" />

### Step 3
<img width="1724" height="898" alt="image" src="https://github.com/user-attachments/assets/f4aa4c09-2f74-4dc0-805a-cca19342c4aa" />
<img width="1582" height="988" alt="image" src="https://github.com/user-attachments/assets/b1e112b4-883f-4644-b1b2-9243103081ad" />
<img width="1656" height="952" alt="image" src="https://github.com/user-attachments/assets/ae3976f4-5237-4ed4-a9c2-a6609eb25250" />
<img width="1376" height="1216" alt="image" src="https://github.com/user-attachments/assets/21ad20aa-5184-45c3-8f32-6e9b8c171cf3" />
<img width="1636" height="162" alt="image" src="https://github.com/user-attachments/assets/36e0b928-cbd0-4f31-8950-106c9b645cc2" />

### Step 4: explanation
<img width="1458" height="746" alt="image" src="https://github.com/user-attachments/assets/ec3c310d-40dd-40f2-a6bb-76cfe2362bb9" />
<img width="1640" height="1060" alt="image" src="https://github.com/user-attachments/assets/70d21768-98be-4003-ae19-9b25412fae1f" />
<img width="1360" height="782" alt="image" src="https://github.com/user-attachments/assets/f478e2af-5688-46dc-91b7-ac1552eca133" />
<img width="1252" height="492" alt="image" src="https://github.com/user-attachments/assets/526e75de-343c-4ffe-8eee-4f3a1dcac16f" />
<img width="1766" height="666" alt="image" src="https://github.com/user-attachments/assets/4f140e55-a729-4c45-b2a7-e13c5eb4933e" />
<img width="1228" height="698" alt="image" src="https://github.com/user-attachments/assets/897ca5ae-08a0-4e7a-8414-20fbd226fa4a" />
<img width="1318" height="510" alt="image" src="https://github.com/user-attachments/assets/6c94fc54-4392-42ec-895c-f363449f1e78" />
<img width="1392" height="1000" alt="image" src="https://github.com/user-attachments/assets/96bb461f-ae5d-4474-ba77-f0af9d990937" />
<img width="1418" height="960" alt="image" src="https://github.com/user-attachments/assets/e3129874-6036-4b83-9742-0e3155f78d93" />
<img width="1128" height="502" alt="image" src="https://github.com/user-attachments/assets/3d7349da-0395-4854-8549-4e51ff34b81d" />

### Step5
<img width="1524" height="784" alt="image" src="https://github.com/user-attachments/assets/a87a47ca-da98-4f2c-938b-35cecabb4f72" />
<img width="2040" height="1190" alt="image" src="https://github.com/user-attachments/assets/d089d725-d605-4e2d-aa5e-846f90b1fa89" />
<img width="1534" height="782" alt="image" src="https://github.com/user-attachments/assets/d64a44a7-5263-4cbe-9c29-29cac4e73a10" />
<img width="1436" height="1134" alt="image" src="https://github.com/user-attachments/assets/bfb817c2-9007-403d-b04c-a3a4b0ab449e" />
<img width="1632" height="934" alt="image" src="https://github.com/user-attachments/assets/45f9dc0e-62bd-4f4a-813b-dfe990a5ec9f" />
<img width="1440" height="1070" alt="image" src="https://github.com/user-attachments/assets/cb552175-3b6a-475b-8658-632c1c92fae7" />
<img width="1720" height="1166" alt="image" src="https://github.com/user-attachments/assets/ef9c7c0e-4c59-4263-b0c8-c73976c11a33" />
<img width="1760" height="624" alt="image" src="https://github.com/user-attachments/assets/e6eb7597-a949-485d-934d-841552c40dbd" />
<img width="2060" height="1002" alt="image" src="https://github.com/user-attachments/assets/b7ddf02e-246c-405a-976c-bd7474d3a194" />
<img width="1480" height="818" alt="image" src="https://github.com/user-attachments/assets/16a4b065-b065-42f9-ae1c-1407196630bf" />
<img width="1318" height="936" alt="image" src="https://github.com/user-attachments/assets/658487b5-ef97-4982-b8f2-1bad132cc077" />
<img width="1122" height="688" alt="image" src="https://github.com/user-attachments/assets/41774c9e-702e-4448-af41-2fa2750f8122" />
<img width="1572" height="962" alt="image" src="https://github.com/user-attachments/assets/21353805-f595-4d47-b2d0-4a189c7bf736" />
<img width="1626" height="1042" alt="image" src="https://github.com/user-attachments/assets/7f2874bc-390e-4d85-bb50-f0ba53dc7811" />
<img width="1662" height="1022" alt="image" src="https://github.com/user-attachments/assets/cf5068a3-7550-49c0-9190-97f4c34897d2" />
<img width="1696" height="1198" alt="image" src="https://github.com/user-attachments/assets/5794934d-82de-41aa-942d-f47ff6b75aef" />
<img width="1572" height="816" alt="image" src="https://github.com/user-attachments/assets/f3dbb4dd-63ee-43ea-a336-aff0681ae4a6" />

### Step 6
<img width="1850" height="922" alt="image" src="https://github.com/user-attachments/assets/554514a4-d5eb-462b-8e68-478125bcd872" />
<img width="1638" height="886" alt="image" src="https://github.com/user-attachments/assets/154b1091-afe6-4f31-88a5-52c8e406d31e" />
<img width="1544" height="798" alt="image" src="https://github.com/user-attachments/assets/7c5fb3e7-a4ee-4abc-9dfe-616c13d43128" />
<img width="1340" height="818" alt="image" src="https://github.com/user-attachments/assets/f9c46760-e69f-44cf-869b-3f53e2096682" />
<img width="1168" height="596" alt="image" src="https://github.com/user-attachments/assets/e27231ec-68bc-4f18-beb6-52a1aea6b2aa" />
<img width="1652" height="1230" alt="image" src="https://github.com/user-attachments/assets/ea1ec4d1-65ab-44a6-bfc0-cb6e34fe013a" />
<img width="1554" height="892" alt="image" src="https://github.com/user-attachments/assets/4dfd679f-93ec-4b84-b5d7-c0358044ae24" />
<img width="1364" height="750" alt="image" src="https://github.com/user-attachments/assets/a948889e-7bf6-45db-8458-957281bb3075" />
<img width="1276" height="648" alt="image" src="https://github.com/user-attachments/assets/1e315627-19cf-4415-9ba3-85eb0c3310d6" />
<img width="1550" height="768" alt="image" src="https://github.com/user-attachments/assets/f7ff4edd-b9d1-4ef8-905e-3f1ab155c425" />
<img width="1764" height="890" alt="image" src="https://github.com/user-attachments/assets/1b4e6383-f3ab-461b-b59f-2da62e21bc1b" />
<img width="1566" height="1180" alt="image" src="https://github.com/user-attachments/assets/6860b9d0-25e1-4caa-bd76-caf30e8da180" />
<img width="1532" height="1004" alt="image" src="https://github.com/user-attachments/assets/42f0add4-d8c9-45f3-b2bc-9c4fd35916ab" />
<img width="1426" height="1036" alt="image" src="https://github.com/user-attachments/assets/2f8d2ce3-5ebc-409e-8d80-b2a124aa95a1" />
<img width="1246" height="1142" alt="image" src="https://github.com/user-attachments/assets/0f22672a-c960-435a-88bc-b939817e7842" />
<img width="1160" height="1096" alt="image" src="https://github.com/user-attachments/assets/ea3dc14e-aed4-4a25-9cf5-f6f0d77e0275" />
<img width="1142" height="868" alt="image" src="https://github.com/user-attachments/assets/1f23d62c-0462-45d4-8485-cc296e27cf25" />
<img width="1540" height="1180" alt="image" src="https://github.com/user-attachments/assets/667c9ddc-492a-4781-a9e2-52ec7862b1ad" />
<img width="1474" height="1020" alt="image" src="https://github.com/user-attachments/assets/b1e37b34-8866-47cb-87fe-4e5df26a0e23" />
<img width="1170" height="448" alt="image" src="https://github.com/user-attachments/assets/afdbaa1d-2e9f-4a5d-a7fe-8f3ba5f79642" />
<img width="1726" height="1182" alt="image" src="https://github.com/user-attachments/assets/2b4bb8c1-5372-4786-89ef-22100af3026e" />
<img width="1354" height="848" alt="image" src="https://github.com/user-attachments/assets/3571d877-563d-494a-b7db-dcb130718759" />
<img width="1292" height="786" alt="image" src="https://github.com/user-attachments/assets/c3c5e125-c984-4c9d-97e6-6e1004ff07ea" />
<img width="1436" height="1150" alt="image" src="https://github.com/user-attachments/assets/2609a81f-b08d-4550-a5dd-792917a2f22c" />
<img width="1454" height="1056" alt="image" src="https://github.com/user-attachments/assets/680bd128-e9bf-45b7-86b1-d286b67492c9" />
<img width="1420" height="1168" alt="image" src="https://github.com/user-attachments/assets/cc68ca4f-dce6-4016-9780-24f07e3576f5" />
<img width="1336" height="978" alt="image" src="https://github.com/user-attachments/assets/39c51e86-3b97-434c-b1e7-6af0e166152e" />
<img width="1364" height="766" alt="image" src="https://github.com/user-attachments/assets/bcf85495-040c-45ad-8b58-18a8dd38580b" />
<img width="1362" height="838" alt="image" src="https://github.com/user-attachments/assets/ee376f1e-1ceb-4239-873c-d69a11e2035a" />
<img width="1058" height="950" alt="image" src="https://github.com/user-attachments/assets/2507aa2e-7ae8-4815-8c4b-fe0f2164c331" />
<img width="1140" height="320" alt="image" src="https://github.com/user-attachments/assets/a128358c-3173-4d3f-ae2d-01216b517ea8" />

### Step 7: Explanation
<img width="1884" height="1198" alt="image" src="https://github.com/user-attachments/assets/a9974aea-9acf-4784-a95c-82e27d18dc68" />
<img width="1646" height="732" alt="image" src="https://github.com/user-attachments/assets/14c7308d-78b3-45f6-ad2a-46c57cb97e1e" />
<img width="1006" height="836" alt="image" src="https://github.com/user-attachments/assets/4462886b-ba2c-4979-a85b-32b7ac3306e5" />
<img width="1068" height="610" alt="image" src="https://github.com/user-attachments/assets/5102a362-66a1-4bf7-a55f-6699d72756a3" />
<img width="1182" height="678" alt="image" src="https://github.com/user-attachments/assets/108b7d46-ad5e-4145-9489-2d34dde7d8e2" />
<img width="1154" height="810" alt="image" src="https://github.com/user-attachments/assets/3f2698dd-f445-4b9f-9f88-64ea35367b2b" />
<img width="1384" height="1120" alt="image" src="https://github.com/user-attachments/assets/c37d8e4e-9cdd-4923-97f1-fe441ff7e070" />
<img width="1522" height="864" alt="image" src="https://github.com/user-attachments/assets/e834af84-ea20-44bc-b863-a56f84136754" />

# Step-by-step Explanation of Deletion code: End
#BST Compared to Other Data Structures
<img width="1784" height="710" alt="image" src="https://github.com/user-attachments/assets/e74f75fb-6994-40a9-8a4f-5d8f08b5f595" />

# Explanation: BST compared to other data structures--start
<img width="1806" height="608" alt="image" src="https://github.com/user-attachments/assets/8dea8971-49ed-4f03-934a-c1652d5822a5" />
<img width="1642" height="824" alt="image" src="https://github.com/user-attachments/assets/5a37fb34-6277-4b84-adb6-60af09063564" />
<img width="1746" height="546" alt="image" src="https://github.com/user-attachments/assets/29c14c79-3fd4-4ffd-b061-7d6175dc2e1b" />
<img width="1626" height="650" alt="image" src="https://github.com/user-attachments/assets/8f11ebb1-7ec9-4ef6-9bd8-0534bd3d8dc2" />
<img width="1930" height="606" alt="image" src="https://github.com/user-attachments/assets/7213b413-e1e4-422e-b993-ddcaf52266f2" />

# Explanation: BST compared to other data structures--END

# BST Balance and Time Complexity
BST Balance and Time Complexity
<img width="2012" height="972" alt="image" src="https://github.com/user-attachments/assets/6dda6803-ec18-4a6c-b6b4-7a8f74621c3f" />
<img width="2012" height="972" alt="image" src="https://github.com/user-attachments/assets/6dda6803-ec18-4a6c-b6b4-7a8f74621c3f" />
<img width="1960" height="474" alt="image" src="https://github.com/user-attachments/assets/b9518636-9b02-40c9-bc23-2c28e8cf0a31" />
<img width="1960" height="474" alt="image" src="https://github.com/user-attachments/assets/b9518636-9b02-40c9-bc23-2c28e8cf0a31" />
<img width="1786" height="1066" alt="image" src="https://github.com/user-attachments/assets/8b9c95a8-198b-48c2-9185-a8ee89d958ef" />
<img width="1786" height="1066" alt="image" src="https://github.com/user-attachments/assets/8b9c95a8-198b-48c2-9185-a8ee89d958ef" />


QQQQQQQQQQQQQQQQQQUUUUUUUUUUUUUUUUUUUUUUUUUUUUU
```python
class TreeNode:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None

def search(node, target, path="Root"):
    if node is None:
        print(f"{target} not found in the tree.")
        print(f"Path taken: {path}")
        return None, path

    print(f"Checking {path} node with value: {node.data}")

    if node.data == target:
        print(f"✅ Found {target} at {path} node.")
        return node, path

    elif target < node.data:
        return search(node.left, target, path + " -> Left")

    else:
        return search(node.right, target, path + " -> Right")


# Build the BST
root = TreeNode(13)
node7 = TreeNode(7)
node15 = TreeNode(15)
node3 = TreeNode(3)
node8 = TreeNode(8)
node14 = TreeNode(14)
node19 = TreeNode(19)
node18 = TreeNode(18)

root.left = node7
root.right = node15

node7.left = node3
node7.right = node8

node15.left = node14
node15.right = node19

node19.left = node18

# Search for a value
result, path = search(root, 18)

if result:
    print(f"\nFound the node with value: {result.data}")
    print(f"Full path: {path}")
else:
    print("\nValue not found in the BST.")
    print(f"Path taken: {path}")


```
<img width="1686" height="1072" alt="image" src="https://github.com/user-attachments/assets/5c390696-2d93-483e-a76a-20ac19115ae9" />
<img width="1700" height="934" alt="image" src="https://github.com/user-attachments/assets/69fccab4-5457-4369-ac31-f798e2609ed4" />
<img width="1534" height="1128" alt="image" src="https://github.com/user-attachments/assets/254390e0-81d9-4d95-92e8-801cd687bb3e" />
<img width="1602" height="180" alt="image" src="https://github.com/user-attachments/assets/6a646811-1caf-4b20-ba04-1db15225c19c" />

```python
class TreeNode:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None

def search(node, target, path="Root"):
    if node is None:
        print(f"{target} not found in the tree.")
        print(f"Path taken: {path}")
        return None, path

    print(f"Checking {path} node with value: {node.data}")

    if node.data == target:
        print(f"✅ Found {target} at {path} node.")
        return node, path

    elif target < node.data:
        return search(node.left, target, path + " -> Left")

    else:
        return search(node.right, target, path + " -> Right")


# Build the BST
root = TreeNode(13)
node7 = TreeNode(7)
node15 = TreeNode(15)
node3 = TreeNode(3)
node8 = TreeNode(8)
node14 = TreeNode(14)
node19 = TreeNode(19)
node18 = TreeNode(18)

root.left = node7
root.right = node15

node7.left = node3
node7.right = node8

node15.left = node14
node15.right = node19

node19.left = node18

# Search for a value
result, path = search(root, 18)

if result:
    print(f"\nFound the node with value: {result.data}")
    print(f"Full path: {path}")
else:
    print("\nValue not found in the BST.")
    print(f"Path taken: {path}")
```
<img width="1298" height="304" alt="image" src="https://github.com/user-attachments/assets/02c35513-6987-4ae0-89fd-8a11924dfd94" />

<img width="1688" height="1140" alt="image" src="https://github.com/user-attachments/assets/cd4f9cbe-3692-4bb3-839f-07a2f4f31fc2" />
<img width="1692" height="1096" alt="image" src="https://github.com/user-attachments/assets/cf76d54d-91b5-420e-8e91-41403c22e4fa" />

<img width="1230" height="478" alt="image" src="https://github.com/user-attachments/assets/398cc4c3-79ce-4958-8c67-d4dea29b447a" />
<img width="1636" height="596" alt="image" src="https://github.com/user-attachments/assets/871052ad-d754-45ef-a445-58e2e0275c74" />
<img width="1638" height="956" alt="image" src="https://github.com/user-attachments/assets/0b0b36dd-d37e-4513-b016-606c44a6b7af" />
<img width="1666" height="790" alt="image" src="https://github.com/user-attachments/assets/4cca008b-e632-43f6-ac5f-00a11b6b15d9" />
<img width="1414" height="936" alt="image" src="https://github.com/user-attachments/assets/eb291a04-1ddc-468f-b748-10c0b9e19078" />
<img width="1868" height="1064" alt="image" src="https://github.com/user-attachments/assets/f739364f-23fb-4213-8876-89ad155a6057" />
<img width="1760" height="1084" alt="image" src="https://github.com/user-attachments/assets/da200596-6ab5-4b4a-80c4-cf375225b376" />
<img width="1470" height="900" alt="image" src="https://github.com/user-attachments/assets/c67669a8-2f3f-49e7-bb2a-2971b5feb6a4" />

# Practice: Start
```python

def search():
  path="root"
  path=path+"->left"
  path=path+"->right"
  return path
  #print(path)
search()
```
<img width="756" height="394" alt="image" src="https://github.com/user-attachments/assets/07883ff7-45ea-4f0d-9f17-c28188a5e415" />
<img width="748" height="380" alt="image" src="https://github.com/user-attachments/assets/7d726cbf-f38a-4eb7-a0da-840040c0adaf" />


# Practice: End

# Full Deletion Code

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

def minValueNode(node):
    current = node
    while current.left is not None:
        current = current.left
    return current

def delete(node, data):
    if not node:
        return None

    if data < node.data:
        node.left = delete(node.left, data)
    elif data > node.data:
        node.right = delete(node.right, data)
    else:
        # Node with only one child or no child
        if not node.left:
            temp = node.right
            node = None
            return temp
        elif not node.right:
            temp = node.left
            node = None
            return temp

        # Node with two children, get the in-order successor
        node.data = minValueNode(node.right).data
        node.right = delete(node.right, node.data)

    return node

root = TreeNode(13)
node7 = TreeNode(7)
node15 = TreeNode(15)
node3 = TreeNode(3)
node8 = TreeNode(8)
node14 = TreeNode(14)
node19 = TreeNode(19)
node18 = TreeNode(18)

root.left = node7
root.right = node15

node7.left = node3
node7.right = node8

node15.left = node14
node15.right = node19

node19.left = node18

# Traverse
inOrderTraversal(root)

# Delete node 15
delete(root,15)

# Traverse
print() # Creates a new line
inOrderTraversal(root)
```
# Explanation of the Deletion Code: Teacher: CL: Start
<img width="1618" height="954" alt="image" src="https://github.com/user-attachments/assets/73a1df91-60be-4318-be47-71a842caddd7" />
<img width="1404" height="460" alt="image" src="https://github.com/user-attachments/assets/ac1fb475-305d-4cc8-9295-b398a79733e3" />
<img width="1720" height="1140" alt="image" src="https://github.com/user-attachments/assets/613f10c2-e049-41a1-ade3-2e0324f824bd" />
<img width="1784" height="914" alt="image" src="https://github.com/user-attachments/assets/49e460e5-8aef-4f6e-9865-ddd752c14c54" />
<img width="1706" height="664" alt="image" src="https://github.com/user-attachments/assets/8bff8662-66eb-4c3e-afc8-025972d268f7" />
<img width="1598" height="950" alt="image" src="https://github.com/user-attachments/assets/a5f7c8f9-37ea-46a3-869b-7defc132d6e9" />
<img width="1576" height="418" alt="image" src="https://github.com/user-attachments/assets/e6b46ae4-dbfb-469b-b92d-53dc17f6125d" />
<img width="1530" height="932" alt="image" src="https://github.com/user-attachments/assets/fae20127-07ed-40cc-91f8-9fc1bd1622ad" />
<img width="1562" height="670" alt="image" src="https://github.com/user-attachments/assets/67dd034f-2968-4800-a31f-96978a15d5a3" />
<img width="1736" height="846" alt="image" src="https://github.com/user-attachments/assets/b05f378d-753b-4d49-bf54-8aa018ba922d" />
<img width="1006" height="518" alt="image" src="https://github.com/user-attachments/assets/de562641-91cc-495f-9d7c-e791122ba134" />
<img width="1632" height="996" alt="image" src="https://github.com/user-attachments/assets/8f56d681-78c7-4802-a515-91ce06199895" />
<img width="1540" height="724" alt="image" src="https://github.com/user-attachments/assets/c1e96f0e-9c82-4876-b860-ed24044df12f" />
<img width="2068" height="848" alt="image" src="https://github.com/user-attachments/assets/dcc8a989-750f-423d-8cc6-9bd9ccf93716" />
<img width="1166" height="170" alt="image" src="https://github.com/user-attachments/assets/11483cb2-ccc6-479f-a347-0baed0b4a43e" />
<img width="1776" height="616" alt="image" src="https://github.com/user-attachments/assets/e06bfd7f-30ff-483a-8975-3fec6848eab2" />
<img width="1576" height="832" alt="image" src="https://github.com/user-attachments/assets/e015f740-f789-4635-b5f1-4a37d8eefe68" />
<img width="1562" height="708" alt="image" src="https://github.com/user-attachments/assets/0458c6be-ed20-440c-9a91-ece6f8151a52" />
<img width="1190" height="536" alt="image" src="https://github.com/user-attachments/assets/b92ac107-3cb1-4436-9c8b-8d285cb35fb5" />
<img width="1640" height="734" alt="image" src="https://github.com/user-attachments/assets/f8165313-6996-4dc6-8b2a-8bef7aa585fe" />
<img width="1826" height="926" alt="image" src="https://github.com/user-attachments/assets/9109efc5-9a9c-4848-a4b6-6b5effba5974" />
<img width="1394" height="624" alt="image" src="https://github.com/user-attachments/assets/5745eba8-ff59-4916-9666-2c28df01b09e" />
<img width="1524" height="538" alt="image" src="https://github.com/user-attachments/assets/365c7e19-9fc5-4ea4-82bb-fcc84bc716a3" />

# Explanation of the Deletion Code: Teacher: CL: End