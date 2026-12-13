# BOOK HAVEN – Online Book Store Management System

Console-based C++17 semester project for CSC-113 Computer Programming, Bahria University Islamabad Campus, Fall 2026.

## Features
- Create accounts with unique five-digit customer IDs and login.
- Browse 42 books in 14 categories; search by title or author.
- Add/remove cart items, validate quantities and stock, calculate totals.
- Demo checkout with a console receipt.
- Persistent customer accounts and purchase history.
- Recommendations based on latest purchase category, or starter suggestions.

## Technologies
C++17, Standard Library, structures, vectors, functions, pointers, loops, conditions, text-file handling, searching, validation and random number generation.

## Team
- Abdul Rehman Kashif — 01-135262-002
- Hasan Raza — 01-135262-062
- Equal contribution by both members.

## Compile and Run
```bash
g++ -std=c++17 -Wall -Wextra -pedantic source/main.cpp -o BOOK_HAVEN
./BOOK_HAVEN
```
On Windows MinGW: `g++ -std=c++17 -Wall -Wextra -pedantic source/main.cpp -o BOOK_HAVEN.exe` then run `BOOK_HAVEN.exe`. In Visual Studio, create a Console App, select C++17 and add `source/main.cpp`.

The program creates `customers.txt` and `purchases.txt` in its current working directory. Keep them there between sessions.

## Limitations
- Inventory stock resets after restart because it is initialized in memory and not saved.
- Payment is demo-only; no real payment gateway is connected.
- This is a local console application, not a GUI or networked store.
- Text records use `|` as a delimiter; names containing this character are rejected.

## Folder Structure
`source/main.cpp` – source code; `diagrams/` – five PNG diagrams; `documentation/` – report and presentation; root text files – build check, testing checklist, LinkedIn draft and demo script.
