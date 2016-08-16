#DECIDING OUR STACK

Here we will explain the reason for which we chose some technologies and not others. 

##Why we didn't use ANTLR (or similar) 

While studying how to write a parser we came across a series of tools that could help us achieving our goal, one of this is ANTLR(ANother Tool for Language Recognition). ANTLR is a tool that, given a certain grammar, generates a lexer and a parser ready to use. 
We decided not to use this tool because of the requirements we wanted to achieve. One of our biggest goals is giving the user some meaningful error messages and this wouldn't have been possible using some automatically generated lexer, because of the nature of the language and the approach we took at parsing the whole program.

Also one of the aspects that fascinate us the most of this project is understanding deeply how a parser works and we felt that using this kind of tools would have take away some of the knowledge we would gain from doing it ourselves.

