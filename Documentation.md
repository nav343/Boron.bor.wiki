# **📃 Docs**
A step-by-step guide to mastering Boron programming language. We will look at all (literally) the features, functions and properties of Boron Programming language.


## Index
[Basics & Installation](#basics) - Installing the Boron programming language.

[Types](#types) - Basic built in types.

[Variables](#variables) - Variable declaration.

[Functions](#functions) - Functions (declaration, usage and built-ins)

***
# Basic
Boron is cross-platform, which means that you can use it on any system you want (Windows, Linux or Mac). The language is dynamically typed programming language and assigns the variable type on runtime depending on the value.

* ### Installation
- ### **Windows**
- #### Prerequisites
Requires NodeJS, pkg, yarn, typescript compiler (tsc) for building.
```sh
# [filename] -> replace a .bor file (use ./test/main.bor for testing) or leave it empty for entering repl more
git clone https://github.com/nav343/Boron.bor.git
cd ./Boron.bor
yarn        # to install all the packages to ./node_modules
yarn build

# This will create a dist/build folder.
./dist/build/boron-win.exe [filename or '']
```
_If you encounter a folder not file, run `tsc` first and then compiling again._