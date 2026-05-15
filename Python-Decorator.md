Source:https://www.w3schools.com/python/python_decorators.asp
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
