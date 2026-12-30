# Library Management System

## Project Overview
A console-based Library Management System developed using Java.
It manages books, members, borrowing, returns, and overdue books
using the Java Collections Framework and File Handling.

## Features
- Add new books with unique ISBNs.
- Register library members.
- Search books by title or author (case-insensitive).
- Issue and return books.
- Prevent the same book from being issued to two members.
- Track overdue books with a 14-day loan period.
- Sort books by title and overdue books by due date.
- Save and load data across program restarts.

## Technologies Used
- Java 17
- HashMap
- ArrayList
- LocalDate
- Comparator
- File Handling
- Object-Oriented Programming (OOP)

## Project Structure
```text
Library-Management-System/
├── src/
│   ├── Book.java
│   ├── Member.java
│   ├── LibraryManager.java
│   └── Main.java
├── data/
├── README.md
└── .gitignore
```

## How to Run

### Prerequisites
- JDK 17 or later
- VS Code or any Java IDE

### Compile
Open the terminal in the project root folder and run:

```powershell
javac -d out src/Book.java src/Member.java src/LibraryManager.java src/Main.java
```

### Run
```powershell
java -cp out Main
```

## Sample Session
```text
===== LIBRARY MANAGEMENT =====
1. Add Book
2. Register Member
3. Search Book
4. Issue Book
5. Return Book
6. Display All Books
7. Overdue Books
8. Exit
Enter choice: 1
Enter ISBN: 101
Enter Title: Harry Potter
Enter Author: J.K. Rowling
Book added successfully.
```

## Data Storage
The program automatically creates a `data` folder to store
books and members in text files.

## Learning Outcomes
- Practical implementation of Java Collections.
- Understanding of object-oriented programming.
- Working with file handling and persistent storage.
- Date management using LocalDate.
- Sorting objects using Comparator.

## Author
Your Name:Radhika
