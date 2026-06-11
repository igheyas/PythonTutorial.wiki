# Numpy Stacking
# 3D 

```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.stack((a1,a2),axis=2)
print(ax)
print("the shape of a1",np.shape(a1))
print("the shape of a2",np.shape(a2))
print("the shape of ax",np.shape(ax))

```
<img width="1282" height="910" alt="image" src="https://github.com/user-attachments/assets/b1b2cf45-73e3-4485-b81b-bc99d580725d" />


```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.dstack((a1,a2))
print(ax)
print("The shape of a1:",np.shape(a1))
print("The shape of a2:",np.shape(a2))
print("The shape of ax:",np.shape(ax))
```
<img width="1228" height="654" alt="image" src="https://github.com/user-attachments/assets/d4f553ec-fc6c-49a2-baaa-d34b72547701" />


```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.stack((a1,a2),axis=1)
print(ax)
print("The shape of a1:",np.shape(a1))
print("The shape of a2:",np.shape(a2))
print("The shape of ax:",np.shape(ax))
```
<img width="1318" height="894" alt="image" src="https://github.com/user-attachments/assets/08f756ac-c1b0-4b49-82f5-26d04f3e9a6e" />




```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.hstack((a1,a2))
print(ax)
print("The shape of a1:",np.shape(a1))
print("The shape of a2:",np.shape(a2))
print("The shape of ax:",np.shape(ax))
```
<img width="1216" height="610" alt="image" src="https://github.com/user-attachments/assets/2aa3cd74-d0f6-495d-991f-df5fe8fd27a0" />

```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.stack((a1,a2),axis=0)
print(ax)
```
<img width="1578" height="734" alt="image" src="https://github.com/user-attachments/assets/0bd4381a-17c6-44cc-a8d9-a0f217766029" />


```python
import numpy as np
a1=np.array([[[2,3,4],[5,6,7]],[[8,9,10],[11,12,13]]])
a2=np.array([[[14,15,16],[17,18,19]],[[20,21,22],[23,24,25]]])
ax=np.vstack((a1,a2))
print(ax)
```
<img width="1294" height="656" alt="image" src="https://github.com/user-attachments/assets/25874a79-0612-4599-b342-5ad38d4953cf" />

# Stacking: 2D

```python
import numpy as np
a1=np.array([[2,3,4],[7,5,6]])
a2=np.array([[11,12,13],[14,15,16]])
ax=np.stack((a1,a2),axis=2)
print(ax)
print("The shape of a1:",np.shape(a1))
print("The shape of a2:",np.shape(a2))
print("The shape of ax:",np.shape(ax))
```
<img width="964" height="720" alt="image" src="https://github.com/user-attachments/assets/6e094e17-0983-463d-9331-ca9c479f4432" />


```python
import numpy as np
a1=np.array([[2,3,4],[7,5,6]])
a2=np.array([[11,12,13],[14,15,16]])
ax=np.dstack((a1,a2))
print(ax)
print("The shape of a1:",np.shape(a1))
print("The shape of a2:",np.shape(a2))
print("The shape of ax:",np.shape(ax))
```
<img width="1012" height="772" alt="image" src="https://github.com/user-attachments/assets/cdb84aa7-fe9e-48cd-817f-7def4bef96cf" />

```python
import numpy as np
a1=np.array([[2,3,4],[7,5,6]])
a2=np.array([[11,12,13],[14,15,16]])
ax=np.stack((a1,a2),axis=1)
print(ax)
print("The shape of a1:",np.shape(a1))
print("The shape of a2:",np.shape(a2))
print("The shape of ax:",np.shape(ax))
print("The dimension of a1:", np.ndim(a1))
print("The dimension of ax:", np.ndim(ax))

```
<img width="1092" height="856" alt="image" src="https://github.com/user-attachments/assets/a796f788-0d27-4fb4-af31-175d43f19ead" />


```python
import numpy as np
a1=np.array([[2,3,4],[7,5,6]])
a2=np.array([[11,12,13],[14,15,16]])
ax=np.hstack((a1,a2))
print(ax)
print("The shape of a1:",np.shape(a1))
print("The shape of a2:",np.shape(a2))
print("The shape of ax:",np.shape(ax))
print("The dimension of a1:", np.ndim(a1))
print("The dimension of ax:", np.ndim(ax))
```
<img width="962" height="824" alt="image" src="https://github.com/user-attachments/assets/77aeaf6a-684c-4390-a33a-0c23a6a9df98" />


```python
import numpy as np
a1=np.array([[2,3,4],[7,5,6]])
a2=np.array([[11,12,13],[14,15,16]])
ax=np.stack((a1,a2),axis=0)
print(ax)
```
<img width="1068" height="498" alt="image" src="https://github.com/user-attachments/assets/36d25ab9-60a7-4a3b-89f6-ff42f58d3a78" />

```python
import numpy as np
a1=np.array([[2,3,4],[7,5,6]])
a2=np.array([[11,12,13],[14,15,16]])
ax=np.vstack((a1,a2))
print(ax)
```
<img width="1014" height="438" alt="image" src="https://github.com/user-attachments/assets/ca893558-3018-426a-b1db-9baa7cfc6d5f" />

# Stacking: 1D

```python
import numpy as np
a1=np.array([2,3,4])
a2=np.array([11,12,13])
ax=np.stack((a1,a2),axis=2)
print(ax)
```
<img width="1908" height="908" alt="image" src="https://github.com/user-attachments/assets/89f012e0-9386-4a48-86d7-2a825e8191ba" />

```python
import numpy as np
a1=np.array([2,3,4])
a2=np.array([11,12,13])
ax=np.dstack((a1,a2))
print(ax)
```
<img width="656" height="422" alt="image" src="https://github.com/user-attachments/assets/087f023c-478c-4130-bf27-d3721f87416a" />

```python
import numpy as np
a1=np.array([2,3,4])
a2=np.array([11,12,13])
ax=np.stack((a1,a2),axis=1)
print(ax)
```
<img width="738" height="418" alt="image" src="https://github.com/user-attachments/assets/10881cb4-97e5-4ef2-97a7-4d10fee279bd" />

```python
import numpy as np
a1=np.array([2,3,4])
a2=np.array([11,12,13])
ax=np.hstack((a1,a2))
print(ax)
```
<img width="766" height="364" alt="image" src="https://github.com/user-attachments/assets/c58a678b-c479-42a1-b98a-69648360d039" />

```python
import numpy as np
a1=np.array([2,3,4])
a2=np.array([11,12,13])
ax=np.stack((a1,a2),axis=0)
print(ax)
```
<img width="740" height="390" alt="image" src="https://github.com/user-attachments/assets/6c897615-eae8-4a13-9e6b-495431f142fc" />

```python
import numpy as np
a1=np.array([2,3,4])
a2=np.array([11,12,13])
ax=np.vstack((a1,a2))
print(ax)
```
<img width="694" height="390" alt="image" src="https://github.com/user-attachments/assets/41d0fe4f-5890-4cd8-b9c5-045643a378bb" />

# Split Array:3D
```python
import numpy as np
a=np.array([[[4,5,7,2],[8,9,10,18]],[[11,12,13,19],[14,15,16,17]]])
print("Array Dimension:",np.ndim(a))
px=np.array_split(a,2,axis=2)
print(px)
```
<img width="1396" height="634" alt="image" src="https://github.com/user-attachments/assets/1a49ee86-0d21-42c4-b772-6c08c718f15c" />

```python
import numpy as np
a=np.array([[[4,5,7,2],[8,9,10,18]],[[11,12,13,19],[14,15,16,17]]])
print("Array Dimension:",np.ndim(a))
px=np.dsplit(a,2)
print(px)
```
<img width="1592" height="646" alt="image" src="https://github.com/user-attachments/assets/e66eecbc-c5bf-4a36-bf98-ac94285fb96e" />

```python
import numpy as np
a=np.array([[[4,5,7,2],[8,9,10,18]],[[11,12,13,19],[14,15,16,17]]])
print("Array Dimension:",np.ndim(a))
px=np.array_split(a,2,axis=1)
print(px)
```
<img width="1340" height="510" alt="image" src="https://github.com/user-attachments/assets/a3cbfe38-124f-4e36-a67b-a27368687f16" />

```python
import numpy as np
a=np.array([[[4,5,7,2],[8,9,10,18]],[[11,12,13,19],[14,15,16,17]]])
print("Array Dimension:",np.ndim(a))
px=np.hsplit(a,2)
print(px)
```
<img width="1408" height="476" alt="image" src="https://github.com/user-attachments/assets/0220f087-92ee-4914-9473-95cc05156d2e" />

```python
import numpy as np
a=np.array([[[4,5,7,2],[8,9,10,18]],[[11,12,13,19],[14,15,16,17]]])
print("Array Dimension:",np.ndim(a))
px=np.array_split(a,2,axis=0)
print(px)
```
<img width="1410" height="434" alt="image" src="https://github.com/user-attachments/assets/6d934500-fed1-46cc-b866-e1d9f13596a7" />

