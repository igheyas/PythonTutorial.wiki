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
<img width="1936" height="1388" alt="image" src="https://github.com/user-attachments/assets/57d590c5-62db-4019-a1ec-34ec2e3a1ae2" />
