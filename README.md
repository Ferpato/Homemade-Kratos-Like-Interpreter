# Kratos-Like Language Compiler & Interpreter

A custom compiler and interpreter for a Kratos-inspired programming language, developed in C++ between January and December 2024 as an academic computer science project at Instituto Tecnológico de Durango (ITD).

## Features
- Lexical and syntactic analysis (tokenization and AST parsing)
- Semantic validation and symbol table management
- Custom runtime execution / interpretation of language constructs

## Tech Stack
- **Language:** C++
- **Build System & IDE:** CMake, Qt Creator

## How to Build & Run
1. Open `CMakeLists.txt` in **Qt Creator** (or configure via CMake in terminal: `mkdir build && cd build && cmake .. && make`).
2. Compile the project using a C++17 (or newer) compatible compiler.
3. Run the generated executable and load a source code file written in the custom language syntax.