```python
import numpy as np
a=np.array([[[4,5,7,2],[8,9,10,18]],[[11,12,13,19],[14,15,16,17]]])
print("Array Dimension:",np.ndim(a))
px=np.vsplit(a,2)
print(px)
```
<img width="1326" height="400" alt="image" src="https://github.com/user-attachments/assets/5c72cff2-02ba-460e-83f0-159d010d2dbf" />

# Split Array: 2D
```python
import numpy as np
a=np.array([[4,5,7,2],[10,11,12,13]])
print("Array Dimension:",np.ndim(a))
px=np.array_split(a,2,axis=2)
print(px)
```
<img width="1950" height="892" alt="image" src="https://github.com/user-attachments/assets/9fed6784-536d-4ae7-8372-421f26ed54cb" />

```python
import numpy as np
a=np.array([[4,5,7,2],[10,11,12,13]])
print("Array Dimension:",np.ndim(a))
px=np.dsplit(a,2)
print(px)
```
<img width="1752" height="900" alt="image" src="https://github.com/user-attachments/assets/579ea6a5-80e0-4fb4-ae5c-3140c6ab89d7" />

```python
import numpy as np
a=np.array([[4,5,7,2],[10,11,12,13]])
print("Array Dimension:",np.ndim(a))
px=np.array_split(a,2,axis=1)
print(px)
```
<img width="1012" height="408" alt="image" src="https://github.com/user-attachments/assets/7c6afea0-0629-41b0-9125-b3ea3bc42440" />

```python
import numpy as np
a=np.array([[4,5,7,2],[10,11,12,13]])
print("Array Dimension:",np.ndim(a))
px=np.hsplit(a,2)
print(px)
```
<img width="1040" height="436" alt="image" src="https://github.com/user-attachments/assets/3cd61b9d-f7ea-4090-9530-3dc929669dae" />

```python
import numpy as np
a=np.array([[4,5,7,2],[10,11,12,13]])
print("Array Dimension:",np.ndim(a))
px=np.array_split(a,2,axis=0)
print(px)
```
<img width="1156" height="354" alt="image" src="https://github.com/user-attachments/assets/4c09d2bb-489d-4ab6-9683-fa7f2ba47bcd" />

```python
import numpy as np
a=np.array([[4,5,7,2],[10,11,12,13]])
print("Array Dimension:",np.ndim(a))
px=np.vsplit(a,2)
print(px)
```
<img width="1168" height="342" alt="image" src="https://github.com/user-attachments/assets/04591b30-e883-422d-a0d9-b09a193370df" />

# Split Array: 1D
```python
import numpy as np
a=np.array([4,5,7,2])
print("Array Dimension:",np.ndim(a))
px=np.array_split(a,2,axis=2)
print(px)
```
<img width="1926" height="914" alt="image" src="https://github.com/user-attachments/assets/dc39b1f3-ef5f-4664-8a6a-69e0aa2a4662" />

```python
import numpy as np
a=np.array([4,5,7,2])
print("Array Dimension:",np.ndim(a))
px=np.dsplit(a,2)
print(px)
```
<img width="1806" height="906" alt="image" src="https://github.com/user-attachments/assets/c3f8d953-e340-4662-8d3e-cac15d25bb5b" />

```python
import numpy as np
a=np.array([4,5,7,2])
print("Array Dimension:",np.ndim(a))
px=np.array_split(a,2,axis=1)
print(px)
```
<img width="1986" height="926" alt="image" src="https://github.com/user-attachments/assets/7298c9c9-eefb-4779-bfd6-e59d9926f34d" />

```python
import numpy as np
a=np.array([4,5,7,2])
print("Array Dimension:",np.ndim(a))
px=np.hsplit(a,2)
print(px)
```
<img width="896" height="356" alt="image" src="https://github.com/user-attachments/assets/57ef213a-6644-44ae-97e2-7207ee47b076" />

```python
import numpy as np
a=np.array([4,5,7,2])
print("Array Dimension:",np.ndim(a))
px=np.array_split(a,2,axis=0)
print(px)
```
<img width="984" height="360" alt="image" src="https://github.com/user-attachments/assets/b2ce9a31-db01-4468-9744-e51da4fb1006" />

```python
import numpy as np
a=np.array([4,5,7,2])
print("Array Dimension:",np.ndim(a))
px=np.vsplit(a,2)
print(px)
```
<img width="1810" height="898" alt="image" src="https://github.com/user-attachments/assets/87e8e5b7-5f70-41a8-97cc-1af423452f7a" />

# Python AVL Trees
<img width="2098" height="698" alt="image" src="https://github.com/user-attachments/assets/828fe5ab-9460-4f50-b3c0-762efdf54a70" />
<img width="2014" height="442" alt="image" src="https://github.com/user-attachments/assets/8b7ef436-d910-41a6-8d18-a89ecc6bfbc8" />
<img width="2068" height="1028" alt="image" src="https://github.com/user-attachments/assets/f32145b4-7d34-41fb-aa51-3fcfefe8d5ee" />
<img width="2028" height="1012" alt="image" src="https://github.com/user-attachments/assets/5ddd89db-2966-4fbb-a5b7-e93bd04f7070" />
<img width="1966" height="410" alt="image" src="https://github.com/user-attachments/assets/d3d37c21-f9c9-4814-8fee-ea9700690329" />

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
<img width="656" height="270" alt="image" src="https://github.com/user-attachments/assets/f499a6e9-d6c9-4416-8ca1-dfd6d53b6313" />

# AVL Delete Node Implementation

```python
def minValueNode(node):
  current = node
  while current.left is not None:
    current = current.left
  return current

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

# Time Complexity for AVL Trees
<img width="2014" height="376" alt="image" src="https://github.com/user-attachments/assets/8bff22c8-3d53-4fb8-a819-1953d20c2c42" />

# Binary Search Tree
<img width="2120" height="678" alt="image" src="https://github.com/user-attachments/assets/31155f3e-4e6c-4c67-a58f-197a9a4b36d0" />
<img width="2114" height="1050" alt="image" src="https://github.com/user-attachments/assets/91c1c480-3ee2-44db-810a-828f2e7d0e4c" />

# Traversal of a Binary Search Tree
<img width="1984" height="620" alt="image" src="https://github.com/user-attachments/assets/711af61c-42db-4935-ab42-7cefee9a8a95" />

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
<img width="812" height="272" alt="image" src="https://github.com/user-attachments/assets/81238554-b295-4c80-83ae-a72418dc3754" />

# Search for a Value in a BST
<img width="2002" height="1006" alt="image" src="https://github.com/user-attachments/assets/a95e0c3a-6918-46c1-99f7-4d82885c5545" />
<img width="804" height="354" alt="image" src="https://github.com/user-attachments/assets/6586ebb2-b69f-4f7e-a1f3-350549152f4c" />

```python
def search(node, target):
  if node is None:
    return None
  elif node.data == target:
    return node
  elif target < node.data:
    return search(node.left, target)
  else:
    return search(node.right, target)

# Search for a value
result = search(root, 13)
if result:
  print(f"Found the node with value: {result.data}")
else:
  print("Value not found in the BST.")
```
<img width="506" height="144" alt="image" src="https://github.com/user-attachments/assets/b194d7f2-2879-476e-9641-e2ba502c795f" />

# To find where the target value is:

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
<img width="1172" height="324" alt="image" src="https://github.com/user-attachments/assets/75f82c8f-dec1-46ca-ae93-22aa99d9b4aa" />

# Insert a Node in a BST
<img width="1974" height="950" alt="image" src="https://github.com/user-attachments/assets/f4403b76-bf62-4f60-8f64-ca2344e214c7" />
<img width="658" height="220" alt="image" src="https://github.com/user-attachments/assets/234d9224-163c-4aac-8ffe-171f63a06962" />

```python
def insert(node, data):
  if node is None:
    return TreeNode(data)
  else:
    if data < node.data:
      node.left = insert(node.left, data)
    elif data > node.data:
      node.right = insert(node.right, data)
  return node

# Inserting new value into the BST
insert(root, 10)
```
<img width="674" height="204" alt="image" src="https://github.com/user-attachments/assets/df74f1a9-4af3-476a-8388-1e591c967094" />

# Find The Lowest Value in a BST Subtree
<img width="2024" height="940" alt="image" src="https://github.com/user-attachments/assets/3045d58f-0213-4fe1-962a-4a24449a0d72" />

```python
def minValueNode(node):
  current = node
  while current.left is not None:
    current = current.left
  return current

