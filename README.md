# Go Reloaded

A command-line text-processing utility written in **Go**. It reads text from an input file, applies a set of transformations, and writes the processed result to an output file.

The project focuses on string manipulation, file handling, modular functions, and text formatting.

## Features

### 1. Number Conversion

- Convert hexadecimal values marked with `(hex)` into decimal numbers.
- Convert binary values marked with `(bin)` into decimal numbers.

Example:

```text
Input:  1E (hex) files were added
Output: 30 files were added
```

```text
Input:  It has been 10 (bin) years
Output: It has been 2 years
```

### 2. Case Transformations

Apply case transformations using markers in the input text:

| Marker | Behaviour |
|---|---|
| `(up)` | Converts the preceding word to uppercase |
| `(low)` | Converts the preceding word to lowercase |
| `(cap)` | Capitalizes the preceding word |
| `(up, n)` | Converts the preceding n words to uppercase |
| `(low, n)` | Converts the preceding n words to lowercase |
| `(cap, n)` | Capitalizes the preceding n words |

Example:

```text
Input:  This is so exciting (up, 2)
Output: This is SO EXCITING
```

### 3. Punctuation Formatting

The processor formats punctuation by removing unnecessary spaces before punctuation marks and ensuring appropriate spacing after them.

It also handles groups of punctuation marks, such as `...` and `!?`.

### 4. Quote Formatting

The processor adjusts paired single quotation marks so that quoted text is formatted without unnecessary spaces immediately inside the quotation marks.

### 5. Article Correction

Corrects the article `a` to `an` when the following word begins with a vowel or `h`, according to the project specification.

Example:

```text
Input:  A amazing rock
Output: An amazing rock
```

## Built With

- **Go**
- Go standard library
- File input and output
- String processing
- Regular expressions

## Getting Started

### Prerequisites

- Go installed on your machine

Check your installation:

```bash
go version
```

### Installation

Clone the repository:

```bash
git clone https://github.com/KvngRagnar/go-reloaded.git
```

Move into the project directory:

```bash
cd go-reloaded
```

## Usage

The application expects an input file and an output file.

Run:

```bash
go run . input.txt output.txt
```

Where:

- `input.txt` is the file containing the original text.
- `output.txt` is the destination for the processed text.

The program reads the input file, applies the transformations, and writes the result to the output file.

## How It Works

The main processing flow applies three stages:

1. Case and number transformations.
2. Punctuation and quotation formatting.
3. Article correction.

The processed text is then written to the specified output file.

## What This Project Demonstrates

- Reading and writing files in Go.
- Working with strings and text transformations.
- Breaking application logic into functions.
- Handling command-line arguments.
- Applying regular expressions to text-processing problems.
- Implementing a multi-stage processing workflow.

## Future Improvements

- Add automated tests for individual transformation rules.
- Improve error handling for invalid input and file operations.
- Expand edge-case coverage for punctuation and quotation formatting.
- Add clearer command-line error messages and usage documentation.

## Author

**Godwin Emaikwu**

- GitHub: [@KvngRagnar](https://github.com/KvngRagnar)
- LinkedIn: [Godwin Emaikwu](https://linkedin.com/in/godwin-emaikwu-61a58a245)

---

Built as a practical exercise in Go programming and text processing.
