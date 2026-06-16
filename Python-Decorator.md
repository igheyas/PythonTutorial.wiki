[Back](https://github.com/igheyas/PythonTutorial/wiki/Python-Function)

Source:https://www.w3schools.com/python/python_decorators.asp

<img width="1618" height="896" alt="image" src="https://github.com/user-attachments/assets/5677b0a7-1fa2-4c86-bed5-a68322a474bc" />

```python
def changecase(func):
  def myinner():
    return func().upper()
  return myinner

@changecase
def myfunction():
  return "Hello Sally"

print(myfunction())

```
<img width="554" height="310" alt="image" src="https://github.com/user-attachments/assets/d0f24429-1b4b-45c7-aa66-12a41779a139" />

<img width="1962" height="272" alt="image" src="https://github.com/user-attachments/assets/29055f9b-6bfc-4a27-b086-56a89a785485" />

# Explanation of the above code: Start
<img width="1636" height="786" alt="image" src="https://github.com/user-attachments/assets/3618725c-bc71-4945-8408-02e555df6eb2" />
<img width="1676" height="736" alt="image" src="https://github.com/user-attachments/assets/4758cb1d-2659-449d-864f-292539630f99" />
<img width="1534" height="578" alt="image" src="https://github.com/user-attachments/assets/a0842ffa-bb45-45da-a051-5f5ec1ca63d7" />
<img width="1614" height="906" alt="image" src="https://github.com/user-attachments/assets/7734318b-080b-4bee-8bee-35811a8fdd90" />
<img width="1552" height="836" alt="image" src="https://github.com/user-attachments/assets/3276ac47-8a49-49e2-b317-f7f64d3926c8" />
<img width="1892" height="714" alt="image" src="https://github.com/user-attachments/assets/739902bb-8b13-4e42-831c-de91ad4eaa7b" />
<img width="1566" height="592" alt="image" src="https://github.com/user-attachments/assets/5d996434-76b7-42d5-9eea-5a6f628c6e35" />
<img width="1568" height="724" alt="image" src="https://github.com/user-attachments/assets/605db001-a94d-4d68-b9e0-daf88bf353d1" />
<img width="1622" height="704" alt="image" src="https://github.com/user-attachments/assets/74486b95-a601-439d-a368-dfeb191da0f9" />

<img width="1430" height="308" alt="image" src="https://github.com/user-attachments/assets/05ecae6f-9027-4db0-baca-a225b7a3534e" />

# Explanation of the above code: End

# Multiple Decorator Calls
<img width="1558" height="320" alt="image" src="https://github.com/user-attachments/assets/16f29bdb-4d4a-4baa-88bc-be88a5dbf073" />

```python
def changecase(func):
  def myinner():
    return func().upper()
  return myinner

@changecase
def myfunction():
  return "Hello Sally"

@changecase
def otherfunction():
  return "I am speed!"

print(myfunction())
print(otherfunction())

```
<img width="594" height="480" alt="image" src="https://github.com/user-attachments/assets/86105a7b-edc7-4525-979c-379b75134a98" />

# Arguments in the Decorated Function
<img width="1662" height="456" alt="image" src="https://github.com/user-attachments/assets/3a320d6c-58cb-4ee9-8710-d6803483c5d3" />

```python
def changecase(func):
  def myinner(x):
    return func(x).upper()
  return myinner

@changecase
def myfunction(nam):
  return "Hello " + nam

print(myfunction("John"))

```
<img width="632" height="336" alt="image" src="https://github.com/user-attachments/assets/db92a2c9-56db-4056-bf6a-b7f80a5fac80" />

# *args and **kwargs

<img width="2030" height="656" alt="image" src="https://github.com/user-attachments/assets/9a023d96-649c-4163-bfab-582bf1826173" />

```python
def changecase(func):
  def myinner(*args, **kwargs):
    return func(*args, **kwargs).upper()
  return myinner

@changecase
def myfunction(nam):
  return "Hello " + nam

print(myfunction("John"))
```
<img width="658" height="318" alt="image" src="https://github.com/user-attachments/assets/342644ad-89c9-4fbc-b224-821930cd7539" />

# Decorator With Arguments
<img width="1590" height="406" alt="image" src="https://github.com/user-attachments/assets/aea94b26-12ce-43d2-be2b-3cc8e206eb2b" />

```python
def changecase(n):
  def changecase(func):
    def myinner():
      if n == 1:
        a = func().lower()
      else:
        a = func().upper()
      return a
    return myinner
  return changecase

@changecase(1)
def myfunction():
  return "Hello Linus"

print(myfunction())
```
<img width="538" height="484" alt="image" src="https://github.com/user-attachments/assets/958f56d1-e4d0-40cf-b293-76a94b96f638" />

#Multiple Decorators


<img width="1218" height="558" alt="image" src="https://github.com/user-attachments/assets/215fbb1e-958d-45ed-b1e5-81f33b64d785" />

```python
def changecase(func):
  def myinner():
    return func().upper()
  return myinner

def addgreeting(func):
  def myinner():
    return "Hello " + func() + " Have a good day!"
  return myinner

@changecase
@addgreeting
def myfunction():
  return "Tobias"

print(myfunction())
```
<img width="702" height="486" alt="image" src="https://github.com/user-attachments/assets/12b0a77d-e18b-4b87-b57d-de49f190ba6a" />

# Preserving Function Metadata
<img width="1462" height="466" alt="image" src="https://github.com/user-attachments/assets/d8dd0eeb-2679-4bd4-a510-7ae18d3ed333" />

```python
def myfunction():
  return "Have a great day!"

print(myfunction.__name__)
```
<img width="602" height="188" alt="image" src="https://github.com/user-attachments/assets/4a063d8d-879c-4c4d-9a7d-52b8c81e6e98" />
<img width="1376" height="314" alt="image" src="https://github.com/user-attachments/assets/07a540c9-e0e0-46b5-87c4-fadb3643bffa" />

```python
def changecase(func):
  def myinner():
    return func().upper()
  return myinner

@changecase
def myfunction():
  return "Have a great day!"

print(myfunction.__name__)
```
<img width="568" height="332" alt="image" src="https://github.com/user-attachments/assets/33c1159e-9700-4afb-be71-473358089db0" />

<img width="1886" height="312" alt="image" src="https://github.com/user-attachments/assets/ce365394-e83c-4fdb-91bc-580638875093" />

```python
import functools

def changecase(func):
  @functools.wraps(func)
  def myinner():
    return func().upper()
  return myinner

@changecase
def myfunction():
  return "Have a great day!"

print(myfunction.__name__)
```
<img width="590" height="420" alt="image" src="https://github.com/user-attachments/assets/b090d340-958a-49cf-9521-e5e35226dc9c" />

#explanationnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnnn
<img width="1694" height="362" alt="image" src="https://github.com/user-attachments/assets/ccd8b529-954b-49be-bb92-e362915d2b24" />
```python
def changecase(func):
    def myinner():
        return func().upper()
    return myinner

@changecase
def myfunction():
    """This function returns a greeting"""  # ← docstring
    return "Hello Sally"

print(myfunction.__name__)  # → "myinner" ❌ wrong!
print(myfunction.__doc__)   # → None      ❌ lost!
```

<img width="890" height="402" alt="image" src="https://github.com/user-attachments/assets/25251c4e-e171-4297-85dd-04fa221fde22" />
<img width="1624" height="838" alt="image" src="https://github.com/user-attachments/assets/d7eaad0a-7c0f-45ce-96be-a5075ac00f68" />
<img width="572" height="124" alt="image" src="https://github.com/user-attachments/assets/78cd2998-8aa4-4114-ab61-48eeffb063f9" />

```python
import functools

def changecase(func):
    @functools.wraps(func)    # ← preserves metadata!
    def myinner():
        return func().upper()
    return myinner

@changecase
def myfunction():
    """This function returns a greeting"""
    return "Hello Sally"

print(myfunction.__name__)  # → "myfunction" ✅ preserved!
print(myfunction.__doc__)   # → "This function returns a greeting" ✅ preserved!
```
<img width="1092" height="504" alt="image" src="https://github.com/user-attachments/assets/116c2649-c0d3-46c7-8249-202ca36b6bcc" />
<img width="1512" height="828" alt="image" src="https://github.com/user-attachments/assets/0dacc3b0-f0cd-4988-9f70-a6642ba656c5" />
<img width="616" height="128" alt="image" src="https://github.com/user-attachments/assets/162acdf3-0143-404b-9a62-cd26590e803a" />

```python
import functools

def my_decorator(func):
    @functools.wraps(func)      # ← always include this!
    def wrapper(*args, **kwargs):  # ← accepts any arguments
        print("Before function")
        result = func(*args, **kwargs)
        print("After function")
        return result
    return wrapper

@my_decorator
def greet(name):
    """Greets a person"""
    return f"Hello {name}"

print(greet("Emil"))
print(greet.__name__)   # → "greet" ✅
print(greet.__doc__)    # → "Greets a person" ✅
```

<img width="1540" height="796" alt="image" src="https://github.com/user-attachments/assets/44bf7f54-6f6d-45dd-90e7-2ebea404ea2e" />
<img width="1558" height="292" alt="image" src="https://github.com/user-attachments/assets/614a44c6-2a35-4c15-a2b1-4ba1be14f09c" />

# EXPLANATION ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
<img width="1752" height="668" alt="image" src="https://github.com/user-attachments/assets/d9ec1109-ebda-47b7-bcb1-c8863f3667ae" />
<img width="1478" height="716" alt="image" src="https://github.com/user-attachments/assets/08cbe067-3e57-4322-a870-0aae64980e4a" />
<img width="1652" height="446" alt="image" src="https://github.com/user-attachments/assets/b0f39eb4-115d-428e-8811-b2a176f7e27f" />

```python
def my_decorator(func):
    # This is the wrapper (the gift wrap)
    def wrapper():
        print("**********")  # Extra behavior before
        func()               # The original function runs here
        print("**********")  # Extra behavior after
    return wrapper

def greet():
    print("Hello, World!")

# Manually wrapping the function
wrapped_greet = my_decorator(greet)

# Calling the wrapped function
wrapped_greet()

```

<img width="1212" height="436" alt="image" src="https://github.com/user-attachments/assets/bed6973c-6220-43e8-934c-62974420445a" />
<img width="1534" height="272" alt="image" src="https://github.com/user-attachments/assets/b4938400-d29d-49d3-ad38-a0cee88564f5" />

```python
@my_decorator
def greet():
    print("Hello, World!")

# Now you just call greet() normally, and it's automatically wrapped!
greet()
```
```python
def my_decorator(func):
    # This is the wrapper (the gift wrap)
    def wrapper():
        print("**********")  # Extra behavior before
        func()               # The original function runs here
        print("**********")  # Extra behavior after
    return wrapper

@my_decorator
def greet():
    print("Hello, World!")

# Now you just call greet() normally, and it's automatically wrapped!
greet()
```
<img width="1126" height="570" alt="image" src="https://github.com/user-attachments/assets/fbe3f90a-1cf3-4c77-8ec7-68bf6891a3ce" />
<img width="1314" height="790" alt="image" src="https://github.com/user-attachments/assets/845a30b4-d91a-4d5d-8918-787214f57c7c" />
<img width="1906" height="634" alt="image" src="https://github.com/user-attachments/assets/aeb06085-5b4e-409a-af22-490d1823e520" />
<img width="1544" height="550" alt="image" src="https://github.com/user-attachments/assets/da8c1ba9-c783-486f-9d6c-b36cedec17a5" />
<img width="1586" height="588" alt="image" src="https://github.com/user-attachments/assets/62c7d1e5-d383-4369-abc1-de8b5e8c227a" />

```python
def my_decorator(func):
    # 1. Allow the wrapper to accept any arguments (*args, **kwargs)
    def wrapper(*args, **kwargs):
        print("**********")  
        
        # 2. Pass those exact arguments into the original function
        func(*args, **kwargs)               
        
        print("**********")  
    return wrapper

@my_decorator
def greet(x, y):
    z = x + y
    print("Sum:", z)

# Now this will work perfectly!
greet(99, 20)
```
<img width="1142" height="696" alt="image" src="https://github.com/user-attachments/assets/c19d6a28-4b60-43e7-b1b6-0d8ad7465f60" />
<img width="1788" height="354" alt="image" src="https://github.com/user-attachments/assets/f06b26a3-c501-4aa5-9b9e-084caccff019" />
<img width="1906" height="644" alt="image" src="https://github.com/user-attachments/assets/3a1add52-d76d-45ef-978a-78a074d6b418" />

```python
@log_time
@check_payment
def make_pizza():
    # Pizza logic here
    pass
```
<img width="1456" height="248" alt="image" src="https://github.com/user-attachments/assets/2d77bbf9-c044-468e-b576-1dcab7b89ca5" />

<img width="1586" height="892" alt="image" src="https://github.com/user-attachments/assets/45d31c0b-3233-4e0a-bcf1-2c21d5107a8b" />
<img width="1576" height="408" alt="image" src="https://github.com/user-attachments/assets/c5b68ad8-ee69-4867-808f-f1b900204a8f" />

```python
@log_time
@check_payment
def make_pizza():
    pass
```
<img width="1546" height="624" alt="image" src="https://github.com/user-attachments/assets/33881bd3-8d28-42d5-9708-1285541327b2" />
<img width="1348" height="624" alt="image" src="https://github.com/user-attachments/assets/9cb5a5c8-29a8-4ca9-8d21-bcc3735ca1fc" />

```python
@check_payment
@log_time
def make_pizza():
    pass
```
<img width="1546" height="330" alt="image" src="https://github.com/user-attachments/assets/13a729a4-eb5d-455e-ab45-f372a3da2883" />

<img width="1750" height="516" alt="image" src="https://github.com/user-attachments/assets/f37240d6-65e5-4dda-a628-8d866842c2fd" />

```python
import time

# Decorator 1: Logs the time an action starts
def log_time(func):
    def wrapper(*args, **kwargs):
        current_time = time.strftime("%H:%M:%S")
        print(f"⏰ [LOG] Order received at {current_time}")
        
        # Run the next step in line
        result = func(*args, **kwargs)
        
        return result
    return wrapper

# Decorator 2: Checks if the customer has paid
def check_payment(func):
    def wrapper(*args, **kwargs):
        # We look at the 'paid' argument passed to the function
        is_paid = kwargs.get('paid', False)
        
        if is_paid:
            print("💳 [PAYMENT] Verified! Starting preparation...")
            return func(*args, **kwargs) # Run the original function
        else:
            print("❌ [PAYMENT] Denied! Pizza canceled.")
            return None
    return wrapper

# --- Applying both decorators ---
@log_time
@check_payment
def make_pizza(pizza_type, paid=False):
    print(f"🍕 [KITCHEN] Baking a delicious {pizza_type} pizza!")

# --- Let's test it out! ---

print("--- TEST 1: Customer has not paid ---")
make_pizza("Pepperoni", paid=False)

print("\n--- TEST 2: Customer has paid ---")
make_pizza("Margherita", paid=True)

```
<img width="1338" height="1288" alt="image" src="https://github.com/user-attachments/assets/e596911a-18d8-4540-b585-84440a80b492" />
<img width="1170" height="648" alt="image" src="https://github.com/user-attachments/assets/811156fa-d05a-40db-b506-c6a7d5514414" />
<img width="1498" height="514" alt="image" src="https://github.com/user-attachments/assets/0c3d73ff-9834-4a2b-ad3a-ea1f070059b3" />

# Teacher: CH
<img width="1876" height="846" alt="image" src="https://github.com/user-attachments/assets/a57d387e-1abc-44ff-be60-5ac7b206f812" />
<img width="944" height="818" alt="image" src="https://github.com/user-attachments/assets/f4fef2cb-7cfa-475a-af43-4d58ed5502dc" />
<img width="1162" height="978" alt="image" src="https://github.com/user-attachments/assets/c8e77d77-6b84-41a3-b270-79a6acdbf438" />
<img width="1406" height="950" alt="image" src="https://github.com/user-attachments/assets/1c478c61-38d4-403b-8623-74b17ba45936" />
<img width="1182" height="522" alt="image" src="https://github.com/user-attachments/assets/316a9b84-a1f4-49ca-851a-9acc17c81b9e" />

```python
def outer():

    def inner():
        print("Inside inner")

    inner()

outer()
```
<img width="972" height="294" alt="image" src="https://github.com/user-attachments/assets/2424df96-9a67-408e-8501-82c836e0d62c" />
<img width="1170" height="514" alt="image" src="https://github.com/user-attachments/assets/e3050907-9d6d-409e-9577-09124857663d" />

```python
def outer():

    def inner():
        print("Inside inner")

    return inner
```
<img width="374" height="120" alt="image" src="https://github.com/user-attachments/assets/5fd60732-0841-4a31-8c2d-cf990ef4967b" />

```python
x = outer()

x()
```

```python
def outer():

    def inner():
        print("Inside inner")

    return inner

x = outer()

x()
```
<img width="596" height="338" alt="image" src="https://github.com/user-attachments/assets/c740dd0b-3779-4cd0-84e3-835ced1eb283" />
<img width="1176" height="734" alt="image" src="https://github.com/user-attachments/assets/c15da449-272c-4635-b1a2-778eedfd5e5b" />
<img width="906" height="198" alt="image" src="https://github.com/user-attachments/assets/5560b70c-143c-42d7-babb-926fd7e3b082" />

```python
def my_decorator(func):

    def wrapper():
        print("Before function")

        func()

        print("After function")

    return wrapper
```
<img width="446" height="116" alt="image" src="https://github.com/user-attachments/assets/c3e96045-d75f-428b-b15e-2894494a4003" />

```python
def say_hello():
    print("Hello")
```
<img width="384" height="88" alt="image" src="https://github.com/user-attachments/assets/32a684ac-5f28-4665-ab75-aa87e80f6114" />

```python
say_hello = my_decorator(say_hello)

say_hello()
```
<img width="734" height="600" alt="image" src="https://github.com/user-attachments/assets/8d8c8aed-e169-4c97-8105-dbc42f8c3566" />

```python
say_hello = my_decorator(say_hello)
```

<img width="1108" height="774" alt="image" src="https://github.com/user-attachments/assets/ff6033d2-b476-4b46-8632-4a784ec07f01" />

```python
say_hello = my_decorator(say_hello)
```
<img width="1194" height="1056" alt="image" src="https://github.com/user-attachments/assets/3f084267-b22f-4af7-a40f-f0747a4f137d" />
<img width="964" height="200" alt="image" src="https://github.com/user-attachments/assets/ef3bceb5-1d17-4546-a6d8-abae83f420df" />

```python
def f1():
    print("Logging")
    print("Real work")

def f2():
    print("Logging")
    print("Real work")
```
<img width="562" height="186" alt="image" src="https://github.com/user-attachments/assets/ecbbc73a-b627-4a46-9071-5c07f3d386c7" />

```python
def logger(func):

    def wrapper():
        print("Logging started")
        func()

    return wrapper
```
<img width="454" height="144" alt="image" src="https://github.com/user-attachments/assets/3196ea5c-eba4-4c93-bba9-82ad3674f657" />

```python
@logger
def process_data():
    print("Processing")

@logger
def train_model():
    print("Training")
```
<img width="776" height="336" alt="image" src="https://github.com/user-attachments/assets/af08bf5f-13f2-454d-83b3-0ca4621a149f" />

```python
@my_decorator
def add(a, b):
    print(a + b)
```
<img width="794" height="242" alt="image" src="https://github.com/user-attachments/assets/68e131b6-6346-4440-8384-f2b0279d4f8f" />

```python
def my_decorator(func):

    def wrapper(*args, **kwargs):

        print("Before")

        func(*args, **kwargs)

        print("After")

    return wrapper
```
<img width="306" height="120" alt="image" src="https://github.com/user-attachments/assets/02ed9414-962c-4830-8091-b10c0688f120" />

```python
@my_decorator
def add(a, b):
    print(a + b)

add(3, 4)
```
<img width="960" height="342" alt="image" src="https://github.com/user-attachments/assets/608ddc8c-8a3a-4442-87c3-e5364a657dd4" />

```python
def f(*args):
    print(args)

f(1,2,3)
```
<img width="756" height="576" alt="image" src="https://github.com/user-attachments/assets/f3297aa3-2c24-425a-90a9-bbac27fd3ea2" />

```python
def f(**kwargs):
    print(kwargs)

f(name="Iffat", age=40)
```
<img width="1270" height="514" alt="image" src="https://github.com/user-attachments/assets/6a85a382-6f9e-49a7-bb3a-f196d6f420f0" />
<img width="618" height="212" alt="image" src="https://github.com/user-attachments/assets/de38a003-036a-4f2b-8112-fc612d2429cd" />

```python
def decorator(func):

    def wrapper(*args, **kwargs):

        result = func(*args, **kwargs)

        return result

    return wrapper
```
<img width="594" height="108" alt="image" src="https://github.com/user-attachments/assets/b2c9eb16-04bc-4ffe-acaf-f76818e7773d" />

```python
@decorator
def multiply(a,b):
    return a*b

x = multiply(3,4)

print(x)
```
<img width="942" height="280" alt="image" src="https://github.com/user-attachments/assets/4e63e4e3-fa21-48c8-9ac9-724233532c00" />
<img width="938" height="190" alt="image" src="https://github.com/user-attachments/assets/439bd463-9d42-4cb8-a42f-419ae3f57a77" />

```python
import time

def timer(func):

    def wrapper(*args, **kwargs):

        start = time.time()

        result = func(*args, **kwargs)

        end = time.time()

        print("Execution time:", end-start)

        return result

    return wrapper
```
<img width="284" height="86" alt="image" src="https://github.com/user-attachments/assets/a7b8b126-438a-440c-9c9c-23aab478a57c" />

```python
@timer
def slow_function():

    time.sleep(2)

    print("Done")

slow_function()
```
<img width="748" height="362" alt="image" src="https://github.com/user-attachments/assets/ca4ed3b6-53d2-4116-a514-915ba139085a" />

<img width="1200" height="1184" alt="image" src="https://github.com/user-attachments/assets/1c399e87-0aac-4cb9-9a68-5610cf4a9a01" />
<img width="1078" height="1118" alt="image" src="https://github.com/user-attachments/assets/3c4ea652-8608-404b-b697-caff8d316e9a" />
<img width="866" height="188" alt="image" src="https://github.com/user-attachments/assets/35ed2558-98da-47e7-b9f5-ba2ade77b30c" />

```python
def repeat(n):

    def decorator(func):

        def wrapper(*args, **kwargs):

            for i in range(n):
                func(*args, **kwargs)

        return wrapper

    return decorator
```
<img width="278" height="114" alt="image" src="https://github.com/user-attachments/assets/05900dac-0a45-4417-a586-9aa747822550" />

```python
@repeat(3)
def hello():
    print("Hello")

hello()
```
<img width="790" height="614" alt="image" src="https://github.com/user-attachments/assets/2b55154e-bc2a-4af9-9953-a375f0df941f" />
<img width="926" height="1018" alt="image" src="https://github.com/user-attachments/assets/30217ada-2a53-4474-bae8-d31b3a6411fe" />
<img width="906" height="544" alt="image" src="https://github.com/user-attachments/assets/497512d2-25a5-493a-8dbb-9f13e8fb2a6f" />

# Teacher: CL
<img width="1796" height="848" alt="image" src="https://github.com/user-attachments/assets/845ce601-7465-46fa-970d-38b893ae0acb" />
<img width="824" height="140" alt="image" src="https://github.com/user-attachments/assets/063ac407-68ed-4bb3-b758-46a2a53b0221" />

```python
def changecase(func):      # decorator function — takes a function as input
    def myinner():         # wrapper function defined inside
        return func().upper()  # calls original function + adds .upper()
    return myinner         # returns the wrapper (NOT calling it!)
```
<img width="854" height="134" alt="image" src="https://github.com/user-attachments/assets/57dce84f-6148-457a-8b9f-da9f63b14ae8" />

```python
@changecase
def myfunction():
    return "Hello Sally"
```
<img width="656" height="96" alt="image" src="https://github.com/user-attachments/assets/6aa36196-cf97-46bd-b40f-8b8c2bd0b369" />

```python
myfunction = changecase(myfunction)
# myfunction is now REPLACED by myinner!
```
<img width="1414" height="748" alt="image" src="https://github.com/user-attachments/assets/8e5f72f0-c956-4ba1-8fe3-ee7a2d4d9c9f" />
<img width="1370" height="568" alt="image" src="https://github.com/user-attachments/assets/610f24a9-2dbf-4a4d-8cc9-f20139548eb8" />
<img width="1558" height="636" alt="image" src="https://github.com/user-attachments/assets/18586930-28bd-4600-89d4-e14ecfb96465" />
<img width="1438" height="594" alt="image" src="https://github.com/user-attachments/assets/93d36887-93a7-45ce-bf0b-6b0e6d92e06e" />

# Teacher CP
<img width="1788" height="772" alt="image" src="https://github.com/user-attachments/assets/6b935f1f-fb20-4e6d-b75e-feb56cd1b0fa" />
<img width="1338" height="694" alt="image" src="https://github.com/user-attachments/assets/288853e7-3971-4f2c-a90f-a40f6dff92e1" />
<img width="1112" height="766" alt="image" src="https://github.com/user-attachments/assets/0a0177de-846f-42c4-a492-e68efe758260" />
<img width="1654" height="750" alt="image" src="https://github.com/user-attachments/assets/0d5d4c27-a2d8-45ce-9081-4e20d3df8a40" />
<img width="1396" height="712" alt="image" src="https://github.com/user-attachments/assets/c64a6c2f-0a1f-4e2e-bc8a-56996d44b05f" />
<img width="1560" height="890" alt="image" src="https://github.com/user-attachments/assets/bdf6cd91-2de8-46e4-8e9b-289d7905a644" />
<img width="1546" height="1010" alt="image" src="https://github.com/user-attachments/assets/9c2d12a6-9423-4554-b86c-a31e61ebdf16" />
<img width="1890" height="634" alt="image" src="https://github.com/user-attachments/assets/d8ad7f39-78e1-473d-855b-4980abf5c9f5" />
<img width="1734" height="716" alt="image" src="https://github.com/user-attachments/assets/4e84ea2b-5e91-4fbf-a651-3d73674b497a" />
<img width="1880" height="866" alt="image" src="https://github.com/user-attachments/assets/1f73673c-adeb-4da6-8b70-646835a0b002" />
<img width="1544" height="918" alt="image" src="https://github.com/user-attachments/assets/8cc202e8-52f5-4d90-921f-8e563d0ea3f3" />
<img width="1648" height="790" alt="image" src="https://github.com/user-attachments/assets/b1c136a5-3387-44b1-8408-fe2ae8edb83e" />
<img width="1304" height="410" alt="image" src="https://github.com/user-attachments/assets/c8b52eab-3034-450f-b0a4-3ca49a2cb81e" />
<img width="1622" height="664" alt="image" src="https://github.com/user-attachments/assets/168893a3-7b59-422d-bfba-07bb15fad7fe" />
