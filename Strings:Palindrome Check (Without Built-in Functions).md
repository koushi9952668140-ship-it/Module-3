# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
~~~
s = input("Enter a String:")

rev = s[::-1]

if s == rev:
    print("The string is a palindrome")
else:
    print("The string is not a palindrome")
~~~


## Output
<img width="1034" height="398" alt="{A77A8DE0-13C7-4567-9C35-60DE6082BF48}" src="https://github.com/user-attachments/assets/8fce25d6-d76b-4a80-b7cd-eaafe36a6361" />

## Result
The program was Executed Successfully.
