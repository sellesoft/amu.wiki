What follows is a summary of amu, including some history and features.

This article is written in first person by sushi, but should probably be changed to third person eventually.

## History
Originally amu was called su, and was a project for me to learn how compilers worked. It was started in May of 2021 using Nora Sandler's [Writing a C Compiler](https://norasandler.com/2017/11/29/Write-a-Compiler.html) tutorial. Then the project was put on hold for awhile until January of 2022 when delle and I began working on it a lot more. The tutorial was still followed, but ended abruptly at the time (since Nora was making the tutorial into a book), so we started to work on our own. Then it was put on hold again until the summer of 2022 when it's syntax was largely changed and it was renamed to amu.

## Name
あむ (kanji: 編む, romanji: amu) literally means "to compile," or "to edit." It also means to knit, to plait, and to braid (source is Jisho). The name was chosen as an alternative to our original name, su. su didn't work because it conflicted with the built in Linux command su, and I personally didn't like it because it was originally chosen when I first started working on su and couldn't think of anything else and it felt narcissistic to partially name it after myself. I like this name for the compiler because of its meaning, but would like to look into other names for the language itself. 

## Standard
Currently the source code of the compiler, the various notes within, and messages in our discord server serve as the standard specification for amu. A formal standards document may never be typed up, but it certainly shouldn't be until the compiler and language have stabilized.

## Motivation
amu is motivated by a dislike for C++. C++ has a lot of good ideas, but we feel that it has implemented them poorly. Our goal is to extend the concepts of C in the same way C++ does, but without a lot of the bloat, implicitness, and complex rules that it has.

## Features
NOTE(sushi) this is a list of features amu has planned and does NOT represent everything that is currently implemented and is subject to change. 
* Strong typing
* Operator overloading
* Function overloading
* Multiple return values
* Functions can be declared anywhere
* Compile time execution of any code
* Direct access to compiler through an interface
* Generics
* Pointers



