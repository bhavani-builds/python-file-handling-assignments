# Python File Handling Assignments

A collection of Python exercises from **Module: File Handling Assignments — Lesson: File Handling and Operations**, covering reading, writing, copying, merging, and parsing files (text, binary, CSV, and JSON), plus error handling for file operations.

## 📓 Notebook
All solutions are provided in [`filehandlingsolution.ipynb`](./filehandlingsolution.ipynb).

## 📋 Table of Contents

| # | Assignment | Concept |
|---|------------|---------|
| 1 | [Reading a File](#1-reading-a-file) | Basic file reading |
| 2 | [Writing to a File](#2-writing-to-a-file) | Basic file writing |
| 3 | [Copying a File](#3-copying-a-file) | File copying |
| 4 | [Appending to a File](#4-appending-to-a-file) | Append mode |
| 5 | [Counting Words in a File](#5-counting-words-in-a-file) | Text processing |
| 6 | [Finding and Replacing Text](#6-finding-and-replacing-text) | Text search/replace |
| 7 | [Reading a File in Reverse](#7-reading-a-file-in-reverse) | Reversed iteration |
| 8 | [Counting Lines, Words, and Characters](#8-counting-lines-words-and-characters) | File statistics |
| 9 | [Merging Multiple Files](#9-merging-multiple-files) | File concatenation |
| 10 | [Splitting a Large File](#10-splitting-a-large-file) | File chunking |
| 11 | [Creating a Log File](#11-creating-a-log-file) | Logging with timestamps |
| 12 | [Binary File Operations](#12-binary-file-operations) | Binary I/O |
| 13 | [CSV File Operations](#13-csv-file-operations) | `csv` module |
| 14 | [JSON File Operations](#14-json-file-operations) | `json` module |
| 15 | [File Permission Handling](#15-file-permission-handling) | Exception handling |

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Jupyter Notebook (optional, for running the `.ipynb` directly)

### Running
```bash
jupyter notebook filehandlingsolution.ipynb
```
Or extract any function into a standalone `.py` script and run it directly.

## 📖 Assignments

### 1. Reading a File
Reads a file line by line and prints each line.
```python
def read_file(filename):
    with open(filename, 'r') as file:
        for line in file:
            print(line.strip())
```

### 2. Writing to a File
Writes a list of strings to a file, one per line.
```python
def write_file(lines, filename):
    with open(filename, 'w') as file:
        for line in lines:
            file.write(line + '\n')
```

### 3. Copying a File
Copies the contents of one file to another.
```python
def copy_file(source, destination):
    with open(source, 'r') as src:
        with open(destination, 'w') as dest:
            dest.write(src.read())
```

### 4. Appending to a File
Appends a string to the end of a file.
```python
def append_to_file(text, filename):
    with open(filename, 'a') as file:
        file.write(text + '\n')
```

### 5. Counting Words in a File
Counts the total number of words in a file.
```python
def count_words(filename):
    with open(filename, 'r') as file:
        return len(file.read().split())
```

### 6. Finding and Replacing Text
Finds and replaces all occurrences of a word in a file.
```python
def find_and_replace(filename, old_word, new_word):
    with open(filename, 'r') as file:
        text = file.read()
    new_text = text.replace(old_word, new_word)
    with open(filename, 'w') as file:
        file.write(new_text)
```

### 7. Reading a File in Reverse
Prints the lines of a file in reverse order.
```python
def read_reverse(filename):
    with open(filename, 'r') as file:
        lines = file.readlines()
    for line in reversed(lines):
        print(line.strip())
```

### 8. Counting Lines, Words, and Characters
Returns the number of lines, words, and characters in a file.
```python
def count_lwc(filename):
    with open(filename, 'r') as file:
        lines = file.readlines()
        words = sum(len(line.split()) for line in lines)
        characters = sum(len(line) for line in lines)
    return len(lines), words, characters
```

### 9. Merging Multiple Files
Merges the contents of several files into one.
```python
def merge_files(file_list, output_file):
    with open(output_file, 'w') as outfile:
        for fname in file_list:
            with open(fname, 'r') as infile:
                outfile.write(infile.read() + '\n')
```

### 10. Splitting a Large File
Splits a large file into smaller files of a fixed number of lines each.
```python
def split_file(filename, lines_per_file):
    with open(filename, 'r') as file:
        lines = file.readlines()
    for i in range(0, len(lines), lines_per_file):
        with open(f'{filename}_part{i//lines_per_file + 1}.txt', 'w') as part_file:
            part_file.writelines(lines[i:i + lines_per_file])
```

### 11. Creating a Log File
Appends timestamped log messages to a log file.
```python
import datetime

def log_message(message, filename='activity.log'):
    timestamp = datetime.datetime.now().isoformat()
    with open(filename, 'a') as file:
        file.write(f'[{timestamp}] {message}\n')
```

### 12. Binary File Operations
Copies a binary file to another binary file.
```python
def copy_binary_file(source, destination):
    with open(source, 'rb') as src:
        with open(destination, 'wb') as dest:
            dest.write(src.read())
```

### 13. CSV File Operations
Reads a CSV file and returns its rows as a list of dictionaries.
```python
import csv

def read_csv_as_dicts(filename):
    with open(filename, 'r') as file:
        reader = csv.DictReader(file)
        return list(reader)
```

### 14. JSON File Operations
Reads a JSON file and returns its contents as a Python dictionary.
```python
import json

def read_json(filename):
    with open(filename, 'r') as file:
        return json.load(file)
```

### 15. File Permission Handling
Attempts to read a file and gracefully handles permission errors.
```python
def read_protected_file(filename):
    try:
        with open(filename, 'r') as file:
            print(file.read())
    except PermissionError as e:
        print(f"Permission error: {e}")
```

## 🛠️ Concepts Covered
- Reading, writing, and appending text files
- Context managers (`with` statement)
- Binary file I/O
- CSV and JSON parsing
- File splitting and merging
- Logging with timestamps
- Exception handling (`PermissionError`)

## 📄 License
This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing
Contributions, issues, and feature requests are welcome. Feel free to open a pull request.
