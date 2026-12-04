# Lab 6 Control Flow
Name: Mongo
File extension: .mng
Written in Python

## Grammar

program --- declaration* EOF ;
declaration --- varDecl | statement ;
varDecl --- "var" IDENTIFIER ( "=" expression )? ";" ;
statement --- exprStmt | forStmt | ifStmt | printStmt | whileStmt | block ;
exprStmt --- expression ";" ;
forStmt --- "for" "(" ( varDecl | exprStmt | ";" ) expression? ";" expression? ")" statement ;
ifStmt --- "if" "(" expression ")" statement ( "else" statement )? ;
printStmt --- "print" expression ";" ;
whileStmt --- "while" "(" expression ")" statement ;
block --- "{" declaration* "}" ;

expression --- assignment ;
assignment --- IDENTIFIER "=" assignment | logic_or ;
logic_or --- logic_and ( "or" logic_and )* ;
logic_and --- equality ( "and" equality )* ;
equality --- comparison ( ( "!=" | "==" ) comparison )* ;
comparison --- term ( ( ">" | ">=" | "<" | "<=" ) term )* ;
term --- factor ( ( "-" | "+" ) factor )* ;
factor --- unary ( ( "/" | "*" ) unary )* ;
unary --- ( "!" | "-" ) unary | primary ;
primary --- NUMBER | STRING | "true" | "false" | "nil" | "(" expression ")" | IDENTIFIER ;

## Design Choices

Same as chapter 9 in the book but in Python.

python cant have methods named or and and so they are logic_or and logic_and in
src/parser.py like the grammar.

## Files

src/expr.py           added Logical
src/stmt.py           added If and While
src/parser.py         parses if, while, for, and, or
src/interpreter.py    runs if, while and the logical operators
src/ast_printer.py    added logical so it still works
src/environment.py, src/scanner.py, src/token.py, src/token_type.py, src/error_handler.py, src/runtime_error.py, src/mongo.py  from labs 1 to 5
test/lab6/            the tests

## Setup

Nothing to install. Just Python.

## Running

ran it from my root folder.

Interactive mode
python src\mongo.py

Source file mode
python src\mongo.py test\lab6\if.mng

tests
python src\mongo.py test\lab6\if.mng
python src\mongo.py test\lab6\while.mng
python src\mongo.py test\lab6\var_in_if.mng
python src\mongo.py test\lab6\dangling_else.mng
python src\mongo.py test\lab6\paren_errors.mng
python src\mongo.py test\lab6\for.mng
python src\mongo.py test\lab6\for_paren_errors.mng
python src\mongo.py test\lab6\logical.mng

## If and While

### Test 1 if.mng

var a = 1;
if (a == 1) print "a is one";
if (a == 2) print "a is two"; else print "a is not two";
if (a) {
  print "block then";
} else {
  print "block else";
}
if (nil) print "nil is true"; else print "nil is false";

Expected
a is one
a is not two
block then
nil is false

Actual
a is one
a is not two
block then
nil is false

matches

### Test 2 while.mng

var i = 0;
while (i < 3) {
  print i;
  i = i + 1;
}
while (false) print "never";

Expected
0
1
2

Actual
0
1
2

matches

### Test 3 var_in_if.mng

variable declaration as the body of an if without braces

if (true) var a = "declared";
print a;

Expected: [line 1] Error at 'var': Expect expression.
Actual: [line 1] Error at 'var': Expect expression.
matches

the body of an if is a statement not a declaration so a var cant go there. it isnt
any statement so it falls to an expression statement and var isnt an expression so
its a syntax error. to declare a variable in an if you have to put it in a block like
if (true) { var a = "declared"; } and then the variable only lives in that block.

### Test 4 dangling_else.mng

if (true) if (false) print "inner then"; else print "inner else";
if (false) if (true) print "inner then"; else print "inner else";
print "done";

Expected
inner else
done

Actual
inner else
done

matches

the else goes with the closest if. after the inner if parses its then branch it
checks for an else right away so it takes it before the outer if can. on line 1 the
outer if is true so it runs the inner if, which is false, so it prints inner else. on
line 2 the outer if is false and has no else so nothing prints.

