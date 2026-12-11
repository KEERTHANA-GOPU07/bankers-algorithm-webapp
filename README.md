# Banker's Algorithm Solver

## Project Overview

Banker's Algorithm Solver is a web-based application designed to demonstrate the Banker's Algorithm used in Operating Systems for deadlock avoidance.

The application allows users to enter the number of processes, resources, available resources, allocation matrix, and maximum resource requirements. It calculates the Need Matrix and determines whether the system is in a safe state or an unsafe state.

It also supports resource request handling and displays all possible safe sequences.

## Features

- Dynamic input for the number of processes and resources.
- Enter available resources.
- Enter Allocation Matrix and Max Matrix.
- Automatically calculate the Need Matrix.
- Check whether the system is in a safe or unsafe state.
- Display all possible safe sequences.
- Accept additional resource requests for a selected process.
- Grant or deny resource requests based on availability and process requirements.
- Display safe sequences after a resource request.
- Interactive and user-friendly interface.

## Technologies Used

- HTML
- CSS
- JavaScript

## Algorithm Used

**Banker's Algorithm**

The application uses the following formula:

**Need Matrix = Max Matrix − Allocation Matrix**

The algorithm checks whether each process can complete with the currently available resources.

When a process finishes, its allocated resources are released and added back to the available resources.

The system is considered safe if all processes can complete in some execution order.

## How It Works

1. Enter the number of processes and resources.
2. Click the Generate button.
3. Enter the available resources.
4. Fill in the Allocation Matrix.
5. Fill in the Max Matrix.
6. Click Solve.
7. The application calculates and displays the Need Matrix.
8. It checks the system's safety and displays all possible safe sequences.
9. Optionally, enter a process number and resource request to check whether the request can be granted.
10. View the resulting safe sequences after the request.

## Project Structure

```text
Bankers-Algorithm/
│
├── index.html
└── README.md
```

## Sample Input

Number of Processes: 3

Number of Resources: 3

Available Resources:
- R0 = 3
- R1 = 3
- R2 = 2

The user can enter the Allocation and Max matrices dynamically through the application.

## Output

The application displays:

- Calculated Need Matrix.
- System Safe or Not Safe status.
- All possible safe sequences.
- Resource Request Granted or Denied status.
- Safe sequences after a resource request, if available.

## Learning Outcomes

- Understanding deadlock avoidance in Operating Systems.
- Learning how Banker's Algorithm works.
- Understanding Allocation, Max, Available, and Need matrices.
- Implementing backtracking to find all possible safe sequences.
- Using JavaScript for dynamic input generation and interactive calculations.

## Future Enhancements

- Improve input validation.
- Add step-by-step algorithm visualization.
- Improve the user interface for mobile devices.
- Add graphical representation of resource allocation.

## Author

**Keerthana Gopu**

B.E. Computer Science and Engineering  
Kongu Engineering College

GitHub: https://github.com/KEERTHANA-GOPU07
