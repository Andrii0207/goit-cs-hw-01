# Task 1: Assembler

### Task: modify the assembler code to calculate the arithmetic expression `b - c + a`

### File: task/calc.asm

#### How to Run

1. Requirements:
    - DOSBox emulator
    - NASM assembler 

2. Execution: execute the following command in your terminal. It will automatically mount the task1 directory, compile calc.asm, and run the resulting .com file in DOSBox.

    `dosbox -c "mount c ./task1" -c "c:" -c "nasm calc.asm -o calc.com" -c "calc.com"`

    The calculation result (Result: 6) will appear in the DOSBox window.



# Task 2: Interpreter

### Task: Extend an existing Python arithmetic expression interpreter to support multiplication (*), division (/), and parentheses (()) operations.

### File: task2/interpreter.py