### Test 5 paren_errors.mng

if true) print 1;
if (true print 2;
while false) print 3;
while (false print 4;

Expected
[line 1] Error at 'true': Expect '(' after 'if'.
[line 2] Error at 'print': Expect ')' after if condition.
[line 3] Error at 'false': Expect '(' after 'while'.
[line 4] Error at 'print': Expect ')' after condition.

Actual
[line 1] Error at 'true': Expect '(' after 'if'.
[line 2] Error at 'print': Expect ')' after if condition.
[line 3] Error at 'false': Expect '(' after 'while'.
[line 4] Error at 'print': Expect ')' after condition.

matches

## For

### Test 6 for.mng

second loop is the fibonacci example from the book

for (var i = 0; i < 3; i = i + 1) print i;
var a = 0;
var temp;
for (var b = 1; a < 10000; b = temp + b) {
  print a;
  temp = a;
  a = b;
}

Expected
0
1
2
0
1
1
2
3
5
8
13
21
34
55
89
144
233
377
610
987
1597
2584
4181
6765

Actual
0
1
2
0
1
1
2
3
5
8
13
21
34
55
89
144
233
377
610
987
1597
2584
4181
6765

matches

### Parsing code

```python
def for_statement(self):
    self.consume(TokenType.LEFT_PAREN, "Expect '(' after 'for'.")

    if self.match(TokenType.SEMICOLON):
        initializer = None
    elif self.match(TokenType.VAR):
        initializer = self.var_declaration()
    else:
        initializer = self.expression_statement()

    condition = None
    if not self.check(TokenType.SEMICOLON):
        condition = self.expression()
    self.consume(TokenType.SEMICOLON, "Expect ';' after loop condition.")

    increment = None
    if not self.check(TokenType.RIGHT_PAREN):
        increment = self.expression()
    self.consume(TokenType.RIGHT_PAREN, "Expect ')' after for clauses.")

    body = self.statement()

    if increment is not None:
        body = Block([body, Expression(increment)])

    if condition is None:
        condition = Literal(True)
    body = While(condition, body)

    if initializer is not None:
        body = Block([initializer, body])

    return body
```

desugaring is when the parser turns syntax sugar into something the interpreter
already knows how to run. a for loop doesnt do anything a while loop cant, it just
makes it easier to write, so there is no for node.

the parser reads the initializer, condition, increment and body. if there is an
increment it puts the body and the increment in a block. if there is no condition it
uses true. then it makes a While with the condition and that body. if there is an
initializer it puts the initializer and the While in another block so the variable
only lives in the loop. the interpreter just runs the Block and While like normal.

for (var i = 0; i < 3; i = i + 1) print i;
turns into
{
  var i = 0;
  while (i < 3) {
    print i;
    i = i + 1;
  }
}

### Test 7 for_paren_errors.mng

for var i = 0; i < 3; i = i + 1) print i;
for (var i = 0; i < 3; i = i + 1 print i;

Expected
[line 1] Error at 'var': Expect '(' after 'for'.
[line 1] Error at ')': Expect ';' after expression.
[line 2] Error at 'print': Expect ')' after for clauses.

Actual
[line 1] Error at 'var': Expect '(' after 'for'.
[line 1] Error at ')': Expect ';' after expression.
[line 2] Error at 'print': Expect ')' after for clauses.

matches

the second error on line 1 is from panic mode. after the first error it skips to the
; after 0 and starts again at i < 3; which parses fine. then i = i + 1) print i; is
parsed as an expression statement and the ) is where the ; should be.

## Logical Operators

### Test 8 logical.mng

print "hi" or 2;
print nil or "yes";
print true and false or "both";
print false or true and nil;

Expected
hi
yes
both
nil

Actual
hi
yes
both
nil

matches

and is higher than or. true and false or "both" is (true and false) or "both". the and
gives false so the or returns "both". false or true and nil is false or (true and nil).
the and gives nil so the or returns nil. they return the operand that decided it, not
true or false, and the right side only runs if the left side doesnt decide it.
