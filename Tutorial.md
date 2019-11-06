# Contents

1. Basic usage
2. Compilable symbols
3. Types
4. Scoping
5. Functions

# Basic usage

A *Wolfram Language* function that can be compiled should be a function with zero or more formal parameters:
```
Function[{<arg1>, <arg2>, ...}, <body>]
```
Each argument of the function should have its type specified by `Typed[<name>, <type>]`. The body of the function is an expression consist of
- [compilable constants or functions](https://github.com/njpipeorgan/MathCompile/wiki/Compilable-Constants-and-Functions)
- function arguments and local variables
- integral or floating-point literals, such as `2` or `-3.1`. 

For example, 
```
Function[{Typed[x, Integer], Typed[y, Integer]}, x + y]
```
is effectively the native `Plus` function for two integers. Note that when the function is called in its uncompiled form, *Mathematica* will ignore type specifications. 

The function `CompileToCode` compiles a *Wolfram Language* function to a string of C++ code, e.g.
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

The following table shows the types supported by MathCompile, and how the types are represented:

| Type     | Width | Type specifier |
|----------|-------|----------------|
| Integer  | 8-bit<br>16-bit<br>32-bit<br>64-bit | `"Integer8"`, `"UnsignedInteger8"`<br>`"Integer16"`, `"UnsignedInteger16"`<br>`"Integer32"`, `"UnsignedInteger32"`<br>`"Integer64"`, `"UnsignedInteger64"` |
| Real     | single precision<br>double precision | `"Real32"`<br>`"Real64"` |
| Complex  | single precision<br>double precision | `"ComplexReal32"`<br>`"ComplexReal64"` |
| Array    | | `{<type>,<rank>}` |

Three commonly used types &mdash; `Integer`, `Real` and `Complex` &mdash; are aliases of `"Integer64"`, `"Real64"` and `"ComplexReal64"`.

The function `Typed` is used to specify the type of function arguments. For example, 
```
Function[{Typed[x, "UnsignedInteger32"]}, ...]
```
denotes a function taking a 32-bit unsigned integer named `x` as its argument.

`Typed` is also used to initialize local variables. For example, 
```
Module[{z = Typed[{Real, 2}]}, ...]
```
initialize a local variable named `z` with an empty matrix of real numbers. 

# Scoping

*Wolfram Language* has two scoping mechanisms: lexical and dynamic scoping, of which MathCompile only support lexical scoping using `Module`.

