#Roku Linter Wiki

##How is a programming language composed? 
A Programming language is made up **Static Aspects** and **Dynamic Aspects**, in the scope of this project we will take care only of Static Aspects.

Static aspects basically are: 
* **Syntax**
* **Scope**
* **Type Checking**

A Language is made of 
* **terminal symbols**: elementary symbols of the language
* **non-terminal symbols**: that can be replaced (such as variables)
* **production rules**: the rules that define the language grammar

##What will we build
We will start building a parser that will enables us to check that a code is syntactically correct matching a given program against a set of grammar rules. 

##Parsing techniques taken into consideration

##Code errors management

A program can have various kinds of errors at various stages:

* **Lexical** : name of some identifier typed incorrectly
* **Syntactical** : missing semicolon or unbalanced parenthesis
* **Semantical** : incompatible value assignment
* **Logical** : code not reachable, infinite loop

We'll have to be able to recover from this sort of errors and continue with parsing the code. 
The main error-recovery strategies we've taken into considerations are


| Techniques    | Description     | Advantages           | Disadvantages  |
| ------------- | --------------- | -------------------- | -------------- |
| Panic Mode| If we encounter a statement with an error, we skip the statement| Cool Name, easier to implement| |
| Statement Mode| If we encounter a statement with an error we try to guess an appropriate correction| We mustn't skip any statements and all the code gets checked every time|If we guess the wrong think we can generate infinite loops|