# Find Lowest
print("\nLowest value:",minValueNode(root).data)
```
<img width="498" height="154" alt="image" src="https://github.com/user-attachments/assets/0b77d1d2-375d-4174-a7a3-70c71ec37b00" />
<img width="1814" height="166" alt="image" src="https://github.com/user-attachments/assets/7bcde4da-f840-48aa-b4e0-d955fbfee48c" />

# Delete a Node in a BST
<img width="2028" height="1148" alt="image" src="https://github.com/user-attachments/assets/ffb7a498-bda2-4225-bd05-bcc3e1003cfe" />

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
<img width="566" height="174" alt="image" src="https://github.com/user-attachments/assets/2bf19aeb-49a2-4bd5-83ba-90fe29cee350" />

# Complexity of BST
<img width="1816" height="754" alt="image" src="https://github.com/user-attachments/assets/1c00babe-5992-45de-b686-34526dd7b6d0" />
<img width="1978" height="374" alt="image" src="https://github.com/user-attachments/assets/2fb388af-2208-4c32-88e7-c05af012fbfd" />
<img width="2004" height="494" alt="image" src="https://github.com/user-attachments/assets/7fa3ec33-cccf-42ee-b82c-9bb96795a853" />
<img width="1726" height="202" alt="image" src="https://github.com/user-attachments/assets/c966eae1-a0a3-4fd2-86b4-eadda2b41f8a" />

# Python Binary Trees
<img width="2002" height="1012" alt="image" src="https://github.com/user-attachments/assets/d0c20e00-6edc-4bc5-96b1-fd5c0d537157" />
# Binary Tree Implementation
<img width="2052" height="358" alt="image" src="https://github.com/user-attachments/assets/6aa9d749-1b8f-4f0f-83b7-a5f78f40fda1" />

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
<img width="1198" height="1170" alt="image" src="https://github.com/user-attachments/assets/3e91de2d-8a01-4f77-bad3-969431dbbe7c" />
<img width="1948" height="832" alt="image" src="https://github.com/user-attachments/assets/d4b631a3-bd8f-4150-aa35-b6bea95c2c82" />
<img width="1974" height="1110" alt="image" src="https://github.com/user-attachments/assets/f655e224-2274-4c7a-9440-bec47a0e0581" />
<img width="1968" height="992" alt="image" src="https://github.com/user-attachments/assets/6a8dd9e1-ffb4-4c95-8b49-91c8f7c23aa7" />
<img width="2046" height="716" alt="image" src="https://github.com/user-attachments/assets/00ab8826-d2cd-4939-998a-3ad1c7268100" />

```python
def preOrderTraversal(node):
  if node is None:
    return
  print(node.data, end=", ")
  preOrderTraversal(node.left)
  preOrderTraversal(node.right)
```
<img width="1830" height="1096" alt="image" src="https://github.com/user-attachments/assets/62495eca-e7b5-44d0-b9db-a8846b920481" />
<img width="2014" height="1224" alt="image" src="https://github.com/user-attachments/assets/7f1df881-871f-44c0-896e-6f6cf5904cfd" />

# Full Code: Pre-Order Traversal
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

# In-order Traversal of Binary Trees
<img width="1986" height="768" alt="image" src="https://github.com/user-attachments/assets/cb58b0d1-b9b2-470f-9f58-95f0ce31a57b" />
```python
def inOrderTraversal(node):
  if node is None:
    return
  inOrderTraversal(node.left)
  print(node.data, end=", ")
  inOrderTraversal(node.right)
```
<img width="1890" height="1068" alt="image" src="https://github.com/user-attachments/assets/4d7d580e-803a-4735-877f-44ec33a19019" />
<img width="1916" height="1204" alt="image" src="https://github.com/user-attachments/assets/90d2ed0a-0cdf-44f6-8822-fab5e4dac8ed" />

# Full code: in-order traversal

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
# Post-order Traversal of Binary Trees
<img width="2040" height="686" alt="image" src="https://github.com/user-attachments/assets/3b871303-1f83-4c9e-9fda-a8878da02cce" />

```python
def postOrderTraversal(node):
  if node is None:
    return
  postOrderTraversal(node.left)
  postOrderTraversal(node.right)
  print(node.data, end=", ")
```
<img width="1870" height="1034" alt="image" src="https://github.com/user-attachments/assets/c35d2da8-952d-4095-8b9f-d45eb839e5b8" />
<img width="1676" height="1168" alt="image" src="https://github.com/user-attachments/assets/689d23d3-a3d5-4526-a92b-54c87e7a65ca" />
# Full code: Post Order Traversal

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

# Python Trees
<img width="2000" height="898" alt="image" src="https://github.com/user-attachments/assets/5062d3e1-57a6-43d1-9732-26ba21202fc3" />
<img width="1614" height="834" alt="image" src="https://github.com/user-attachments/assets/06329aa2-78e2-4465-8ba4-2d3a66e3ed5d" />
<img width="1996" height="656" alt="image" src="https://github.com/user-attachments/assets/ec7cc485-bd67-42e1-90bd-391fb3f37ba8" />
<img width="1958" height="570" alt="image" src="https://github.com/user-attachments/assets/3482e6d0-e322-430b-8b8e-64c0b1311afd" />

# Python Lists and Arrays
<img width="1634" height="1152" alt="image" src="https://github.com/user-attachments/assets/e45a7f12-0312-4ffd-828d-265fc6666fdf" />

```python
# Empty list
x = []

# List with initial values
y = [1, 2, 3, 4, 5]

# List with mixed types
z = [1, "hello", 3.14, True]

print(x)
print(y)
print(z)
```
<img width="1856" height="522" alt="image" src="https://github.com/user-attachments/assets/7bea1760-ba0a-4c8b-a5ab-a03da869bf9c" />

# List Methods
<img width="1868" height="396" alt="image" src="https://github.com/user-attachments/assets/c8b8475c-2ffa-4d7d-bcff-ca534d6ddb76" />

```python
x = [9, 12, 7, 4, 11]

# Add element:
x.append(8)

# Sort list ascending:
x.sort()

print(x)
```
<img width="1950" height="402" alt="image" src="https://github.com/user-attachments/assets/81b3b604-2a89-465c-8af4-623f6dce27e8" />
<img width="1428" height="580" alt="image" src="https://github.com/user-attachments/assets/cd3ae2bb-8263-430d-b3b4-40ab8083666f" />

```python
my_array = [7, 12, 9, 4, 11, 8]
minVal = my_array[0]

for i in my_array:
  if i < minVal:
    minVal = i

print('Lowest value:', minVal)
```
<img width="1598" height="452" alt="image" src="https://github.com/user-attachments/assets/aec3a798-1b0b-497e-95ce-e4f854de6f78" />

# Stacks with Python
<img width="1426" height="488" alt="image" src="https://github.com/user-attachments/assets/4a0f5919-4ac4-4570-b4ca-06bd153d6791" />
<img width="2074" height="936" alt="image" src="https://github.com/user-attachments/assets/c1cec966-a420-418c-8a49-806054b23d00" />
<img width="2012" height="746" alt="image" src="https://github.com/user-attachments/assets/e2242c53-dd9d-4897-85be-d91872231f0e" />

```python
stack = []

# Push
stack.append('A')
stack.append('B')
stack.append('C')
print("Stack: ", stack)

# Peek
topElement = stack[-1]
print("Peek: ", topElement)

# Pop
poppedElement = stack.pop()
print("Pop: ", poppedElement)

# Stack after Pop
print("Stack after Pop: ", stack)

# isEmpty
isEmpty = not bool(stack)
print("isEmpty: ", isEmpty)

# Size
print("Size: ",len(stack))
```
<img width="1250" height="1250" alt="image" src="https://github.com/user-attachments/assets/57e0c65a-0f4c-412d-aaf2-379a6653f3e5" />
<img width="1840" height="312" alt="image" src="https://github.com/user-attachments/assets/4ddb03f5-b596-4a0b-8c32-76608f703efa" />

```python
class Stack:
  def __init__(self):
    self.stack = []

  def push(self, element):
    self.stack.append(element)

  def pop(self):
    if self.isEmpty():
      return "Stack is empty"
    return self.stack.pop()

  def peek(self):
    if self.isEmpty():
      return "Stack is empty"
    return self.stack[-1]

  def isEmpty(self):
    return len(self.stack) == 0

  def size(self):
    return len(self.stack)

# Create a stack
myStack = Stack()

myStack.push('A')
myStack.push('B')
myStack.push('C')

print("Stack: ", myStack.stack)
print("Pop: ", myStack.pop())
print("Stack after Pop: ", myStack.stack)
print("Peek: ", myStack.peek())
print("isEmpty: ", myStack.isEmpty())
print("Size: ", myStack.size())
```
<img width="2220" height="1222" alt="image" src="https://github.com/user-attachments/assets/9ef9126a-2979-4d55-b5fb-535957b80447" />
<img width="1970" height="514" alt="image" src="https://github.com/user-attachments/assets/6478d3b7-5957-4113-871e-2e9b56c26375" />
# Stack Implementation using Linked Lists
<img width="2058" height="996" alt="image" src="https://github.com/user-attachments/assets/c6b6fdea-a93e-42d4-baf7-6760a8185654" />

```python
class Node:
  def __init__(self, value):
    self.value = value
    self.next = None

