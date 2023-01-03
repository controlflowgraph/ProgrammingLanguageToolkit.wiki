The Programming Language Toolkit contains an example implementation of a simple procedural language. This implementation uses a lexer, parser and the virtual machine.
## Sample Language
```
git clone https://github.com/controlflowgraph/ProgrammingLanguageToolkit
cd ProgrammingLanguageToolkit
mkdir out
javac -d out -cp ./src ./src/SimpleExample.java
java -cp out SimpleExample ./examples/test.s
```