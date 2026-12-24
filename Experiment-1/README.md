# Ex-1: Lexical Analyzer Program

## Aim
To write a C program to implement a lexical analyzer that reads a C statement and identifies keywords, identifiers, constants, operators, and special symbols.

## Pseudocode
```text
START
  READ C statement
  WHILE input is not finished
    IF character is whitespace
      SKIP character
    ELSE IF character is a letter or '_'
      READ complete word
      IF word is a keyword
        PRINT "Keyword"
      ELSE
        PRINT "Identifier"
      END IF
    ELSE IF character is a digit
      READ numeric constant
      PRINT "Constant"
    ELSE IF character begins a string or character literal
      READ complete literal
      PRINT "String Literal" or "Character Constant"
    ELSE IF character is an operator
      IDENTIFY longest matching operator
      PRINT "Operator"
    ELSE IF character is a special symbol
      PRINT "Special Symbol"
    ELSE
      PRINT "Unknown Symbol"
    END IF
  END WHILE
STOP
```

## Code
[lexical_analyzer.c](lexical_analyzer.c)

## Run
```bash
gcc lexical_analyzer.c -o lexical_analyzer
./lexical_analyzer
```

## Sample Input
```c
if (marks >= 50 && grade != 'F') total += marks * 2.5; // pass
```

## Output
See the output screenshot in the lab-record PDF.

## Result
Thus, the C program to implement a lexical analyzer was successfully executed. It reads a C statement and identifies and classifies the tokens into keywords, identifiers, constants, operators, and special symbols.