class Stack:
  def __init__(self):
    self.head = None
    self.size = 0

  def push(self, value):
    new_node = Node(value)
    if self.head:
      new_node.next = self.head
    self.head = new_node
    self.size += 1

  def pop(self):
    if self.isEmpty():
      return "Stack is empty"
    popped_node = self.head
    self.head = self.head.next
    self.size -= 1
    return popped_node.value

  def peek(self):
    if self.isEmpty():
      return "Stack is empty"
    return self.head.value

  def isEmpty(self):
    return self.size == 0

  def stackSize(self):
    return self.size

  def traverseAndPrint(self):
    currentNode = self.head
    while currentNode:
      print(currentNode.value, end=" -> ")
      currentNode = currentNode.next
    print()

myStack = Stack()
myStack.push('A')
myStack.push('B')
myStack.push('C')

print("LinkedList: ", end="")
myStack.traverseAndPrint()
print("Peek: ", myStack.peek())
print("Pop: ", myStack.pop())
print("LinkedList after Pop: ", end="")
myStack.traverseAndPrint()
print("isEmpty: ", myStack.isEmpty())
print("Size: ", myStack.stackSize())
```
# Output:
<img width="984" height="264" alt="image" src="https://github.com/user-attachments/assets/c9813450-86a3-4325-94b4-f1ff3fa76eaa" />

<img width="1602" height="816" alt="image" src="https://github.com/user-attachments/assets/7cb28f3b-8dd9-4c90-8b98-efa74782781d" />

#Queues with Python
<img width="1420" height="470" alt="image" src="https://github.com/user-attachments/assets/c205b674-8764-4608-adef-0d61c0a01f9f" />
<img width="1996" height="904" alt="image" src="https://github.com/user-attachments/assets/b3c666b9-ba16-4297-a6aa-607fbee61ab3" />
<img width="1996" height="808" alt="image" src="https://github.com/user-attachments/assets/d4a60156-3ee9-4ed6-8cca-db5e6ea3e1be" />

```python
queue = []

# Enqueue
queue.append('A')
queue.append('B')
queue.append('C')
print("Queue: ", queue)

# Peek
frontElement = queue[0]
print("Peek: ", frontElement)

# Dequeue
poppedElement = queue.pop(0)
print("Dequeue: ", poppedElement)

print("Queue after Dequeue: ", queue)

# isEmpty
isEmpty = not bool(queue)
print("isEmpty: ", isEmpty)

# Size
print("Size: ", len(queue))

```
<img width="1776" height="868" alt="image" src="https://github.com/user-attachments/assets/2baf8cce-f78e-45fc-8a76-36939fb03bcc" />

<img width="1938" height="260" alt="image" src="https://github.com/user-attachments/assets/b859a200-6868-4a6f-9b19-744437978969" />
<img width="1060" height="432" alt="image" src="https://github.com/user-attachments/assets/c0456a3c-5ca2-47f1-9a2a-b8e2133b3121" />

```python
class Queue:
  def __init__(self):
    self.queue = []
    
  def enqueue(self, element):
    self.queue.append(element)

  def dequeue(self):
    if self.isEmpty():
      return "Queue is empty"
    return self.queue.pop(0)

  def peek(self):
    if self.isEmpty():
      return "Queue is empty"
    return self.queue[0]

  def isEmpty(self):
    return len(self.queue) == 0

  def size(self):
    return len(self.queue)

# Create a queue
myQueue = Queue()

myQueue.enqueue('A')
myQueue.enqueue('B')
myQueue.enqueue('C')

print("Queue: ", myQueue.queue)
print("Peek: ", myQueue.peek())
print("Dequeue: ", myQueue.dequeue())
print("Queue after Dequeue: ", myQueue.queue)
print("isEmpty: ", myQueue.isEmpty())
print("Size: ", myQueue.size())
```
<img width="1802" height="1218" alt="image" src="https://github.com/user-attachments/assets/a166a130-fdfb-4fbc-b881-e20afe5fdfde" />

<img width="2074" height="1054" alt="image" src="https://github.com/user-attachments/assets/a9aad324-144f-4733-855a-3d8e77b5b470" />

```python
class Node:
  def __init__(self, data):
    self.data = data
    self.next = None

class Queue:
  def __init__(self):
    self.front = None
    self.rear = None
    self.length = 0

  def enqueue(self, element):
    new_node = Node(element)
    if self.rear is None:
      self.front = self.rear = new_node
      self.length += 1
      return
    self.rear.next = new_node
    self.rear = new_node
    self.length += 1

  def dequeue(self):
    if self.isEmpty():
      return "Queue is empty"
    temp = self.front
    self.front = temp.next
    self.length -= 1
    if self.front is None:
      self.rear = None
    return temp.data

  def peek(self):
    if self.isEmpty():
      return "Queue is empty"
    return self.front.data

  def isEmpty(self):
    return self.length == 0

  def size(self):
    return self.length

  def printQueue(self):
    temp = self.front
    while temp:
      print(temp.data, end=" -> ")
      temp = temp.next
    print()

# Create a queue
myQueue = Queue()

myQueue.enqueue('A')
myQueue.enqueue('B')
myQueue.enqueue('C')

print("Queue: ", end="")
myQueue.printQueue()
print("Peek: ", myQueue.peek())
print("Dequeue: ", myQueue.dequeue())
print("Queue after Dequeue: ", end="")
myQueue.printQueue()
print("isEmpty: ", myQueue.isEmpty())
print("Size: ", myQueue.size())
```
<img width="864" height="348" alt="image" src="https://github.com/user-attachments/assets/a7a6c569-4708-4c2c-a95d-1f0260e9d54b" />
<img width="1852" height="470" alt="image" src="https://github.com/user-attachments/assets/4dacc592-afe0-4d90-b8a6-09209f0ae275" />
<img width="1024" height="412" alt="image" src="https://github.com/user-attachments/assets/76ec98f1-cb02-4159-8edd-0d40e9f0909a" />

# Linked List
<img width="2060" height="996" alt="image" src="https://github.com/user-attachments/assets/4b7eef44-228b-4ea1-8a9e-62acf69d278b" />
<img width="1812" height="694" alt="image" src="https://github.com/user-attachments/assets/71b62a68-62e2-40b9-a3d0-2a44d6cfabe6" />
<img width="1942" height="756" alt="image" src="https://github.com/user-attachments/assets/3d21ecb9-761b-465a-9d9d-586836640fd2" />
<img width="2014" height="622" alt="image" src="https://github.com/user-attachments/assets/b37f4f32-e884-4d41-9a49-c73e44b69559" />
# Types of Linked Lists
<img width="1998" height="778" alt="image" src="https://github.com/user-attachments/assets/2f176ebb-2e66-486f-909b-8ac05b22cf27" />
<img width="1916" height="410" alt="image" src="https://github.com/user-attachments/assets/ae1f1d44-28e4-49ef-9607-fdb0692c4402" />
<img width="1978" height="1204" alt="image" src="https://github.com/user-attachments/assets/219e97fe-fccf-4690-9dc8-fe7553f8fcf0" />
<img width="1334" height="532" alt="image" src="https://github.com/user-attachments/assets/20b970e5-2afa-473f-a793-0c329ba7abbf" />
# Traversal of a Linked List
<img width="2056" height="746" alt="image" src="https://github.com/user-attachments/assets/add1c442-8cdf-4cca-a0d7-e75ef50047e6" />

```python
class Node:
  def __init__(self, data):
    self.data = data
    self.next = None

def traverseAndPrint(head):
  currentNode = head
  while currentNode:
    print(currentNode.data, end=" -> ")
    currentNode = currentNode.next
  print("null")

node1 = Node(7)
node2 = Node(11)
node3 = Node(3)
node4 = Node(2)
node5 = Node(9)

node1.next = node2
node2.next = node3
node3.next = node4
node4.next = node5

traverseAndPrint(node1)
```
<img width="2064" height="902" alt="image" src="https://github.com/user-attachments/assets/203356b6-da68-4745-8c0f-fe7a08c8e7d2" />

# Find The Lowest Value in a Linked List
<img width="2032" height="794" alt="image" src="https://github.com/user-attachments/assets/9a932f15-10f5-4536-976d-a0980107437e" />

```python
class Node:
  def __init__(self, data):
    self.data = data
    self.next = None

def findLowestValue(head):
  minValue = head.data
  currentNode = head.next
  while currentNode:
    if currentNode.data < minValue:
      minValue = currentNode.data
    currentNode = currentNode.next
  return minValue

node1 = Node(7)
node2 = Node(11)
node3 = Node(3)
node4 = Node(2)
node5 = Node(9)

node1.next = node2
node2.next = node3
node3.next = node4
node4.next = node5

