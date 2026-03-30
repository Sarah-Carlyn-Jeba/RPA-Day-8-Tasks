🤖 RPA DAY 8 TASKS: UiPath – Error & Exception Handling (Try-Catch-Finally)

📌 Overview

This project focuses on implementing robust error and exception handling in UiPath using Try-Catch-Finally blocks.
It covers handling common runtime exceptions and improving workflow stability through controlled error management.

🧠 Concepts Covered

Try-Catch-Finally implementation

Handling runtime exceptions

Null Reference Exception handling

Index Out of Range Exception handling

Selector Not Found Exception handling

Throw activity usage

Rethrow usage in Catch blocks

Debugging and logging errors

⚙️ Workflow Description

🔹 Process 1: Null Reference Exception

Handled scenarios where variables or objects are not initialized before usage.

🔹 Process 2: Index Out of Range Exception

Managed errors when accessing invalid array or list indexes.

🔹 Process 3: Selector Not Found Exception

Handled UI automation failures when elements are not found on screen.

🔹 Process 4: Try-Catch Implementation

Used Try block to execute risky operations and Catch block to handle exceptions gracefully by executing division by zero.

🔹 Process 5: Throw Activity

Manually generated exceptions using Throw to simulate error scenarios.

🔹 Process 6: Rethrow in Catch Block

Used Rethrow to pass exceptions after partial handling for higher-level processing.

🛠️ Implementation Details

Activities Used:

Try Catch

Throw

Rethrow

Assign

Message Box

Exception Types Handled:

System.NullReferenceException

System.IndexOutOfRangeException

SelectorNotFoundException

🔄 Execution

Run the workflows in UiPath Studio

Each process demonstrates a specific exception scenario

Exceptions are caught, logged, and handled appropriately

Output messages display the error handling flow

⚠️ Notes

Always use Try-Catch for critical operations

Avoid unhandled exceptions to prevent workflow crashes

Rethrow should be used when escalation is required

Finally block is useful for cleanup activities

👩‍💻 Author

Sarah Carlyn Jeba.S
