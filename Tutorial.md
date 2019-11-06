# Contents

1. Basic usage
2. Types
3. Scoping
4. Functions

# Basic usage

A *Wolfram Language* function that can be compiled should have the types of its arguments specified, and is in the form of 
```
Function[{Typed[<arg1>, <type1>], Typed[<arg2>, <type2>], ...}, <expression>]
```
For example, 
```
Function[{Typed[x, Integer], Typed[y, Integer]}, x + y]
```
is effectively the native `Plus` function for two integers. Note that when the function is called in its uncompiled form, *Mathematica* will ignore type specifications. 

The function `CompileToCode` compiles a function to a string of C++ code, e.g.
```
CompileToCode[Function[{Typed[x, Integer]}, x + 1]]
```
evaluates to
```c++
auto main_function(const int64_t& v11) {
    return wl::val(wl::plus(WL_PASS(v11), int64_t(1)));
}
```
The function `CompileToBinary`, [requiring a C++ compiler](https://github.com/njpipeorgan/MathCompile/wiki/Prerequisites-for-C-Compiler), compiles a function to binary and load it into the current session as a library function, e.g.
```
CompileToCode[Function[{Typed[x, Integer]}, x + 1]]
```
It can be called like normal functions when arguments of correct types are supplied, e.g.
```
%[5]  (* gives 6 *)
```

# Types






 