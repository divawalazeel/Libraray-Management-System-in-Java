# Library Management System (Java)

A simple, file-based Library Management System built in Java. It supports ingesting book data, persisting to CSV and binary formats, and running basic operations from the console.

- Java 11+
- Console application

## Features
- Parse and process book data from input files
- Persist data to `csv/` and `binary/` directories
- Basic operations for adding, listing, and searching books
- Serializable `Book` model

## Quick Start
1. Clone the repo
   - `git clone https://github.com/divyapatil711/Libraray-Management-System-in-Java`
   - `cd Libraray-Management-System-in-Java`
2. Build and Run
   - From an IDE: run `Main` in `src/Main.java`
   - Or compile via command line:
     ```bash
     javac -d out src/**/*.java
     java -cp out Main
     ```

## Screenshot
![Library](imgs/library.png)

## Project Structure
- `src/Main.java` — entry point; coordinates the 3 parts of the assignment
- `src/Book.java` — serializable book model
- `csv/` — generated CSV files
- `binary/` — generated binary files

## Notes
- Ensure input files referenced by `Main` (e.g., `Part1_input_file_names.txt`) are present in the project root.
- Existing files in `csv/` and `binary/` may be deleted on each run.
