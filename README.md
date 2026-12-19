# Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## 🧾 Program

a = 16
b = bin(a)
print("Binary representation:", b)

## Output
<img width="1137" height="195" alt="image" src="https://github.com/user-attachments/assets/b6a97fab-a406-4595-ad7d-aad7b417e7a3" />

## Result
he Python program was executed successfully, and the decimal number 16 was converted into its binary representation using the built-in bin() function.
# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program

def result(a, b):
    print("Modulo:", a % b)

a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

result(a, b)

## Output
<img width="1147" height="352" alt="image" src="https://github.com/user-attachments/assets/4af944b2-8649-416e-8775-df2b15240e15" />

## Result
The Python program was executed successfully. The function result() accepts two integer values and calculates their modulo using the % operator. The remainder is displayed as the output.