print("The lowest value in the linked list is:", findLowestValue(node1))
```
<img width="2064" height="1010" alt="image" src="https://github.com/user-attachments/assets/d718a7ac-29b9-4e70-a2ed-1f5117e81359" />

# Delete a Node in a Linked List
<img width="1962" height="1142" alt="image" src="https://github.com/user-attachments/assets/c8aafb21-f31c-4174-ba72-c1a574b6aabc" />
<img width="1238" height="256" alt="image" src="https://github.com/user-attachments/assets/cdf0dabd-0ea5-457e-a6e9-bc0e14fa15b1" />

```python
class Node:
  def __init__(self, data):
    self.data = data
    self.next = None

def traverseAndPrint(head):
  currentNode = head
  while currentNode:
    print(currentNode.data, end=" -> ")
    currentNode = currentNode.next
  print("null")

def deleteSpecificNode(head, nodeToDelete):
  if head == nodeToDelete:
    return head.next

  currentNode = head
  while currentNode.next and currentNode.next != nodeToDelete:
    currentNode = currentNode.next

  if currentNode.next is None:
    return head

  currentNode.next = currentNode.next.next

  return head

node1 = Node(7)
node2 = Node(11)
node3 = Node(3)
node4 = Node(2)
node5 = Node(9)

node1.next = node2
node2.next = node3
node3.next = node4
node4.next = node5

print("Before deletion:")
traverseAndPrint(node1)

# Delete node4
node1 = deleteSpecificNode(node1, node4)

print("\nAfter deletion:")
traverseAndPrint(node1)

```
<img width="996" height="408" alt="image" src="https://github.com/user-attachments/assets/65ec585c-9b29-4091-b09d-7cc4812d9f66" />

<img width="1916" height="186" alt="image" src="https://github.com/user-attachments/assets/3e397893-4ee9-4305-b072-2b57df31ad50" />

# Insert a Node in a Linked List
<img width="1960" height="1022" alt="image" src="https://github.com/user-attachments/assets/057b271d-2d40-41b7-862f-2bfcd6f9295a" />

<img width="1228" height="234" alt="image" src="https://github.com/user-attachments/assets/f51bd20c-c63b-4010-8dbe-bfdf2f857c23" />

```python
class Node:
  def __init__(self, data):
    self.data = data
    self.next = None

def traverseAndPrint(head):
  currentNode = head
  while currentNode:
    print(currentNode.data, end=" -> ")
    currentNode = currentNode.next
  print("null")

def insertNodeAtPosition(head, newNode, position):
  if position == 1:
    newNode.next = head
    return newNode

  currentNode = head
  for _ in range(position - 2):
    if currentNode.next is None:
      break
    currentNode = currentNode.next

  newNode.next = currentNode.next
  currentNode.next = newNode
  return head

node1 = Node(7)
node2 = Node(3)
node3 = Node(2)
node4 = Node(9)

node1.next = node2
node2.next = node3
node3.next = node4

print("Original list:")
traverseAndPrint(node1)

# Insert a new node with value 97 at position 2
newNode = Node(97)
node1 = insertNodeAtPosition(node1, newNode, 2)

print("\nAfter insertion:")
traverseAndPrint(node1)
```
<img width="850" height="410" alt="image" src="https://github.com/user-attachments/assets/f2bf1cae-0530-4ffd-a36f-69a8301a7ad6" />
<img width="1976" height="202" alt="image" src="https://github.com/user-attachments/assets/8de8dcd1-6003-470a-9628-da096e9dccfd" />
# Time Complexity of Linked Lists Operations
<img width="1938" height="970" alt="image" src="https://github.com/user-attachments/assets/0244ae47-ef44-47fd-b951-dda48da4e85b" />

# Python Functions
<img width="1152" height="750" alt="image" src="https://github.com/user-attachments/assets/ac3e8656-1830-4355-9701-7a6dae9f934b" />

# Creating a Function
<img width="1710" height="896" alt="image" src="https://github.com/user-attachments/assets/f736aa63-6ce5-4702-8c20-bb3de23b2c47" />

# Calling a Function
<img width="1068" height="416" alt="image" src="https://github.com/user-attachments/assets/09208f80-1bcd-42cf-99cb-fe4427098b1d" />

```python
def my_function():
  print("Hello from a function")

my_function()
```
<img width="1750" height="428" alt="image" src="https://github.com/user-attachments/assets/0f0b2b67-2b52-4fa1-aaef-296c93880a86" />
<img width="1004" height="586" alt="image" src="https://github.com/user-attachments/assets/0f7d0401-8e07-472f-8220-eda04d244501" />

# Function Names
<img width="1522" height="648" alt="image" src="https://github.com/user-attachments/assets/0e4efe61-6c3a-4faf-8d47-a11cd8900bb2" />
<img width="1438" height="522" alt="image" src="https://github.com/user-attachments/assets/2e5ae89e-adbd-48e0-839d-e531d1c282d4" />

# Return Values
<img width="1540" height="550" alt="image" src="https://github.com/user-attachments/assets/53b8b1bf-218f-4205-b591-bf011dee0c1e" />

```python
def get_greeting():
  return "Hello from a function"

message = get_greeting()
print(message)
```
<img width="1780" height="340" alt="image" src="https://github.com/user-attachments/assets/d0a7b1d3-376e-4b16-8a2e-310cc979e1c9" />
<img width="818" height="346" alt="image" src="https://github.com/user-attachments/assets/dea5bc96-7015-43f8-8332-f1988eaf614a" />

```python
def get_greeting():
  return "Hello from a function"

print(get_greeting())
```
<img width="1594" height="328" alt="image" src="https://github.com/user-attachments/assets/7803a943-8f3d-4a59-b6dc-456c12709a8a" />

<img width="1190" height="230" alt="image" src="https://github.com/user-attachments/assets/a701f86f-c548-4aa2-af9c-37cc66f3b339" />

# The pass Statement
<img width="1898" height="428" alt="image" src="https://github.com/user-attachments/assets/f215b22a-7cd0-4984-b9f1-1d3adcb455b4" />

```python
def my_function():
  pass
```
<img width="1774" height="158" alt="image" src="https://github.com/user-attachments/assets/1f6e9f0e-3e00-4f22-8b5a-073b800f8bdb" />

# Python Function Arguments
<img width="1936" height="1038" alt="image" src="https://github.com/user-attachments/assets/4b7e41dc-c1f3-4ce5-a5f4-f6a8bfa77096" />

```python
def my_function(fname):
  print(fname + " Refsnes")

my_function("Emil")
my_function("Tobias")
my_function("Linus")
```
<img width="1522" height="344" alt="image" src="https://github.com/user-attachments/assets/03d8e7fa-ae93-420d-8bef-90dd3d03e07c" />

# Parameters vs Arguments
<img width="1888" height="1044" alt="image" src="https://github.com/user-attachments/assets/30d487d8-8174-4cd9-afe7-02ab2d6ba7de" />

# Number of Arguments
<img width="1538" height="584" alt="image" src="https://github.com/user-attachments/assets/70fbcadb-ee1d-4581-9203-1652d6b29b92" />

```python
def my_function(fname, lname):
  print(fname + " " + lname)

my_function("Emil", "Refsnes")
```
<img width="1460" height="326" alt="image" src="https://github.com/user-attachments/assets/f4f3da24-08d0-4f29-840e-a7c427adbd53" />
<img width="1484" height="570" alt="image" src="https://github.com/user-attachments/assets/22b94600-0c4e-4ca5-86ef-3449ded9d44f" />
<img width="2304" height="398" alt="image" src="https://github.com/user-attachments/assets/46c16d25-af6e-4c25-a563-46b21179749d" />

# Default Parameter Values
<img width="1738" height="408" alt="image" src="https://github.com/user-attachments/assets/419790b8-fb4a-4db2-be7e-ac701153a42c" />

```python
def my_function(name = "friend"):
  print("Hello", name)

my_function("Emil")
my_function("Tobias")
my_function()
my_function("Linus")
```
<img width="1656" height="506" alt="image" src="https://github.com/user-attachments/assets/b350036b-8671-41b2-a97d-631f7e5e31ea" />
<img width="766" height="246" alt="image" src="https://github.com/user-attachments/assets/957cb0d8-5901-4ca5-a9a0-6362c1cc0f40" />

```python
def my_function(country = "Norway"):
  print("I am from", country)

my_function("Sweden")
my_function("India")
my_function()
my_function("Brazil")
```
<img width="1588" height="352" alt="image" src="https://github.com/user-attachments/assets/ba166173-7f1e-44a5-a61f-0c050c8bbd4d" />

# Keyword Arguments
<img width="1254" height="404" alt="image" src="https://github.com/user-attachments/assets/da0b74c8-060a-431a-b9a6-f77d5f320073" />

```python
def my_function(animal, name):
  print("I have a", animal)
  print("My", animal + "'s name is", name)

my_function(animal = "dog", name = "Buddy")
```
<img width="1622" height="320" alt="image" src="https://github.com/user-attachments/assets/7e267883-a001-4272-8235-8d68f4c306b9" />
<img width="1376" height="312" alt="image" src="https://github.com/user-attachments/assets/44614ce1-6653-4559-b011-5790372b55ac" />

```python
def my_function(animal, name):
  print("I have a", animal)
  print("My", animal + "'s name is", name)

