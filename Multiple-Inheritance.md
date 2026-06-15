[Back](https://github.com/igheyas/PythonTutorial/wiki/Object-Oriented-Programming)

<img width="1738" height="1054" alt="image" src="https://github.com/user-attachments/assets/ea9276d4-8524-4dc1-aec1-2ef16e6d058b" />
<img width="1348" height="584" alt="image" src="https://github.com/user-attachments/assets/8c2439c0-2b35-4e0b-9fe4-4b893004f1ff" />
<img width="1012" height="426" alt="image" src="https://github.com/user-attachments/assets/7c1a3ade-2621-41b2-a1e4-42c176debb91" />

```python
class A:
    def __init__(self):
        print("A init")
        super().__init__()

class B(A):
    def __init__(self):
        print("B init")
        super().__init__()

class C(A):
    def __init__(self):
        print("C init")
        super().__init__()

class D(B, C):
    def __init__(self):
        print("D init")
        super().__init__()

```
<img width="1618" height="936" alt="image" src="https://github.com/user-attachments/assets/117bddfb-fb49-441a-9561-41328984298d" />
<img width="1238" height="956" alt="image" src="https://github.com/user-attachments/assets/3b64607e-3043-432a-9a60-6add8ce3ad87" />
<img width="1266" height="1002" alt="image" src="https://github.com/user-attachments/assets/adc0f938-9378-4eb3-9df9-7d2cc8ef8899" />
<img width="990" height="516" alt="image" src="https://github.com/user-attachments/assets/5f57c187-72be-4d31-8c4f-49a08011ed36" />
<img width="1596" height="1048" alt="image" src="https://github.com/user-attachments/assets/b98aa55d-1d02-4ad0-b7d1-4fc3e8dec8fd" />
<img width="1114" height="806" alt="image" src="https://github.com/user-attachments/assets/981b2578-712b-43e9-9415-e96936f4f105" />
<img width="1238" height="838" alt="image" src="https://github.com/user-attachments/assets/d4882608-1f91-4c8c-b386-1884e0a3c9e1" />
<img width="1542" height="1162" alt="image" src="https://github.com/user-attachments/assets/2500994b-d769-4411-9f8e-87b71344526c" />
<img width="1136" height="970" alt="image" src="https://github.com/user-attachments/assets/369342c8-b644-479a-9016-2075d68d018b" />
<img width="1016" height="502" alt="image" src="https://github.com/user-attachments/assets/98bbcf29-d380-4f9a-a3b3-004e95513a51" />
