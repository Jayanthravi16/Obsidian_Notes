
**Scanner** - It gnerated lexical analyser from input that consist of regualr experession description based on token of language.
It generate finite automata to recognize the regular expression.

**Parser Generator** - It produce syntax analyser(parser) from the input that is based on description of programming language. 

**Syntax Directed Translation Engine** - It generates intermediate code with 3 address code (TAC) from the input that consist of parsed tree.  They traverse the parsed tree. Each node of the parse tree is associated with one or more translation rules. These rules are used to produce the intermediate code.
Output : Three Address Code.

**Data Flow Analyzer** - It is used in code optimization. Is a key part of code optimization that gather the information, that is the values that flow from one part of program to another. 

**Automatic Code Generator** - It generate the machine language for a target machine. Each operation of the intermediate language is translated using a collection of rules and then is takesn as input by the code generator. 
A template matching process is used. It used template matching to find the appropriate machine instruction. The intermediate statement is replaced by its equivalent machine language statement.
Input: Intermediate Code
Output Machine Code 

### Multi-Pass  Compiler

- Lexical Analysis
- Syntax Analysis 
- Semantic Analysis
- Intermediate Code Generation
- Code Optimization
- Code Generation

**Compiler Construction Toolkits**
Compiler construction toolkits provide an integrated set of routines and tools for building different components of a compiler. Help in developing individual compiler phases. Provide reusable routines for compiler construction. Make compiler development easier and faster. 

**LEX and REX** 




T -> T + T + / T*T/id 
input = id * id + id 
