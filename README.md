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
# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

f = lambda a, b: a + b

print("Sum:", f(a, b))

## Output
<img width="1115" height="297" alt="image" src="https://github.com/user-attachments/assets/3b3feba7-c634-45e9-9015-b872dbc1651c" />

## Result
The Python program was executed successfully using a lambda function. It accepts two integer values, calculates their sum, and displays the result.
# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
n = int(input("Enter number of rows: "))

for i in range(n):
    print(" " * (n - i), end="")
    num = 1

    for j in range(i + 1):
        print(num, end=" ")
        num = num * (i - j) // (j + 1)

    print()

## Sample Output
<img width="1133" height="371" alt="image" src="https://github.com/user-attachments/assets/55447789-37a7-4ae8-a4d9-52adf6d3787d" />

## Result
The Python program was executed successfully. Pascal's Triangle was generated using loops based on the number of rows entered by the user. The program calculated and displayed the numbers in a triangular pattern.
## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
num = int(input("Enter a number: "))
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print("Palindrome")
else:
    print("Not a Palindrome")
## Output
<img width="1162" height="301" alt="image" src="https://github.com/user-attachments/assets/dc6158f4-b1aa-449f-8bd5-ae76693c260d" />

## Result
The Python program was executed successfully. It checks whether the given number is a palindrome using a while loop by reversing the number and comparing it with the original number. If both are equal, it displays "Palindrome"; otherwise, it displays "Not a Palindrome."
