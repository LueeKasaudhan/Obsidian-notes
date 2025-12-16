
---

# 📘 **OOP + Operator Overloading (Ray Tracing in One Weekend)**
---

## 🧱 **1. Core OOP Concepts Used in the Book**

### **Class**

A blueprint for objects.  
Example:

```cpp
class vec3 {
public:
    double e[3];
};
```

### **Object**

A real instance created from the class.

```cpp
vec3 v(1,2,3);
```

### **Members**

Variables stored _inside_ each object.

- In `vec3`, `e[0]`, `e[1]`, `e[2]` are the members
    
- They hold the actual x, y, z values
    

### **Constructor**

Special function that initializes an object.

```cpp
vec3(double x, double y, double z) : e{x,y,z} {}
```

**Initializer list** runs _before_ the constructor body.

### **Accessor (Getter)**

Returns a stored member.  
Not related to constructor parameters.

```cpp
double x() const { return e[0]; }
```

### **Key understanding**

- Constructor parameters (`double x, double y, double z`) are **temporary variables**
    
- Accessors (`x()`) read the **actual stored values** (`e[0]`)
    

These two “x” names live in totally different scopes.

---

## 🧠 **2. Operator Overloading — Final Understanding**

Operators (`+ - * / []`) are just **functions with special names**.

### **Binary operator syntax (2 parameters)**

Used for `u - v`, `u + v`, `u * v`, etc.

```cpp
vec3 operator-(const vec3& a, const vec3& b) {
    return vec3(a.e[0] - b.e[0],
                a.e[1] - b.e[1],
                a.e[2] - b.e[2]);
}
```

### **Unary operator syntax (0 parameters)**

Used for `-v`.

```cpp
vec3 operator-() const {
    return vec3(-e[0], -e[1], -e[2]);
}
```

### **C++ rules**

- Unary operator takes **0** explicit parameters.
    
- Binary operator takes **2** parameters.
    
- No operator can take **3 or more** parameters.
    

---

## 🔄 **3. Operator Chaining (`u - v - w`)**

Your earlier confusion:

> “Do I need a special overload for three operands?”

**Resolution:**  
NO.  
C++ evaluates:

```
u - v - w
```

as:

```cpp
temp = operator-(u, v);
result = operator-(temp, w);
```

- Only the 2-argument operator is used
    
- It is called multiple times
    
- You NEVER define a 3-parameter operator
    

---

## ✨ **4. Two Overloads for Multiplication (`v * t` and `t * v`)**

Your earlier confusion:

> “These two look the same, why do we need both?”

```cpp
vec3 operator*(const vec3&, double);   // v * t
vec3 operator*(double, const vec3&);   // t * v
```

**Resolution:**  
C++ does NOT assume commutativity.  
It does NOT flip arguments for you.

So:

- `v * t` → calls the 1st overload
    
- `t * v` → calls the 2nd overload
    

---

## 🎯 **5. Where Members Come From (`u.x`, `v.x`)**

Your question:

> “Where do u.x and v.x come from in operator+(u, v)?”

**Resolution:**  
They are the members defined _inside the class_:

```cpp
class V2 {
public:
    float x, y;
};
```

So in:

```cpp
V2 operator+(const V2& u, const V2& v)
{
    return V2(u.x + v.x, u.y + v.y);
}
```

`u.x` = the x-component of object `u`.

---

## 🧩 **6. Accessors vs Constructor Parameters — Final Clarification**

Your earlier misconception:

> “Is `double x()` accessor related to the `double x` in the constructor signature?”

**Resolution:**  
They are completely unrelated.

- Constructor parameter `x` is a temporary variable
    
- Accessor `x()` is a method
    
- The real value is stored in `e[0]`
    

✔ Accessors depend on **members**  
❌ Accessors do NOT depend on **constructor arguments**

---

## 📌 **7. Valid Operator Overload Forms**

### **Correct (binary)**

```cpp
vec3 operator-(const vec3& a, const vec3& b)
{
    return vec3(a.e[0] - b.e[0],
                a.e[1] - b.e[1],
                a.e[2] - b.e[2]);
}
```

### **Also correct (using temp variable)**

```cpp
vec3 operator-(const vec3& a, const vec3& b)
{
    vec3 temp(a.e[0] - b.e[0],
              a.e[1] - b.e[1],
              a.e[2] - b.e[2]);
    return temp;
}
```

### **Incorrect (your old confusion)**

Trying to define:

```cpp
operator-(a, b, c)
```

NO operator in C++ can take 3 parameters.

---

## 🔥 **8. Summary of Your Confusions + Resolutions**

### ❌ Confusion 1

“Are accessors the same as constructor parameters?”

✔ **Fix:**  
Constructor parameters are temporary.  
Accessors read the stored members.

---

### ❌ Confusion 2

“Do we need special operator for `u - v - w`?”