my_function(name = "Buddy", animal = "dog")
```
<img width="1742" height="314" alt="image" src="https://github.com/user-attachments/assets/d77a8871-0c03-431e-aa3e-e4191c48dd38" />
<img width="1384" height="228" alt="image" src="https://github.com/user-attachments/assets/ed2fc072-f25a-4de1-b01a-59aff965533c" />

# Positional Arguments
<img width="1546" height="504" alt="image" src="https://github.com/user-attachments/assets/93fbd76e-d1ac-4b0d-9608-483809accd36" />

```python
def my_function(animal, name):
  print("I have a", animal)
  print("My", animal + "'s name is", name)

my_function("dog", "Buddy")
```
<img width="1624" height="334" alt="image" src="https://github.com/user-attachments/assets/c59a7554-abee-47c7-b75b-85d0a2b9cb15" />
<img width="986" height="338" alt="image" src="https://github.com/user-attachments/assets/8aaddc4e-cfe0-4e6e-aa92-8bfae595be43" />

```python
def my_function(animal, name):
  print("I have a", animal)
  print("My", animal + "'s name is", name)

my_function("Buddy", "dog")
```
<img width="1680" height="350" alt="image" src="https://github.com/user-attachments/assets/35834b4a-2635-4874-b489-f1f9a22f9e14" />

# Mixing Positional and Keyword Arguments
<img width="1432" height="518" alt="image" src="https://github.com/user-attachments/assets/66e6eb25-dfc9-4bd0-99e5-800124af4adc" />

```python
def my_function(animal, name, age):
  print("I have a", age, "year old", animal, "named", name)

my_function("dog", name = "Buddy", age = 5)
```
<img width="1906" height="364" alt="image" src="https://github.com/user-attachments/assets/de6acda2-94f8-40b7-a002-6bee52567a62" />

<img width="1340" height="566" alt="image" src="https://github.com/user-attachments/assets/aefdc02c-c4db-4006-bd01-7cb7c1c9b87a" />
<img width="1226" height="406" alt="image" src="https://github.com/user-attachments/assets/825c2ae7-a795-4ad1-82f0-b6095233204a" />

# Passing Different Data Types
<img width="1580" height="570" alt="image" src="https://github.com/user-attachments/assets/ff4745f7-07ba-44bd-884f-f94545421307" />

```python
def my_function(fruits):
  for fruit in fruits:
    print(fruit)

my_fruits = ["apple", "banana", "cherry"]
my_function(my_fruits)
```
<img width="1450" height="338" alt="image" src="https://github.com/user-attachments/assets/779acd92-8e98-4bf2-856f-ff701610d6ef" />
<img width="752" height="238" alt="image" src="https://github.com/user-attachments/assets/fb6d2574-f8e8-4bcd-8474-b18d4ea85158" />

```python
def my_function(person):
  print("Name:", person["name"])
  print("Age:", person["age"])

my_person = {"name": "Emil", "age": 25}
my_function(my_person)
```
<img width="1674" height="444" alt="image" src="https://github.com/user-attachments/assets/63dbca78-c797-4b10-8f23-6c44e1b70502" />

# Return Values
<img width="1006" height="398" alt="image" src="https://github.com/user-attachments/assets/7b01d90d-63e5-488c-bfee-92a00095bc7d" />

```python
def my_function(x, y):
  return x + y

result = my_function(5, 3)
print(result)
```
<img width="1356" height="472" alt="image" src="https://github.com/user-attachments/assets/20817181-1e12-4607-bce6-7255ac3ef11f" />

# Returning Different Data Types
<img width="1318" height="480" alt="image" src="https://github.com/user-attachments/assets/92167720-9531-42ed-847c-6afd7460a582" />

```python
def my_function():
  return ["apple", "banana", "cherry"]

fruits = my_function()
print(fruits[0])
print(fruits[1])
print(fruits[2])
```
<img width="1478" height="358" alt="image" src="https://github.com/user-attachments/assets/4a252f75-a095-4ecc-88d7-c28c28901b3b" />
<img width="1246" height="784" alt="image" src="https://github.com/user-attachments/assets/0ec1a20f-8a9c-4dba-8c51-7f5d9e16cea1" />

<img width="670" height="204" alt="image" src="https://github.com/user-attachments/assets/27a96800-b87a-4ee9-b9e5-a640aaf02cac" />

```python
def my_function():
  return (10, 20)

x, y = my_function()
print("x:", x)
print("y:", y)

```
<img width="1666" height="392" alt="image" src="https://github.com/user-attachments/assets/22147fe4-4cd4-4f5f-96f9-a855b064d83a" />

# Positional-Only Arguments
<img width="1292" height="526" alt="image" src="https://github.com/user-attachments/assets/12f5fb40-6157-4b0a-a687-da67756781d8" />

```python
def my_function(name, /):
  print("Hello", name)

my_function("Emil")
```
<img width="1412" height="338" alt="image" src="https://github.com/user-attachments/assets/f9ee68b4-5908-4ea2-a191-cac6dc022fcf" />
<img width="1858" height="306" alt="image" src="https://github.com/user-attachments/assets/519fca0a-481f-487c-9417-e4536e406557" />

```python
def my_function(name):
  print("Hello", name)

my_function(name = "Emil")
```
<img width="1504" height="384" alt="image" src="https://github.com/user-attachments/assets/32d9c62c-2a55-4aa6-99b1-9c35ba8f3d25" />
<img width="1394" height="486" alt="image" src="https://github.com/user-attachments/assets/0b09232e-20e9-4cfe-af24-3f5dfecb494b" />
<img width="2314" height="410" alt="image" src="https://github.com/user-attachments/assets/999d35eb-afec-4f21-bd09-325a440b1ede" />

# Keyword-Only Arguments
<img width="1576" height="408" alt="image" src="https://github.com/user-attachments/assets/5989ab1f-092b-42ee-8d38-d334d491783d" />

```python
def my_function(*, name):
  print("Hello", name)

my_function(name = "Emil")
```
<img width="1424" height="270" alt="image" src="https://github.com/user-attachments/assets/91e8448e-1305-441d-8e8c-b4727959e744" />
<img width="1638" height="272" alt="image" src="https://github.com/user-attachments/assets/c387f78d-7db4-4b27-9f8c-64d8dc853578" />

```python
def my_function(name):
  print("Hello", name)

my_function("Emil")
```
<img width="1606" height="382" alt="image" src="https://github.com/user-attachments/assets/e95f1f36-feac-421b-824d-f60d5fd62fdb" />
<img width="1776" height="630" alt="image" src="https://github.com/user-attachments/assets/39c51279-ab34-4c37-9221-59f5246040d4" />
<img width="2328" height="498" alt="image" src="https://github.com/user-attachments/assets/1223483d-300b-4bb4-9530-9e884f7ec002" />

# Combining Positional-Only and Keyword-Only
<img width="1626" height="482" alt="image" src="https://github.com/user-attachments/assets/b9905c95-f234-44ac-9d57-1947b7df84ff" />

```python
def my_function(a, b, /, *, c, d):
  return a + b + c + d

result = my_function(5, 10, c = 15, d = 20)
print(result)
```
<img width="1450" height="274" alt="image" src="https://github.com/user-attachments/assets/0e0e1a0f-a445-4c89-bcdd-c1457f22b0e0" />

# Python *args and **kwargs
<img width="1722" height="778" alt="image" src="https://github.com/user-attachments/assets/4c6596e0-417f-4520-9095-25cc6775365c" />
<img width="1860" height="608" alt="image" src="https://github.com/user-attachments/assets/1a0b4bd4-ba88-4d64-b391-c825624072a4" />

```python
def my_function(*kids):
  print("The youngest child is " + kids[2])

my_function("Emil", "Tobias", "Linus")
```
<img width="1762" height="288" alt="image" src="https://github.com/user-attachments/assets/54c5935c-9e97-49eb-a057-c54381352c4b" />

<img width="1554" height="582" alt="image" src="https://github.com/user-attachments/assets/ae58a777-741d-4e72-b305-c54da620394f" />

```python
def my_function(*args):
  print("Type:", type(args))
  print("First argument:", args[0])
  print("Second argument:", args[1])
  print("All arguments:", args)

my_function("Emil", "Tobias", "Linus")
```
<img width="2032" height="472" alt="image" src="https://github.com/user-attachments/assets/23d76e34-93ed-41bd-918d-20927cac56bf" />
<img width="1400" height="486" alt="image" src="https://github.com/user-attachments/assets/9703c5f4-5ef5-45b9-8dfa-b11e1205d267" />

```python
def my_function(greeting, *names):
  for name in names:
    print(greeting, name)

