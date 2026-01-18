# Student Record System

A simple, reliable, and portable command-line Student Record System written in C. This program provides basic CRUD operations (Create, Read, Update, Delete) for student records and stores data in a binary file. It is intended for educational use and small-scale demonstrations.

## Features

- Add new student records (name, roll number, address)
- Delete records by roll number
- Search for a student by roll number
- Display all student records
- Robust input handling and safe string operations

## Repository Structure

- `student_record.c` — Main C source file implementing the student record system.
- `students.dat` — Binary data file created at runtime to store student records (not committed to repository).

## Prerequisites

- A C compiler (GCC recommended)
- Make (optional, if you add a Makefile)
- Unix-like environment (Linux, macOS, WSL) or MinGW on Windows

## Building

From the repository root, run:

```
gcc student_record.c -o student_record
```

This command produces an executable named `student_record`.

## Running

Run the program from the terminal:

```
./student_record
```

Follow the on-screen menu to add, delete, search, or display student records. The program stores records in a binary file named `students.dat` in the current working directory.

## Data Format

Records are stored as fixed-size binary structures. Each record contains:

- `name` — up to 49 characters (plus null terminator)
- `roll` — integer roll number
- `address` — up to 199 characters (plus null terminator)

Because the data file is binary and structure-layout dependent, the file may not be portable across different architectures or compiler settings.

## Safety and Limitations

- The program uses safe input functions (`fgets`) and performs simple input validation. However, it is a learning project and not intended for production use.
- The binary data format is not suitable for concurrent access or large datasets.

## Suggested Improvements

- Convert storage to a portable text format (CSV or JSON) for interoperability.
- Add validation to prevent duplicate roll numbers.
- Implement update/edit functionality for existing records.
- Add unit tests and a Makefile for reproducible builds.

## Contributing

Contributions are welcome. Please open an issue to propose changes or create a pull request with a clear description of your changes.

## License

This repository does not include an explicit license. If you want to open-source this project, consider adding an OSI-approved license such as the MIT License.

## Contact

For questions or feedback, contact the repository owner.