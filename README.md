**Concepts Covered**
- Functions  
- Loops (`while` loop)  
- Conditional Statements (`if-elif-else`)  
- User Input (`input()`)  
- CLI Interaction  

---

 **How It Works**
1. The user runs the script in the terminal.  
2. The program displays a menu with options for addition, subtraction, multiplication, division, and exit.  
3. The user selects an operation and enters two numbers.  
4. The program performs the calculation using respective functions.  
5. The loop continues until the user chooses “Exit”.

---
**Code Structure**
```text
calculator.py
│
├── add(a, b)         # Function to add two numbers
├── subtract(a, b)    # Function to subtract two numbers
├── multiply(a, b)    # Function to multiply two numbers
├── divide(a, b)      # Function to divide two numbers (handles division by zero)
└── calculator()      # Main function for user interaction
```

---

# **Usage**
1. Clone this repository or download the code.  
2. Run the Python script using the command below:

```bash
python calculator.py
```

3. Follow on-screen instructions to perform calculations.  

---
**Sample Output**
```text
===================================
     Welcome to CLI Calculator     
===================================

Select Operation:
1. Addition (+)
2. Subtraction (-)
3. Multiplication (*)
4. Division (/)
5. Exit

Enter your choice (1-5): 1
Enter first number: 10
Enter second number: 5
Result: 10 + 5 = 15.0