my_function("Hello", "Emil", "Tobias", "Linus")
```
<img width="1752" height="500" alt="image" src="https://github.com/user-attachments/assets/ab5cd936-bbd1-4a2b-9ce0-d55dfbd4d387" />
<img width="1666" height="180" alt="image" src="https://github.com/user-attachments/assets/75c800c7-93db-41dd-9ae0-ac9ff62f7728" />
<img width="1310" height="534" alt="image" src="https://github.com/user-attachments/assets/783e370f-475d-4811-8a5b-ee3cde0e5bf9" />

```python
def my_function(*numbers):
  total = 0
  for num in numbers:
    total += num
  return total

print(my_function(1, 2, 3))
print(my_function(10, 20, 30, 40))
print(my_function(5))
```
<img width="1348" height="570" alt="image" src="https://github.com/user-attachments/assets/80845c18-2f70-4053-9d46-df3d50771d4d" />

<img width="784" height="238" alt="image" src="https://github.com/user-attachments/assets/00e23f15-e294-4a8a-b055-af8538fd6611" />

```python
def my_function(*numbers):
  if len(numbers) == 0:
    return None
  max_num = numbers[0]
  for num in numbers:
    if num > max_num:
      max_num = num
  return max_num

print(my_function(3, 7, 2, 9, 1))
```
<img width="1332" height="460" alt="image" src="https://github.com/user-attachments/assets/3f7f6b5c-604b-46b7-9a1a-6a0ce8865106" />
<img width="1822" height="698" alt="image" src="https://github.com/user-attachments/assets/3e46440f-e47b-46cc-9c5e-90f60e385c26" />

```python
def my_function(**kid):
  print("His last name is " + kid["lname"])

my_function(fname = "Tobias", lname = "Refsnes")
```
<img width="1890" height="852" alt="image" src="https://github.com/user-attachments/assets/487fcee3-7a99-46bf-9518-16976a076579" />

```python
def my_function(**myvar):
  print("Type:", type(myvar))
  print("Name:", myvar["name"])
  print("Age:", myvar["age"])
  print("All data:", myvar)

my_function(name = "Tobias", age = 30, city = "Bergen")
```
<img width="2244" height="560" alt="image" src="https://github.com/user-attachments/assets/5cb1a208-7b87-4f3b-990c-a360728bff26" />
<img width="1186" height="494" alt="image" src="https://github.com/user-attachments/assets/28d0e8f2-2c9c-44ef-b872-3d95c025cd47" />
<img width="1634" height="542" alt="image" src="https://github.com/user-attachments/assets/932e37c4-79a5-492e-a6d5-2e39d43c5b5f" />

```python
def my_function(username, **details):
  print("Username:", username)
  print("Additional details:")
  for key, value in details.items():
    print(" ", key + ":", value)

my_function("emil123", age = 25, city = "Oslo", hobby = "coding")
```
<img width="1200" height="524" alt="image" src="https://github.com/user-attachments/assets/e0fb299c-fef8-4ed2-955a-5411c060c280" />
<img width="1182" height="730" alt="image" src="https://github.com/user-attachments/assets/4f624dfc-2d1b-4d44-b46c-4477f3e20813" />

```python
def my_function(title, *args, **kwargs):
  print("Title:", title)
  print("Positional arguments:", args)
  print("Keyword arguments:", kwargs)

my_function("User Info", "Emil", "Tobias", age = 25, city = "Oslo")
```
<img width="1160" height="424" alt="image" src="https://github.com/user-attachments/assets/5de7a0a2-a295-4a23-a5b6-a0ad6bc50166" />
<img width="1820" height="782" alt="image" src="https://github.com/user-attachments/assets/fa7aa6ff-ce53-4fdd-94e7-80e2e551cec1" />

```python
def my_function(a, b, c):
  return a + b + c

numbers = [1, 2, 3]
result = my_function(*numbers) # Same as: my_function(1, 2, 3)
print(result)
```
<img width="1458" height="458" alt="image" src="https://github.com/user-attachments/assets/672c9027-bfe7-44ea-a8b3-2f148f8faac4" />
<img width="1504" height="658" alt="image" src="https://github.com/user-attachments/assets/1a1d80d5-985c-4036-98f7-0c24ac920cf2" />
<img width="1178" height="346" alt="image" src="https://github.com/user-attachments/assets/d75224c9-6bda-48ed-9a54-6f6900c9d0cf" />
<img width="1724" height="552" alt="image" src="https://github.com/user-attachments/assets/5a92ee0e-9656-4dab-91fc-09c74bd4a72b" />

```python
def my_function(fname, lname):
  print("Hello", fname, lname)

person = {"fname": "Emil", "lname": "Refsnes"}
my_function(**person) # Same as: my_function(fname="Emil", lname="Refsnes")

```
<img width="1588" height="402" alt="image" src="https://github.com/user-attachments/assets/ab59f3e8-caba-4c3e-9507-fa31f8eb1432" />
<img width="1866" height="266" alt="image" src="https://github.com/user-attachments/assets/e3c7d387-e0ac-4b23-8e64-128b61a9fda6" />

# Python Scope
<img width="1870" height="1198" alt="image" src="https://github.com/user-attachments/assets/0bee0245-6cb5-4e47-ae53-0383a1b7e293" />

```python
def myfunc():
  x = 300
  print(x)

myfunc()
```
<img width="1474" height="386" alt="image" src="https://github.com/user-attachments/assets/568546c8-4a06-4aa6-9540-a044da88c18c" />
<img width="1862" height="578" alt="image" src="https://github.com/user-attachments/assets/058b6a83-48cd-4a51-8261-36ac62a713c3" />

```python
def myfunc():
  x = 300
  def myinnerfunc():
    print(x)
  myinnerfunc()

myfunc()
```
<img width="1328" height="456" alt="image" src="https://github.com/user-attachments/assets/2107d7cc-9ba4-4813-acb4-d8026493be94" />
<img width="1816" height="592" alt="image" src="https://github.com/user-attachments/assets/153b798e-ec06-47a8-a000-b43b7fab186a" />

```python
x = 300

def myfunc():
  print(x)

myfunc()

print(x)
```
<img width="1370" height="380" alt="image" src="https://github.com/user-attachments/assets/ca57921c-03b4-4ce5-9f4e-4c2e9319deb8" />
<img width="1886" height="618" alt="image" src="https://github.com/user-attachments/assets/5e779aee-14aa-4dc0-bbdb-4a9d35a1bf63" />

```python
x = 300

def myfunc():
  x = 200
  print(x)

myfunc()

print(x)
```
<img width="1256" height="586" alt="image" src="https://github.com/user-attachments/assets/f767686b-98c5-4bfa-89ae-f31d3b14d769" />

<img width="1864" height="648" alt="image" src="https://github.com/user-attachments/assets/18fd558c-e7eb-4011-9401-a9368c8a4ad5" />

```python
def myfunc():
  global x
  x = 300

myfunc()

print(x)
```
<img width="1414" height="480" alt="image" src="https://github.com/user-attachments/assets/2960461e-56df-4115-8e45-8a4f331da549" />
<img width="1952" height="420" alt="image" src="https://github.com/user-attachments/assets/6a282cb4-33c4-458c-8e0d-63354185c576" />

```python
x = 300

def myfunc():
  global x
  x = 200

myfunc()

print(x)
```
<img width="1376" height="572" alt="image" src="https://github.com/user-attachments/assets/64d3fbb2-c1b7-41cf-b157-929078a09c59" />
<img width="1696" height="632" alt="image" src="https://github.com/user-attachments/assets/077e52cb-8ff8-4809-9d3a-d39ae613b83c" />

```python
def myfunc1():
  x = "Jane"
  def myfunc2():
    nonlocal x
    x = "hello"
  myfunc2()
  return x

print(myfunc1())

```
<img width="630" height="470" alt="image" src="https://github.com/user-attachments/assets/90fbf7cc-2298-42dc-b4f9-d73e188acc5a" />
<img width="1660" height="756" alt="image" src="https://github.com/user-attachments/assets/f501ea91-923c-4b17-a508-200e4e3fdc2d" />

```python
x = "global"

def outer():
  x = "enclosing"
  def inner():
    x = "local"
    print("Inner:", x)
  inner()
  print("Outer:", x)

outer()
print("Global:", x)

