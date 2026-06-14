# 🐍 My First Python Calculator
## A Learn-by-Typing Guide for Scratch Coders

**Important:** Do not copy-paste the code in this guide. Read each section, understand what it does, then type it yourself in your `calculator.py` file. The complete code at the end is only there so you can check your work if you get stuck.

---

## 🛠️ What You Need

- **Python** installed (ask an adult to help from [python.org](https://www.python.org))
- **VS Code** open with a new folder for this project
- A new file named `calculator.py` (right-click in the Explorer → New File)

---

## 🧠 How to Use This Guide

1. Read the explanation in each step.
2. Look at the small code example.
3. Close this guide or look away from the screen.
4. Type what you remember into `calculator.py`.
5. Run it (`Ctrl + F5` or the ▶️ button) to see if it works.
6. If it breaks, read the error message and fix it.
7. Only peek at the reference code if you are truly stuck.

---

## 🔄 Scratch Blocks → Python Code

You already know these ideas from Scratch. Here is how they look in Python text:

| Scratch Block | Python Code | What It Does |
|---|---|---|
| `say Hello!` | `print("Hello!")` | Shows text on the screen |
| `ask What's your name? and wait` | `name = input("What's your name? ")` | Asks the user a question and saves the answer |
| `set score to 0` | `score = 0` | Creates a variable (a box) to store a number |
| `if ... then ... else` | `if score > 10:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`print("Win!")`<br>`else:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`print("Try again!")` | Makes a decision |
| `repeat 10` | `for i in range(10):` | Runs code multiple times |
| `My Block` | `def my_block():` | Creates a reusable chunk of code |

---

## 🧱 Step 1: Say Hello

When you run a Python program, it runs from top to bottom. Let's start by making it greet you.

**Concept:** The `print()` function shows text on the screen. Whatever you put inside the quotes is what appears.

**Type this yourself in `calculator.py`:**

```python
print("Welcome to My Python Calculator!")
```

**Run it.** You should see `Welcome to My Python Calculator!` in the terminal.

---

## 🧱 Step 2: Ask for the First Number

In Scratch, you used the `ask` block and then stored the answer in a variable. In Python, we do the same thing in one line.

**Concept:**
- `input()` pauses the program and waits for the user to type something and press Enter.
- `float()` turns the user's text into a number (like `5` or `3.14`) so we can do math on it.
- We store that number in a variable named `num1`.

**Type this:**

```python
num1 = float(input("Enter the first number: "))
```

**Run it.** The program will wait for you to type a number. Try typing `5` and pressing Enter.

---

## 🧱 Step 3: Ask for the Second Number

You need two numbers to calculate something. Make another variable called `num2`.

**Think:** How was Step 2 written? Can you write Step 3 by yourself without looking?

**Type this (try from memory first!):**

```python
num2 = float(input("Enter the second number: "))
```

**Run it.** Now it should ask for two numbers.

---

## 🧱 Step 4: Ask for the Operation

The user needs to tell us whether to add, subtract, multiply, or divide.

**Concept:** This time we do NOT use `float()`, because the user is typing a symbol like `+`, not a number.

**Type this:**

```python
operation = input("Choose an operation (+, -, *, /): ")
```

**Run it.** Type `+` when it asks.

---

## 🧱 Step 5: Check the Operation and Do the Math

This is your `if/else` block from Scratch. Python checks what the user typed, then does the right math.

**Concept:**
- `if` checks if something is true.
- `elif` (short for "else if") checks another thing if the first one was false.
- `else` catches everything else.
- The lines under each `if` must be indented (pushed in with the Tab key). Python uses indentation to know what belongs inside the `if`.

**Type this carefully. Watch the indentation:**

```python
if operation == "+":
    result = num1 + num2
    print("The answer is:", result)
elif operation == "-":
    result = num1 - num2
    print("The answer is:", result)
elif operation == "*":
    result = num1 * num2
    print("The answer is:", result)
elif operation == "/":
    result = num1 / num2
    print("The answer is:", result)
else:
    print("I don't know that operation yet!")
```

**Run it.** Try `5`, `3`, and `+`. It should say `8`.

**Try another:** `10`, `2`, and `/`. It should say `5.0`.

---

## 🧱 Step 6: Run Forever (The Loop)

A real calculator lets you do many problems without restarting the program. In Scratch, you used a `forever` block. In Python, we use `while True:`.

**Concept:**
- `while True:` means "repeat forever."
- We need a way to break out of the loop. The `break` command stops the loop immediately.
- We ask the user if they want to go again. If they say `"no"`, we print goodbye and `break`.

You need to **push your existing code inside the loop**. That means adding `while True:` at the top, and indenting everything under it.

**Type this. The lines inside the loop must all be indented:**

```python
while True:
    num1 = float(input("Enter first number: "))
    num2 = float(input("Enter second number: "))
    operation = input("Choose an operation (+, -, *, /): ")
    
    if operation == "+":
        result = num1 + num2
        print("The answer is:", result)
    elif operation == "-":
        result = num1 - num2
        print("The answer is:", result)
    elif operation == "*":
        result = num1 * num2
        print("The answer is:", result)
    elif operation == "/":
        result = num1 / num2
        print("The answer is:", result)
    else:
        print("I don't know that operation yet!")
    
    again = input("Do another calculation? (yes/no): ")
    if again == "no":
        print("Goodbye!")
        break
```

**Run it.** Do a few calculations, then type `no` when it asks. The program should end politely.

---

## 🧱 Step 7: Add a Welcome Banner

Before the loop starts, add a nice title so it looks like a real app.

**Type this at the very top of your file, above the loop:**

```python
print("=== PYTHON CALCULATOR ===")
```

---

## ✅ Reference: What Your Final Code Should Look Like

**Only look at this if you are stuck!** Try to build the file from memory and understanding first.

```python
# My First Python Calculator
# Built by a Scratch coder!

print("=== PYTHON CALCULATOR ===")

while True:
    num1 = float(input("Enter first number: "))
    num2 = float(input("Enter second number: "))
    
    op = input("Pick an operation (+, -, *, /): ")
    
    if op == "+":
        print("Answer:", num1 + num2)
    elif op == "-":
        print("Answer:", num1 - num2)
    elif op == "*":
        print("Answer:", num1 * num2)
    elif op == "/":
        print("Answer:", num1 / num2)
    else:
        print("Hmm, I only know +, -, *, and / right now.")
    
    again = input("Do another? (yes/no): ")
    if again == "no":
        print("Thanks for calculating!")
        break
```

---

## 🧪 How to Test It Like a Pro

Testing means trying to break your own program on purpose. Do these tests one by one:

1. **Normal test:** `5 + 3` should give `8`
2. **Decimal test:** `4.5 * 2` should give `9.0`
3. **Subtraction test:** `10 - 20` should give `-10`
4. **Division test:** `7 / 2` should give `3.5`
5. **Oops test:** Type `pizza` when it asks for a number. What happens?
   - Spoiler: it crashes! That is a bug you can learn to fix later.
6. **Loop test:** Do three calculations in a row, then type `no`. It should say goodbye and stop.

---

## 🚀 Level Up: Your Next Challenges

Do **one** of these at a time. Do not try to do all at once.

- **Division by zero guard:** If the user tries to divide by `0`, print `"Cannot divide by zero!"` instead of crashing.
  *Hint:* You need an `if` inside your `/` block.
- **Power operation:** Add `**` so the user can calculate powers (like `2 ** 3` = `8`).
- **Round decimals:** Use `round(result, 2)` to show only 2 decimal places.
- **Calculator quiz:** Make the computer ask 5 random math questions and keep a score.

---

## 💡 Tips to Remember

- **Type slowly.** Python cares about spelling and spaces.
- **Indentation matters.** The code inside `if`, `elif`, `else`, and `while` must be indented with the Tab key.
- **Errors are normal.** Even professional programmers get bugs every day. Read the last line of the error message — it usually tells you exactly what went wrong.
- **Make it yours.** Change the welcome message, add emojis, or rename the variables. Make it feel like *your* project.

---

You already have the logic brain from Scratch. Now you have the syntax to match it. **Build it, test it, and show it off!**