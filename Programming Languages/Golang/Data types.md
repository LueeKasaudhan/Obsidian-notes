
---

# 🧩 Go has 4 major categories of types

## **1. Basic (primitive) types**

These are the smallest indivisible types.

### Numeric:

- `int`, `int8`, `int16`, `int32`, `int64`
    
- `uint`, `uint8`(byte), `uint16`, `uint32`, `uint64`
    
- `uintptr`
    
- `float32`, `float64`
    
- `complex64`, `complex128`
    

### Text:

- `string` (immutable)
    

### Boolean:

- `bool`
    

---

## **2. Composite types**

These are types made from other types.

### Includes:

- **array**
    
- **slice**
    
- **map**
    
- **struct**
    
- **pointer**
    
- **function**
    
- **channel**
    
- **interface**
    

Slices, maps, channels → these require `make()` because they need runtime allocation.

---

## **3. Reference types**

These are _composite_ types that reference memory indirectly:

- **slice**
    
- **map**
    
- **channel**
    
- **function**
    
- **interface** (technically a 2-word header)
    

These don’t behave like plain C structs; they contain pointers internally.

---

## **4. User-defined types**

You can define your own:

```go
type MyInt int
type Person struct { Name string }
type Scores []int
type Handler func(int) int
```

These aren't built-in but built _from_ built-in categories.

---

# 🎯 So how many _built-in types_ are there?

If you count strictly the language-defined types:

### **Basic types**: ~25

### **Composite kinds**: 8 kinds

### Total _type categories_: around **33+**

BUT Go doesn’t list them like “there are 52 types”.  
Instead, it defines _type families_ and lets you build your own.

---

# 📌 The key built-in categories you should remember

|Category|Includes|Needs `make`?|
|---|---|---|
|**Basic**|int, float, bool, string|❌|
|**Array**|[5]int|❌|
|**Slice**|[]int|✔|
|**Map**|map[string]int|✔|
|**Struct**|struct { ... }|❌|
|**Pointer**|*int|❌|
|**Function**|func(int) int|❌|
|**Channel**|chan T|✔|
|**Interface**|interface{}|❌|

---

# 🧠 Thought-friendly summary

- Slices, maps, channels → **reference types** needing `make`
    
- Arrays, structs, pointers → **value types**
    
- Strings → **immutable built-in type**
    
- Functions and interfaces → **runtime-backed types**
    
- Everything is statically typed
    
- But Go can infer type using `:=`
