# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
my_dict = {

    'banana': 3,
    
    'apple': 5,
    
    'orange': 2,
    
    'grapes': 4
    
}

print("Original Dictionary:", my_dict)

sort_keys = dict(sorted(my_dict.items()))

print("Sorted by Keys:", sort_keys)

sort_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

print("Sorted by Values:", sort_values)

## Sample Output
<img width="801" height="147" alt="Screenshot 2026-12-19 221952" src="https://github.com/user-attachments/assets/559213be-ee30-4aa1-855a-353c3af03f22" />

## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values was executed successfully and the output was verified.