✔ **Fix:**  
NO.  
C++ rewrites it to multiple calls to the 2-argument operator.

---

### ❌ Confusion 3

“Is `vec3 operator*(vec3, double)` the same as `(double, vec3)`?”

✔ **Fix:**  
NO.  
C++ requires TWO separate overloads for `t * v` and `v * t`.

---

### ❌ Confusion 4

“Does `operator/(v, t)` magically know how to divide?”

✔ **Fix:**  
NO.  
You must write the implementation manually.

---

### ❌ Confusion 5

“Can operator- have 3 parameters?”

✔ **Fix:**  
NEVER.  
Only unary or binary, never ternary.

---

### ❌ Confusion 6

“Is this correct syntax for chaining?”

```cpp
vec3 direction operator-();
```

✔ **Fix:**  
Wrong.  
You only define:

```cpp
vec3 operator-(const vec3&, const vec3&);
```

C++ handles calling it.

# 📘 **`operator[]`, const-correctness, returned values, and object behavior**

---

## 🧱 **1. `operator[]` in vec3 — Why There Are Two Overloads**

### ✔ Overload 1 (for const objects)

`double operator[](int i) const {      return e[i];  }`

- Can be called on **const vec3**
    
- Returns a **copy** of the selected component
    
- Object cannot be modified through this
    
- Safe, read-only access
    
- Used when you only want to _get_ a value
    

---

### ✔ Overload 2 (for non-const objects)

`double& operator[](int i) {      return e[i];  }`

- Can only be called on **non-const vec3**
    
- Returns a **reference** to `e[i]`
    
- Allows assignment: `v[0] = 5;`
    
- Used when you want to _modify_ a component
    

---

## 🎯 **2. Why Two Versions Exist**

C++ needs to enforce safety:

|Object type|Which overload?|Behavior|
|---|---|---|
|`const vec3 v;`|`operator[](int) const`|Read-only access|
|`vec3 v;`|`operator[](int)`|Read-write access|

This pattern is standard, safe, and clean.

---

## 🧠 **3. Returned Values vs Stored Object Data**

Your confusion:

> _“When a function returns a value into an object, does the object only store that value?”_

### ✔ Correct understanding:

An object **always stores ALL of its members**, no matter what function returned it.


## 🔍 **4. Reference Return vs Value Return**

### ✔ Returning by **value**:

`double operator[](int i) const;`

- Returns a copy
    
- No modification
	- This method guarantees not to change the object
    
- Works on const objects
	
- Returns by value to ensure safety
    

### ✔ Returning by **reference**:

`double& operator[](int i);`

- Returns an alias to the actual member
    
- Assignment modifies the original object
    
- Used for syntax like: `v[i] = something`
    
- Not allowed on const objects

---
## Class Methods vs Instance Methods in C++

### Overview
understanding of class methods and instance methods in C++

### Class Method
- **Definition**: A class method is a function that belongs to the class itself rather than to any specific object.
- **Keyword**: Declared with the `static` keyword.
- **Access to Instance Variables**: Cannot directly access instance variables; it needs an object reference.

#### Example
```cpp
#include <iostream>

class MyClass {
private:
    int value;

public:
    MyClass(int v) : value(v) {}

    static void displayValue(MyClass &obj) {
        std::cout << "The value from class method is: " << obj.value << std::endl;
    }
};

int main() {
    MyClass obj(42);
    MyClass::displayValue(obj);
    return 0;
}
```

---

### Instance Method
- **Definition**: An instance method acts on a specific object of the class and can access its instance variables.
- **Keyword**: Not declared with `static`.
- **Access to Instance Variables**: Can directly manipulate instance variables.

#### Example
```cpp
#include <iostream>

class MyClass {
private:
    int value;

public:
    MyClass(int v) : value(v) {}

    void display() {
        std::cout << "The value from instance method is: " << value << std::endl;
    }
};

int main() {
    MyClass obj(58);
    obj.display();
    return 0;
}
```

---

### Summary of Differences
| Feature               | Class Method                            | Instance Method                      |
|-----------------------|----------------------------------------|--------------------------------------|
| Keyword               | `static`                               | No `static`                          |
| Access to Instance Data| Requires an instance passed as argument| Direct access to instance variable    |
| Call Method           | Must pass an instance                  | Called directly on the instance      |
| Use Case              | Suitable for static context scenarios   | Ideal for instance-specific actions  |

---

### Common Confusions
1. **Access to Instance Variables**: 
	1. Don't confuse class methods as being able to access instance variables. 
	2. Class methods need to work with a passed instance to access any instance variables.
  
2. **Usage Context**: When to use a class method versus an instance method. 
	1. If the operation requires data from specific objects, use an instance method;
	2. if it's a utility function not tied to object state, then a class method is appropriate.

3. **Instantiating Objects**: 
	1. Don't think that static methods can instantiate objects directly. They cannot; 
	2. static methods exist independently of object instances.

---
