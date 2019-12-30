# Contents

1. [Installation](https://github.com/njpipeorgan/MathCompile/wiki/Guide#installation)
1. [Basic usage](https://github.com/njpipeorgan/MathCompile/wiki/Guide#basic-usage)
2. [Types](https://github.com/njpipeorgan/MathCompile/wiki/Guide#types)
3. [Scoping](https://github.com/njpipeorgan/MathCompile/wiki/Guide#scoping)
4. [Functions](https://github.com/njpipeorgan/MathCompile/wiki/Guide#functions)
5. [Compilation Errors](https://github.com/njpipeorgan/MathCompile/wiki/Guide#compilation-errors)
6. [Caveats](https://github.com/njpipeorgan/MathCompile/wiki/Guide#caveats)

# Installation

1. Download the package from the [latest release](https://github.com/njpipeorgan/MathCompile/releases) and uncompress the archive. 

2. Start *Mathematica*, and choose **File | Install...** to open the **Install Wolfram System Item** panel. 

3. Select **Application** for the type of item to install, and select **From Directory...** for the source. Open the MathCompile directory. 

To load and test the package, execute
```
<<MathCompile`
CompileToCode[Function[{Typed[x, Integer]}, x + 2]]
```
It should output a C++ function as a string. 

4. Setup a C++ compiler (see [Prerequisites for C++ Compiler](https://github.com/njpipeorgan/MathCompile/wiki/Prerequisites-for-C-Compiler)).

# Basic usage

## Writing a function

A *Wolfram Language* function that can be compiled should be a function with zero or more formal parameters:
```
Function[{<arg1>, <arg2>, ...}, <body>]
```
Each argument of the function should have its type specified by `Typed[<name>, <type>]`. The body of the function is an expression consist of: 
- constants or [compilable functions](https://github.com/njpipeorgan/MathCompile/wiki/Compilable-Functions), 
- function arguments or local variables, and
- integral or floating-point literals, such as `2` or `-3.1`. 

For example, the following function is effectively the native `Plus` function for two integers: 
```
Function[{Typed[x, Integer], Typed[y, Integer]}, x + y]
```

## Use compilation

The function `CompileToCode` compiles a *Wolfram Language* function to C++ code, e.g.
```
CompileToCode[Function[{Typed[x, Integer]}, x + 1]]
```
evaluates to a string: 
```c++
auto main_function(const int64_t& v11) {
    return wl::val(wl::plus(WL_PASS(v11), int64_t(1)));
}
```
The function `CompileToBinary` compiles a function to binary and load it into the current session as a library function (it [requires a C++ compiler](https://github.com/njpipeorgan/MathCompile/wiki/Prerequisites-for-C-Compiler)), e.g.
```
CompileToCode[Function[{Typed[x, Integer]}, x + 1]]
```
The compiled functions can be called just like normal functions when arguments of correct types are supplied, e.g.
```
%[5]  (* gives 6 *)
```

# Types

The following table shows the types supported by MathCompile, and how the types are represented:

| Type     | Width | Type specifier |
|----------|-------|----------------|
| Boolean  |       | `"Boolean"`    |
| Integer  | 8-bit<br>16-bit<br>32-bit<br>64-bit | `"Integer8"`, `"UnsignedInteger8"`<br>`"Integer16"`, `"UnsignedInteger16"`<br>`"Integer32"`, `"UnsignedInteger32"`<br>`"Integer64"`, `"UnsignedInteger64"` |
| Real     | single precision<br>double precision | `"Real32"`<br>`"Real64"` |
| Complex  | single precision<br>double precision | `"ComplexReal32"`<br>`"ComplexReal64"` |
| Array    |       | `{<type>,<rank>}` |

Three commonly used types &mdash; `Integer`, `Real` and `Complex` &mdash; are aliases of `"Integer64"`, `"Real64"` and `"ComplexReal64"`.

The function `Typed` is used to specify the type of function arguments. For example, 
```
Function[{Typed[x, {Integer, 2}]}, ...]
```
denotes a function taking a matrix (rank-2 array) of integers named `x` as its argument.

# Scoping

*Wolfram Language* has two scoping mechanisms: lexical and dynamic scoping, of which MathCompile only support lexical scoping using `Module`. A module creates a scope; local variables can be introduced within the scope, then they are invalidated at the end of the scope.

Note that a local variable must be initialized before use. It is recommended that local variables are initialized at the beginning of a module, either by value or using `Typed` with a type specifier: 
```
Module[{x = 2}, ...]                (* OK, x is integer 2 *)
Module[{y = Typed[{Real, 1}]}, ...] (* OK, y is an empty list of reals *)
Module[{z}, Sin[z]]                 (* error, z is used before initialization *)
```

The initialization of local variables can be delayed, but it must be one of the compound expressions in the module. A common cause of the delay is that the initialization of one variable depends on another. For example, 
```
Module[{x = 3, y}, y = x^2; ...]      (* OK, y is initialized *)
Module[{x = 3, y}, Sin[y = x^2]; ...] (* error, not a proper initialization *)
```

# Functions

The functions nested in the body of the compiled function do not need to have the types of their arguments specified. For example, the two snippets below are equivalent: 
```
Module[{f = Function[{Typed[x, Real]}, x^2]}, f[5.5]]  (* OK *)
Module[{f = #^2 &}, f[5.5]]                            (* OK *)
```

## Functions as values

When compiled, the functions can be used as values in most cases: 
```
Module[{f, g}, f = #^2 &; g = f; ...]  (* OK *)
```
They can also be returned by divergent code paths, the code compiles when the types from both paths is consistent: 
```
Module[{f = If[Pi > 3, # + 1 &, Sin[#] &]}, f[1.6]]  (* OK *)
Module[{f = If[Pi > 3, # + 1 &, Sin[#] &]}, f[1]]    (* error *)
```

## Slot and SlotSequence

`Slot` can be compiled except for `#0`
```
(#1 + #2 &)[3, 4, 5]      (* OK; 5 is ignored *)
(#1 + #2 &) @@ Range[5]   (* OK; 3, 4, 5 are ignored *)
```
`SlotSequence` are designed to be used as the argument of variadic functions, such as `List`, `Plus`, and `BitXor`. Some of the native functions may take different number of arguments, such as `Range` and `ArcTan`, but `SlotSequence` cannot be used with them. For example, 
```
ArcTan[##1] &     (* error *)
ArcTan[#1] &      (* OK *)
ArcTan[#1, #2] &  (* OK *)
```

## Recursive functions

Recursive functions can be defined in two steps:
 1. declare the type of the function in the form of `{<argument types>} → <return type>`; 
 2. set the definition of the function. 

For example, factorial takes an integer and returns an integer, so it can be defined as
```
Module[{f = Typed[{Integer} → Integer]}
  f = If[# == 1, 1, # f[# - 1]] &;
  f[10]    (* gives 3628800 *)
]
```

As a guideline, a recursive function is favored in these conditions: 
 1. the algorithm is naturally recursive and a recursive definition greatly reduces complexity;
 2. the depth of recursion is relatively small especially arrays are defined inside the function so that [stack overflow](https://en.wikipedia.org/wiki/Stack_overflow) is unlikely to occur.

Otherwise, employ a iterative definition of the function instead.

# Compilation Errors

The compilation errors are divided into two categories:

- syntactic and semantic errors, issued in *Wolfram Language* &rarr; C++ stage; 
- overload resolution and type errors, issued in C++ &rarr; binary stage. 

## Syntax and semantics

```
CompileToCode[Function[{}, Table[i + j]]];
  syntax::bad: Table[Plus[i,j]] does not have a correct syntax for Table.
```
**Explanation:** Functions with iterators such as Table and Sum require a certain syntax, including how to specify the iterators.

```
CompileToCode[Function[{}, Range[5] += 1]];
  syntax::bad: AddTo[Range[5],1] does not have a correct syntax for AddTo.
```
**Explanation:** A function that changes any of its argument requires that argument to be modifiable, but `Range[5]` is not. 

```
CompileToCode[Function[{}, Module[{x}, x + 1]]];
  semantics::noinit: Variable x is declared but not initialized.
  semantics::badref: Variable x is referenced before initialization.
```
**Explanation:** A variable must be initialized in order to be used. In this case, an initialization `x = 0` will fix the issue. 

```
CompileToCode[Function[{x}, Dot[x, x]]];
  codegen::notype: One or more arguments of the main function is declared without types.
```
**Explanation:** The argument types of the main function must be specified. In this case, if the input to this function is a list of real numbers, declare `{Typed[x, {Real, 1}]}` instead of `{x}`.

## Overload resolution and type errors

These errors are given by the C++ compiler, and they are formatted and forwarded by MathCompile. Be aware that the error message is always accurate but the location of the error is estimated and can be inaccurate.

```
CompileToBinary[Function[{}, Module[{x = 5}, x = Sin[x]]]];
  cxx::error:
    ...[List[],Module[List[Set[x,5]],Set[x,Sin[x]]]]...
                                     ∧
    The type of the source cannot be converted to that of the target.
```
**Explanation:** Each variable can only have one type. `Sin[x]` gives a real number and it cannot be assigned back to `x`.

```
CompileToBinary[Function[{}, Range[10][[;; 2.5]]]];
  cxx::error:
    ..unction[List[],Part[Range[10],Span[1,2.5]]]...
                                    ∧
            The arguments should be integers.
```
**Explanation:** `Span` specifications can only be integers.

```
CompileToBinary[Function[{}, Sin[1, 2, 3]]];
  cxx::error:
    ...Function[List[],Sin[1,2,3]]...
                       ∧
    no matching function for call to 'sin(int64_t, int64_t, int64_t)'
```
**Explanation:** Each function has its requirements for arguments (`Sin` can only take one numerical argument). When a function is called with some inappropriate argument types, the compiler is unable to resolve it. 

```
CompileToBinary[Function[{}, Nest[List, {1}, 3]]];
  cxx::error:
    ...Function[List[],Nest[List,List[1],3]]...
                       ∧
    The type should be consistent when the function is applied repeatedly.
```
**Explanation:** The return type of a function is determined at compile time. Applying `List` repeatedly on a variable does not give a consistent type.

# Caveats

### 1. Arrays must be rectangular

**Example**
```
f = CompileToBinary[Function[{}, Table[Range[i], {i, 5}]]]
```
Attempting to create a ragged array causes run-time error. 

### 2. Avoid signed integer overflow

**Example**
```
f = CompileToBinary[Function[{Typed[x, Integer]}, x + 1]];
```
`f[10]` evaluates to 11, but the behavior of `f[2^63 - 1]` is undefined. 

### 3. The evaluation order of function arguments is generally unspecified

**Example**
```
f = CompileToBinary[Function[{}, Module[{y = 0}, {y += 5, y *= 5}; y]]]
```
The order of evaluating `y += 5` and `y *= 5` is not specified; `f[]` may gives either 5 or 25. 

### 4. Avoid reading or writing an invalidated variable

**Example**
```
Module[{g, x = 3}, g = Module[{y = 4}, x + y &]; g[]]
```
In the definition of function `g`, local variable `y` was referred, but when `g[]` is called, `y` has been invalidated. A simple fix to this issue is to pull `y` out of the local scope: 
```
Module[{g, x = 3, y = 4}, g = x + y &; g[]]  (* good *)
```

