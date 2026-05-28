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