```
<img width="1698" height="610" alt="image" src="https://github.com/user-attachments/assets/17f6aaf5-dee5-4d8f-872c-4648d41e9009" />

# Graphs
<img width="1854" height="986" alt="image" src="https://github.com/user-attachments/assets/c2d35979-dc24-419f-acf1-49fe50dd65f6" />
<img width="1878" height="602" alt="image" src="https://github.com/user-attachments/assets/779777c8-19b1-42ab-8daa-7d952696e42c" />
<img width="1874" height="1098" alt="image" src="https://github.com/user-attachments/assets/79682345-f772-4f0d-b413-98c7b866b8f4" />
<img width="1908" height="1150" alt="image" src="https://github.com/user-attachments/assets/8faabc05-74bf-47c5-b98d-07fd89c1ed6d" />
<img width="1910" height="1042" alt="image" src="https://github.com/user-attachments/assets/ea6676ef-6ea7-4c0f-b813-a7a66b10d05d" />
<img width="1872" height="350" alt="image" src="https://github.com/user-attachments/assets/ced29b64-3992-471f-9a55-52806704b2a1" />
<img width="1906" height="1274" alt="image" src="https://github.com/user-attachments/assets/d25ff8d2-dd69-4411-bfc1-d6751445dfb6" />
<img width="1888" height="1114" alt="image" src="https://github.com/user-attachments/assets/3195c913-12cf-4e82-9a7f-fa478a8adc17" />
<img width="1828" height="176" alt="image" src="https://github.com/user-attachments/assets/d4a4e751-9288-407e-8085-ab0700afd54a" />
# Hash Tables with Python
<img width="2030" height="1032" alt="image" src="https://github.com/user-attachments/assets/5012aa85-97d9-4361-9d0b-84ec6b8b2cf0" />

<img width="1502" height="580" alt="image" src="https://github.com/user-attachments/assets/cf3a9d63-bfc7-4ad4-880a-ff4e5bde5d7d" />
<img width="1656" height="598" alt="image" src="https://github.com/user-attachments/assets/0a1e12fb-a698-4aba-90f9-b55804168183" />
<img width="1914" height="674" alt="image" src="https://github.com/user-attachments/assets/1b416883-b5a4-4982-bf47-a3a5f51ea7d8" />

```python
def hash_function(value):
  sum_of_chars = 0
  for char in value:
    sum_of_chars += ord(char)

  return sum_of_chars % 10

print("'Bob' has hash code:", hash_function('Bob'))
```
<img width="1678" height="450" alt="image" src="https://github.com/user-attachments/assets/af6c4f97-1f12-4969-8cf1-56f04e334b18" />
<img width="2000" height="708" alt="image" src="https://github.com/user-attachments/assets/8d636c6f-24f7-405d-a9bf-fd1ca28adf5b" />
<img width="1110" height="404" alt="image" src="https://github.com/user-attachments/assets/21b94efb-1717-441b-822b-56fadd0dff20" />

```python
def add(name):
  index = hash_function(name)
  my_list[index] = name

add('Bob')
print(my_list)
```
<img width="2206" height="646" alt="image" src="https://github.com/user-attachments/assets/0e1444ee-61b3-41a9-aec0-db7d789021f3" />
<img width="1880" height="510" alt="image" src="https://github.com/user-attachments/assets/091e082c-1526-4af6-af23-bca4ce81d437" />

```python
add('Pete')
add('Jones')
add('Lisa')
add('Siri')
print(my_list)
```
# Full code:
```python
my_list = [None, None, None, None, None, None, None, None, None, None]

def hash_function(value):
  sum_of_chars = 0
  for char in value:
    sum_of_chars += ord(char)

  return sum_of_chars % 10

def add(name):
  index = hash_function(name)
  my_list[index] = name

add('Bob')
add('Pete')
add('Jones')
add('Lisa')
add('Siri')
print(my_list)
```
<img width="2328" height="848" alt="image" src="https://github.com/user-attachments/assets/0fc2ca4f-da8c-49c6-b0a7-e67d7d7413f4" />
<img width="1772" height="448" alt="image" src="https://github.com/user-attachments/assets/d885ba74-6584-483c-8539-c1aa98e17852" />
<img width="2036" height="688" alt="image" src="https://github.com/user-attachments/assets/0090f80a-585f-4de5-bbb7-b8083096af79" />

```python
my_list = [None, None, None, None, None, None, None, None, None, None]

def hash_function(value):
  sum_of_chars = 0
  for char in value:
    sum_of_chars += ord(char)

  return sum_of_chars % 10

def add(name):
  index = hash_function(name)
  my_list[index] = name

def contains(name):
  index = hash_function(name)
  return my_list[index] == name

add('Bob')
add('Pete')
add('Jones')
add('Lisa')
add('Siri')
print("'Pete' is in the Hash Table:", contains('Pete'))

```
<img width="1866" height="904" alt="image" src="https://github.com/user-attachments/assets/5be98314-154a-4eb0-80ff-07f4a4e74be8" />
<img width="1920" height="188" alt="image" src="https://github.com/user-attachments/assets/43e920b8-0d6b-4fdf-be49-603c34b490da" />
<img width="1998" height="566" alt="image" src="https://github.com/user-attachments/assets/85ba958a-6b8e-4f10-9e9c-e6cd5af22f7d" />
<img width="1206" height="738" alt="image" src="https://github.com/user-attachments/assets/9be37e07-68d3-414e-85a6-c972e5697f99" />
<img width="1296" height="804" alt="image" src="https://github.com/user-attachments/assets/c5174fd4-e690-4c9f-b9ae-7dbeda684cb6" />

```python
my_list = [
  [],
  [],
  [],
  [],
  [],
  [],
  [],
  [],
  [],
  []
]

def hash_function(value):
  sum_of_chars = 0
  for char in value:
    sum_of_chars += ord(char)

  return sum_of_chars % 10

def add(name):
  index = hash_function(name)
  my_list[index].append(name)

def contains(name):
  index = hash_function(name)
  return my_list[index] == name

add('Bob')
add('Pete')
add('Jones')
add('Lisa')
add('Siri')
add('Stuart')
print(my_list)

```
<img width="2408" height="1222" alt="image" src="https://github.com/user-attachments/assets/5eaae32c-1298-413d-b4c5-e45e2d4616f7" />
<img width="1950" height="960" alt="image" src="https://github.com/user-attachments/assets/a000e101-e01d-4046-8bdd-796819a0e26a" />
<img width="1896" height="1172" alt="image" src="https://github.com/user-attachments/assets/4708758b-75d2-44ba-b1fe-c7f4d0444b97" />

# Python Recursion
<img width="1912" height="1172" alt="image" src="https://github.com/user-attachments/assets/e7ae955b-519a-46cb-8a78-af1aed07b491" />

```python
def countdown(n):
  if n <= 0:
    print("Done!")
  else:
    print(n)
    countdown(n - 1)

countdown(5)
```
<img width="1290" height="536" alt="image" src="https://github.com/user-attachments/assets/b6036f63-f83a-42c4-8901-5330b1f03f1e" />
<img width="1490" height="740" alt="image" src="https://github.com/user-attachments/assets/c87436ca-f151-457c-a46d-3268f5cd3bd2" />

```python
def factorial(n):
  # Base case
  if n == 0 or n == 1:
    return 1
  # Recursive case
  else:
    return n * factorial(n - 1)

print(factorial(5))
```
<img width="1376" height="460" alt="image" src="https://github.com/user-attachments/assets/afd14559-22af-433d-84d3-343dd35ebc12" />
<img width="1924" height="230" alt="image" src="https://github.com/user-attachments/assets/49613e6d-4b90-4117-9e8c-41bdbd582f8c" />
<img width="1828" height="836" alt="image" src="https://github.com/user-attachments/assets/79e5a274-112e-4e5f-be12-fef67c319bca" />

```python
def fibonacci(n):
  if n <= 1:
    return n
  else:
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(7))
```
<img width="1340" height="472" alt="image" src="https://github.com/user-attachments/assets/fa839be4-c13a-45d7-913a-96d15e404054" />
<img width="1318" height="512" alt="image" src="https://github.com/user-attachments/assets/1be98e5e-3790-4fe6-9eb6-fad594d1b658" />
<img width="1364" height="556" alt="image" src="https://github.com/user-attachments/assets/4a8236a0-923c-4767-b2a4-2fbb69239cbf" />
<img width="790" height="250" alt="image" src="https://github.com/user-attachments/assets/42bafa11-7595-455a-88f5-d599e47409ec" />

```python
def find_max(numbers):
  if len(numbers) == 1:
    return numbers[0]
  else:
    max_of_rest = find_max(numbers[1:])
    return numbers[0] if numbers[0] > max_of_rest else max_of_rest

my_list = [3, 7, 2, 9, 1]
print(find_max(my_list))
```
<img width="1428" height="564" alt="image" src="https://github.com/user-attachments/assets/bded25ec-e87c-4d5f-8858-085de6e2f0d9" />

<img width="1736" height="472" alt="image" src="https://github.com/user-attachments/assets/b3f65cf7-15cb-4ff7-9ffd-b8d0fcddd056" />

```python
import sys
print(sys.getrecursionlimit())
```
<img width="1438" height="434" alt="image" src="https://github.com/user-attachments/assets/f75ecf6c-1545-41af-b35e-af9dcfe2c739" />
<img width="1652" height="266" alt="image" src="https://github.com/user-attachments/assets/c6a764fb-f3c3-479e-957f-d4a9ee601352" />

```python
import sys
sys.setrecursionlimit(2000)
print(sys.getrecursionlimit())
```
<img width="1882" height="204" alt="image" src="https://github.com/user-attachments/assets/c3ecf5c4-c1c7-4801-83b0-d00eb65d5289" />
