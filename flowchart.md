```mermaid

flowchart TD

A[We don't know if a number is odd or even] --> B{Does the number end in 1, 3, 5, 7, or 9?}

B -- No --> C[Your number is even]

B -- Yes --> D[Your number is odd]

