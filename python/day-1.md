**compiler:** Compiler is like a translation tool that converts the human-readable code into machine-code that is it indirectly helps the running process 
That is compiler's final output is executable code (.exe) which is given to the execution 
- Compiler is a software (that is a program)
- For example:
   - C/C++: GCC (GNU Compiler Collection), Clang, MSVC
   - Java: javac compiler (produces bytecode for JVM)
   - Go: Go compiler
**General Compilation Steps**
1. Lexical Analysis (Tokenization)
   - Breaks the code into tokens (small pieces like keywords, numbers, symbols).
     Example: int x = 5; → int | x | = | 5 | ;
2. Syntax Analysis (Parsing)
   - Checks if the sequence of tokens follows the language rules (grammar).
   - If not, it throws a syntax error.
3. Semantic Analysis
   - Checks meaning of the code.
   - Example: Are you trying to assign a string to an integer variable?
4. Optimization (Optional)
   - Improves code for speed or memory without changing what it does.
5. Code Generation
   - Converts high-level code into machine code (or sometimes intermediate code like bytecode).
6. Output / Linking
   - Combines different modules/libraries and produces a final executable.
