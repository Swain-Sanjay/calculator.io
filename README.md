🧮 Simple Calculator with History

This is a Python-based simple calculator that allows you to perform basic arithmetic operations (addition, subtraction, multiplication, division) and keeps a record of your calculations in a history file.

✨ Features

Perform operations: +, -, *, /

Stores calculation history in history.txt

View history in reverse order (latest first)

Clear history when needed

Prevents division by zero errors

Clean command-based interface

📂 Project Structure
calculator.py   # Main program
history.txt     # Stores calculation history

⚡ Usage

Run the program:

python calculator.py


Enter expressions in the format:

number operator number


Example:

8 + 8
10 / 2
7 * 3
9 - 4


Special commands:

history → Shows calculation history

clear → Clears calculation history

exit → Exit the calculator

📝 Example Run
---SIMPLE CALCULATOR (type history, clear or exit)
Enter calculation (+ - * /) or command (history, clear, exit): 8 + 8
result: 16
Enter calculation (+ - * /) or command (history, clear, exit): 5 * 5
result: 25
Enter calculation (+ - * /) or command (history, clear, exit): history
5 * 5 = 25
8 + 8 = 16
Enter calculation (+ - * /) or command (history, clear, exit): clear
History cleared.
Enter calculation (+ - * /) or command (history, clear, exit): exit
Goodbye

✅ Requirements

Python 3.x

No external libraries are required.
