HERMIT has state. Here is a break down of what we have.

AST / ModGuts
=============

We have a map of ModGuts AST's.

    ASTs : AST -> ModGuts

were AST is an Int label.

Properties

 * An AST's id number is always higher that its parent

Scoped AST 
==========

    ScopedASTs : ScopedAST -> ModGuts x Path x [Path]

Commands
========

There are four types of commands: 

Commands changes things. We record this using a list.

   Commands : [ ScopedASTs x Command x ScopedASTs ]
   Queries : [ ScopedAST x Query ]

To Consider
===========

???