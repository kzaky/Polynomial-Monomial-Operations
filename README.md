# Polynomial and monomial operations

![language: Java](https://img.shields.io/badge/language-Java-b07219) ![topic: numerical methods](https://img.shields.io/badge/topic-numerical_methods-4b5563) ![year: 2013](https://img.shields.io/badge/year-2013-0284c7) ![type: coursework](https://img.shields.io/badge/type-coursework-4b5563) ![status: archived](https://img.shields.io/badge/status-archived-9ca3af)

> This repository is archived. It is kept as a record of older work and is not maintained.

A polynomial class in Java, written as university coursework in 2013. A polynomial is stored as an `ArrayList` of `Monomial` objects, and each monomial has a coefficient and a degree. Terms are kept in order with an insertion sort.

An earlier version that stores coefficients in a plain array is in [PolynomialOperations](https://github.com/kzaky/PolynomialOperations).

## What it does

```mermaid
classDiagram
    class Monomial {
        double coeff
        int degree
    }
    class Polynomial {
        sum(Polynomial)
        multiply(Polynomial)
        evaluate(x)
        differentiate()
        integrate(a, b)
        squareRoot(x0)
    }
    Polynomial "1" o-- "many" Monomial
```

| Method | Result |
|---|---|
| `sum`, `multiply` | A new polynomial |
| `evaluate(x)` | The value at `x` |
| `differentiate()` | The derivative, as a polynomial |
| `integrate(a, b)` | The definite integral from `a` to `b` |
| `squareRoot(x0)` | The square root of the polynomial's value at `x0`, by Newton-Raphson, iterated down to machine precision |

## Where the lines are

```mermaid
pie showData title Lines of Java by file
    "Polynomial.java" : 361
    "Monomial.java" : 29
```

## Run it

```bash
cd Polynomial/src
javac *.java
java Polynomial      # main() runs the class's own test method
```
