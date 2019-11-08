## What is MathCompile

MathCompile is a package that translates Wolfram Language functions into C++ code and generate dynamic libraries that can be called in Wolfram Language. 

The primary usage of MathCompile is to speed up the execution of *Wolfram Language* code, similar to the [built-in compiler](https://reference.wolfram.com/language/guide/CodeCompilation.html). Compared to the built-in compiler, MathCompile supports functional programming much better, and it implements all supported functions so that the compiled functions do not depend on the *Wolfram* run-time library to run. 

## When to use MathCompile

Here are some scenarios where you should consider using MathCompile: 
- This part of the code is a performance bottleneck;
- The code does numerical calculation;
- The code uses loop, such as `Table`, `Do`, or `NestList`;
- The code does numerous operations on small lists.

And here are some scenarios where you cannot/do not need to use MathCompile:
- The code does symbolic computation; 
- The code uses functions that are not compilable, e.g. `NIntegrate`;
- The performance is limited by the functions highly optimized already, e.g. matrix multiplication;
- Compilation does not provide a speed-up according to tests.

## How to install

1. Clone the repository to local machine, with the path to the package begin `"<some-path>/MathCompile.wl"` ;
2. Load the package by `Get["<some-path>/MathCompile.wl"]` .

## How to use

See the [Guide](https://github.com/njpipeorgan/MathCompile/wiki/Guide).




