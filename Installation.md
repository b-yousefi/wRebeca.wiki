wRebeca is written in java and needs the following libraries to work, which are maintained in **lib** folder:
* antlr-3.5.2-complete: [ANTLR](http://www.antlr.org/), ANother Tool for Language Recognition, is a parser generator which generates a lexer and parser based on your given grammar. 
* translator: this library provides a translator which use ANTLR to translate a given wRebeca model to its corresponding **java** classes.
* editor: [RSyntaxTextArea ](https://github.com/bobbylight/RSyntaxTextArea)is a customizable, syntax highlighting text component for Java Swing applications.

You need to download these libraries and add references to them in your class path so program would be able to use them. This is also necessary to have JDK 8 or later version installed on your computer since wRebeca use some features which are not supported by JDK 7 or earlier.  