# Parser – CS50 AI

This project implements a **natural language parser** using Context-Free Grammar (CFG) and the NLTK library.

The program analyzes English sentences, builds syntax trees, and identifies noun phrase chunks (NP chunks).

## Features

- **Text Preprocessing:** Converts sentences to lowercase, tokenizes words, and removes tokens without alphabetic characters.
- **Context-Free Grammar:** Defines grammatical rules for sentence structures, including noun phrases, verb phrases, adjective phrases, and prepositional phrases.
- **Syntax Parsing:** Uses NLTK's ChartParser to generate possible syntax trees.
- **Noun Phrase Chunks:** Identifies noun phrase subtrees that do not contain other noun phrases.

## Technologies

- Python
- NLTK (Natural Language Toolkit)
- Context-Free Grammar (CFG)

## Project Structure

```text
parser/
├── parser.py
├── sentences/
│   ├── 1.txt
│   ├── 2.txt
│   └── ...
└── requirements.txt
```

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Run the program with a sentence as input:

```bash
python parser.py
```

You can also provide a text file containing a sentence:

```bash
python parser.py sentences/1.txt
```

## Example

Input:

```text
Holmes sat in the armchair.
```

The program generates a syntax tree representing the grammatical structure of the sentence and prints the identified noun phrase chunks.

Example output:

```text
Noun Phrase Chunks
Holmes
the armchair
```

## Implementation

The project consists of three main components:

- `preprocess(sentence)` – prepares the input sentence for parsing.
- `NONTERMINALS` – defines the grammatical rules used to construct syntax trees.
- `np_chunk(tree)` – extracts noun phrase chunks from a parsed sentence.

---

**Course:** CS50's Introduction to Artificial Intelligence with Python

**Project:** 6 – Parser

**Institution:** Harvard University
